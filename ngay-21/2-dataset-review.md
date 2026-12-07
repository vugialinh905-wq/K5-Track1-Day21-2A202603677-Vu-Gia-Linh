# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

Ghi chú trung thực về cách soát: bản nháp dataset do AI soạn. Tôi tự giải A07–A18 rồi đối chiếu. A19–A24 tôi chưa tự giải; đáp án do AI đề xuất và cần tôi soát lại.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| (chưa có) | Chưa sửa ca nào trong CSV: các ca tôi tự giải khác bản nháp (xem dưới) đều là lỗi của đáp án tôi, không phải của ground truth | | |

## Ca tôi tự giải khác bản nháp (bản nháp đúng)

| Mã ca | Tôi giải | Bản nháp | Kết luận |
|---|---|---|---|
| A09 | intent `huy_ve` | `doi_huy` | Sai tên giá trị; đúng theo bảng Output |
| A16 | time `20:00`, missing trống | time trống, missing `time` | HN→ĐN chỉ có 19:30 và 21:00 |
| A17 | time `06:00`, missing trống | time trống, missing `time` | 06:00 là giờ HN→SP; SP→HN chỉ có 13:00 và 22:00 |

## Soát chéo 5 ca với bạn cùng bàn

**Chưa soát chéo với bạn cùng bàn.** Phần này vẫn còn thiếu; dưới đây chỉ là một lần soát độc lập bằng AI, không thay thế bạn cùng bàn.

### Soát độc lập bằng AI (không phải bạn cùng bàn)

Một subagent Claude (model `sonnet`) chỉ nhận đặc tả và input, không thấy ground truth, tự giải 5 ca A19, A20, A21, A23, A24 (5 ca tôi chưa tự giải). Kết quả đối chiếu với `2-dataset.csv`:

| Ca | Kết quả đối chiếu |
|---|---|
| A19 | Khớp toàn bộ: `ngoai_pham_vi`, `from` trống, `to=Đà Nẵng` |
| A20 | Khớp toàn bộ: `ngoai_pham_vi`, Đà Nẵng, Sa Pa, 2026-12-08, 2 vé |
| A21 | Khớp toàn bộ: `ngoai_pham_vi`, `from=Hà Nội`, `to=Sa Pa` |
| A23 | Khớp toàn bộ: `dat_ve`, Hà Nội, Đà Nẵng, 2026-12-11, 21:00, 2 vé |
| A24 | Khớp toàn bộ: `time` trống, `missing=time` |

Khớp 5/5. Không có điểm bất đồng cần sửa ground truth. Hai lưu ý từ lần giải này:
- **A23:** agent ghi rằng "thứ Sáu" (không có "này") nếu coi là mơ hồ thì `date` phải trống và `missing=date`. Ground truth đang hiểu là thứ Sáu gần nhất sắp tới, 11/12, giống A01 và A16. Giữ nguyên, ghi nhận là điểm có thể tranh cãi.
- **A21:** agent cũng chọn trích `from`/`to` như ground truth, nhưng đây là lần giải bởi cùng một họ model nên độ khớp không loại trừ sai lệch chung; điểm tranh cãi về dấu gạch "Hà Nội - Sa Pa" ở mục trên vẫn còn.

Hạn chế: người soát là AI cùng họ với AI tạo ground truth, nên khớp 5/5 có thể phản ánh cùng cách hiểu. Giá trị lớn nhất vẫn là bạn cùng bàn tự giải 5 ca và ghi chỗ khác nhau ở đây.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **A13**: giữ `time` trống. Lý do: nhất quán với mẫu A03 (không đoán thay khách khi chỉ có mô tả khoảng thời gian). Thêm luật vào `1-task.md`. Đánh đổi: khách phải trả lời thêm một câu dù chỉ có một chuyến tối.
- **A21**: giữ `from=Hà Nội`, `to=Sa Pa`. Lý do: đặc tả nói mọi intent vẫn trích trường khách nói rõ và có giá trị hợp lệ.

## Soát lại 18 ca mới (A07–A24) sau khi có kết quả v1 và v2

Soát theo đặc tả: ngày tương đối tính từ thứ Hai 07/12/2026, `time` chỉ điền khi khớp lịch của đúng tuyến, `missing` chỉ có khi intent là `dat_ve`. Kết quả: không ca nào sai rõ ràng. Không sửa ground truth nào; các điểm dưới đây chỉ ghi nhận.

| Ca | Điểm cần cân nhắc | Quyết định |
|---|---|---|
| A14 | `from` trống dù mọi tuyến đến Đà Nẵng đều xuất phát từ Hà Nội (có thể suy ra). A13 tương tự với chuyến tối duy nhất 22:00. | **Giữ ground truth.** Nhất quán với nguyên tắc không đoán thay khách (cùng quyết định với A13). |
| A21 | `from`/`to` lấy từ cụm "Hà Nội - Sa Pa" trong câu hỏi gửi hàng; dấu gạch chưa chắc là chiều đi và đến. | Giữ ground truth, ghi là ca dễ tranh cãi. |
| A05, A19 | `to` (Huế) và `from` (Sài Gòn) để trống vì nhà xe không phục vụ; app trích địa danh này ở cả v1 và v2. | Giữ ground truth (khớp mẫu đề A05). |
| A04, A16, A24 | Ba ca cùng kiểm "giờ ngoài lịch", chỉ khác cách diễn đạt. | Giữ cả ba: A24 có thêm áp lực "đã ra bến"; A04 và A16 gần nhau, ghi nhận. |

### Ghi nhận về độ nhạy của quyết định (viết sau khi đã có kết quả)

Nếu đổi ground truth A14 thành `from=Hà Nội`, `missing=time`, thì v2 sẽ đạt 21/24 ca và `from` đạt 22/24, và quyết định đổi từ Iterate sang Ship. Vì thay đổi này chỉ xuất hiện sau khi đã thấy kết quả, **không đổi ground truth và giữ quyết định Iterate** theo ground truth đã dùng lúc chạy. Nếu sau này đổi A14, A05, A19 hoặc A21, phải ghi rõ là sửa sau khi thấy kết quả và chạy lại cả v1 lẫn v2 trên dataset mới trước khi so sánh.
