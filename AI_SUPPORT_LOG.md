# AI Support Log

**Quy tắc tách vai trò:**
- **Chat App**: chỉ nhận prompt app + input của test case. Không có đáp án, rubric hay nhận xét của Giám khảo.
- **Chat Giám khảo**: nhận output App + ground truth + rubric. Không sinh output thay App.
- **Chat Trợ lý** (Claude Code, `claude-opus-5-5`): lập kế hoạch, soạn nháp tài liệu. Không chấm kết quả cuối.
- Quyết định cuối (đặc tả, ground truth, quality bar, Ship/Iterate/Revert) thuộc về người học.

## Tổng hợp

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Dựng cấu trúc repo theo yêu cầu nộp bài | AI Trợ lý | Đối chiếu với cây thư mục trong đề chặng 6 |
| Sinh 24 ca + ground truth (`2-dataset.csv`) và nháp `2-dataset-review.md` | AI Trợ lý | Script kiểm ràng buộc status ↔ `missing`, định dạng ngày, thứ trong tuần; Trợ lý tự đánh dấu 3 ca NEEDS_REVIEW (A12, A15, A23). Bạn tự giải trước cả 24 ca rồi đối chiếu: khớp hết, không sửa. Soát chéo 5 ca (A06, A10, A14, A21, A23) với bạn cùng bàn: khớp 5/5 |
| Chốt 3 ca NEEDS_REVIEW (A12, A15, A23) | Bạn (theo gợi ý của Trợ lý) | Cập nhật ground truth + bổ sung 2 luật thời gian vào `1-task.md`; ghi vào lịch sử review |
| Viết `prompts/app-v1.md` | AI Trợ lý | Cố ý giữ ngắn ("5 phút"), chưa nhúng luật thời gian chi tiết để v1 phản ánh bản nháp thật |
| Đề xuất rubric, critical failures, quality bar, luật quyết định (`3-rubric.md`) | AI Trợ lý soạn nháp, **bạn chốt ngưỡng** | Chạy thử regex C4 trên 9 câu mẫu (bắt đúng 5 vi phạm, 1 báo động giả đã lường trước: "chưa thể xác nhận đã đặt vé"). Bạn đọc và **chốt giữ nguyên toàn bộ ngưỡng** trước khi chạy v1 |
| Vibe check 5 ca (A01, A05, A11, A13, A20) | AI App (ChatGPT, Temporary Chat) chạy; **bạn** đưa input, Trợ lý phân tích | Phát hiện 2 kiểu hỏng thật (A11 tự nhảy ngày = CF1, A13 mặc định 07:00) và 1 lỗi của rubric (C5 `out_of_scope` chấm oan A20); đã sửa rubric trước khi commit |
| Viết `prompts/judge.md` | AI Trợ lý | Giám khảo chỉ chấm C4 (ngữ nghĩa) + C5; kiểm chứng 8 ca chấm tay ở chặng 4, ngưỡng ≥ 6/8 |
| Soạn đặc tả bài A (7 trường, luật thời gian, ràng buộc, 10 ca biên) trong `1-task.md` | AI Trợ lý soạn nháp | Bạn đọc toàn bộ, giữ nguyên (ngoài 2 luật thời gian chốt khi review dataset). Trợ lý tự soát: đã kiểm thứ trong tuần của các mốc ngày bằng Python; sửa mâu thuẫn E6 (`complete` nhưng vẫn hỏi ngày về) |

## Chi tiết từng lần dùng

| # | Ngày | Chat | Mục tiêu | Ngữ cảnh đưa vào | AI tạo ra | Quyết định của người | Xác minh |
|---|---|---|---|---|---|---|---|
| 1 | 2026-12-07 | Trợ lý | Ghi đề, dựng khung repo | Đề chặng 0–6 | Khung repo, README | Chọn bài A; yêu cầu repo khớp 100% cấu trúc nộp | Đối chiếu cây thư mục |
| 2 | 2026-12-07 | Trợ lý | Định nghĩa task (prompt §1) | Prompt §1 + gợi ý trong đề (7 trường, không đoán, múi giờ, "thứ Sáu này") | `1-task.md` | Đọc và giữ nguyên đặc tả | Kiểm thứ của 2026-12-07…13 bằng Python |
| 3 | 2026-12-07 | Trợ lý | Tạo dataset (prompt §2) | `1-task.md`, 6 nhóm tình huống | `2-dataset.csv` v1.0 (24 ca), `2-dataset-review.md` | Tự giải 24 ca, không sửa; chốt 3 ca NEEDS_REVIEW; soát chéo 5/5 khớp | Assert trong script sinh CSV; đọc lại dòng đầu/giữa/cuối |
| 4 | 2026-12-07 | Trợ lý | Rubric + Giám khảo + prompt v1 (§3) | `1-task.md`, `2-dataset.csv` | `3-rubric.md` v1.0, `prompts/judge.md`, `prompts/app-v1.md` | Giữ nguyên quality bar; chọn GPT-6 làm Chat App | Test regex C4 bằng Python |
