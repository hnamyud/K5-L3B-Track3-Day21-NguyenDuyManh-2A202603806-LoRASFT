# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Duy Mạnh (cá nhân) · Máy: GPU local (NVIDIA GeForce RTX 4050 Laptop 6 GB, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenDuyManh-2A202603806-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: (cần cập nhật link HF/Drive sau khi upload `adapters/n21-lora` và `out/n21-*.gguf`) · Công cụ AI đã dùng: Antigravity (hỗ trợ thiết lập môi trường, chạy lệnh, kiểm tra lỗi)

## 1 · Mask audit
Trong mode `decision` (mẫu `A-0002`, quyết định 3/4), chỉ có 37/1,194 token (3.1%) của quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) mang loss. Toàn bộ system prompt, định nghĩa tool, tin nhắn user, các lượt gọi tool trước đó, mọi `<tool_response>` và cặp thẻ `<think></think>` đều bị loại khỏi loss (`-100`). Tool result bắt buộc bị loại vì đó là phản hồi từ môi trường (SQLite); nếu tính loss lên nó sẽ dạy model tự bịa observation thay vì đọc kết quả thật.

## 2 · Train
Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`q/k/v/o_proj`, `gate/up/down_proj`, 10,092,544 / 606,142,464 tham số = 1.67%), `lr=2e-4` (cosine, warmup 10 steps), `epochs=1.0`, `effective_batch=8` (`batch_size=1`, `grad_accum=8`), contract `tool` (lọc 1,058 → 782 PASS → 727 dedup, split theo `task_id`, không leak dev) · rows: 1,040 (34,400 / 1,118,648 token supervised = 3.1%) · thời gian: 18.1 phút.
Loss huấn luyện giảm từ 0.6810 (step 5) xuống 0.0045 (step 130, trung bình 0.0641), cho thấy adapter khớp tốt với định dạng và quyết định trên tập train. Tuy nhiên loss thấp không đồng nghĩa model giải đúng chuỗi nhiều bước trên task mới (có thể overfit hoặc hỏng contract chưa train), nên không dùng loss để kết luận mà phải đánh giá trên dev ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13769 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (sql) | base → adapted (few) | 0.15 → 0.43 (+0.28) | 1650 → 1152 |

Kết luận: LoRA SFT thắng áp đảo prompt mạnh nhất của chính base model trên contract `tool` (`pass^3`: `0.27 → 1.00`, 60/60 dev tasks đều pass cả 3 lượt; `base-tool-zero` chỉ đạt `0.07`), đồng thời giảm ~4× chi phí token cho mỗi task giải được (`13,769 → 3,396`) do không cần nhồi ví dụ few-shot (`1,056` vs `1,916` prompt tok/call) và không tốn lượt fail. Trên contract `sql` (không được train, cùng prompt `few`), không xảy ra regression mà còn tăng `0.15 → 0.43` (`delta = +0.2833`), chủ yếu do tuân thủ format tăng từ `0.69 → 1.00`. Đổi lại, cần chi phí train một lần (~18.1 phút trên RTX 4050) và quản lý thêm adapter/file export.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 dev tasks) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.87 |

Export sang `f16` và `Q8_0` không làm mất điểm nào (`pass^3 = 1.00`, `Q8_0` giảm gần một nửa dung lượng còn 639.4 MB); khi nén xuống `Q4_K_M` (396.7 MB), `pass^3` giảm từ `1.00` xuống `0.87` (`pass^1 = 0.94`, `format = 1.00`) do sai số lượng tử hóa 4-bit làm model chọn nhầm tham số ở một vài ca khó. Chat template có nằm đầy đủ trong file GGUF (`template_in_gguf = true`, 4,168 ký tự) và được `llama-server --jinja` áp dụng nhất quán (`same_task_ids = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo mới chạy với một seed duy nhất (`seed = 21`), `k = 3` (`temperature = 0.7`), tập dev gồm 60 task mỗi contract (bước export chạy trên slice 30 task đầu) và chưa thử baseline `many-shot` (`--many`) cho base model. Dữ liệu LogiX-VN là synthetic với 6 tool cố định và 5 luật vận hành, nên mức `pass^3 = 1.00` phản ánh khả năng học tốt phân phối hẹp này chứ chưa chứng minh khả năng khái quát hóa sang domain ngoài phân phối hay các nhiệm vụ mở rộng khác. Ngoài ra, toàn bộ thí nghiệm mới dùng một cấu hình LoRA cố định (`r=16, lr=2e-4, 1 epoch`) trên GPU RTX 4050 (`bf16`) và chưa kiểm chứng regression trên các tác vụ hội thoại tổng quát ngoài SQL.
