# Day 18 – Domain Gap và Augmentation

**Họ và tên:** Phạm Hoàng Minh  
**MSSV:** 2A202603064  
**Repository:** https://github.com/Adendz87/K5-L2L3-Lab-Day18-PhamHoangMinh-2A202603064-DomainGap-Augmentation  
**Môi trường huấn luyện:** Google Colab – NVIDIA Tesla T4 GPU  
**Mô hình:** YOLO26n, hai lớp car và person.

## 1. Dữ liệu và rà nhãn

Bộ dữ liệu sử dụng gồm 30 ảnh real_train, 24 ảnh test_real, 448 ảnh synthetic và 24 ảnh test_synth. Tôi đã rà soát nhãn trên toàn bộ ảnh real_train và test_real, kiểm tra class, vị trí bounding box, đối tượng bị bỏ sót và các box không phù hợp. Kết quả trên test_real: giữ nguyên 133 box, chỉnh sửa 5 box, thêm 4 box và xóa 5 box. Kết quả trên real_train: giữ nguyên 143 box, chỉnh sửa 0 box, thêm 6 box và xóa 34 box. Các thay đổi được thực hiện sau khi đối chiếu ảnh gốc với nhãn có sẵn, ưu tiên box bám sát phần đối tượng nhìn thấy và đúng định nghĩa hai lớp mục tiêu.

Ảnh tổng hợp sau rà nhãn được lưu tại results/test_labels.jpg và results/train_labels.jpg. Đây là hai ảnh trực quan dùng để kiểm tra kết quả chỉnh sửa. Các quyết định rà nhãn tập trung vào việc loại bỏ box sai hoặc không phù hợp, bổ sung đối tượng bị thiếu và giữ lại những box đã chính xác.

## 2. Baseline và domain gap

Hai baseline được huấn luyện với cùng 400 iterations, imgsz 480 và freeze 10. Mô hình real_only sử dụng 30 ảnh thật, đạt AP50 56.2 trên test_real, trong đó Car đạt 62.2 và Person đạt 50.3. Mô hình synth_only sử dụng 448 ảnh synthetic, đạt AP50 33.1 trên test_real nhưng đạt 95.5 trên test_synth.

Domain gap (điểm AP50): 62.4

Domain gap được tính bằng AP50 synth_only trên test_synth trừ AP50 synth_only trên test_real: 95.5 - 33.1 = 62.4 điểm. Chênh lệch lớn cho thấy mô hình học từ dữ liệu mô phỏng chưa tổng quát hóa tốt sang ảnh thực. Ảnh results/synth_only_misses.jpg được sử dụng để quan sát các trường hợp dự đoán sai trên ảnh thật và xem xét ảnh hưởng của khác biệt miền dữ liệu.

## 3. Quá trình thử nghiệm

Tôi thực hiện bốn thử nghiệm bổ sung, giữ cố định 400 iterations, imgsz 480 và freeze 10 để so sánh ảnh hưởng của tỷ lệ dữ liệu và augmentation.

- thu1: Kết hợp 30 ảnh thật và 200 ảnh synthetic, không bổ sung augmentation. AP50 trên ảnh thật đạt 59.6, tăng 3.4 điểm so với real_only.
- thu2: Giảm số ảnh synthetic xuống 100, giữ các yếu tố khác tương tự thu1. AP50 đạt 60.0, tăng 3.8 điểm so với baseline.
- thu3: Giữ tỷ lệ dữ liệu như thu2 và thêm horizontal flip với xác suất 0.5. AP50 đạt 60.0. Chỉ số Person tăng từ 53.9 lên 54.9 so với thu2, trong khi AP50 tổng thể không đổi.
- thu4: Giữ horizontal flip và bổ sung Mosaic với xác suất 0.5. AP50 đạt 64.4, Car đạt 71.1 và Person đạt 57.7. Đây là kết quả tốt nhất trong các cấu hình đã thử.

Các kết quả cho thấy bổ sung synthetic giúp cải thiện AP50 so với baseline real_only, nhưng tăng số lượng synthetic không mặc nhiên đem lại kết quả tốt hơn. Cấu hình thu4 kết hợp dữ liệu thật, synthetic, horizontal flip và Mosaic cho kết quả tích cực nhất. Các ảnh batch, misses và dự đoán được lưu trong thư mục results để phục vụ kiểm tra trực quan.

## 4. Kết quả và kết luận

| Thử nghiệm | Real + Synthetic | AP50 real | Car | Person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30 + 0 | 56.2 | 62.2 | 50.3 | 53.5 | 80.0 | 84.5 |
| synth_only | 0 + 448 | 33.1 | 38.4 | 27.9 | 24.6 | 83.3 | 95.5 |
| thu1 | 30 + 200 | 59.6 | 69.3 | 49.9 | 52.8 | 83.3 | 99.6 |
| thu2 | 30 + 100 | 60.0 | 66.1 | 53.9 | 51.4 | 88.0 | 100.0 |
| thu3 | 30 + 100 | 60.0 | 65.1 | 54.9 | 54.2 | 80.2 | 97.8 |
| thu4 | 30 + 100 | 64.4 | 71.1 | 57.7 | 54.2 | 81.1 | 99.8 |

Tôi lựa chọn thu4 làm cấu hình tốt nhất. So với real_only, thu4 tăng 8.2 điểm AP50 trên ảnh thật. Cấu hình này sử dụng 30 ảnh thật, 100 ảnh synthetic, horizontal flip và Mosaic, với 400 iterations, imgsz 480 và freeze 10. Cả hai lớp Car và Person đều có AP50 cao hơn baseline real_only.

Một hạn chế của đánh giá là các cấu hình đều được so sánh trên cùng 24 ảnh test_real. Điều này giúp đảm bảo tính nhất quán khi đối chiếu kết quả nhưng tập kiểm tra còn nhỏ, chưa đại diện đầy đủ cho mọi điều kiện giao thông và môi trường thực tế. Cần đánh giá thêm trên một tập ảnh thật độc lập lớn hơn để kiểm tra khả năng tổng quát hóa của mô hình.
