# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mode `decision`, chỉ có đúng quyết định cuối cùng của model (`<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3.1%) được tính loss; toàn bộ system prompt, schema tool, câu hỏi người dùng, các lượt gọi tool trước đó, mọi khối `<tool_response>` và cặp thẻ `<think></think>` đều bị loại khỏi loss (gán nhãn `-100`). Tool result tuyệt đối không được tính loss vì đó là phản hồi từ thế giới bên ngoài (database SQLite) chứ không phải lời model cần sinh ra — tính loss lên phần này sẽ dạy model tự bịa (hallucinate) kết quả tool thay vì dựa vào dữ liệu thật. Nếu dùng mode `everything` (1194/1194 token = 100%), gradient sẽ bị áp đảo bởi gần 97% token ngữ cảnh và tool response, làm lãng phí dung lượng LoRA vào việc học thuộc prompt/giả lập output của môi trường thay vì tối ưu độ chính xác của quyết định gọi tool. Cuối cùng, việc tách mỗi quyết định thành một dòng riêng giúp prompt lúc inference luôn là prefix chính xác của chuỗi training (`True`), tránh lệch template như khi render gộp cả trajectory (chỉ 1/4 lượt khớp prefix).
