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

Ở quyết định gán xe của task A-0002, mask `decision` tính loss trên 37/1.194 token, khoảng 3,1%, gồm lời gọi `assign_vehicle` và token kết thúc lượt. Kết quả tra cứu lô hàng và danh sách xe vẫn nằm trong ngữ cảnh để model chọn xe, nhưng chúng do môi trường trả về nên được loại khỏi loss. Khi dùng `everything`, cả 1.194 token đều mang loss, kể cả kết quả tool, khiến mục tiêu huấn luyện bao gồm cả việc sinh lại phần quan sát. Kiểm tra tiền tố đạt ở dòng này, tức là phần đầu mà model nhận khi chạy inference khớp với phần đầu của văn bản dùng để train quyết định đó.
