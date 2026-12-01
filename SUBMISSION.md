# Nộp bài Day 17 · K5 L3 · Track 4

Nộp repo GitHub cá nhân. Giữ cấu trúc lab để Coach chạy lại test và thí nghiệm.

## Tên repo

Dùng mẫu `K5-L3-Track4-DAY17-HoVaTen-MSSV-NeuralNetworkArchitectures`. Viết họ tên không dấu, không khoảng trắng và điền mã số vào `MSSV`.

## File nộp

| File | Nội dung |
|---|---|
| `tinyarch/` và các tệp mã lab bạn đã sửa | Mã làm TODO và tạo kết quả. Giữ các script và test của starter. |
| `results.csv` | Đầu ra của `train.py` cho baseline, xáo pixel, lượt thử seed 0 và cấu hình chọn qua ba seed. |
| `report.md` | Báo cáo một trang ở gốc repo. Dùng bốn câu hỏi trong README hoặc nút sao chép mẫu trong guide. Ghi cả tên model và config chọn. |
| `diffusion.csv`, `samples_200.png`, `samples_20.png`, `samples_5.png` | Chỉ nộp khi làm bonus diffusion. Gồm kết quả đo và ba ảnh cùng cấu hình. |

Giữ `data/`, `.venv/` và checkpoint `*.pt` trên máy. Kiểm tra trước khi nộp từ thư mục gốc:

```bash
python verify.py --rerun 2
```

## Đẩy repo và gửi link

1. Tạo repo GitHub trống. Nếu `origin` trỏ về repo đề, chạy các lệnh sau với URL clone của repo cá nhân.

   ```bash
   git remote rename origin upstream
   git remote add origin https://github.com/TaiKhoan/TenRepo.git
   git remote -v
   ```

2. Thêm mã, CSV và báo cáo vào commit.

   ```bash
   git status --short
   git add -- tinyarch/ results.csv report.md
   ```

   Dùng `git add --` để thêm các file mã khác bạn đã sửa và các file bonus trong bảng nếu có.

3. Kiểm tra danh sách file, rồi commit và push.

   ```bash
   git diff --cached --name-only
   git commit -m "Nộp bài Day 17"
   git push -u origin HEAD
   ```

4. Mở repo trên GitHub để kiểm tra file rồi gửi URL vào kênh nhận bài Day 17 do Key Coach thông báo. Nếu repo riêng tư, cấp quyền xem theo hướng dẫn của lớp.

Hạn mặc định theo quy định chung là **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**. Dùng mốc riêng nếu Key Coach đã thông báo cho lớp.
