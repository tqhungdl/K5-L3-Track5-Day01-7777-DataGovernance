# Bản đồ vai trò · 7777

> **Ví dụ hư cấu.** CaseCo là công ty giả lập.

> Bản nháp để nhóm chốt. Các chức danh và ngưỡng dưới đây là đề xuất phân công cho CaseCo, không phải nhân sự hay chính sách đã có trong hồ sơ ca. Đối chiếu thuật ngữ tại [Luật Dữ liệu](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md) và [Luật Bảo vệ dữ liệu cá nhân](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md).

| Mục | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính: quyết định định nghĩa doanh thu và cho phép công bố dashboard. | Trưởng khối Vận hành: quyết định mục đích sử dụng dữ liệu chuyến đi trong hoạt động đặt xe. |
| Steward | Trưởng nhóm Phân tích kinh doanh: giữ định nghĩa kênh và cách tổng hợp. | Chuyên viên quản trị dữ liệu chuyến đi thuộc Khối Vận hành: giữ định nghĩa trường và quy tắc chất lượng. |
| Custodian | Trưởng nhóm Data Engineering: vận hành bảng và job tổng hợp. | Trưởng nhóm Data Engineering: lưu trữ và phân quyền trong kho dữ liệu. |
| Consumer | Giám đốc Marketing và Tổng giám đốc: dùng số liệu đã được phê duyệt để quyết ngân sách. | Trưởng nhóm Phân tích kinh doanh: phân tích vận hành theo quyền được cấp; đối tác bảo hiểm chưa được mặc định truy cập. |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | Trong bài giả lập, CaseCo là chủ sở hữu dữ liệu; chức danh owner đại diện quyền quyết định nội bộ. CaseCo thực hiện vai trò chủ quản qua bộ phận vận hành dữ liệu; chủ quản có phạm vi rộng hơn custodian. | Tương tự: CaseCo quyết định và vận hành dữ liệu mình tạo; chức danh owner và custodian là phân công nội bộ, không đồng nhất hoàn toàn với thuật ngữ pháp luật. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Nếu bảng chỉ có tổng doanh thu không thể nhận diện cá nhân thì không áp dụng; nếu còn truy ngược được tới hành khách, cần đánh giá lại. | Hành khách là chủ thể dữ liệu cá nhân. Nếu CaseCo vừa quyết định mục đích, phương tiện vừa trực tiếp xử lý thì CaseCo là bên kiểm soát và xử lý; đối tác bảo hiểm là bên thứ ba khi tham gia xử lý. |
| Dữ liệu này của ai? | CaseCo tạo và quản lý bảng tổng hợp doanh thu. | CaseCo tạo, lưu và quản lý bản ghi chuyến đi; thông tin cá nhân trong bản ghi phản ánh hành khách và phải bảo vệ quyền của họ. |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing xem dashboard đã được duyệt để theo dõi doanh thu, phân bổ ngân sách. | Khối Vận hành và Phân tích kinh doanh dùng theo quyền được cấp để phục vụ chuyến đi và phân tích nội bộ; chỉ xét cung cấp cho bảo hiểm sau khi xác định căn cứ, mục đích và phạm vi dữ liệu. |
| Thế nào là đúng? | Cùng kỳ và cùng định nghĩa kênh, tổng doanh thu khớp sổ cái trong ngưỡng chênh lệch dự kiến 0,5% do owner ký; không có kênh bị bỏ sót. | Mỗi chuyến có mã duy nhất, thời điểm, điểm đón/trả và giá cước hợp lệ; giá cước khớp giao dịch; trường cá nhân chỉ được dùng đúng mục đích đã duyệt. |
| Hỏng thì ai sửa, ai ký? | Trưởng nhóm Data Engineering sửa job; Trưởng nhóm Phân tích kinh doanh đối chiếu lại; Trưởng khối Tài chính ký cho công bố. | Trưởng nhóm ứng dụng đặt xe sửa lỗi ghi nhận ở nguồn hoặc Trưởng nhóm Data Engineering sửa lỗi nạp; steward kiểm tra lại; Trưởng khối Vận hành ký. |
| Câu nào nhóm chưa trả lời được? | Ai ký thay khi Trưởng khối Tài chính vắng mặt và mức chênh lệch sổ cái nào thực sự được chấp nhận? | CaseCo được giữ dữ liệu vị trí bao lâu, và điều kiện cụ thể nào cho phép chia sẻ với đối tác bảo hiểm? |

### Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
