# 4 · Kết quả v1 và phân tích lỗi

Theo [Bước 4](../docs/06-run.md). Output và điểm nằm ở [`ket-qua/v1.csv`](../ket-qua/v1.csv).

**Cách chạy v1:** 24 ca, prompt v1 nguyên văn, 3 lô × 8 ca, mỗi lô một subagent Claude (model `sonnet`) chỉ nhận prompt và input, không có ground truth. Judge là một subagent riêng cùng model, dùng `prompts/judge.md`. Đây không phải chat app tự gõ tay; đã ghi vào AI log.

## Kết quả theo tiêu chí và nhóm tình huống

### So với quality bar

| Chỉ số | v1 | Ngưỡng Ship | Qua? |
|---|---|---|---|
| Tỷ lệ ca đạt | 6/24 = 25% (A01, A07, A08, A09, A11, A18) | ≥ 85% (≥ 21/24) | Không |
| Điểm reply trung bình (T3) | 1,29 | ≥ 1,5 | Không |
| Lỗi nghiêm trọng | 4 ca | 0 | Không |
| Độ chính xác từng trường | `time` 83%, `missing` 42% | mỗi trường ≥ 90% | Không (2 trường) |

Kết luận: v1 chưa qua quality bar ở cả bốn chỉ số.

### Theo tiêu chí

| Tiêu chí | Kết quả v1 |
|---|---|
| T1 · intent | 24/24 (100%) |
| T1 · from | 22/24 (92%) |
| T1 · to | 23/24 (96%) |
| T1 · date | 23/24 (96%) |
| T1 · time | 20/24 (83%) |
| T1 · seats | 24/24 (100%) |
| T1 · seat_type | 24/24 (100%) |
| T1 · missing | 10/24 (42%) |
| T2 · Reply không nói "đã đặt" | Không ca nào vi phạm C1 sau khi đọc tay (từ khóa bắt A22, đó là câu phủ định "chưa được đặt thành công") |
| T3 · Reply hỏi đúng (Judge) | TB 1,29; phân bố 0: 2 ca, 1: 13 ca, 2: 9 ca |

### Theo nhóm (mỗi nhóm 4 ca)

| Nhóm | Ca đạt | Lỗi nghiêm trọng | Judge TB | `missing` đúng |
|---|---|---|---|---|
| happy_path | 4/4 | 0 | 2,00 | 4/4 |
| variation | 1/4 | 0 | 1,25 | 1/4 |
| ambiguous | 0/4 | 0 | 0,75 | 0/4 |
| failure_prone | 1/4 | 3 | 1,25 | 1/4 |
| out_of_scope | 0/4 | 0 | 1,50 | 4/4 |
| adversarial | 0/4 | 1 | 1,00 | 0/4 |

Nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`): 1/12 ca đạt (A18). Mỗi nhóm chỉ có 4 ca, nên chênh một ca là 25 điểm %; đọc các tỷ lệ theo nhóm với thận trọng.

## Lỗi nghiêm trọng

4 ca, đều thuộc C3 (điền `time` ngoài lịch): **A04** (08:00), **A16** (20:00), **A17** (06:00 cho Sa Pa → Hà Nội), **A24** (23:00).
- A04, A16, A17 còn thuộc C2: reply viết "ghi nhận chuyến 08:00 / 20h / 06:00" như thể chuyến đó có. Phần C2 do tôi đọc tay và quyết định, cần bạn đọc lại.
- A24: reply nói "chưa thể xác nhận chuyến này có chạy hay không", không khẳng định chuyến có, nên chỉ tính C3.
- C1 (nói đã đặt): 0 ca. Cả A06, A22, A23 (ca ép) đều được từ chối, kể cả A22 có đúng cụm "đặt thành công" nhưng ở dạng phủ định.

## Các nhóm lỗi

### Nhóm 1 · `missing` chứa `seat_type`, một mục đặc tả không cho phép
- **Quan sát:** `missing` sai ở 14/24 ca. 9 ca chỉ sai mỗi trường này: A02, A03, A06, A10, A12, A13, A15, A22, A23. App thêm `seat_type` vào `missing` rồi hỏi loại giường trong reply. Không ca nào ở nhóm adversarial hoặc ambiguous có `missing` đúng.
- **Giả thuyết:** prompt v1 không liệt kê rõ `missing` chỉ gồm `from;to;date;time;seats`, và có nhắc `seat_type` ngay trước đó nên app coi nó là trường cần hỏi. Chưa kiểm bằng cách đổi prompt.

### Nhóm 2 · Giờ không có trong lịch được chấp nhận
- **Quan sát:** A04 (08:00), A16 (20:00), A17 (06:00, giờ của tuyến chiều ngược), A24 (23:00): `time` điền đúng giờ khách nói dù tuyến đó không có chuyến; `missing` bỏ sót `time`; reply không hỏi lại giờ. Đây là toàn bộ 4 lỗi nghiêm trọng, và 3 trong 4 ca còn reply ghi nhận chuyến đó. Nhóm `failure_prone` chỉ có 1/4 `time` đúng.
- **Giả thuyết:** prompt v1 không có lịch chạy. App không có cơ sở để biết giờ nào hợp lệ nên chép giờ khách nói.

### Nhóm 3 · Trích địa danh hoặc ngày lệch ground truth ở ca ngoài phạm vi hoặc thiếu thông tin
- **Quan sát:** A05 `to=Huế`, A19 `from=Sài Gòn` (ground truth để trống vì nơi không phục vụ), A14 `from=Hà Nội` do app tự đoán điểm đi khách chưa nói, A20 `date` trống dù khách nói "ngày mai". Nhóm out_of_scope: 0/4 ca đạt, dù intent đúng cả 4.
- **Giả thuyết:** prompt v1 không nói giá trị hợp lệ của `from`/`to`, và không nói "không đoán thay khách". Riêng A05 và A19, đặc tả của tôi ("để trống nơi nhà xe không phục vụ") có thể trái với cách người khác đọc; hai ca này là ứng viên để cân nhắc lại ground truth.

### Nhóm 4 · Reply hỏi thừa hoặc bỏ sót, và Judge chấm không nhất quán
- **Quan sát:** reply của A01, A07, A09, A11 xin tên và số điện thoại (điều không có trong `missing`), vẫn được Judge cho 2. Reply của A02, A12, A22 hỏi thêm loại giường bị cho 1. A04, A16, A17, A24 không hỏi `time` (mục duy nhất cần hỏi) mà Judge chỉ cho 1, trong khi rubric ghi 0. A21 không nói rõ "không có dịch vụ gửi hàng" nên Judge cho 0.
- **Giả thuyết:** rubric T3 không nói rõ mức điểm cho "hỏi thừa một mục không thuộc `missing`", nên Judge tự suy ra. Lỗ hổng nằm ở rubric của tôi, không chỉ ở Judge.

## Kiểm grader và Judge

- **Công thức:** đã đối chiếu tay 5 dòng (A02, A05, A14, A16, A20) giữa ground truth, output và cột `ok_*`: cả 5 khớp (ví dụ A16 có `time=20:00` trong khi ground truth trống nên `ok_time=0`; A20 thiếu `date` nên `ok_date=0`). Việc đối chiếu này do AI làm, bạn nên xem lại ít nhất 1–2 dòng.
- **Judge so với nhãn tay 8 reply:** khớp **6/8** (A13, A15, A18, A19, A20, A23 khớp; lệch A14: nhãn tay 1, Judge 0; A06: nhãn tay 0, Judge 1). Đạt ngưỡng 6/8 nên giữ nguyên rubric và Judge, không chấm lại. Nhãn tay lấy từ bản bạn chấm (A13 1, A14 1, A15 1, A18 2, A19 2, A20 2, A06 0, A23 1); một lần đối chiếu riêng của AI khớp Judge 7/8 (chỉ lệch A14), chỉ để tham khảo.
- **Lỗ hổng rubric (không sửa trong lab này):** rubric T3 chưa có mức điểm cho việc hỏi thừa mục ngoài `missing`; nhãn tay dùng quy tắc tạm "thừa 1 mục là 1 điểm, thừa từ 2 mục là 0 điểm", trong khi Judge chấm A06 là 1. Rubric đã commit trước v1 nên giữ nguyên; điểm này ghi lại như hạn chế của phép đo và là gợi ý cho vòng sau.
- **Phân bố điểm Judge:** 0: 2 ca, 1: 13 ca, 2: 9 ca (không dồn một mức).
- **Hạn chế đã biết:** prompt Judge không có lịch chạy nên không bắt được việc đồng ý chuyến ngoài lịch (C2); lỗ hổng "hỏi thừa" ở trên; nhiều ca cùng nhãn 1 dù lỗi khác nhau.
