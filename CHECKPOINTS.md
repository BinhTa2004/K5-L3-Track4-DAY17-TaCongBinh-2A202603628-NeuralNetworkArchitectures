# Checkpoint Day 17 · K5 L3 · Track 4

Chạy các lệnh từ thư mục gốc của repo trong môi trường của lab. Xem [README](README.md) để biết lệnh setup và ví dụ chi tiết. Dùng cùng số ảnh train cho mọi lượt phân loại.

## Bước 0 · Cài đặt (10 phút)

- Tạo môi trường `.venv`, cài dependency theo lệnh dành cho terminal của bạn trong README.
- Chạy `python tests/test_todos.py`. Starter có một test qua và sáu test báo `NotImplementedError` tại các TODO. Kết quả này xác nhận bộ test chạy được với Python bạn vừa chọn. Lần chạy `train.py` đầu tiên sẽ tải MNIST vào `data/`.

## Bước 1 · Mạng nơ-ron thô (25 phút)

- Hoàn thành `forward`, `cross_entropy` và `sgd_step` trong `tinyarch/raw.py`.
- Chạy `python tests/test_todos.py`. Ba test `test_1*` cần qua. Giải thích được cách logits đi vào loss, autograd tính gradient và SGD cập nhật trọng số.
- Chạy `python train.py --model raw_mlp --seed 0`, rồi lặp lại với seed 1 và 2. Kiểm tra `results.csv` có ba dòng `raw_mlp` cấu hình `default` với `permute=0`.

## Bước 2 · CNN và xáo pixel (30 phút)

- Hoàn thành `conv2d` trong `tinyarch/conv.py`. Chạy `python tests/test_todos.py` và kiểm tra cả hai test `test_2*` qua. Giải thích cách `unfold` tạo các cột và cách CNN dùng chung kernel cho mọi vị trí.
- Chạy CNN gốc bằng `python train.py --model cnn --seed 0`, rồi lặp lại với seed 1 và 2. Kiểm tra CSV có ba dòng `cnn` cấu hình `w8-flatten` với `permute=0`.
- Tạo thêm hai dòng xáo pixel với `python train.py --model raw_mlp --seed 0 --permute` và `python train.py --model cnn --seed 0 --permute`. Chạy `python summary.py` để xem bảng riêng cho các lượt xáo pixel. So tác động của phép xáo trên hai model với baseline ở seed 0.

## Bước 3 · Cải tiến và chọn cấu hình (45 phút)

- Hoàn thành `random_shift` trong `tinyarch/data.py`. Chạy `python tests/test_todos.py` và kiểm tra cả bảy test qua. Giải thích vì sao mỗi ảnh train cần một độ dịch riêng và phần trống dùng màu nền sau chuẩn hóa.
- Chạy ít nhất ba thay đổi riêng lẻ ở seed 0, gồm ít nhất một kiến trúc khác CNN. Mỗi lượt có một dòng trong `results.csv`. Có thể thử ghép sau khi đo riêng từng thay đổi. Ba lượt bắt buộc là các lượt riêng lẻ.
- So với CNN gốc ở seed 0. Giữ các cấu hình có `val_acc` giảm tối đa 0,5 điểm phần trăm và chọn `val_shift4` cao nhất trong số đó. Nếu chưa có cấu hình đạt ngưỡng, thử thêm một thay đổi ở seed 0 rồi lọc lại. Dùng số đo trên test cho báo cáo cuối.
- Chạy cấu hình chọn thêm seed 1 và 2. Dùng `python summary.py` để lấy trung bình và độ lệch chuẩn qua ba seed. Giải thích kết quả khi so cùng seed và mức đánh đổi giữa độ chính xác với khả năng chịu dịch. Ghi model, config, số đo và lý do chọn vào `report.md`.

## Bước 4 · Diffusion (tùy chọn)

- Hoàn thành TODO-A `attention()` trong `tinyarch/attention.py` vì U-Net dùng self-attention. Làm tiếp `q_sample` và `diffusion_loss` trong `tinyarch/diffusion.py`.
- Chạy `python tests/test_extra.py`. Kiểm tra ba test attention và hai test diffusion đều PASS. Hai test Mamba có thể báo FAIL nếu TODO-M còn trống.
- Chạy `python diffuse.py --epochs 3`. Kiểm tra có `diffusion.csv` và `samples_200.png`, `samples_20.png`, `samples_5.png` tương ứng với 200, 20 và 5 lần gọi mạng. Dùng ảnh và số đo thời gian để giải thích tác động của số bước lấy mẫu.

## Trước khi nộp

- Viết đủ bốn phần của `report.md` theo [README](README.md). Dùng các số đo trong `results.csv` để giải thích kết luận.
- Chạy `python verify.py --rerun 2`. Kiểm tra mã đã sửa, CSV, báo cáo và các file bonus nếu có theo [hướng dẫn nộp](SUBMISSION.md). Xem [rubric](RUBRIC.md) để tự đối chiếu bằng chứng.
