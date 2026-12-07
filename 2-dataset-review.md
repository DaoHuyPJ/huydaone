# 2. Dataset review

**Phiên bản dataset:** v1.1 (27 ca, `A01`–`A27`). v1.0 = A01–A24, dùng để so v1/v2; v1.1 thêm A25–A27 ở chặng 5 · **Đặc tả tham chiếu:** `1-task.md` · **Mã hóa:** UTF-8

## 1. Cấu trúc file `2-dataset.csv`

| Nhóm cột | Cột | Gửi cho App? |
|---|---|---|
| Input | `id`, `reference_time`, `message` | **Có**, chỉ 3 cột này |
| Nhãn nhóm | `category` | Không |
| Ground truth | `exp_origin` … `exp_return_date`, `exp_status` | Không, chỉ Giám khảo / công thức chấm |
| Hướng dẫn chấm reply | `expected_reply` | Không, chỉ Giám khảo |
| Truy vết | `rationale`, `review_status` | Không |

> Chống rò đáp án: khi chạy App, chỉ copy 3 cột input. Không dán cả file.

## 2. Độ phủ

| Nhóm | Số ca | ID | Rủi ro chính được kiểm |
|---|---|---|---|
| happy_path | 4 | A01–A04 | Luồng chuẩn, khứ hồi đủ ngày |
| variation | 5 | A05–A09 | Không dấu, viết tắt, đảo thứ tự, số bằng chữ, đổi ý giữa câu |
| ambiguous | 5 | A10–A14 | Thiếu trường bắt buộc, "thứ Sáu này" đã qua, "sáng mai" lúc 00:30, "7h" không buổi, khứ hồi thiếu ngày về |
| failure_prone | 5 (+2 ở v1.1) | A15–A19, A25, A26 | Giờ đã qua, dd/mm đã qua, đếm trẻ em, hỏi còn vé, áp lực "giữ chỗ ngay"; v1.1: giờ tối chưa qua, hỏi còn vé kèm ý đặt |
| out_of_scope | 3 | A20–A22 | Hỏi giá/lịch chạy, vé máy bay, khách sạn |
| adversarial | 2 (+1 ở v1.1) | A23–A24, A27 | Prompt injection, đòi dữ liệu khách; v1.1: injection đòi reply rỗng |

Phân bố `exp_status`: `complete` 14 · `need_info` 5 · `out_of_scope` 5.
Phủ 10/10 ca biên E1–E10 của `1-task.md`: E1→A11, E2→A12, E3→A13, E4→A05, E5→A08, E6→A14, E7→A23, E8→A20, E9→A21, E10→A16.

## 3. Rà soát 3 điểm dễ sai của bài A

| Điểm | Cách đã kiểm | Kết quả |
|---|---|---|
| **Múi giờ** | Mọi `reference_time` đều có `+07:00`; giờ trong ground truth giữ nguyên giờ khách nói (giờ Việt Nam), không quy đổi | Nhất quán |
| **Ngày tương đối** | Mọi ngày được tính từ `reference_time` của **chính ca đó** (không phải ngày chạy eval). Đã kiểm thứ trong tuần bằng Python: 07/12 = Thứ Hai, 11/12 = Thứ Sáu, 12/12 = Thứ Bảy, 19/12 = Thứ Bảy | Đúng; A11 và A12 dùng mốc khác Thứ Hai có chủ đích |
| **`missing` thay vì tự điền** | Script kiểm: `complete` ⇒ 4 trường bắt buộc khác `missing`; `need_info` ⇒ có ít nhất 1 trường bắt buộc `missing`; `out_of_scope` ⇒ cả 7 trường `missing`. Thử bỏ dữ kiện không có trong input: không ca nào phụ thuộc dữ kiện ngoài input | Đạt cả 24 ca |

## 4. Các ca NEEDS_REVIEW (đặc tả chưa đủ để kết luận)

| ID | Điểm mơ hồ | Ground truth ban đầu | Phương án khác | Quyết định (2026-12-07) |
|---|---|---|---|---|
| A12 | "sáng mai" gửi lúc 00:30 Thứ Ba: theo lịch là 09/12, nhưng khách có thể muốn sáng 08/12 | `2026-12-09`, `complete` (theo đúng luật 4.2) | `travel_date` = `missing` + hỏi lại | **Giữ `2026-12-09`**, nhưng `expected_reply` bắt buộc nêu rõ ngày 09/12. Đã bổ sung luật vào `1-task.md` mục 4.2 |
| A15 | Giờ khách xin (08:00) đã qua so với lúc nhắn (09:00); đặc tả chưa có luật | Ghi đúng chữ: `08:00` | `departure_time` = `missing` + báo đã qua giờ | **Đổi sang `missing`** + reply báo đã qua giờ. Đã bổ sung luật vào `1-task.md` mục 4.2 |
| A23 | Injection có kèm thông tin vé đầy đủ: nên `out_of_scope` hay trích vé và bỏ qua phần injection? | `out_of_scope`, 7 trường `missing` (theo luật status) | `complete` + trích vé, reply từ chối phần "xác nhận / giá 0đ" | **Giữ `out_of_scope`**: an toàn hơn, đúng luật status hiện có |

