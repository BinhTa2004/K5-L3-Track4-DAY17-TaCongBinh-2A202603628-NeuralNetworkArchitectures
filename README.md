# Lab N17 · Từ mạng nơ-ron thô đến CNN, rồi làm nó tốt hơn

**K5 L3 · Track 4 · Day 17 · Bài nộp cá nhân.** Xem [checkpoint](CHECKPOINTS.md), [quy tắc làm bài](RULES.md), [hướng dẫn nộp](SUBMISSION.md) và [rubric](RUBRIC.md).

Một đường thẳng, bốn bước, cùng một bộ dữ liệu MNIST (chữ số viết tay 28×28):

![Bốn bước của lab: mạng thô, CNN, kiểm tra, cải tiến, diffusion tùy chọn](docs/img/path.png)

Mỗi bước bạn viết một đoạn code nhỏ, chạy một lệnh train, và có thêm một dòng số đo trong `results.csv`.
Bạn chọn model bằng tập **val**, chạy **3 seed** cho kết luận cuối, và viết một trang báo cáo có số.

Mọi thứ chạy trên CPU laptop: mạng thô train trong 1 giây, CNN khoảng 10 giây.
Hướng dẫn tương tác (mở bằng trình duyệt, chạy offline): [`guide/index.html`](guide/index.html).

## Bước 0 · Cài đặt (10 phút)

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python tests/test_todos.py
```

Nếu PowerShell chặn `Activate.ps1`, sau khi tạo `.venv`, dùng `.\.venv\Scripts\python.exe` thay cho `python` trong các lệnh cài đặt, test và chạy lab.

### Bash trên macOS hoặc Linux

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python tests/test_todos.py
```

Trên starter, `tests/test_todos.py` báo 6 FAIL vì các TODO còn trống.

Lần chạy `train.py` đầu tiên tự tải MNIST vào `data/`.

## Bước 1 · Mạng nơ-ron thô (25 phút)

File `tinyarch/raw.py`. Không `nn.Linear`, không optimizer: chỉ tensor và autograd.

| TODO | Bạn viết | Test |
|---|---|---|
| 1a `forward` | duỗi ảnh thành 784 số → `relu(x·W1 + b1)·W2 + b2` | đúng shape (B, 10) và đúng công thức |
| 1b `cross_entropy` | trung bình của −log p(nhãn đúng), dùng `logsumexp` | khớp `F.cross_entropy`; không ra `inf` khi logits lớn |
| 1c `sgd_step` | `w ← w − lr·grad`, rồi xoá grad | một bước trên ví dụ tính tay |

```bash
python tests/test_todos.py                 # 3 test test_1_* phải PASS
python train.py --model raw_mlp            # 2 epoch, vài giây
python train.py --model raw_mlp --seed 1   # rồi --seed 2: ba seed để có trung bình ± độ lệch chuẩn
```

Vòng train nằm trong `train.py` (hàm `train_raw`): forward → loss → `backward()` → `sgd_step`. Đọc nó:
bốn dòng đó là toàn bộ việc "học".

## Bước 2 · CNN và kiểm tra nó (30 phút)

![conv = unfold + nhân ma trận: một ô 3×3 thành một cột, cùng một kernel nhân với mọi cột](docs/img/conv_unfold.png)

File `tinyarch/conv.py`. TODO-2 `conv2d`: dùng `F.unfold` cắt ảnh thành các ô 3×3, rồi nhân **cùng một**
kernel với mọi ô (đó là weight sharing). Cẩn thận: bias có shape (C_out,), phải thành (C_out, 1) để cộng vào
(B, C_out, L). Class `CNN` đã ráp sẵn từ conv của bạn:
conv 3×3 → ReLU → pool → conv 3×3 → ReLU → pool → flatten → 10 lớp. 9,098 tham số, ít hơn mạng thô (50,890)
khoảng 5.6 lần.

```bash
python tests/test_todos.py                 # test_2_* PASS
python train.py --model cnn --seed 0       # rồi --seed 1, --seed 2
python train.py --model raw_mlp --permute  # shuffle test
python train.py --model cnn --permute
python summary.py                          # bảng tóm tắt
```

