# V20.0.0 FULL – báo cáo kiểm tra
- Nguồn: ZIP V19.0.0; giữ 25 mục điều hướng và Schema 8.
- Đạt: node --check các script nhúng, app.js, sw.js, server.mjs; JSON manifest và đường dẫn icon; kiểm đếm 25 mục điều hướng.
- Đã sửa: kiểm tra liên kết mục tiêu/dự án bằng Set; tải bản sao trước khi khôi phục JSON; chờ callback bất đồng bộ trước khi lưu; fallback PWA khi HTTP không thành công.
- Chromium/Playwright: truy cập localhost và file đều bị ERR_BLOCKED_BY_ADMINISTRATOR. Không xác nhận khởi động, nút, lưu trữ, khôi phục, offline hoặc bố cục thực tế. Chưa triển khai GitHub Pages.
- Bản sao JSON không mã hóa; trình duyệt có thể chặn tải xuống, nên người dùng cần tự xác nhận đã lưu bản sao trước khi khôi phục. Tích hợp trực tuyến tùy chọn kế thừa chưa được kiểm toán toàn diện. FULL là tên mốc, không phải chứng nhận nghiệm thu.
