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

- Trong chế độ `decision`, loss chỉ được tính trên duy nhất quyết định cuối của model (`<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3.1%), còn toàn bộ system prompt, định nghĩa tool, yêu cầu người dùng và lịch sử các bước trước đó đều bị loại khỏi loss để chỉ đóng vai trò context.
- Các token trong `<tool_response>` (tool result) tuyệt đối không được tính loss vì đó là phản hồi từ môi trường bên ngoài (SQLite), không phải phát ngôn hay hành động do model sinh ra; tính loss lên chúng sẽ dạy model tự bịa đặt observation (hallucinate kết quả tool).
- Nếu dùng chế độ `everything` (1194/1194 token = 100% mang loss), gradient sẽ bị pha loãng bởi ~97% token ngữ cảnh và ép model học thuộc prompt, schema lẫn dữ liệu trả về của DB thay vì tập trung vào năng lực gọi tool đúng luật.
- Việc tách mỗi quyết định thành một dòng huấn luyện đảm bảo prompt lúc inference luôn là prefix chính xác của chuỗi lúc train (`True`), khắc phục lỗi lệch prefix khi render cả trajectory một lần (chỉ 1/4 lượt khớp prefix).
