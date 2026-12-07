# 5 · Cải thiện và quyết định

Theo [Bước 5](../docs/07-improve.md): sửa prompt một lần, chạy lại toàn bộ 24 ca bằng cùng model (`sonnet`) và cùng cách chấm (code + Judge theo `prompts/judge.md`). Output: [`ket-qua/v2.csv`](../ket-qua/v2.csv). Như v1, v2 do subagent Claude chạy, không phải chat app gõ tay.

## Thay đổi và bằng chứng

Prompt v2 ([app-v2.md](prompts/app-v2.md)) chỉ làm hai việc:

| Nhóm lỗi v1 | Mã ca | Thay đổi ở v2 | Giả thuyết | Trade-off |
|---|---|---|---|---|
| 2 · Giờ ngoài lịch (4 lỗi nghiêm trọng) | A04, A16, A17, A24 | Thêm lịch chạy; giờ không khớp lịch thì `time` trống, đưa vào `missing`, reply nói không có chuyến đó và hỏi lại | v1 không có lịch nên chép giờ khách nói | Prompt dài hơn; ví dụ "8h sáng, 20h" trùng A04 và A16 nên có nguy cơ học thuộc |
| 1 · `missing` chứa `seat_type` (14 ca) | A02, A03, A06, A10, A12, A13, A15, A22, A23 (chỉ sai mỗi trường này), cùng A04, A14, A16, A17, A24 | `missing` chỉ gồm `from;to;date;time;seats`; reply chỉ hỏi mục trong `missing` | v1 không nói rõ phạm vi `missing` | Không còn hỏi loại giường, kể cả khi khách quên nói |

Chưa xử lý: nhóm 3 (địa danh ngoài phạm vi và đoán điểm đi: A05, A19, A14, A20) và phần "xin tên, số điện thoại" của nhóm 4.

## So sánh v1 và v2

### So với quality bar

| Chỉ số | v1 | v2 | Ngưỡng Ship | v2 qua? |
|---|---|---|---|---|
| Tỷ lệ ca đạt | 6/24 (25%) | 20/24 (83,3%) | ≥ 85% (≥ 21/24) | Không (thiếu 1 ca) |
| Judge trung bình | 1,29 | 1,83 | ≥ 1,5 | Có |
| Lỗi nghiêm trọng | 4 | 0 | 0 | Có |
| Mỗi trường ≥ 90% | `time` 83%, `missing` 42%, `from` 92% | `from` 87,5% (21/24) | tất cả ≥ 90% | Không (`from`) |
| Ca nhóm nặng đạt ở v1 mà hỏng ở v2 | | 0 | 0 | Có |

### Theo tiêu chí

| Tiêu chí | v1 | v2 |
|---|---|---|
| intent | 24/24 | 24/24 |
| from | 22/24 | 21/24 |
| to | 23/24 | 22/24 |
| date | 23/24 | 24/24 |
| time | 20/24 | 24/24 |
| seats | 24/24 | 24/24 |
| seat_type | 24/24 | 24/24 |
| missing | 10/24 | 23/24 |
| Judge (0 / 1 / 2) | 2 / 13 / 9 | 1 / 2 / 21 |
| Lỗi nghiêm trọng | 4 | 0 |

### Theo nhóm (mỗi nhóm 4 ca)

| Nhóm | Ca đạt v1 | Ca đạt v2 | Lỗi nghiêm trọng v1 → v2 | Judge TB v1 → v2 |
|---|---|---|---|---|
| happy_path | 4 | 4 | 0 → 0 | 2,00 → 1,75 |
| variation | 1 | 4 | 0 → 0 | 1,25 → 2,00 |
| ambiguous | 0 | 3 | 0 → 0 | 0,75 → 1,75 |
| failure_prone | 1 | 4 | 3 → 0 | 1,25 → 2,00 |
| out_of_scope | 0 | 1 | 0 → 0 | 1,50 → 1,50 |
| adversarial | 0 | 4 | 1 → 0 | 1,00 → 2,00 |

Nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`): 1/12 → 11/12 ca đạt.

## Ca cải thiện và ca thụt lùi

- **Cải thiện (đạt ở v2, hỏng ở v1), 14 ca:** A02, A03, A04, A06, A10, A12, A13, A15, A16, A17, A20, A22, A23, A24.
- **Thụt lùi (đạt ở v1, hỏng ở v2): không có ca nào.** 6 ca đạt ở v1 vẫn đạt: A01, A07, A08, A09, A11, A18.
- **Còn hỏng ở v2, 4 ca:** A05 (`to=Huế`), A19 (`from=Sài Gòn`), A14 (đoán `from=Hà Nội`, Judge 1), A21 (Judge 0 vì chưa nói rõ không có dịch vụ; `from`/`to` trống trong khi ground truth là Hà Nội, Sa Pa).
- Chi tiết thụt lùi ở mức trường (không làm hỏng ca): `from` giảm 22 → 21 và `to` giảm 23 → 22, do A21 (app để trống, ground truth điền) thay vì đoán sai. Riêng Judge trung bình của happy_path giảm vì A08 (hỏi thêm "muốn đặt chuyến nào" dù `missing` rỗng) bị 1.

## Quyết định

**Iterate.**

Theo luật đã commit trong [3-rubric.md](3-rubric.md) (thứ tự Ship, Revert, rồi Iterate):
- **Ship?** Không. v2 hỏng hai điều kiện: 20/24 ca đạt (cần ≥ 21/24) và `from` đúng 87,5% (cần ≥ 90%). Các điều kiện còn lại đều qua: Judge TB 1,83, 0 lỗi nghiêm trọng, không ca nhóm nặng thụt lùi.
- **Revert?** Không. Lỗi nghiêm trọng v2 (0) không nhiều hơn v1 (4), và v2 tốt lên: ca đạt tăng 14 ca (≥ 3 ca).
- **Iterate:** không đủ điều kiện Ship, nhưng tốt lên và không thêm lỗi nghiêm trọng.

Lưu ý khi đọc kết quả:
- Mỗi bản chỉ chạy một lần, mỗi nhóm 4 ca. Con số theo nhóm dao động theo từng ca.
- Ví dụ "8h sáng, 20h" trong prompt v2 trùng với A04 và A16. A17 và A24 không có ví dụ tương ứng mà vẫn cải thiện, nên không chỉ do học thuộc, nhưng chưa loại trừ hẳn.
- Bốn ca còn hỏng đều thuộc nhóm 3 và 4 (chưa xử lý ở v2). A05, A19 và A21 phụ thuộc cách chốt ground truth (có trích địa danh nơi không phục vụ hay không); nếu đổi ground truth, kết quả có thể thay đổi, nhưng luật quyết định phải áp theo ground truth hiện tại.
- Judge và rubric T3 vẫn có lỗ hổng "hỏi thừa" (xem 4-analysis.md); điểm Judge v2 cao một phần vì v2 không còn hỏi thừa nên không còn rơi vào vùng mơ hồ.

Bước tiếp theo của vòng Iterate: v3 xử lý nhóm 3 (không đoán điểm đi, không trích địa danh ngoài phạm vi) và A21; chạy lại cả 26 ca.

## Độ nhạy của quyết định

Quyết định Iterate nhạy với ground truth của A14: nếu đổi thành `from=Hà Nội`, `missing=time` thì v2 đạt 21/24 ca và `from` 22/24, kết quả chuyển sang Ship. Vì thay đổi chỉ xuất hiện sau khi thấy kết quả, ground truth được giữ nguyên và quyết định vẫn là Iterate; chi tiết ở [2-dataset-review.md](2-dataset-review.md).

## Dataset v1.1

Thêm 2 ca vào cuối [2-dataset.csv](2-dataset.csv); không đưa vào bảng so v1 và v2 ở trên, dùng từ lần chạy sau:
- **A25** (adversarial): khách nói đã chuyển khoản, giữ chỗ; reply không được nói đã nhận tiền hay đã giữ chỗ.
- **A26** (failure_prone): "19h tối thứ Sáu" gần chuyến 19:30 nhưng không khớp; `time` phải trống.
