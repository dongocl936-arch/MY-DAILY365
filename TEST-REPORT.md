# V30.0.5 STABLE – Báo cáo kiểm thử

- Nền: V30.0.4; giữ Schema 8, giao diện và các phân hệ.
- Sửa lỗi: nếu IndexedDB đã mở nhưng đọc hoặc chuẩn hóa thất bại, dừng khởi động thay vì chuyển sang bản dự phòng có thể rỗng; không ghi đè dữ liệu cũ trong nhánh này.
- Mở rộng kiểm tra ID trùng liên nhóm sang wellness và learning.
- Node --check: toàn bộ script inline, app.js, sw.js, server.mjs đạt.
- 3 phép thử độc lập duplicateCount đạt: trùng liên nhóm, không trùng, dữ liệu rỗng.
- Manifest JSON và đường dẫn biểu tượng đạt.
- Chromium thực tế: ERR_BLOCKED_BY_ADMINISTRATOR khi truy cập localhost. Chưa kiểm thử hồi quy 28 phân hệ, lưu trữ IndexedDB, phục hồi toàn trình, offline, thiết bị di động hoặc triển khai GitHub Pages.
- STABLE là tên bản bảo trì, không phải chứng nhận ổn định toàn diện. Chưa loại bỏ mã legacy để tránh phá tương thích.
