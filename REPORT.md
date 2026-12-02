# Day 18 – Domain Gap và Augmentation

**Họ và tên:** Phạm Hoàng Minh  
**MSSV:** 2A202603064  
**Repository:** https://github.com/Adendz87/K5-L2L3-Lab-Day18-PhamHoangMinh-2A202603064-DomainGap-Augmentation  
**Môi trường huấn luyện:** Google Colab – NVIDIA Tesla T4 GPU  
**Mô hình:** YOLO26n, hai lớp car và person.

## 1. Dữ liệu và rà nhãn
Quá trình rà soát nhãn được thực hiện trên cả tập real_train và test_real. Với test_real, có 133 nhãn được giữ nguyên, 5 nhãn được chỉnh sửa, 4 nhãn được bổ sung và 5 nhãn bị xóa. Sau khi rà soát, tập test có 108 đối tượng car và 34 đối tượng person. Với real_train, có 143 nhãn được giữ nguyên, 6 nhãn được bổ sung và 34 nhãn bị xóa; không có nhãn nào cần chỉnh sửa. Kết quả cuối cùng của real_train gồm 135 car và 14 person. Các trường hợp được xem xét dựa trên vị trí bounding box, mức độ bao phủ đối tượng và tính nhất quán giữa nhãn với hình ảnh. Những nhãn không còn phù hợp được loại bỏ, nhãn thiếu được bổ sung và nhãn lệch được điều chỉnh. Hai ảnh results/test_labels.jpg và results/train_labels.jpg được sử dụng để kiểm tra trực quan kết quả rà soát. Do số lượng person trong real_train còn ít, đây vẫn là một hạn chế cần lưu ý khi huấn luyện và đánh giá mô hình.

## 2. Baseline và domain gap
Thí nghiệm baseline sử dụng cùng thiết lập huấn luyện YOLO26n với 400 iterations, imgsz 480 và freeze 10. Mô hình real_only được huấn luyện bằng 30 ảnh thật, đạt AP50 trên test_real là 56.2, trong đó Car đạt 62.2 và Person đạt 50.3; AP50 trên test_synth là 84.5. Mô hình synth_only sử dụng 448 ảnh synthetic, đạt AP50 trên test_synth là 95.5 nhưng chỉ đạt 33.1 trên test_real, với Car 38.4 và Person 27.9. 

Domain gap (điểm AP50): 62.4

 Khoảng cách lớn giữa kết quả trên dữ liệu synthetic và dữ liệu thật cho thấy khả năng tổng quát hóa sang miền dữ liệu thực còn hạn chế. Quan sát results/synth_only_misses.jpg cho thấy một ô tô màu bạc lớn ở tiền cảnh bị bỏ sót và được đánh dấu bằng khung đỏ. Trong results/thu4_misses.jpg, chiếc xe tương ứng đã được phát hiện bằng khung xanh, dù một số phương tiện nhỏ ở xa vẫn bị bỏ sót. Đây là bằng chứng trực quan cho thấy việc kết hợp dữ liệu thật và augmentation có thể cải thiện khả năng phát hiện, nhưng chưa loại bỏ hoàn toàn lỗi với vật thể nhỏ hoặc ở xa.

## 3. Quá trình thử nghiệm
Bốn thí nghiệm được thiết kế để kiểm tra ảnh hưởng của số lượng dữ liệu synthetic và augmentation trong khi giữ thiết lập huấn luyện ở 400 iterations, imgsz 480 và freeze 10. Ở thu1, giả thuyết là bổ sung 200 ảnh synthetic bên cạnh 30 ảnh thật sẽ giúp mô hình học thêm biến thiên dữ liệu; kết quả AP50 test_real đạt 59.6. Vì mức cải thiện còn hạn chế, thu2 giảm dữ liệu synthetic xuống 100 ảnh để kiểm tra liệu tỷ lệ dữ liệu thật cao hơn có hữu ích hơn hay không; AP50 tăng nhẹ lên 60.0. Ở thu3, giữ tỷ lệ 30 ảnh thật và 100 ảnh synthetic, đồng thời thêm horizontal flip với xác suất 0.5 để tăng đa dạng tư thế và hướng xuất hiện; AP50 vẫn là 60.0, nhưng Person tăng lên 54.9. Ở thu4, giả thuyết là kết hợp horizontal flip và Mosaic với xác suất 0.5 sẽ tạo thêm biến thiên về bố cục và tỷ lệ đối tượng; kết quả AP50 tăng lên 64.4. Vì thu4 có kết quả tốt nhất trên test_real, cấu hình này được chọn. Tuy nhiên, thu4 kết hợp đồng thời flip và Mosaic nên không thể kết luận mức tăng đến riêng từ một augmentation. Các cấu hình sử dụng số lượng ảnh synthetic được khai báo trong từng thí nghiệm; không khẳng định đã áp dụng bộ lọc theo thời tiết hoặc điều kiện môi trường nếu cấu hình không ghi nhận điều đó.

## 4. Kết quả và kết luận
Bảng so sánh cho thấy real_only đạt AP50 test_real 56.2, synth_only đạt 33.1, thu1 đạt 59.6, thu2 đạt 60.0, thu3 đạt 60.0 và thu4 đạt 64.4. Cấu hình thu4 đạt Car 71.1, Person 57.7, Recall 54.2 và Precision 81.1; AP50 trên test_synth đạt 99.8. So với baseline real_only, thu4 cải thiện 8.2 điểm AP50 trên dữ liệu thật. Đây là cấu hình tốt nhất trong các thử nghiệm đã thực hiện và được lựa chọn làm kết quả cuối cùng. Kết quả gợi ý rằng việc kết hợp dữ liệu thật với một lượng dữ liệu synthetic phù hợp và augmentation có thể giúp giảm ảnh hưởng của domain gap. Tuy nhiên, các cấu hình đều được đánh giá trên cùng 24 ảnh test_real nên phép so sánh nhất quán nhưng phạm vi đánh giá còn nhỏ. Tập test này chưa đại diện đầy đủ cho mọi điều kiện giao thông, thời tiết, ánh sáng và góc nhìn. Cần đánh giá thêm trên một tập ảnh thật độc lập lớn hơn để kiểm tra độ ổn định và khả năng tổng quát hóa của mô hình.
