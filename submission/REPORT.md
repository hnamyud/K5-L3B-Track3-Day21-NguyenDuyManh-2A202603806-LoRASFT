# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Duy Mạnh (cá nhân) · Máy: GPU local (NVIDIA GeForce RTX 4050 Laptop 6 GB, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenDuyManh-2A202603806-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Antigravity (hỗ trợ thiết lập môi trường, chạy lệnh, kiểm tra lỗi)

## 1 · Mask audit
Trong mode `decision` (mẫu `A-0002`, quyết định 3/4), chỉ có 37/1,194 token (3.1%) của quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) mang loss. Toàn bộ system prompt, định nghĩa tool, tin nhắn user, các lượt gọi tool trước đó, mọi `<tool_response>` và cặp thẻ `<think></think>` đều bị loại khỏi loss (`-100`). Tool result bắt buộc bị loại vì đó là phản hồi từ môi trường (SQLite); nếu tính loss lên nó sẽ dạy model tự bịa observation thay vì đọc kết quả thật.

## 2 · Train
Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`q/k/v/o_proj`, `gate/up/down_proj`, 10,092,544 / 606,142,464 tham số = 1.67%), `lr=2e-4` (cosine, warmup 10 steps), `epochs=1.0`, `effective_batch=8` (`batch_size=1`, `grad_accum=8`), contract `tool` (lọc 1,058 → 782 PASS → 727 dedup, split theo `task_id`, không leak dev) · rows: 1,040 (34,400 / 1,118,648 token supervised = 3.1%) · thời gian: 18.1 phút.
Loss huấn luyện giảm từ 0.6810 (step 5) xuống 0.0045 (step 130, trung bình 0.0641), cho thấy adapter khớp tốt với định dạng và quyết định trên tập train. Tuy nhiên loss thấp không đồng nghĩa model giải đúng chuỗi nhiều bước trên task mới (có thể overfit hoặc hỏng contract chưa train), nên không dùng loss để kết luận mà phải đánh giá trên dev ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
