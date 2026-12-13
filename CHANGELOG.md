# V30.0.4 – Mobile & PWA

- Cỡ chữ nhập liệu 16px trên điện thoại, vùng an toàn và chiều cao động.
- Kiểm tra cập nhật khi quay lại ứng dụng sau 5 phút; thông báo khi service worker đổi, không tự tải lại.
- Bỏ hai tệp legacy không dùng khỏi danh sách cache bắt buộc; giữ nguyên mã nguồn và Schema 8.
- Chưa kiểm thử thiết bị thật hoặc ngoại tuyến.

# V30.0.3 – Security & Data Integrity
- Kiểm tra cấu trúc JSON, khóa nguy hiểm, độ sâu, số nút và ID trùng trước khi phục hồi.
- Chặn xung đột ID khi phục hồi từng nhóm trước chuẩn hóa.
- Giữ Schema 8, cập nhật cache.

# V30.0.2 – Giao diện

- Nhóm điều hướng thu gọn, tự mở nhóm đang xem.
- Điều chỉnh bố cục màn hình nhỏ, vùng an toàn và nút thao tác.
- Giữ Schema 8 và chức năng cũ.

# V30.0.1 STABLE

- Bỏ cấu hình Azure lưu trữ legacy; cập nhật cache PWA và xác thực lại HTML khi có mạng. Giữ Schema 8.
- Nếu repository còn workflow Azure, vào Actions > Disable workflow. Upload ZIP không tự xóa tệp cũ. Giữ pages-build-deployment và .nojekyll. Sao lưu trước khi nâng cấp.

# V25.0.0 – Hệ sinh thái cá nhân

Trung tâm tích hợp truy cập 25 phân hệ, tìm kiếm cục bộ 5 nhóm, tổng hợp ngày/tuần/tháng/năm và liên kết công việc với dự án/mục tiêu. Giữ Schema 8.

# V24.0.0
- Mở rộng ghi chú với PARA, thẻ, nguồn, liên kết và tìm kiếm không dấu.
- Cập nhật cache PWA.

# V23.0.0 – Personal Goal Management

- Tầm nhìn 1/3/5 năm hoặc tùy chọn; ngày bắt đầu và hạn do người dùng đặt.
- Nhãn SMART/OKR, lý do và cách đo; cột mốc đánh dấu thủ công.
- Cảnh báo tiến độ tuyến tính với dung sai 5 điểm phần trăm; đánh giá gần nhất.
- Giữ Schema 8 và liên kết công việc hiện có. Không tự tính hạn theo tầm nhìn.

# V22.0.0 – Personal Automation Engine

- Điều kiện có việc chưa hoàn thành hôm nay.
- Tổng kết 7 ngày gần nhất thành ghi chú.
- Hai mẫu quy trình mới: nhắc việc còn lại và tổng kết tuần.
- Giữ nguyên cơ chế xác nhận, tự chạy chỉ khi trang mở và được cấp phép.
- Schema 8 giữ nguyên.

# V21.0.0 – Trợ lý cá nhân nâng cao

- Phát hiện cặp công việc chưa hoàn thành trùng giờ trong ngày.
- Gợi ý việc chưa có giờ theo ngân sách 30/60/120/180 phút, hôm nay hoặc ngày mai.
- Cảnh báo mục tiêu chưa đạt đến hạn trong 7 ngày hoặc quá hạn.
- Giữ Schema 8, xử lý theo quy tắc cục bộ; không tự đổi lịch.

# V20.0.2

- Tối ưu bố cục responsive, menu cuộn độc lập, vùng an toàn màn hình, SVG điều hướng, biểu mẫu và bảng.
- Giữ nguyên dữ liệu và logic nghiệp vụ. Sao lưu JSON trước khi cập nhật toàn bộ tệp ở thư mục gốc GitHub Pages.
- Chưa nghiệm thu trên trình duyệt thực tế.

# V20.0.1
- Chặn gửi biểu mẫu lặp trong khi lưu; mở lại nút khi kết thúc.
- Tách cache PWA theo phạm vi website; chỉ đọc cache phiên bản hiện tại.
- Giữ Schema 8, giao diện và các phân hệ.

# V19.0.0

Báo cáo ngày, tuần, tháng, quý, năm đến hôm nay; tổng hợp công việc, thời gian, thói quen, tài chính và ảnh chụp mục tiêu/dự án hiện tại. Xuất CSV có xác nhận. Giữ Schema 8. Sao lưu JSON trước khi cập nhật GitHub Pages; tải các tệp ZIP đã giải nén vào thư mục gốc.

# V18.0.0

Bổ sung Trợ lý thông minh trong nhóm Trợ lý và công cụ: ưu tiên, quá hạn, tổng kết tuần, kế hoạch ngày mai, mục tiêu và câu lệnh tổng hợp để sao chép thủ công. Không đổi Schema 8. Không thêm API.