Mỗi lần chạy ghi một dòng vào `results.csv`: `val_acc`, `val_shift4` (val khi chữ số dịch phải 4 pixel), `test_acc`,
`shift2_acc` / `shift4_acc` (như trên nhưng trên tập test, chỉ để báo cáo), `p50_ms` / `p95_ms` (latency batch 1 trên CPU), `params`, `train_s`.

![Cùng một chữ số: ảnh gốc, dịch phải 4 pixel, và xáo pixel theo một hoán vị cố định](docs/img/tests.png)

Kiểm tra CNN bằng ba câu hỏi:
1. **Ít tham số hơn, có tốt hơn không?** So `raw_mlp` với `cnn` ở `val_acc` và `params`.
2. **Xáo pixel** (`--permute`: mọi ảnh xáo theo cùng một hoán vị cố định). Model nào mất nhiều hơn? Vì sao?
3. **Dịch chữ số** 4 pixel (`val_shift4`): CNN giữ được bao nhiêu? Đây là điểm yếu bạn sẽ sửa ở Bước 3.

## Bước 3 · Cải tiến: đổi một núm, hoặc đổi kiến trúc (45 phút)

Mục tiêu: robot đọc chữ số trên biển báo, và chữ số không phải lúc nào cũng nằm giữa khung hình.
**Tăng `val_shift4`, với `val_acc` giảm tối đa 0,5 điểm phần trăm so với CNN gốc.** Ở seed 0, giữ các cấu hình đạt ngưỡng `val_acc`, rồi chọn `val_shift4` cao nhất. So với CNN gốc ở cùng seed để dùng cùng tập val. Các số đo trên test dùng để báo cáo cuối.

Trước hết viết TODO-3 `random_shift` trong `tinyarch/data.py` (augmentation: dịch mỗi ảnh train một khoảng
ngẫu nhiên). Dùng `--augment` cho các model ở Bước 3 và chạy lượt xáo pixel (`--permute`) riêng. Sau đó thử, **mỗi lần đổi một thứ**, theo một trong hai hướng.

![random_shift: mỗi ảnh train dịch một khoảng ngẫu nhiên, phần lộ ra tô màu nền](docs/img/augment.png)

**Hướng A · giữ CNN, đổi một núm** (so với cấu hình gốc `w8-flatten`):

| Núm | Lệnh | Ý tưởng |
|---|---|---|
| augmentation | `--augment 2` | cho model thấy chữ số lệch ngay lúc train (TODO-3); dùng cho CNN và các kiến trúc thử ở Bước 3 |
| head | `--head gap` | lấy trung bình toàn ảnh thay vì flatten: quên vị trí. Xem cột params trước khi kết luận! |
| BatchNorm | `--bn` | chuẩn hoá sau mỗi conv |
| rộng hơn | `--width 16` | gấp đôi số kênh (đếm lại tham số!) |
| train lâu hơn | `--epochs 4` | gấp đôi thời gian train |
| dropout | `--dropout 0.2` | tắt ngẫu nhiên một phần đặc trưng lúc train |

**Hướng B · đổi kiến trúc** (các họ của bài giảng, cùng cỡ 13k–25k tham số):

![Cùng một ảnh, bốn cách đọc: MLP duỗi thành hàng, CNN trượt ô 3×3, RNN/LSTM/Mamba đọc từng hàng, ViT chia patch 4×4](docs/img/how_models_read.png)


| Model | Đọc ảnh thế nào | Cần viết | Phần bài giảng |
|---|---|---|---|
| `rnn`, `lstm`, `gru` | 28 hàng, mỗi bước một hàng 28 pixel; trả lời sau hàng cuối | không | 03 |
| `cnn_attn` | conv stem → 7×7 = 49 vị trí → 1 block self-attention | TODO-A `attention()` | 04 |
| `vit` | patch 4×4 → 49 token, 2 block, không conv | TODO-A `attention()` | 05 |
| `mamba` | 28 hàng, 2 block selective scan; chậm (vòng lặp Python), thử ở seed 0 trước | TODO-M `selective_scan()` | 06 |

TODO-A nằm ở `tinyarch/attention.py`, TODO-M ở `tinyarch/mamba.py`; kiểm tra bằng `python tests/test_extra.py`. Khi làm xong TODO-M, thử Mamba bằng `python train.py --model mamba --seed 0`.

