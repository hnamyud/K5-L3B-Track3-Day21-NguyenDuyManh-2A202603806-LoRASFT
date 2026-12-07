# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Duy Mạnh (cá nhân) · Máy: GPU local (NVIDIA GeForce RTX 4050 Laptop 6 GB, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenDuyManh-2A202603806-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1eRIUR930yM4bsAYaUnGQrXK6S5yjXbUD?usp=sharing (gồm `n21-lora/` và `out/` chứa các file GGUF) · Công cụ AI đã dùng: Antigravity (hỗ trợ thiết lập môi trường, chạy lệnh, kiểm tra lỗi)

## 1 · Mask audit
Ở mode `decision` (mẫu `A-0002`, quyết định 3/4), chỉ 37/1,194 token (3.1%) thuộc quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) được tính loss. Toàn bộ system prompt, định nghĩa tool, câu hỏi của user, các lượt gọi tool trước đó, mọi `<tool_response>` và cặp thẻ `<think></think>` đều gán nhãn `-100`. Phần tool result phải loại ra vì đó là dữ liệu trả về từ SQLite; nếu tính loss lên nó, model sẽ học cách tự bịa observation khi chạy thật.

## 2 · Train
Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`q/k/v/o_proj`, `gate/up/down_proj`, 10,092,544 / 606,142,464 tham số = 1.67%), `lr=2e-4` (cosine, warmup 10 steps), `epochs=1.0`, `effective_batch=8` (`batch_size=1`, `grad_accum=8`), contract `tool` (lọc 1,058 → 782 PASS → 727 dedup, split theo `task_id`, không leak dev) · rows: 1,040 (34,400 / 1,118,648 token supervised = 3.1%) · thời gian: 18.1 phút.
Loss giảm từ 0.6810 (step 5) xuống 0.0045 (step 130, trung bình 0.0641), cho thấy adapter khớp định dạng và quyết định trên tập train. Loss thấp chưa đảm bảo model chạy đúng chuỗi nhiều bước trên task mới vì vẫn có thể overfit hoặc làm hỏng contract chưa train, nên cần chấm trên tập dev ở bước 3 để đánh giá chất lượng thật.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13769 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (sql) | base → adapted (few) | 0.15 → 0.43 (+0.28) | 1650 → 1152 |

Kết luận: Trên contract `tool`, LoRA SFT vượt xa prompt tốt nhất của chính base model (`pass^3` tăng từ `0.27` lên `1.00`, đạt 60/60 dev tasks pass cả 3 lượt; `base-tool-zero` chỉ đạt `0.07`). Số token trung bình cho mỗi task giải được giảm khoảng 4 lần (`13,769 → 3,396`) vì prompt không còn ví dụ few-shot (`1,056` so với `1,916` prompt tok/call) và không tốn token cho các lượt hỏng. Trên contract `sql` (không được train, cùng prompt `few`), kết quả không bị regression mà tăng từ `0.15` lên `0.43` (`delta = +0.2833`), chủ yếu do tỉ lệ đúng định dạng tăng từ `0.69` lên `1.00`. Đổi lại, cần tốn thời gian train một lần (18.1 phút trên RTX 4050) và quản lý thêm adapter hoặc file export.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 dev tasks) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.87 |

