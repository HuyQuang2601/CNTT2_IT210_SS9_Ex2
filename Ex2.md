Phần 1: Phân tích logic - Tại sao đoạn check if == null lại vô dụng?
Đoạn code if (guestName == null) hoàn toàn vô dụng đối với khách truy cập lần đầu vì luồng thực thi (execution flow) chưa bao giờ chạm tới được dòng code đó.

Bản chất của @CookieValue: Theo mặc định của Spring Framework, thuộc tính required của annotation @CookieValue luôn được đặt là true (@CookieValue(value="...", required=true)).

Cơ chế bắt lỗi sớm: Trước khi Spring cho phép gọi vào bên trong hàm homePage(), nó sẽ quét qua các tham số. Nó thấy bạn yêu cầu một cookie bắt buộc tên là guest_name.

Điểm đứt gãy: Với khách mới tinh, trình duyệt không gửi cookie này lên. Spring phát hiện thiếu sót này và ngay lập tức ném ra lỗi MissingRequestCookieException (mã HTTP 400). Quá trình bị chặn đứng ngay tại "cửa", hàm homePage không được chạy nên lệnh if bên trong đương nhiên trở nên vô nghĩa.