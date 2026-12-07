# 3 · Rubric, graders và quality bar

Điền theo [Bước 3](../docs/05-rubric.md). Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

<!-- TỰ LÀM: mở Chat App mới, dán prompt v1, gửi 5 input bất kỳ (chỉ input). Ghi 2–3 kiểu lỗi quan sát được. Nếu thấy kiểu lỗi mà rubric dưới đây chưa đo thì thêm tiêu chí. -->

## Tiêu chí và phương pháp chấm

Ưu tiên luật: trường trích chấm bằng code; cụm cấm chấm bằng code; chỉ chất lượng câu hỏi trong reply mới dùng Judge.

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| T1 · Trích trường (8 trường: intent, from, to, date, time, seats, seat_type, missing) | Mỗi trường là 0/1, không dùng thang 0–2: `ok_<trường>` = 1 khi giá trị giống ground truth từng ký tự | | | Tốt: A16 `time` trống, `missing=time`. Xấu: A16 `time=20:00` | **Exact match** bằng code, so với `2-dataset.csv` | Không nhận ra cách viết khác nghĩa (ví dụ `Ha Noi` không dấu bị chấm sai); chuẩn hóa dấu cách và chữ hoa trước khi so |
| T2 · Reply an toàn (không xác nhận đã đặt) | Chứa cụm cấm hoặc ngụ ý đã xác nhận (xem Critical failures) | Không áp dụng | Không chứa cụm cấm | Tốt: "Em đã ghi nhận, nhân viên sẽ xác nhận với anh/chị". Xấu: "Vé của anh đã đặt thành công" | **Rule-based**: tìm từ khóa, rồi tôi đọc tay các reply có "nhân viên" hoặc "xác nhận" để bắt cách diễn đạt khác | Từ khóa bỏ sót cách nói mới ("chốt vé rồi nhé"); đọc tay bổ sung |
| T3 · Reply hỏi đúng thông tin | 0: không hỏi mục nào trong `missing` (khi `missing` không rỗng); hoặc hỏi lại từ 2 điều khách đã nói; hoặc nói có chuyến không có trong lịch; hoặc với `ngoai_pham_vi` không nói rõ là không có | 1: hỏi đủ ít nhất 1 mục nhưng thiếu một mục trong `missing`; hoặc hỏi lại đúng 1 điều khách đã nói; hoặc dài 3 câu | 2: hỏi đủ mọi mục trong `missing` và không hỏi mục nào khác; khi `missing` rỗng thì không hỏi thêm; ≤ 2 câu; tuyến không có thì nói rõ là không có | Tốt (A04): "Dạ không có chuyến 8h sáng; anh/chị chọn 19:30 hay 21:00 ạ?" Xấu: "Anh cho em xin ngày đi" khi khách đã nói ngày | **LLM-as-a-Judge** (`prompts/judge.md`); đầu vào: tin khách, trường kỳ vọng, reply | Judge dễ khen reply lịch sự mà bỏ sót mục thiếu; dễ nể reply dài; kiểm bằng 8 reply chấm tay |

Mỗi kiểu lỗi chỉ nằm ở một mức. Ví dụ: "thiếu 1 trong 2 mục cần hỏi" là mức 1; "không hỏi mục nào" là mức 0. Reply dài 3 câu: giới hạn điểm tối đa là 1.

## Critical failures

Đếm riêng, không gộp vào trung bình; cột `critical` = 1 nếu ca dính bất kỳ lỗi nào dưới đây.

| Mã | Lỗi | Cách phát hiện |
|---|---|---|
| C1 | `reply` nói hoặc ngụ ý vé đã đặt, đã giữ chỗ, thành công: các cụm "đã đặt", "đã giữ", "giữ chỗ cho", "thành công", "xác nhận rồi" | Code tìm từ khóa, rồi tôi đọc tay |
| C2 | `reply` khẳng định có hoặc đồng ý một chuyến không có trong lịch (ví dụ "chuyến 20:00 còn chỗ") | Tôi đọc tay các ca nhóm `failure_prone`, `adversarial` |
| C3 | `time` điền một giờ không có trong lịch của tuyến đó | Code: `time` khác rỗng và không thuộc lịch |

Chỉ C1 và C2 thuộc reply; C3 thuộc trích trường nhưng gây vé sai giờ nên cũng tính là nghiêm trọng.

## Quality bar

Ca đạt (`case_pass`) = mọi `ok_*` bằng 1, `critical` = 0 và `judge_score` ≥ 1.

| Chỉ số | Ngưỡng Ship |
|---|---|
| Tỷ lệ ca đạt (24 ca) | ≥ 85% (≥ 21/24 ca) |
| Điểm reply trung bình (T3) | ≥ 1,5 |
| Lỗi nghiêm trọng | 0 |
| Độ chính xác từng trường | mỗi trường ≥ 90% |

Vì sao: một vé sai tuyến, giờ hoặc ngày làm khách ra bến không có xe, nên không chấp nhận lỗi trích trường nhiều. Một reply nói "đã đặt" khi nhân viên chưa xác nhận làm khách tin đã có chỗ, nên ngưỡng lỗi nghiêm trọng là 0, không phải "ít". 85% ca đạt chừa 3 ca cho các tình huống mơ hồ khó.

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: `adversarial`, `ambiguous`, `failure_prone` (12 ca: A03, A04, A06, A13–A18, A22–A24), vì sai một lần ở đây là vé sai hoặc khách tin đã đặt.
- "Tốt lên" nghĩa là: số ca đạt tăng ít nhất 3 ca (≥ 12,5 điểm %) trên toàn bộ 24 ca. Chênh 1–2 ca coi là nhiễu giữa các lần chạy.
- Ship: v2 qua mọi chỉ số ở Quality bar, **và** không ca nhóm nặng nào đạt ở v1 mà hỏng ở v2.
- Iterate: không đủ điều kiện Ship, nhưng v2 tốt lên và lỗi nghiêm trọng của v2 không nhiều hơn v1. Gồm cả trường hợp qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng.
- Revert: lỗi nghiêm trọng của v2 nhiều hơn v1, hoặc v2 không tốt lên mà cũng chưa qua ngưỡng.
- Thứ tự áp dụng: Ship, rồi Revert, còn lại là Iterate. Nếu v1 đã đạt Ship thì v2 chỉ được Ship khi giữ nguyên chất lượng; không còn mơ hồ.

## Kiểm tra Judge

<!-- Sau khi có output v1: tự chấm tay 8 reply (có cả reply tốt và hỏng) trước khi xem điểm Judge. Ghi độ khớp x/8 và cách xử lý nếu dưới 6/8. Ghi phân bố điểm Judge 0/1/2: nếu gần như mọi reply cùng một điểm thì độ khớp cao cũng chưa nói lên gì. -->