Export sang `f16` và `Q8_0` giữ nguyên `pass^3 = 1.00`, trong đó `Q8_0` giảm gần một nửa dung lượng xuống còn 639.4 MB. Khi nén xuống `Q4_K_M` (396.7 MB), `pass^3` tụt từ `1.00` xuống `0.87` (`pass^1 = 0.94`, `format = 1.00`) do sai số lượng tử hóa 4-bit làm model chọn nhầm tham số ở một số ca khó. Chat template nằm đầy đủ trong file GGUF (`template_in_gguf = true`, 4,168 ký tự) và `llama-server --jinja` áp dụng đúng template này trên cùng tập task (`same_task_ids = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo mới chạy với một seed (`seed = 21`), `k = 3` (`temperature = 0.7`), tập dev 60 task mỗi contract (bước export chạy trên 30 task đầu) và chưa thử baseline `many-shot` (`--many`) cho base model. Dữ liệu LogiX-VN là dữ liệu synthetic với 6 tool cố định và 5 luật vận hành, nên `pass^3 = 1.00` mới cho thấy adapter học tốt phân phối hẹp này, chưa đủ để kết luận khả năng làm việc trên domain ngoài phân phối hay các nhiệm vụ rộng hơn. Kết quả cũng chưa kiểm chứng regression trên các tác vụ hội thoại tổng quát ngoài SQL.

## 6 · Thí nghiệm Bonus (tối đa +10 điểm · chạy live, bằng chứng tại `results/bonus/`)

### 6.1 · Export với `--no-template-kwargs` (+2đ · `results/bonus/export-no-template-kwargs.json`)
Chạy lại 3 file GGUF trên cùng 30 dev tasks × `k = 3` nhưng bỏ tham số `enable_thinking=false`:

| File | Có `enable_thinking=false` (CP4) | `--no-template-kwargs` | Format | Tok / solved |
|---|---:|---:|---:|---:|
| `n21-f16.gguf` | 1.00 | 0.27 (`pass^1 = 0.46`) | 0.91 | 2986 → 3927 |
| `n21-Q8_0.gguf` | 1.00 | 0.27 (`pass^1 = 0.40`) | 0.90 | 2986 → 4448 |
| `n21-Q4_K_M.gguf` | 0.87 | 0.17 (`pass^1 = 0.33`) | 0.84 | 2978 → 5910 |

Lúc train, mọi dòng đều render với `enable_thinking=False` nên prefix kết thúc bằng `<|im_start|>assistant\n<think>\n\n</think>\n\n` ngay trước `<tool_call>`. Khi bỏ `template_kwargs`, template trong GGUF mặc định bật chế độ thinking (mở thẻ `<think>`), làm lệch prefix giữa lúc train và lúc inference. Model sinh thêm token suy luận hoặc dừng sớm (36 đến 37/90 episode dừng ngay vòng 1), khiến `pass^3` tụt mạnh dù server không báo lỗi.

### 6.2 · So sánh `--target q_proj,v_proj` vs `all-linear` ở cùng số tham số (+3đ · `results/bonus/attn-only-r70.json`)
Để khớp ngân sách tham số của `all-linear` (`r=16, α=32`: 10,092,544 params), cấu hình chỉ gắn lên attention dùng `--target q_proj,v_proj --r 70 --alpha 140` (10,035,200 params, chênh 0.57%), train 17.2 phút trên cùng 1,040 dòng và chấm trên cùng 60 dev tasks × `k = 3`:

| Cấu hình | Trainable params | `tool/zero` pass^3 (tok/solved) | `sql/few` pass^3 (tok/solved) |
|---|---:|---:|---:|
| `all-linear` (`r=16, α=32`) | 10,092,544 (1.67%) | 1.00 (3396) | 0.43 (1152) |
| `q_proj,v_proj` (`r=70, α=140`) | 10,035,200 (1.66%) | 0.98 (3422) | 0.30 (1427) |

Dù có cùng số tham số trainable và `train_loss` trung bình hơi thấp hơn (`0.0598` so với `0.0641`), chỉ gắn LoRA lên attention (`q_proj,v_proj`) vẫn thua `all-linear` trên cả contract được train (`0.98` so với `1.00`) lẫn contract `sql` (`0.30` so với `0.43`). Kết quả khớp với nhận xét trong *LoRA Without Regret*: đưa LoRA vào cả các tầng MLP (`gate/up/down_proj`) hiệu quả hơn việc tăng rank lớn cho riêng attention.

### 6.3 · Train cả hai contract `--contracts tool sql` (+5đ · `results/bonus/both-contracts.json`)
Train đồng thời `tool` và `sql` (`r=16, α=32, all-linear`, 1,407 rows gồm 1,040 tool và 367 SQL, 3.8% supervised tokens, 23.7 phút) rồi chấm trên cùng 60 dev tasks × `k = 3`:

| Adapter | `tool/zero` pass^3 (tok/solved) | `sql/zero` pass^3 (tok/solved) | `sql/few` pass^3 (tok/solved) |
|---|---:|---:|---:|
| Base (`few`) | 0.27 (13769) | — | 0.15 (1650) |
| `tool`-only (`n21-lora`) | 1.00 (3396) | — | 0.43 (1152) |
| `tool + sql` (`bonus-both-contracts`) | 0.88 (3689) | 0.97 (300) | 0.78 (623) |

Gộp cả hai contract giúp `sql/zero` đạt `0.97` (`300` tok/solved, cao hơn `sql/few = 0.78` vì khớp prompt zero-shot lúc train), nhưng kéo `tool/zero` giảm từ `1.00` xuống `0.88` do cạnh tranh dung lượng đa nhiệm ở `r=16`. Khi cả hai contract của LogiX đều đã vào tập train, `sql` trở thành dữ liệu in-distribution nên không còn dùng làm regression check được nữa. Lúc này cần đo regression bằng một năng lực held-out ngoài tập train, ví dụ một contract thứ 3 chưa train (trích xuất JSON hóa đơn/đơn hàng hoặc phân loại ticket) hoặc một benchmark tổng quát (IFEval, GSM8K, MMLU, hay dịch/tóm tắt chấm theo `chrF`) để kiểm tra xem adapter có làm giảm khả năng theo lệnh chung của base model hay không.
