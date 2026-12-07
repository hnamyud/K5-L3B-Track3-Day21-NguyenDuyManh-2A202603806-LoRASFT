# Data card (điền bổ sung cho đường LogiX)

Bài nộp này đi theo đường LogiX mặc định (không bắt buộc `DATA_CARD.md`), ghi lại đầy đủ thông số dữ liệu để dễ kiểm chứng.

## Dữ liệu train
- Nguồn: Bộ `data/trajectories.jsonl` và `data/tasks.jsonl` do GV cung cấp trong repo Lab 21 (dữ liệu synthetic của công ty hư cấu LogiX-VN, sinh từ seed cố định).
- License, quyền dùng: Dữ liệu học tập synthetic phát hành kèm bài lab của khóa học, không chứa dữ liệu cá nhân hay bí mật thương mại thật.
- Số example → số row: 360 trajectory contract `tool` (lọc từ pool 1,058 lượt → 782 PASS → 727 dedup gồm cả `tool` và `sql`) → 1,040 row (mỗi quyết định một row) · token p50 / p95: 1,068 / 1,329 (min 931, max 1,428, không dòng nào bị cắt ở `max_length = 1,536`) · share được tính loss: 3.1% (34,400 / 1,118,648 token).
- Đã làm sạch gì, bỏ gì, vì sao: Lọc bỏ 276 trajectory có verdict FAIL từ checker v3 (loại các ca không gọi `get_shipment` trước khi đổi xe/trạng thái, tin nhắn rỗng, hoặc trả lời sai với trạng thái DB), sau đó khử trùng 55 lượt trùng lặp (782 → 727) và chỉ giữ phần quyết định cuối của model trong loss mask (loại toàn bộ `<tool_response>`).

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo khả năng gọi đúng chuỗi 6 tool vận hành (`get_shipment`, `find_vehicles`, `assign_vehicle`, `update_status`, `notify_customer`, `create_ticket`) tuân thủ 5 luật nghiệp vụ LogiX-VN và phản ánh đúng trạng thái cuối trong SQLite.
- Nguồn và số item: Tập dev của `data/tasks.jsonl` gồm 60 task cho contract `tool` (và 60 task cho contract `sql` dùng kiểm regression; bước export CP4 chấm trên 30 task đầu) · scorer: chạy tool thật trên SQLite từ seed cố định rồi chấm state cuối của database + grounding (checker v3 trong `logix/tasks.py`) · ngưỡng PASS: cả `k = 3` lượt đều PASS (`pass^3`).
- Vì sao benchmark là held-out: Tách theo `task_id` (mọi row của cùng một task nằm chung một split) và với SQL tách theo nhóm `gold_sql` (113 nhóm, 0 nhóm vắt qua hai split); `labkit.data.assert_no_leak` kiểm tra trực tiếp trước khi train, overlap `task_id` train ↔ dev = 0 / 0 / 0.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): Checker v3 chấm chặt state DB và câu kết luận (như từ khóa "đã huỷ / đã gán"), nên nếu model diễn đạt đúng ý bằng từ đồng nghĩa ngoài danh sách luật kiểm tra có thể bị chấm sai; ngược lại, checker không chấm độ tự nhiên của văn phong tiếng Việt hoặc các bước gọi tool dư thừa nếu state cuối và điều kiện grounding vẫn thỏa mãn.

## Regression
- Đo thứ gì không được train: Contract B (`sql`, 60 dev tasks, cùng prompt `few-shot`, chấm bằng cách chạy câu `SELECT` thật trên SQLite và so tập kết quả). Mục đích là kiểm tra xem fine-tune contract `tool` có làm hỏng khả năng viết SQL chưa được train hay không (kết quả thực tế không bị regression mà tăng từ `0.15` lên `0.43`).