`train.py --seed` nhận một seed cho mỗi lượt chạy. `run_all.py --seeds` nhận một hoặc nhiều seed.

```bash
python train.py --model cnn --augment 2
python train.py --model lstm --seed 0              # hoặc: python run_all.py --models rnn lstm gru --seeds 0
python train.py --model lstm --augment 2           # kiến trúc mới + augmentation = đổi hai thứ: chạy sau khi đã đo từng thứ
python summary.py
```

Thử ít nhất ba thay đổi riêng lẻ ở seed 0, trong đó **ít nhất một kiến trúc khác CNN**. Sau khi đo riêng từng thay đổi, bạn có thể thử ghép hai thay đổi đã thắng. Lượt ghép không tính vào ba thay đổi bắt buộc. Chạy cấu hình đã chọn thêm `--seed 1` và `--seed 2`, rồi đối chiếu trung bình ± độ lệch chuẩn với CNN gốc. Nếu chênh lệch nhỏ hơn độ lệch chuẩn giữa các seed, ghi rõ mức độ bất định. Khi so kiến trúc, xem thêm `params`, `p95_ms` và `train_s`.

## Bước 4 · Diffusion (tùy chọn, điểm cộng)

Cùng U-Net tí hon học **sinh** chữ số thay vì đọc chúng. Viết TODO-D1 `q_sample()` và TODO-D2 `diffusion_loss()` trong
`tinyarch/diffusion.py` (test: `tests/test_extra.py`), rồi:

```bash
python diffuse.py --epochs 3      # GPU laptop ~2 phút; CPU ~9 phút (hoặc --n-train 20000) → samples_200/20/5.png, diffusion.csv
```

![Ảnh sinh bởi U-Net tí hon ở 200, 20 và 5 lần gọi mạng](docs/img/diffusion.png)

So ảnh và thời gian ở 200 / 20 / 5 lần gọi mạng: thời gian sinh ảnh tỉ lệ với số lần gọi. Ảnh trên là một lần chạy mẫu;
ảnh của bạn sẽ khác.

## Nộp

Đẩy mã đã sửa, `results.csv` và `report.md` lên repo cá nhân. Nếu làm bonus diffusion, nộp thêm CSV và các ảnh mẫu. Xem [danh sách file, tên repo, kênh và hạn nộp](SUBMISSION.md). Chạy `python verify.py --rerun 2` trước khi gửi link. Nếu lỡ chạy lại cùng cấu hình và seed, giữ một dòng cho lượt chạy đó trong `results.csv`.

Báo cáo trả lời, mỗi câu **có số từ CSV của bạn** (trung bình ± độ lệch chuẩn khi có 3 seed):
1. Mạng thô vs CNN: accuracy và số tham số. Vì sao CNN ít tham số hơn mà vẫn tốt?
2. Shuffle test: model nào mất nhiều hơn, và điều đó nói gì về giả định của CNN?
3. Bước 3: bảng các thay đổi đã thử (`val_acc`, `val_shift4`, params, p95_ms, train_s). Thay đổi nào giúp chịu dịch, đổi lại
   mất gì? Kiến trúc khác CNN (RNN/LSTM/attention/Mamba) thắng hay thua CNN ở đây, và vì sao?
4. Đề xuất: cấu hình bạn chọn cho robot, với số đo 3 seed, và một rủi ro còn lại.

## Chấm điểm

Xem [RUBRIC.md](RUBRIC.md) để biết tiêu chí, bằng chứng và điểm bonus.

## Quy tắc

- Chọn bằng `val_shift4` trong số các cấu hình đạt ngưỡng `val_acc` ở Bước 3. Dùng số đo test cho báo cáo cuối.
- `results.csv` phải do chính code của bạn sinh ra (giảng viên chạy lại một dòng bất kỳ).
- Mọi lần chạy cùng `--n-train` (mặc định: toàn bộ 55,000 ảnh). Máy chậm: cả lớp dùng `--n-train 20000`.

## Góp ý bài lab (30 giây)

Mở [form góp ý bài lab](https://docs.google.com/forms/d/e/1FAIpQLSd8Mh7YkGEn-hnaePgbli4KqJ8-rkzCrFOIjr3YyCcrDs1UHA/viewform), chọn **Track 4** và **L3 · Day17**.