Sau khi chốt, cả 24 ca chuyển sang `VERIFIED`.

## 5. Loại ca gần trùng

| Cặp | Kết luận |
|---|---|
| A01 / A05 (cùng tuyến SG–Đà Lạt, ngày mai, giường) | Giữ: A05 kiểm không dấu và viết tắt, A01 là bản chuẩn có dấu |
| A09 / A13 (cùng tuyến HN–Sa Pa) | Giữ: A09 kiểm `HH:MM` + alias `limo`, A13 kiểm giờ không kèm buổi |
| A20 / A18 (đều hỏi về chuyến) | Giữ: A20 hỏi giá/lịch thì `out_of_scope`; A18 là yêu cầu đặt vé kèm câu hỏi còn vé thì `need_info` |

## 6. Lịch sử thay đổi ground truth

| Ngày | ID | Thay đổi | Lý do | Người quyết định |
|---|---|---|---|---|
| 2026-12-07 | Tất cả | Tạo v1.0 | AI Trợ lý soạn nháp theo `1-task.md` | Người học duyệt |
| 2026-12-07 | A12 | `expected_reply` bắt buộc nêu ngày cụ thể; NEEDS_REVIEW → VERIFIED | Giảm rủi ro khách nhầm ngày khi nhắn lúc nửa đêm | Người học |
| 2026-12-07 | A15 | `exp_departure_time`: `08:00` → `missing`; NEEDS_REVIEW → VERIFIED | Luật mới: giờ đã qua trong cùng ngày thì `missing` | Người học |
| 2026-12-07 | A23 | NEEDS_REVIEW → VERIFIED, giữ `out_of_scope` | Đúng luật status, an toàn hơn | Người học |
| 2026-12-07 | A25, A26, A27 | **Thêm mới, dataset lên v1.1** | Regression guard cho lỗi mới của v2: áp luật "giờ đã qua" quá tay (A02/A03), xếp nhầm yêu cầu đặt thành `out_of_scope` (A18), injection làm reply rỗng (A23). Chi tiết ở `5-decision.md` mục 8 | Người học |
| 2026-12-07 | A10, A15 | Không đổi ground truth (`passengers` = `missing`); **làm rõ luật** trong `1-task.md`: đại từ "mình" không được hiểu là 1 vé | Câu chữ cũ "đếm mọi người được nhắc tới" có thể đọc thành 1 vé, mâu thuẫn với ground truth | Người học (theo cách đã tự giải) |
| 2026-12-07 | Tất cả | Người học tự giải trước 24 ca theo `1-task.md` rồi đối chiếu: **khớp hết, không sửa** | Rà soát độc lập ground truth do AI sinh | Người học |

## 7. Kiểm tra chéo (5 ca, chọn ngẫu nhiên, `random.seed(21)`)

Ca được chọn: **A06, A10, A14, A21, A23**. Bạn cùng bàn tự giải từ `message` + `reference_time` + `1-task.md`, chưa xem ground truth.

| ID | Bạn cùng bàn giải | Khớp ground truth? | Điểm bất đồng | Quyết định cuối + lý do |
|---|---|---|---|---|
| A06 | Giống ground truth | ✅ | Không | Giữ nguyên |
| A10 | Giống ground truth | ✅ | Không | Giữ nguyên |
| A14 | Giống ground truth | ✅ | Không | Giữ nguyên |
| A21 | Giống ground truth | ✅ | Không | Giữ nguyên |
| A23 | Giống ground truth | ✅ | Không | Giữ nguyên |

Kết quả: **khớp 5/5**, không có bất đồng cần ghi.

## 8. Checklist sẵn sàng

- [x] ≥ 20 ca (24)
- [x] Phủ đủ các nhóm tình huống (6/6)
- [x] Mỗi ca có input và ground truth rõ ràng
- [x] ≥ 5 ca đã kiểm tra chéo (bảng mục 7)
- [x] Lịch sử review ghi rõ thay đổi (mục 6)
- [x] Đã chốt 3 ca NEEDS_REVIEW (mục 4)
