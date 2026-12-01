# Nộp bài Day 17 · K5 L3 · Track 4

Mỗi học viên nộp một repo GitHub cá nhân. Giữ cấu trúc thư mục của lab để Coach chạy lại test và các thí nghiệm.

## Tên repo

Dùng mẫu `K5-L3-Track4-DAY17-HoVaTen-MSSV-NeuralNetworkArchitectures`. Viết họ tên không dấu và không khoảng trắng. Điền mã số của bạn vào phần `MSSV`.

## File nộp

| File | Nội dung |
|---|---|
| `tinyarch/` và các tệp mã lab bạn đã sửa | Mã thực hiện TODO và tạo kết quả để Coach chạy lại. Giữ các script và test của starter trong repo. |
| `results.csv` | Do `train.py` sinh ra. Gồm các baseline, các lượt xáo pixel, các thử nghiệm ở seed 0 và cấu hình chọn ở ba seed. |
| `report.md` | Báo cáo một trang ở gốc repo. Dùng bốn câu hỏi trong README hoặc nút sao chép mẫu trong guide. Ghi cả tên model và config chọn. |
| `diffusion.csv`, `samples_200.png`, `samples_20.png`, `samples_5.png` | Chỉ nộp khi làm bonus diffusion. Gồm kết quả đo và ba ảnh cùng cấu hình. |

Giữ `data/`, `.venv/` và checkpoint `*.pt` trên máy. Kiểm tra trước khi nộp từ thư mục gốc:

```bash
python verify.py --rerun 2
```

## Đẩy repo và gửi link

1. Tạo repo GitHub trống trên tài khoản của bạn. Nếu `origin` vẫn trỏ về repo đề bài, đổi tên remote đó thành `upstream` rồi thêm `origin` là URL clone của repo cá nhân. Thay URL mẫu bằng URL của bạn.

   ```bash
   git remote rename origin upstream
   git remote add origin https://github.com/TaiKhoan/TenRepo.git
   git remote -v
   ```

2. Chạy `git status --short` để xem thay đổi. Stage `tinyarch/`, `results.csv`, `report.md` và các file nộp thêm ở bảng trên nếu có. Kiểm tra lại bằng `git diff --cached --name-only`, rồi commit và chạy `git push -u origin HEAD`.
3. Mở repo cá nhân trên GitHub và kiểm tra đủ file. Gửi URL repo vào kênh nhận bài Day 17 do Key Coach thông báo. Nếu dùng repo riêng tư, cấp quyền xem bài theo hướng dẫn của lớp.

Hạn mặc định theo quy định chung là **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**. Dùng mốc riêng nếu Key Coach đã thông báo cho lớp.
