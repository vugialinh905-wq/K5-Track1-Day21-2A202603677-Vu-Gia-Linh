# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

Công cụ AI dùng xuyên suốt: Claude (trợ lý lập trình). Phần chạy "Chat App" và "Giám khảo" do các subagent Claude (model `sonnet`) thực hiện, không phải chat app tôi tự gõ tay.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task (`1-task.md`) | Soạn bản nháp: input, bảng output, ràng buộc, 7 ca biên | Chọn bài A; duyệt nội dung | Đối chiếu với đặc tả `docs/02-example.md`; thêm luật "mô tả khoảng thời gian không đủ để chọn chuyến thì để trống" cho ca A13 |
| Dataset và ground truth (`2-dataset.csv`) | Sinh 24 ca và ground truth (6 ca mẫu A01–A06 của đề, 18 ca mới) | Tự giải A07–A18 trước khi xem đáp án rồi đối chiếu | 3 ca tôi giải khác bản nháp (A09 sai tên `doi_huy`, A16 và A17 điền `time` ngoài lịch): bản nháp đúng, tôi sai. Chưa sửa ca ground truth nào của AI. A19–A24 do AI đề xuất, tôi chưa tự giải. **Chưa soát chéo 5 ca với bạn cùng bàn.** |
| Chốt ca NEEDS_REVIEW (A13, A21) | Đề xuất cách xử lý | Duyệt | Giữ `time` trống ở A13, giữ `from`/`to` ở A21; ghi trong `2-dataset-review.md` |
| Rubric, graders, quality bar (`3-rubric.md`, `judge.md`) | Soạn nháp tiêu chí T1–T3, lỗi nghiêm trọng C1–C3, ngưỡng, luật Ship/Iterate/Revert | Duyệt và chốt ngưỡng trước khi chạy v1 | Commit `3-rubric.md` (d8600ee) trước `ket-qua/v1.csv`. Vibe check 5 input được điền bổ sung sau khi đã có v1 và v2 (đọc lại 5 output v1, ghi rõ trong `3-rubric.md`), không phải trước khi viết rubric. |
| Chạy v1 và v2 | 6 subagent Claude chạy 24 ca (3 lô × 8) với prompt v1/v2, không thấy ground truth và không có công cụ | Duyệt prompt v2 trước khi chạy | Prompt v2 commit (d02aee4) trước khi chạy; cùng model và cùng cách chấm cho v1 và v2 |
| Chấm trường trích | Code (`scripts/cham_ket_qua.py` và script tính `ok_*`) | Không | AI đối chiếu tay 5 dòng (A02, A05, A14, A16, A20), khớp 5/5; tôi nên tự kiểm lại một hai dòng |
| Chấm reply | Giám khảo là một subagent Claude chấm v1 và v2 theo `judge.md` | Chấm tay 8 reply (A13, A14, A15, A18, A19, A20, A06, A23) để kiểm Judge | Khớp 6/8 (lệch A14 và A06): đạt ngưỡng 6/8 nên giữ nguyên Judge. Phát hiện lỗ hổng rubric "hỏi thừa", ghi ở `4-analysis.md`, không sửa rubric sau khi đã thấy kết quả |
| Lỗi nghiêm trọng C2 (reply đồng ý chuyến ngoài lịch) | AI đọc tay reply và quyết định | Đọc lại | A04, A16, A17 tính C2 ở v1; v2 không có lỗi nghiêm trọng. Nên đọc lại A06 của v2 (câu "đã ghi nhận yêu cầu... theo quy trình đặt vé") |
| Phân tích lỗi (`4-analysis.md`) | Viết bảng điểm, 4 nhóm lỗi kèm mã ca, giả thuyết | Duyệt | Tách quan sát với giả thuyết; số liệu lấy từ `v1.csv` bằng script. **Tôi chưa mở tay 3 ca mỗi nhóm lỗi để kiểm lại** |
| Prompt v2 (`app-v2.md`) | Soạn, nhắm vào hai nhóm lỗi: giờ ngoài lịch và `missing` chứa `seat_type` | Duyệt | Bỏ qua nhóm lỗi 3 và 4 vì đề chỉ cho sửa 1–2 thay đổi |
| So sánh v1 và v2, quyết định (`5-decision.md`) | Tính bảng, áp luật | Duyệt | Quyết định Iterate khớp luật commit ở `3-rubric.md`: không Ship vì 20/24 < 21/24 và `from` < 90% |
| Thêm ca v1.1 (A25, A26) | Soạn 2 ca mới | Duyệt | Chạy `scripts/kiem_dataset.py`: 26 ca, 6 nhóm, hợp lệ |
| Chốt ngưỡng và quyết định cuối | Gợi ý | **Tôi** | Ngưỡng chốt và commit trước khi chạy v1 |
