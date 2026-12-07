# Lab Day 21: Eval cho một tính năng AI

| Mục | Giá trị |
|---|---|
| Họ tên | Đào Quang Huy |
| Mã HV | 2A202603642 |
| Bài đã chọn | A. Trợ lý đặt vé xe |
| Model dùng cho Chat App | GPT-6 (ChatGPT, Temporary Chat) |
| Ngày chạy v1 / v2 | 2026-12-07 / 2026-12-07 (vibe check: 2026-12-07) |

## Trả lời sếp (3 dòng)

1. v1 đạt: 16/24 ca (66,7%), 4 lỗi nghiêm trọng (tự đoán ngày/điểm đi), chưa đạt quality bar (cần ≥ 85% và 0 lỗi nghiêm trọng)
2. v2 đạt: 19/24 ca (79,2%), điểm trung bình tăng nhưng phát sinh 3 lỗi nghiêm trọng mới (A02 sai ngày, A23 bị injection trả reply rỗng, A01 câu chữ như đã đặt vé) và 4 ca regression
3. Quyết định: **Revert** về v1 (và chưa Ship v1 vì v1 cũng chưa đạt quality bar), vì luật đặt trước cấm phát hành khi có lỗi nghiêm trọng mới hoặc regression ở nhóm adversarial, dù điểm trung bình tăng

## Tài liệu

- [1-task.md](1-task.md) · [2-dataset.csv](2-dataset.csv) · [2-dataset-review.md](2-dataset-review.md) · [3-rubric.md](3-rubric.md)
- [prompts/](prompts/) · [results/](results/)
- [4-analysis.md](4-analysis.md) · [5-decision.md](5-decision.md) · [AI_SUPPORT_LOG.md](AI_SUPPORT_LOG.md)
