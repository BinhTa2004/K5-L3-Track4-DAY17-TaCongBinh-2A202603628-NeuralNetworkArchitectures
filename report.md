# Báo cáo Day 17

`n_train = 55000`, val 5000, test 10000; 2 epoch/lượt phân loại. Máy: Intel Core i7-7700HQ 2.80 GHz, Windows 10, CPU 4 luồng; Python 3.12.9, PyTorch 2.15.0+cpu. Accuracy trong bảng là **%**; ± là độ lệch chuẩn mẫu của seed 0, 1, 2, trừ bảng ghi seed 0.

## 1. MLP và CNN

| Model / config gốc | Tham số | val_acc qua 3 seed (%) |
|---|---:|---:|
| raw_mlp / default | 50,890 | 95.23 ± 0.41 |
| cnn / w8-flatten | 9,098 | 98.09 ± 0.12 |

CNN dùng cùng kernel tại mọi vị trí, học mẫu cục bộ với ít tham số hơn MLP khoảng 5.59 lần. Kết quả phù hợp với cấu trúc ảnh MNIST; so sánh này còn khác optimizer (MLP dùng SGD, CNN dùng AdamW), nên không quy toàn bộ chênh lệch cho kiến trúc.

## 2. Xáo pixel ở seed 0

| Model | val_acc ảnh gốc (%) | val_acc ảnh xáo (%) | Chênh lệch (điểm %) |
|---|---:|---:|---:|
| raw_mlp | 94.82 | 95.28 | +0.46 |
| cnn | 98.18 | 94.56 | -3.62 |

Cùng một hoán vị áp dụng cho train/val/test nên thông tin vẫn còn. MLP có thể học lại liên kết đầy đủ; mức tăng 0.46 điểm % ở một seed chưa đủ kết luận tốt hơn. CNN mất quan hệ lân cận phù hợp với kernel nên giảm 3.62 điểm %.

## 3. Thử nghiệm ở seed 0

| Model | Config | val_acc (%) | val_shift4 (%) | params | p95_ms | train_s |
|---|---|---:|---:|---:|---:|---:|
| cnn | `w8-flatten` | 98.18 | 61.40 | 9,098 | 0.628 | 34.5 |
| cnn | `w8-flatten-aug2` | 97.96 | 90.12 | 9,098 | 0.579 | 36.4 |
| cnn | `w8-flatten-bn` | 98.16 | 64.16 | 9,146 | 0.837 | 39.6 |
| lstm | `default` | 96.98 | 49.82 | 24,714 | 0.638 | 11.9 |

Ba lượt thử lần lượt chỉ thêm augmentation, BatchNorm hoặc đổi sang LSTM. LSTM đọc 28 hàng, train nhanh hơn CNN gốc nhưng nhiều tham số hơn và kém cả hai accuracy. Head flatten giữ vị trí nên CNN gốc vẫn nhạy với dịch ảnh. Augmentation ±2 pixel tăng khả năng chịu dịch mà giữ nguyên số tham số/mạng suy luận; p95 là phép đo batch 1 trên CPU và có dao động.

## 4. Cấu hình đề xuất

Chọn **model `cnn`, config `w8-flatten-aug2`** bằng val seed 0: ngưỡng `0.9818 - 0.005 = 0.9768`. Augmentation (`0.9796`) và BatchNorm (`0.9816`) đạt ngưỡng; LSTM (`0.9698`) bị loại. Augmentation có `val_shift4 = 0.9012` cao hơn BatchNorm (`0.6416`), nên được chọn trước khi chạy thêm seed 1, 2. Các chỉ số test chỉ dùng báo cáo.

| Model / config | val_acc (%) | val_shift4 (%) | test_acc (%) |
|---|---:|---:|---:|
| cnn `w8-flatten` | 98.09 ± 0.12 | 60.33 ± 1.40 | 98.47 ± 0.11 |
| cnn `w8-flatten-aug2` | 97.92 ± 0.03 | 90.01 ± 0.39 | 98.46 ± 0.11 |

Qua ba seed, chịu dịch tăng 29.69 điểm % trong khi val ảnh thường giảm 0.17 điểm %. Mỗi seed đổi cả khởi tạo và cách chia train/val theo starter. Rủi ro thực tế: dịch/rotation lớn hoặc ảnh khác MNIST vẫn có thể sai; phép thử dịch phải 4 pixel chưa chứng minh bất biến với mọi biến đổi.

**Bonus diffusion.** TinyUNet 349,633 tham số; cùng checkpoint, DDIM `eta=1`, `T=200`, seed 0, 55000 ảnh train, 3 epoch (1124.4 s). MSE train: 0.1323 → 0.0422 → 0.0364. Sinh **64 ảnh**: [200 bước](samples_200.png) 31.17 s, [20 bước](samples_20.png) 2.58 s, [5 bước](samples_5.png) 0.69 s. Ảnh 200/20 bước có nhiều chữ số nhận diện được; 5 bước nhanh nhất nhưng còn nhiễu, nét mờ/đứt hơn. Giảm số lần gọi mạng giảm thời gian sinh, đổi lại chất lượng quan sát kém hơn ở 5 bước; chưa có phép đo định lượng chất lượng ảnh.