# V17.0.0
- Thêm sổ thu chi VND, ngân sách tháng, mục tiêu tiết kiệm, thống kê và CSV.
- Bổ sung finance tùy chọn trong Schema 8; cập nhật cache PWA.

## V16.0.0
- Kanban chuyển cột bằng nút; đồng bộ GTD và hoàn thành lần đầu.
- Mốc hoàn thành, liên kết HTTP(S), tổng quan dự án quá hạn còn việc.
- Giữ Schema 8, bổ sung trường tùy chọn.

# V14.0.0

- Thống kê thói quen tuần, tháng, năm đến ngày hiện tại.
- Sáu mẫu thói quen tùy chọn; không tự thêm dữ liệu.
- Tổng quan mục tiêu đã đạt và đang thực hiện.
- Giữ Schema 8, không đổi khóa lưu trữ.
- GitHub Pages: sao lưu JSON, giải nén và tải các tệp vào thư mục gốc nhánh triển khai.

# V12.0.0
- Thêm trạng thái GTD, lọc ưu tiên và mục tiêu, liên kết công việc với mục tiêu.
- Mở rộng Eisenhower sang công việc chưa hoàn thành sắp tới.
- Giữ schema 8, thêm trường tùy chọn.

# V11.0.0
- Trang tổng quan ưu tiên công việc hôm nay, quá hạn, lịch 7 ngày, thói quen, mục tiêu và ghi chú.
- Nhóm điều hướng 23 phân hệ; giao diện responsive, giữ chế độ sáng/tối.
- Giữ Schema 8 và tên kho dữ liệu; cập nhật cache PWA.

# V10.0.5 STABLE

- Sửa manifest, đường dẫn icon, đăng ký service worker và cache.
- Đồng bộ phiên bản; bỏ index trùng.
- Giữ schema 8 và logic chức năng.
- Chuyển workflow Azure sang legacy để tránh chạy lỗi trên Pages.

## V13.0.0
- Lịch ngày, tuần, tháng, năm; lọc lĩnh vực, thêm nhóm giảng dạy, họp, công tác, nghỉ ngơi, sự kiện.
- Lặp hằng năm; nhập ICS đơn lẻ có xác nhận, bỏ qua trùng theo tên/ngày/giờ.
- Giữ Schema 8 và mã nguồn các phân hệ cũ.

## V15.0.0
- Mở rộng ghi chú thành kho tri thức, 8 phân loại, chủ đề, URL và tiến độ.
- Tìm kiếm kết hợp bộ lọc; giữ ghim và nhật ký ngày.
- Giữ Schema 8, bổ sung trường tùy chọn trong ghi chú và bộ kiểm tra sao lưu.

## V20.0.0 FULL
- Tối ưu kiểm tra liên kết dữ liệu bằng Set; bổ sung tải bản sao trước khi khôi phục; chờ xử lý bất đồng bộ; cập nhật cache PWA và fallback HTTP. Giữ Schema 8 và 25 mục điều hướng.
- Xem TEST-REPORT.md về giới hạn kiểm thử.

## V20.0.3
- Bản sao tùy chọn AES-256-GCM, PBKDF2 SHA-256 600000 vòng, salt và IV ngẫu nhiên.
- Nhập JSON mã hóa hoặc JSON cũ; xác nhận trước khi tải bản sao rõ khi khôi phục.
- Giữ Schema 8, cập nhật cache PWA.

## V20.0.4
Xem trước bản sao, chọn nhóm khôi phục, chặn ID trùng nhóm chính, nhập mật khẩu dạng che ký tự, giữ dữ liệu trong bộ nhớ khi ghi thất bại.

## V20.0.5 STABLE
- Chờ hàng đợi ghi trước khi tạo dữ liệu khôi phục; cập nhật giao diện khi ghi khôi phục thất bại.
- Thông báo lỗi giao dịch IndexedDB bị hủy; tránh đóng hộp thoại đã đóng.
- Service Worker trả thông báo 503 khi không có bản ngoại tuyến.
- Giữ Schema 8 và các phân hệ hiện có.

## V30.0.0
- Thêm ba trang Sinh hoạt, Học tập, Phân tích tổng hợp; tìm kiếm thêm hai nhóm dữ liệu; bổ sung nhóm phục hồi.
- Flashcard với lịch ôn theo khoảng cố định; liên kết học tập với dữ liệu hiện có.
- Cập nhật cache PWA; giữ Schema 8 và giao diện cũ.

## V30.0.5 STABLE
- Dừng khởi động khi đọc IndexedDB đã mở thất bại; mở rộng kiểm tra ID trùng liên nhóm. Giữ Schema 8. Xem TEST-REPORT.md.
