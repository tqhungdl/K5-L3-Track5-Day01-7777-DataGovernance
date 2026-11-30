# Vòng 1 · Ai quyết định? (cá nhân, rồi so theo cặp · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Với mỗi thẻ, ghi: **(a)** quyết định nằm trong việc này là gì, **(b)** governance hay management, **(c)** ai nên quyết.

Bài kiểm tra một dòng: *việc này đặt ra điều phải làm, hay thi hành điều đã được đặt ra?*

| # | Thẻ | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| 1 | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Có được đổi tên cột không? | G | Trưởng khối vận hành |
| 2 | Một đối tác bảo hiểm xin dữ liệu chuyến đi của khách để thiết kế gói bảo hiểm chuyến đi. | Có được lấy dữ liệu không để phân tích không? | M | Trưởng khối vận hành |
| 3 | Data Engineering xóa log ứng dụng cũ hơn 2 năm để tiết kiệm dung lượng. Con số 2 năm do chính nhóm này chọn. | Quyết định thời hạn lưu log ứng dụng và điều kiện được phép xóa log | Governance | Ban điều hành phê duyệt thời hạn lưu giữ vì đây là chính sách cấp công ty và liên quan đến việc chấp nhận rủi ro, chi phí lưu trữ và khả năng điều tra sự cố. |
| 4 | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm bằng dữ liệu chuyến đi 6 tháng gần nhất. | Có cho phép dùng dữ liệu chuyến đi để huấn luyện mô hình giá hay không và phải đáp ứng điều kiện nào | Governance | Nhóm định giá |
| 5 | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Bản Dashboard mới đã đủ chính xác để công bố cho giám đốc ban điều hành chưa, khớp với `gl_revenue_monthly` trong mức cho phép | G | Trưởng khối tài chính |
