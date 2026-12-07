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

<!-- Chưa thực hiện. Ghi mã ca, kết quả đối chiếu, điểm bất đồng và cách xử lý. -->

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **A13**: giữ `time` trống. Lý do: nhất quán với mẫu A03 (không đoán thay khách khi chỉ có mô tả khoảng thời gian). Thêm luật vào `1-task.md`. Đánh đổi: khách phải trả lời thêm một câu dù chỉ có một chuyến tối.
- **A21**: giữ `from=Hà Nội`, `to=Sa Pa`. Lý do: đặc tả nói mọi intent vẫn trích trường khách nói rõ và có giá trị hợp lệ.
