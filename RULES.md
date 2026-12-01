# Quy tắc Day 17 · K5 L3 · Track 4

## Bài cá nhân và kết quả thực nghiệm

- Mỗi học viên nộp repo cá nhân theo [hướng dẫn nộp](SUBMISSION.md), gồm mã thực hiện TODO, `results.csv` do mã nộp sinh ra và `report.md` dùng số đo của chính bài.
- Khi so cấu hình, thử từng thay đổi riêng ở seed 0 và dùng cùng số ảnh train cho mọi lượt phân loại. Mặc định có 55.000 ảnh train. Nếu lớp dùng cấu hình nhẹ do Coach thông báo, áp dụng cùng giá trị `--n-train` cho mọi lượt.
- Chọn cấu hình bằng tập val theo ngưỡng ở [rubric](RUBRIC.md). Dùng số đo trên test cho báo cáo cuối. Nếu chạy cùng một cấu hình và seed nhiều lần, giữ một dòng do chương trình ghi cho lượt chạy đó và giữ nguyên số đo của dòng được chọn.
- Giữ mã và test trong cấu trúc repo để Coach chạy lại. Xem [rubric](RUBRIC.md) để biết bằng chứng và cách tính điểm cho phần bắt buộc và bonus.

## Dùng AI và trao đổi bài

Làm theo thông báo của Key Coach cho Day 17 về phạm vi dùng AI, cách ghi nhận hỗ trợ và mức độ trao đổi bài được phép. Mỗi học viên chịu trách nhiệm về mã, kết quả và nội dung giải thích trong repo cá nhân.

## Nộp bài, nộp muộn và sửa sau hạn

- Gửi link repo cá nhân qua kênh Day 17 do Key Coach thông báo. Nếu repo riêng tư, thực hiện hướng dẫn cấp quyền xem bài của lớp. Mẫu tên và các file cần có nằm trong [SUBMISSION.md](SUBMISSION.md).
- Hạn mặc định là **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**. Dùng mốc riêng nếu Key Coach đã thông báo. Mức trừ khi nộp muộn và việc cập nhật repo sau hạn theo quy định của lớp.

## Bảo mật và dữ liệu

- Giữ khóa API, token và thông tin đăng nhập ngoài repo, log và ảnh chụp chia sẻ. Lưu tệp `.env` trên máy nếu bạn có dùng.
- Giữ thư mục dữ liệu MNIST, môi trường `.venv` và checkpoint `*.pt` trên máy. Các tệp cần nộp cho phần bắt buộc và bonus được liệt kê trong [SUBMISSION.md](SUBMISSION.md).
