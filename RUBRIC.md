# Rubric Day 17 · Neural Network Architectures

| Điểm | Tiêu chí và bằng chứng |
|---|---|
| 30 | Các TODO 1a, 1b, 1c, 2 và 3 trong mã nộp qua `tests/test_todos.py`. |
| 15 | `results.csv` do mã nộp sinh ra, đủ các lượt chạy và qua `verify.py --rerun 2`. |
| 15 | Bước 3 có ít nhất ba thay đổi riêng lẻ ở seed 0, trong đó có ít nhất một kiến trúc khác CNN. Báo cáo giải thích cách chọn theo tập val và trình bày kết quả của cấu hình chọn ở seed 0, 1 và 2. |
| 40 | `report.md` trả lời bốn câu hỏi trong README, có số đo từ CSV, đề xuất cấu hình và nêu một rủi ro còn lại. |
| +10 | Bonus diffusion. Hoàn thành TODO-A, D1 và D2. Nộp mã qua các test attention và diffusion, CSV, ảnh mẫu và so sánh ở 200, 20 và 5 lần gọi mạng. |

## Chọn cấu hình Bước 3

- Thử từng thay đổi ở seed 0 và so với CNN gốc ở cùng seed. Có thể thử ghép hai thay đổi sau khi đã đo riêng từng thay đổi. Lượt ghép không tính vào ba thay đổi riêng lẻ bắt buộc.
- Giữ các cấu hình có `val_acc` không thấp hơn CNN gốc quá 0,5 điểm phần trăm. Chọn cấu hình có `val_shift4` cao nhất trong số đó, rồi chạy thêm seed 1 và 2. Báo cáo trung bình ± độ lệch chuẩn trên ba seed và đối chiếu với CNN gốc.
- Coach kiểm quy trình chọn dựa trên cấu hình và số đo ghi trong báo cáo. Checker tự động kiểm schema CSV, các lượt chạy bắt buộc và các accuracy của những dòng được train lại.

**Trần 60 điểm** nếu dùng `test_acc` để chọn cấu hình hoặc accuracy của một dòng được train lại sai quá 0,003 so với CSV (0,3 điểm phần trăm).
