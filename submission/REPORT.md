# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Duy Mạnh (cá nhân) · Máy: GPU local (NVIDIA GeForce RTX 4050 Laptop 6 GB, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenDuyManh-2A202603806-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1eRIUR930yM4bsAYaUnGQrXK6S5yjXbUD?usp=sharing (gồm `n21-lora/` và `out/` chứa các file GGUF) · Công cụ AI đã dùng: Antigravity (hỗ trợ thiết lập môi trường, chạy lệnh, kiểm tra lỗi)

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
Phép đo mới chạy với một seed duy nhất (`seed = 21`), `k = 3` (`temperature = 0.7`), tập dev gồm 60 task mỗi contract (bước export chạy trên slice 30 task đầu) và chưa thử baseline `many-shot` (`--many`) cho base model. Dữ liệu LogiX-VN là synthetic với 6 tool cố định và 5 luật vận hành, nên mức `pass^3 = 1.00` phản ánh khả năng học tốt phân phối hẹp này chứ chưa chứng minh khả năng khái quát hóa sang domain ngoài phân phối hay các nhiệm vụ mở rộng khác. Ngoài ra, kết quả chưa kiểm chứng regression trên các tác vụ hội thoại tổng quát ngoài SQL.

## 6 · Thí nghiệm Bonus (tối đa +10 điểm · toàn bộ chạy live, bằng chứng tại `results/bonus/`)

### 6.1 · Export với `--no-template-kwargs` (+2đ · `results/bonus/export-no-template-kwargs.json`)
Chạy lại đúng 3 file GGUF trên cùng 30 dev tasks × `k = 3` nhưng không gửi `enable_thinking=false`:

| File | Có `enable_thinking=false` (CP4) | `--no-template-kwargs` | Format | Tok / solved |
|---|---:|---:|---:|---:|
| `n21-f16.gguf` | `1.00` | **`0.27`** (`pass^1 = 0.46`) | `0.91` | `2986 → 3927` |
| `n21-Q8_0.gguf` | `1.00` | **`0.27`** (`pass^1 = 0.40`) | `0.90` | `2986 → 4448` |
| `n21-Q4_K_M.gguf` | `0.87` | **`0.17`** (`pass^1 = 0.33`) | `0.84` | `2978 → 5910` |

**Giải thích:** Lúc train, mọi dòng đều render với `enable_thinking=False` nên prefix kết thúc bằng `<|im_start|>assistant\n<think>\n\n</think>\n\n` ngay trước `<tool_call>`. Khi bỏ `template_kwargs`, template trong GGUF mặc định bật chế độ thinking (mở `<think>`), phá vỡ **train–inference prefix alignment** đã kiểm ở CP1; model sinh token suy luận hoặc dừng sớm (36–37/90 episode dừng ngay vòng 1), làm sụp điểm `pass^3` dù server không báo bất kỳ lỗi nào.

### 6.2 · So sánh `--target q_proj,v_proj` vs `all-linear` ở cùng số tham số (+3đ · `results/bonus/attn-only-r70.json`)
Để khớp ngân sách tham số của `all-linear` (`r=16, α=32`: 10,092,544 params), cấu hình attention-only dùng `--target q_proj,v_proj --r 70 --alpha 140` (10,035,200 params, chênh lệch 0.57%), train 17.2 phút trên cùng 1,040 dòng và chấm trên cùng 60 dev tasks × `k = 3`:

| Cấu hình | Trainable params | `tool/zero` pass^3 (tok/solved) | `sql/few` pass^3 (tok/solved) |
|---|---:|---:|---:|
| `all-linear` (`r=16, α=32`) | 10,092,544 (1.67%) | **1.00** (3396) | **0.43** (1152) |
| `q_proj,v_proj` (`r=70, α=140`) | 10,035,200 (1.66%) | **0.98** (3422) | **0.30** (1427) |

**Giải thích ("LoRA Without Regret"):** Dù cùng số tham số trainable và thậm chí `train_loss` trung bình hơi thấp hơn (`0.0598` vs `0.0641`), chỉ gắn LoRA lên attention (`q_proj,v_proj`) vẫn thua `all-linear` trên cả contract được train (`0.98` vs `1.00`) lẫn khả năng chuyển giao sang `sql` (`0.30` vs `0.43`). Điều này khẳng định nhận định của *LoRA Without Regret*: đưa LoRA vào cả tầng MLP (`gate/up/down_proj`) quan trọng hơn việc dồn rank lớn vào riêng attention.

### 6.3 · Train cả hai contract `--contracts tool sql` (+5đ · `results/bonus/both-contracts.json`)
Train đồng thời cả `tool` và `sql` (`r=16, α=32, all-linear`, `1,407` rows = 1,040 tool + 367 SQL, 3.8% supervised tokens, 23.7 phút) và chấm trên cùng 60 dev tasks × `k = 3`:

| Adapter | `tool/zero` pass^3 (tok/solved) | `sql/zero` pass^3 (tok/solved) | `sql/few` pass^3 (tok/solved) |
|---|---:|---:|---:|
| Base (`few`) | 0.27 (13769) | — | 0.15 (1650) |
| `tool`-only (`n21-lora`) | **1.00** (3396) | — | 0.43 (1152) |
| **`tool + sql`** (`bonus-both-contracts`) | **0.88** (3689) | **0.97** (300) | **0.78** (623) |

**Nhận xét & Đo regression bằng gì lúc này?** Gộp cả hai contract giúp `sql/zero` tăng vọt lên `0.97` (`300` tok/solved, tốt hơn `sql/few = 0.78` vì khớp prompt zero-shot lúc train), nhưng kéo `tool/zero` giảm `1.00 → 0.88` do cạnh tranh dung lượng đa nhiệm ở `r=16`. Khi cả hai contract trong LogiX đều đã vào tập train, `sql` không còn là regression check nữa (nó là in-distribution); lúc này phải đo regression bằng **một năng lực held-out ngoài tập train** — ví dụ: (1) một contract thứ 3 chưa train (như trích xuất JSON hóa đơn/đơn hàng hoặc phân loại ticket), hoặc (2) bộ benchmark năng lực tổng quát tiếng Việt/đa năng (IFEval, GSM8K, MMLU hoặc tóm tắt/dịch thuật theo `chrF`) để đảm bảo adapter không làm mất khả năng theo lệnh chung của base model.
