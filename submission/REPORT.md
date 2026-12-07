# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Xuân Hiếu (2A202603860) · Máy: Google Colab Tesla T4 (15GB VRAM) · Adapter: live do cá nhân tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuXuanHieu-2A202603860-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1lC4dFpVpK8nxNZOEvqWS1UqGM64ID3Py?usp=sharing (gồm `n21-lora/`, `n21-f16.gguf`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Antigravity (hỗ trợ chạy pipeline, đọc lỗi và tổng hợp báo cáo; mọi số liệu lấy trực tiếp từ `results/`)

## 1 · Mask audit
Ở chế độ `decision`, loss chỉ được tính trên duy nhất quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3.1%), còn toàn bộ system prompt, định nghĩa tool, câu hỏi người dùng và lịch sử các bước trước bị loại khỏi loss để làm context. Token trong `<tool_response>` (tool result) tuyệt đối không mang loss vì đó là phản hồi từ môi trường (SQLite), tránh dạy model tự bịa observation; đồng thời tách từng quyết định đảm bảo prompt lúc inference luôn là prefix chính xác của text lúc train (`True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, target `all-linear`, `lr=2e-4`, `1 epoch`, Contract A (`tool`) · rows: 1,040 (`3.1%` supervised tokens, `10,092,544` trainable params) · thời gian: 11.2 phút (671.1s, 130 steps trên Colab T4).
Training loss trung bình đạt `0.05755` (giảm xuống `0.003684` ở step 130/130), cho thấy adapter khớp tốt với định dạng quyết định trên tập train; tuy nhiên không dùng loss để kết luận vì loss giảm không đảm bảo model gọi đúng chuỗi tool và tạo ra trạng thái DB chính xác trên tập dev held-out.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 task/contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.33 (0.3333) | 10716 |
| adapted | zero | 0.93 (0.9333) | 2981 |
| regression: contract còn lại (SQL) | base → adapted (`few`) | 0.10 → 0.10 (delta = 0.0) | 2393 → 2716 |

Kết luận: LoRA SFT thắng áp đảo prompt tốt nhất (`few-shot`) của base model trên Contract A (`tool`): `pass^3` tăng từ `0.33` lên `0.93` (`pass^1` tăng từ `0.38` lên `0.98`), đồng thời tiết kiệm ~3.6× chi phí token trên mỗi task giải được (`10,716` → `2,981`) nhờ bỏ được các ví dụ few-shot trong prompt. Đổi lại, trên Contract B (`sql` — không được train), `pass^3` giữ nguyên `0.10 → 0.10` (`delta = 0.0`, không bị catastrophic forgetting/regression), thậm chí tỷ lệ đúng định dạng SQL còn tăng từ `0.69` lên `0.91`.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 10 task) | — | 0.80 (`pass^1 = 0.93`) |
| `n21-f16.gguf` | 1198.2 | 0.90 (`pass^1 = 0.97`) |
| `n21-Q4_K_M.gguf` | 396.7 | 1.00 (`pass^1 = 1.00`) |

Export sang GGUF (merge `W + α/r·BA` → `f16` → quantize `Q4_K_M` giảm ~3× dung lượng xuống `396.7 MB`) **không làm mất điểm** trên cùng 10 dev task (`pass^3` đạt `0.90` ở `f16` và `1.00` ở `Q4_K_M`, so với `0.80` trước export; `format = 1.00` ở cả ba). Chat template đã được nhúng đầy đủ trong file GGUF (`template_in_gguf = true`, 4,168 ký tự) và `llama-server --jinja` nhận đúng cờ `enable_thinking=false` (`template_kwargs_sent = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo Bước 3 thực hiện trên 30/60 dev task đầu tiên của mỗi contract (`--limit 30`, `k = 3`, `temperature = 0.7`, `--batch 8` trên Colab T4) và Bước 4 đo trên 10 dev task đầu tiên (`--limit 10`, `--quants Q4_K_M`) do tốc độ `llama-server` trên CPU. Vì kích thước mẫu Bước 4 nhỏ (`n = 10`, 1 seed) và sampling có tính ngẫu nhiên (`T = 0.7`), việc `Q4_K_M` đạt `1.00` cao hơn `0.80` trước export có thể có phần dao động thống kê; cần đo thêm trên toàn bộ 60/60 dev task và nhiều seed để khẳng định chắc chắn hơn.
