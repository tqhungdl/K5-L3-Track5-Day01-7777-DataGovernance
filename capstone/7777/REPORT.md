# Báo cáo nhóm · Mổ xẻ một sự cố

Thay mọi chỗ trống bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** 7777
- **Thành viên:** Trần Quang Hưng, Nguyễn Tiến Đạt, Võ Sỹ Thái Sơn
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| … | Lỗi bắt đầu | … | … |
| … | … | … | … |
| … | Được phát hiện | … | … |
| … | Được xử lý | … | … |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Vào ngày 23/9/1999, Mars Climate Orbiter khởi động động cơ để vào quỹ đạo Sao Hỏa lúc 09:00:46 UTC, mất tín hiệu lúc 09:04:52 UTC, sớm hơn dự kiến 49 giây, và các nỗ lực khôi phục liên lạc đến ngày 25/9 đều thất bại. | Các dòng cuối trang 13 |
| 2 | Lỗi gì tồn tại? | Lỗi đã xảy ra là hệ thống "Small Forces" đã không sử dụng hệ thống đơn vị mét. | Đoạn MCO Root Cause của phần 4 trang 16 |
| 3 | Ai đã thấy, khi nào? | Đội thực thi sứ mệnh đã phát hiện, vào ngày 23/9/1999 | Trang 22 |
| 4 | Quyết định nào đã không được ra? | … | … |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Chính sách không ai thực thi | Trang 22 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | … | … |

## Phần B · Thẻ kiểm soát

**Cơ sở:** Báo cáo điều tra [NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10/11/1999](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf): tệp AMD dùng `lbf·s` dù đặc tả yêu cầu `N·s` (tr. 17); dữ liệu tàu và dữ liệu theo dõi có thể được đối chiếu, nhưng nhóm trao đổi bất thường qua email thay vì quy trình Incident, Surprise, Anomaly (ISA) (tr. 23); kiểm thử đầu cuối phần mềm mặt đất chưa đầy đủ (tr. 26). Ba thẻ dưới đây lần lượt chặn lỗi tại giao diện, phát hiện sai lệch khi vận hành và buộc bất thường đi tới quyết định chính thức.

**Giả định để so chi phí, không phải số liệu NASA:** 100 USD/giờ công; nếu mất nhiệm vụ, thiệt hại 100 triệu USD; xác suất xảy ra sự cố tương tự là 1% mỗi nhiệm vụ; xét *riêng từng thẻ*, giả định thẻ giảm 25% xác suất đó. Lợi ích kỳ vọng của từng thẻ theo giả định là `1% × 25% × 100 triệu = 250.000 USD`. Các thẻ có thể cùng chặn một sự cố nên không cộng ba khoản lợi ích này.

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Xác nhận đơn vị xung lực ở giao diện AMD |
| Đặt ở đâu | Trước khi phần mềm mặt đất xuất tệp AMD cho hệ thống tính quỹ đạo; kiểm lại ở mỗi bản phát hành phần mềm. |
| Ngưỡng hoặc điều kiện | 100% tệp AMD xuất ra có đơn vị `N·s` theo đặc tả; 0 tệp thiếu hoặc sai đơn vị. Phép thử đầu cuối với giá trị tham chiếu phải phát hiện cả trường hợp giá trị vẫn là `lbf·s` nhưng bị gắn nhãn `N·s`. |
| Người ký (một chức danh) | Kỹ sư hệ thống nhiệm vụ ký chấp nhận giao diện trước khi đưa bản phát hành vào vận hành. |
| Tự động thế nào | Bước kiểm thử bản phát hành dùng dữ liệu mẫu có giá trị xung lực đã biết để đối chiếu cả nhãn đơn vị lẫn trị số sau chuyển đổi; bộ kiểm tra lúc xuất tệp từ chối tệp thiếu nhãn hoặc sai đơn vị. Lỗi làm chặn phát hành và gửi cảnh báo cho người ký. |
| Bằng chứng để lại | Phiên bản đặc tả giao diện, kết quả phép thử đầu cuối, log từng tệp bị chặn và bản ghi chấp nhận có chữ ký. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Đáng làm theo giả định trên: xây bộ kiểm tra 40 giờ + 2 giờ × 10 bản phát hành = 60 giờ, tức 6.000 USD, thấp hơn lợi ích kỳ vọng 250.000 USD. Với rủi ro ban đầu 1% × 100 triệu USD, chỉ cần giảm trên 0,6% rủi ro tương đối là hòa vốn. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối chiếu thay đổi vận tốc sau mỗi lần AMD |
| Đặt ở đâu | Trong giám sát quỹ đạo khi tàu bay, sau mỗi lần xả mô men bằng động cơ (AMD). |
| Ngưỡng hoặc điều kiện | Chênh lệch trên 5% giữa thay đổi vận tốc theo mô hình và ước lượng độc lập từ dữ liệu tàu cùng dữ liệu theo dõi trong 2 lần AMD liên tiếp thì phải mở bất thường; thiếu dữ liệu để đối chiếu cũng phải mở bất thường. Ngưỡng 5% là đề xuất của nhóm, cần hiệu chỉnh theo nhiễu đo thực tế. |
| Người ký (một chức danh) | Trưởng nhóm dẫn đường ký kết luận xử lý bất thường. |
| Tự động thế nào | Job đối chiếu tính tỉ lệ chênh lệch sau mỗi AMD; khi đạt ngưỡng hoặc thiếu dữ liệu đo, tự mở phiếu ISA và gửi cảnh báo cho người ký. |
| Bằng chứng để lại | Chuỗi số liệu đo và mô hình, log phép tính chênh lệch, phiếu ISA, thời điểm cảnh báo và kết luận đã ký. |
| Đáng làm không | Đáng làm theo giả định trên: xây job 80 giờ + rà kết quả 0,5 giờ × 100 lần AMD = 130 giờ, tức 13.000 USD, thấp hơn lợi ích kỳ vọng 250.000 USD. Chỉ cần giảm trên 1,3% rủi ro tương đối là hòa vốn. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chuyển cấp và chốt bất thường quỹ đạo |
| Đặt ở đâu | Tại quy trình ISA và trước quyết định hiệu chỉnh quỹ đạo hoặc đưa tàu vào quỹ đạo Sao Hỏa. |
| Ngưỡng hoặc điều kiện | Bất thường có thể ảnh hưởng quỹ đạo còn mở quá 24 giờ phải tự chuyển cấp. Trước quyết định bay quan trọng, 100% bất thường loại này phải có kết luận xử lý hoặc chấp nhận rủi ro được ký chính thức. |
| Người ký (một chức danh) | Quản lý nhiệm vụ ký quyết định xử lý hoặc chấp nhận rủi ro. |
| Tự động thế nào | Hệ thống ISA theo dõi tuổi phiếu, tự nhắc và chuyển cấp khi quá 24 giờ; danh sách kiểm tra trước quyết định bay báo thiếu chữ ký và không cho đánh dấu hoàn tất. |
| Bằng chứng để lại | Phiếu ISA, lịch sử chuyển cấp, danh sách bất thường còn mở và bản ghi quyết định có thời điểm, chữ ký. |
| Đáng làm không | Đáng làm theo giả định trên: cấu hình hệ thống 24 giờ + xử lý bổ sung 1 giờ × 20 bất thường = 44 giờ, tức 4.400 USD, thấp hơn lợi ích kỳ vọng 250.000 USD. Chỉ cần giảm trên 0,44% rủi ro tương đối là hòa vốn. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
