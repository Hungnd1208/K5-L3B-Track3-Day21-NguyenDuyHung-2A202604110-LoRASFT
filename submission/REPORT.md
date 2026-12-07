# LAB 21 · Báo cáo

Người làm: Nguyen Duy Hung · Máy: Google Colab Tesla T4 · Adapter: live

Đường: LogiX · Model: `Qwen/Qwen3-0.6B` · Repo: `K5-L3B-Track3-Day21-NguyenDuyHung-2A202604110-LoRASFT` · Thành viên và đóng góp: [TEAM.md](../TEAM.md)

Link adapter / GGUF: https://drive.google.com/drive/folders/1Oxt0QVmPUeqMCuw8i_8ITTNWksVedbUK?hl=vi · Công cụ AI đã dùng: OpenAI Codex để hỗ trợ chạy notebook, kiểm tra kết quả và soạn bản nháp.

## 1 · Mask audit

Ở task A-0002, mask `decision` tính loss trên 37/1.194 token, gồm lời gọi `assign_vehicle` và token kết thúc. Kết quả tool được giữ làm ngữ cảnh và loại khỏi loss. Kiểm tra tiền tố inference đạt. [Kết quả mask audit](../results/mask_audit.json)

## 2 · Train

LoRA dùng `r=16`, `α=32`, `all-linear`, learning rate `2e-4`, 1 epoch và batch hiệu dụng 8. Pipeline lọc PASS, khử trùng, tạo 1.040 dòng tool-call và kiểm tra task ID thuộc train. Train chạy 130 bước trong 671,5 giây (khoảng 11,2 phút). Loss theo dõi việc học trên train. Hiệu quả trên dev được đo độc lập ở CP3. [Metadata huấn luyện](../results/train_meta.json)

## 3 · So sánh trên cùng dev task IDs

CP3 dùng 30 task mỗi contract và 3 lượt lấy mẫu mỗi task. Base thử zero-shot và few-shot. Baseline few-shot đạt pass^3 cao hơn trong hai chế độ đã thử. [Bảng toàn bộ lượt chạy](../results/summary.md)

| Lượt chạy | Prompt | Pass^3 | Token / lượt PASS |
|---|---|---:|---:|
| Base tool-call tốt nhất | Few-shot | 0.37 | 10.599 |
| Adapter tool-call | Zero-shot | 1.00 | 2.986 |
| SQL regression, base → adapter | Few-shot cả hai | 0.13 → 0.13 | 2.271 → 2.316 |

Trên lát cắt này, adapter tăng pass^3 của tool-call và giảm khoảng 72% token trên mỗi lượt tool-call PASS. Trên SQL, pass^3 giữ nguyên và token trên mỗi lượt PASS tăng nhẹ. [Kết quả so sánh](../results/compare.json)

## 4 · Export

| Bản model | Kích thước (MB) | Pass^3 |
|---|---:|---:|
| Adapter HF trước export | — | 1.00 |
| GGUF f16 | 1.198,2 | 1.00 |
| GGUF Q8_0 | 639,4 | 1.00 |
| GGUF Q4_K_M | 396,7 | 0.80 |

Các bản dùng cùng dev task IDs với mốc HF và GGUF có chat template. F16 và Q8_0 giữ mức pass^3 của HF trong phép đo này. Q4_K_M nhỏ hơn và giảm 20 điểm phần trăm pass^3. [Kết quả round-trip](../results/export.json)

## 5 · Giới hạn

Phép đo chỉ bao phủ 30 dev task đầu mỗi contract với 3 lượt lấy mẫu và một cấu hình train. Kết quả SQL chỉ phản ánh lát cắt regression đã chạy.
