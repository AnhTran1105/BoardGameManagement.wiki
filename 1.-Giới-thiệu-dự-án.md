# Tổng quan
Dự án là một trang web phục vụ việc quản lý cho thuê board game với các chức năng chính quản lý thông tin các sản phẩm trong cửa hàng, thông tin khách hàng thuê sản phẩm, các thông tin dịch vụ chi tiết liên quan khi cho thuê. Bên cạnh đó phân tích xu hướng sản phẩm được phần đông khách hàng sử dụng cũng như doanh số của từng sản phẩm board game mà cửa hàng sở hữu. Thiết kế một giao diện thân thiện, ưa nhìn cho khách hàng dễ tiếp cận và sử dụng dịch vụ của cửa hàng, thông tin chi tiết đến khách hàng những lưu ý cơ bản như nội dung, thể loại, trình trạng còn hàng, chất lượng và phản hồi của những người dùng khác đối với sản phẩm. Từ đó mở rộng ra thành bảng phân loại những sản phẩm được lựa chọn sử dụng nhiều nhất với chất lượng tốt nhất – song song là sản phẩm ít được quan tâm đến, giúp người quản lý có thể điều chỉnh lựa chọn mặt hàng kinh doanh cho cửa hàng nhằm cải thiện và tối ưu kinh tế, nâng cao doanh thu hoạt động.

# Mục tiêu
## Yêu cầu cần đạt được khi xây dựng một trang web quản lý thuê Board Game mà dự án nhắm đến là những mục tiêu cụ thể như sau:
### Đối với người sử dụng - quản lý cửa hàng:
* Quản lý danh sách sản phẩm Board Game của cửa hàng: cho phép người quản lý trang web thực hiện các thao tác cơ bản như thêm, xóa, sửa các thông tin về sản phẩm Board Game như: tên, thông tin mô tả sản phẩm, giá, số lượng, hình ảnh sản phẩm.
* Quản lý danh sách khách hàng cửa hàng hàng: giống như sản phẩm cho phép người quản lý thực hiện các thao thêm, xóa, sửa danh sách các khách hàng: họ và tên khách hàng, tuổi, địa điểm, số điện thoại.
* Quản lý các giao dịch cho thuê sản phẩm: tên sản phẩm Board Game được cho thuê, số lượng, ngày thuê, giá thuê, hạn trả, tình trạng sản phẩm trước khi cho thuê. Thông tin khách hàng cho thuê, những chính sách giảm giá có thể thêm vào, giá tiền trả trước khi thuê và thanh toán sau khi trả.
* Có khả năng phân loại danh sách những sản phẩm được khách hàng yêu thích nhất cũng như có doanh số cho thuê tốt nhất, những sản phẩm trong tình trạng không còn đủ đáp ứng cho nhu cầu sử dụng của khách hàng.
* Có khả năng phân loại danh sách khách hàng dựa trên mức độ thường xuyên sử dụng dịch vụ của cửa hàng từ đó có thể thiết lập chính sách ưu đãi thích hợp tùy theo ý người quản lý.
* Quản lý tình hình kinh doanh cửa hàng: doanh thu kiếm được từ hoạt động cho thuê, số tiền chi tiền cho việc mua những Board Game mới hoặc thay thế những Board Game đã hư hỏng trong quá trình hoạt động.
* Quản lý ưu đãi: các đợt giảm giá với nhiều mức giảm khác nhau cho từng sản phẩm và loại khách hàng.
### Đối với khách hàng khi sử dụng trang web:
* Có hệ thống đăng ký và đăng nhập tài khoản dành cho khách hàng. Tài khoản của khách hàng có thể lưu những thông tin cơ bản như họ và tên, năm sinh, số điện thoại, địa chỉ, email của khách hàng.
* Hiển thị danh sách sản phẩm của cửa hàng với các mức phân loại chi tiết như: thể loại của Board Game, giá tiền, số lượng người có thể chơi chung, tình trạng sản phẩm tùy theo như cầu của khách hàng.
* Cho phép khách hàng có thể đánh giá về chất lượng của từng sản phẩm sau khi sử dụng dịch vụ cũng như có một thống đánh giá mức độ hài lòng của sản phẩm để cho các khách hàng khác có thể tham khảo trước khi thuê.
* Giao diện trang web đạt mức độ thẩm mỹ nhất định và thân thiện với người dùng: khách hàng có thể dễ dàng sử dụng các thao tác tra cứu sản phẩm một cách dễ dàng, thao tác đặt hàng và thanh toán đơn giản với nhiều hình thức.
* Quản lý đơn hàng và lịch sử thuê Board Game: cho phép khách hàng xem ngày thuê và hạn phải trả sản phẩm, giá tiền khi thanh toán, tình trạng thanh toán cùng với lịch sử các đơn hàng trước đấy.
