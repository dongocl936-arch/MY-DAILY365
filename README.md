# V30.0.4 – Mobile & PWA

- Cỡ chữ nhập liệu 16px trên điện thoại, vùng an toàn và chiều cao động.
- Kiểm tra cập nhật khi quay lại ứng dụng sau 5 phút; thông báo khi service worker đổi, không tự tải lại.
- Bỏ hai tệp legacy không dùng khỏi danh sách cache bắt buộc; giữ nguyên mã nguồn và Schema 8.
- Chưa kiểm thử thiết bị thật hoặc ngoại tuyến.

# V30.0.3 – Giao diện

- Nhóm điều hướng thu gọn, tự mở nhóm đang xem.
- Điều chỉnh bố cục màn hình nhỏ, vùng an toàn và nút thao tác.
- Giữ Schema 8 và chức năng cũ.

# V30.0.1 STABLE

- Bỏ cấu hình Azure lưu trữ legacy; cập nhật cache PWA và xác thực lại HTML khi có mạng. Giữ Schema 8.
- Nếu repository còn workflow Azure, vào Actions > Disable workflow. Upload ZIP không tự xóa tệp cũ. Giữ pages-build-deployment và .nojekyll. Sao lưu trước khi nâng cấp.

# V25.0.0 – Hệ sinh thái cá nhân

Trung tâm tích hợp truy cập 25 phân hệ, tìm kiếm cục bộ 5 nhóm, tổng hợp ngày/tuần/tháng/năm và liên kết công việc với dự án/mục tiêu. Giữ Schema 8.

# MY DAILY 365 V24.0.0

Kho tri thức: PARA, thẻ, nguồn, liên kết hai chiều theo ID, tìm kiếm nhiều từ không dấu, câu lệnh nghiên cứu thủ công. Giữ Schema 8; ghi chú cũ mặc định Hộp thu. Không tự gửi dữ liệu.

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

# MY DAILY 365 V20.0.1

Sao lưu JSON trước khi cập nhật. Giải nén ZIP, tải các tệp vào thư mục gốc GitHub Pages, giữ nguyên địa chỉ website. Kiểm tra tạo/sửa công việc, tải lại, khôi phục và ngoại tuyến.

# V19.0.0

Báo cáo ngày, tuần, tháng, quý, năm đến hôm nay; tổng hợp công việc, thời gian, thói quen, tài chính và ảnh chụp mục tiêu/dự án hiện tại. Xuất CSV có xác nhận. Giữ Schema 8. Sao lưu JSON trước khi cập nhật GitHub Pages; tải các tệp ZIP đã giải nén vào thư mục gốc.

# V18.0.0

Bổ sung Trợ lý thông minh trong nhóm Trợ lý và công cụ: ưu tiên, quá hạn, tổng kết tuần, kế hoạch ngày mai, mục tiêu và câu lệnh tổng hợp để sao chép thủ công. Không đổi Schema 8. Không thêm API.

# MY DAILY 365 V17.0.0

Tài chính: mở mục Tài chính trong menu Tổ chức. Chọn ngày và kỳ thống kê; thêm thu chi, ngân sách tháng, mục tiêu tiết kiệm. CSV xuất các giao dịch trong kỳ. JSON chung chứa dữ liệu tài chính. Sao lưu trước khi cập nhật; giải nén và tải các tệp vào thư mục gốc GitHub Pages, giữ nguyên URL. Không kết nối ngân hàng.

# V16.0.0

Kanban bốn trạng thái, mốc hoàn thành và một liên kết tài liệu mỗi dự án. Giữ Schema 8. Sao lưu JSON trước khi cập nhật; tải toàn bộ tệp lên thư mục gốc GitHub Pages.

# V15.0.0

- Thống kê thói quen tuần, tháng, năm đến ngày hiện tại.
- Sáu mẫu thói quen tùy chọn; không tự thêm dữ liệu.
- Tổng quan mục tiêu đã đạt và đang thực hiện.
- Giữ Schema 8, không đổi khóa lưu trữ.
- GitHub Pages: sao lưu JSON, giải nén và tải các tệp vào thư mục gốc nhánh triển khai.

# V12.0.0 — Quản lý công việc
Chọn trạng thái GTD và mục tiêu trong hộp sửa công việc; lọc tại trang Công việc. Sao lưu JSON trước khi cập nhật. Tải các tệp giải nén lên thư mục gốc GitHub Pages, giữ nguyên địa chỉ trang.

# Cập nhật V12.0.0
Giải nén ZIP, sao lưu dữ liệu từ ứng dụng cũ, tải các tệp vào thư mục gốc GitHub Pages hiện tại. Không xóa dữ liệu trình duyệt. Trang chủ mới ưu tiên việc cần làm; các phân hệ cũ nằm trong menu.

# MY DAILY 365 V12.0.0 STABLE

Sao lưu JSON trước khi cập nhật. Giữ schema 8. Giải nén ZIP và tải các tệp lên gốc nhánh main; biểu tượng nằm ở gốc, không phải icons/. Settings → Pages → main → /(root). Giữ nguyên URL và không xóa dữ liệu trang. index.html là mã thực thi chính; app.js và styles.css giữ để tham chiếu. Đồng bộ cloud tùy chọn có thể phát sinh chi phí. Các hướng dẫn bên dưới là lịch sử.

# V10.0.1 Personal AI OS

Trang Trung tâm, giao diện sáng/tối tối giản và logo mới. Để cài biểu tượng màn hình chính ổn định, triển khai toàn bộ PWA, giữ thư mục icons, manifest và sw.js. Bản HTML một tệp dùng biểu tượng nhúng; iOS có thể không nhận biểu tượng nhúng. Giữ nguyên schema 8. Sao lưu trước khi cập nhật.

# V9.0 Multi-Agent

Năm mô-đun phân tích cục bộ: kế hoạch, ưu tiên, dự án, tổng kết, quy trình. Mở Multi-Agent và chọn Phân tích tổng hợp. Báo cáo chỉ đọc; các nút mở màn hình tương ứng để người dùng quyết định hành động. Không dùng mô hình AI độc lập, không chạy nền. Giữ nguyên định dạng dữ liệu V8 để tương thích.

# V8.0 – Personal Memory

Mục Bộ nhớ cá nhân cho phép lưu khung giờ, khoảng nghỉ, thời lượng mặc định và 50 ghi nhớ tự chọn. Bật cá nhân hóa để áp dụng khung giờ và thời lượng cho trợ lý cục bộ. Ghi nhớ tự chọn chỉ hiển thị khi hỏi “Bạn nhớ gì về tôi?”, không tự suy luận hoặc gửi tới AI. Bộ nhớ có trong JSON và bản đồng bộ nếu bật. Xóa bộ nhớ tại thiết bị không xóa bản sao cũ. Không nhập thông tin nhạy cảm. Sao lưu trước khi nâng cấp.

# MY DAILY 365 V7.0 – Voice Agent

Mở mục Giọng nói, nhấn Bắt đầu nói, cấp quyền micro, kiểm tra văn bản rồi chuyển tới trợ lý. Nhấn Gửi cục bộ và xác nhận riêng nếu muốn thêm công việc. Có đọc văn bản, đọc phản hồi và dừng đọc. Nhận dạng tùy trình duyệt, có thể dùng dịch vụ trực tuyến; không lưu âm thanh. Nếu không hỗ trợ, dùng bàn phím hoặc đọc chính tả của hệ điều hành. Không chạy nền. Sao lưu JSON trước khi nâng cấp. Các hướng dẫn V6.0 bên dưới vẫn áp dụng cho chức năng cũ.

# MY DAILY 365 V6.0 FULL

PWA tiếng Việt, nâng cấp từ V3.0. Mặc định lưu dữ liệu tại thiết bị (IndexedDB, LocalStorage dự phòng), không yêu cầu đăng nhập. 17 màn hình: công việc, lịch, thói quen, mục tiêu, ghi chú, kế hoạch, tập trung, nhật ký, trợ lý, dự án, báo cáo, đồng bộ và kết nối lịch. Trợ lý mặc định dùng quy tắc cục bộ, không phải mô hình AI trực tuyến.

## 1. Cập nhật GitHub Pages
- Xuất JSON trong Cài đặt của phiên bản cũ trước khi nâng cấp. V5 đọc sao lưu V1–V5. Dữ liệu thường được giữ nếu cùng địa chỉ, trình duyệt và vùng lưu trữ. Không hạ cấp V3 bằng bản sao V4.
- Bản ONE_FILE: chỉ tải index.html lên thư mục gốc nhánh main. Không có manifest/service worker; không đảm bảo chạy ngoại tuyến hay cài PWA đầy đủ. Nếu bản PWA cũ vẫn được cache, tải lại khi có mạng hoặc xóa riêng bộ nhớ đệm service worker (không xóa dữ liệu trang).
- Bản FULL: giải nén ZIP, tải index.html, styles.css, app.js, manifest.webmanifest, sw.js, .nojekyll và thư mục icons/ lên gốc nhánh main. Không cần tải server.mjs hoặc supabase.sql lên GitHub. Không tải tệp sao lưu cá nhân hay khóa bí mật lên GitHub.
- Settings → Pages → Deploy from a branch → main → /(root) → Save. Kiểm tra Actions và địa chỉ Pages. Nếu 404, kiểm tra index.html nằm ở gốc nhánh triển khai, repo và trạng thái Pages.
- iPhone: Safari → Chia sẻ → Thêm vào màn hình chính. Android: Chrome → menu → Cài đặt ứng dụng (nếu hỗ trợ). PWA chỉ ngoại tuyến sau khi đã tải trực tuyến và hoàn tất cache.

## 2. Đồng bộ nhiều thiết bị (tùy chọn)
Cần một dự án Supabase do bạn quản lý. Có thể phát sinh chi phí tùy gói và hạn mức. Không có tài khoản cloud được tạo sẵn.
1. Tạo dự án ở https://supabase.com/; mở SQL Editor và chạy toàn bộ supabase.sql. Script tạo bảng daily365_snapshots và RLS giới hạn mỗi người chỉ đọc/ghi/xóa hàng của chính mình. Kiểm tra RLS đã bật; không thêm chính sách cho anon. SQL thiết kế cho dự án mới, tránh sử dụng bảng trùng tên với ứng dụng khác.
2. Authentication → Users: tạo người dùng email/mật khẩu và xác nhận email theo thiết lập dự án. Tắt đăng ký công khai nếu chỉ dùng cá nhân. Dùng mật khẩu riêng, không dùng lại mật khẩu tài khoản khác.
3. Trong Project Settings/API keys (hoặc hộp Connect của dự án), lấy URL https://<project>.supabase.co và publishable key hoặc legacy anon key. Tuyệt đối không dùng secret, service_role, database password hay OpenAI key ở phía trình duyệt.
4. Mở MY DAILY 365 → Đồng bộ → nhập URL, khóa công khai, email, mật khẩu tài khoản Supabase. Đăng nhập. Phiên/token chỉ giữ trong bộ nhớ trang; tải lại cần đăng nhập lại. Khi hết hạn, ngắt kết nối rồi đăng nhập lại. Không lưu mật khẩu trong app.
5. Thiết bị A: xuất JSON dự phòng, chọn Kiểm tra bản sao, Gửi dữ liệu lên và xác nhận. Thiết bị B: mở cùng app, đăng nhập cùng dự án/tài khoản, xuất JSON dự phòng rồi Nhận dữ liệu về và xác nhận. Mỗi lượt gửi thay thế bản sao cloud; nhận thay thế bản cục bộ. Không hợp nhất từng công việc, không chạy nền. Sửa ở một thiết bị rồi gửi trước khi đổi thiết bị.
6. Kiểm tra revision trước ghi; nếu bản sao đổi giữa lúc kiểm tra và ghi, app báo xung đột. Không tự ghi đè. Bản sao tối đa 5 MB. Xóa bản sao online chỉ xóa bản cloud; không xóa dữ liệu trên thiết bị. Dữ liệu cloud gồm công việc, ghi chú, thói quen, dự án, nhật ký, mục tiêu, cài đặt, lịch sử tập trung; không gồm mật khẩu, token, hội thoại. Truyền HTTPS, không mã hóa đầu cuối. Không gửi dữ liệu nhạy cảm; quản trị viên dự án có thể truy cập dữ liệu. Không dùng chung tài khoản trên máy không tin cậy.

## 3. Kết nối lịch
Mở Kết nối lịch → chọn khoảng ngày (tối đa 366) → Xuất .ics. Công việc có giờ dùng múi giờ hiện tại của thiết bị và chuyển sang UTC; không giờ là cả ngày. Việc lặp được xuất thành sự kiện riêng từng ngày, bỏ qua lần đã xóa; có thể gồm việc đã hoàn thành nếu chọn. Chỉ xuất tên công việc, thời điểm/thời lượng, không xuất nội dung ghi chú. Google Calendar trên máy tính: Settings → Import & export → Import → chọn tệp .ics và lịch đích. Apple Calendar: mở tệp trên thiết bị hỗ trợ nhập. Đây là trao đổi một chiều thủ công, không phải OAuth hay đồng bộ hai chiều. Nhập nhiều lần có thể trùng sự kiện. Kiểm tra ngày giờ sau nhập.

## 4. Trợ lý AI tùy chọn
GitHub Pages dùng trợ lý cục bộ. Chỉ chạy AI trực tuyến trên máy tính riêng bằng server.mjs (Node.js 20+). Đặt OPENAI_API_KEY và OPENAI_MODEL trong biến môi trường phía máy chủ, chạy `node server.mjs`, mở http://127.0.0.1:8765. Chỉ gửi câu hỏi người dùng xác nhận; không gửi lịch hoặc nhật ký tự động. API có thể tính phí. Không public máy chủ này, không đưa key lên GitHub. Chưa kiểm thử bằng API thật.

## 5. Giới hạn
Nhắc việc chỉ hoạt động khi trang đang mở. Không đồng bộ tự động, không hỗ trợ Google Calendar OAuth, không có mã hóa đầu cuối. Kiểm thử dịch vụ Supabase thật, nhập lịch thật và thiết bị thực tế cần thực hiện sau cấu hình. Sao lưu JSON định kỳ. Hạn chế lưu thông tin riêng tư, bí mật trên thiết bị dùng chung.

## V5.0 – Agent lập kế hoạch cục bộ
- Mở AI Agent từ menu. Chọn hôm nay/ngày mai, khung giờ, khoảng nghỉ, ngân sách phút. Có thể chọn chuyển việc quá hạn (đổi ngày gốc của công việc).
- Agent đọc các việc chưa hoàn thành, ưu tiên theo mức quan trọng/khẩn cấp, xếp việc một lần chưa có giờ và các việc quá hạn đủ điều kiện. Giữ nguyên lịch cố định, việc lặp và việc có lịch sử. Không xếp vào thời gian đã qua.
- Xem trước, rồi xác nhận. Nếu danh sách thay đổi thì cần tạo lại đề xuất. Có thể hoàn tác lần áp dụng gần nhất trong phiên nếu danh sách chưa thay đổi. Lịch sử 100 lần áp dụng/hoàn tác được lưu vào bản sao JSON.
- Không chạy nền, không tự thực hiện, không gọi mô hình AI trong màn hình Agent. Tích hợp AI trực tuyến tùy chọn V3 vẫn cần máy chủ riêng. Supabase và ICS giữ nguyên như V4.
- Khi nâng cấp, xuất bản sao JSON trước; không dùng bản sao V5 để hạ cấp.


## V6.0 – Workflow Automation
Mở menu Tự động hóa. Tạo quy trình hoặc dùng 4 mẫu có sẵn. Chọn kích hoạt thủ công/hằng ngày/ngày làm việc/hằng tuần, điều kiện, hành động tạo danh sách việc hoặc ghi chú tổng kết. Chọn Xem trước rồi xác nhận. Mỗi quy trình chạy tối đa một lần mỗi ngày; việc trùng tên trong ngày được bỏ qua.

Tự chạy mặc định tắt. Để tự tạo mục mới, bật quyền tự chạy trong từng quy trình, rồi bật chế độ tự chạy trong phiên. Chỉ chạy khi trang hiển thị; kiểm tra mỗi 15 giây. Không chạy nền, không hồi tố ngày trước, không gửi email hay dữ liệu ra ngoài. Chỉ dùng một tab/thiết bị để tự chạy, tránh ghi đè dữ liệu cục bộ hoặc xung đột đồng bộ. Chế độ tự chạy tắt khi tải lại, nhập bản sao hoặc sửa quy trình. Nhật ký lưu 200 lượt. Xóa quy trình không xóa việc đã tạo. Không có hoàn tác workflow; có thể sửa/xóa từng mục thủ công.

V6.0 đọc bản sao V1.0–V5.0 và giữ khóa lưu trữ cũ. Sao lưu trước khi cập nhật; không khôi phục bản V6 vào bản cũ. Các chức năng AI trực tuyến/Supabase vẫn cần cấu hình riêng.

## V13.0.0
Mở Lịch để chọn ngày/tuần/tháng/năm và lọc lĩnh vực. Mở Kết nối lịch để nhập hoặc xuất ICS. Nhập ICS chỉ hỗ trợ sự kiện đơn lẻ, ngày bắt đầu, giờ địa phương hoặc UTC; không hỗ trợ TZID, chuỗi lặp, thời lượng gốc. Thời lượng mặc định 30 phút. Sao lưu JSON trước khi cập nhật; giải nén ZIP và tải nội dung thư mục gốc lên nhánh GitHub Pages hiện tại. Không xóa dữ liệu trình duyệt.

## V15.0.0 – Kho tri thức
Trong Ghi chú, chọn phân loại, chủ đề, tiến độ và liên kết HTTP/HTTPS. Tìm kiếm theo tiêu đề, nội dung, chủ đề hoặc URL; kết hợp bộ lọc phân loại và tiến độ. Ghi chú cũ mặc định là Ghi chú / Chưa thực hiện. Sao lưu JSON trước khi cập nhật. Giải nén ZIP và tải các tệp vào thư mục gốc GitHub Pages, giữ nguyên địa chỉ trang.

## V20.0.0 FULL
Giải nén ZIP, sao lưu JSON và xác nhận tệp đã tải xuống, tải các tệp ở thư mục gốc lên nhánh main của kho GitHub Pages hiện tại. Giữ nguyên địa chỉ trang và không xóa dữ liệu trình duyệt. Kiểm tra lại các chức năng trước khi dùng dữ liệu thật. Xem TEST-REPORT.md.

## V20.0.3: Bản sao mã hóa
Trong Cài đặt chọn Xuất mã hóa, nhập mật khẩu riêng ít nhất 12 ký tự. Nhập lại qua Nhập dữ liệu. Cần HTTPS/Web Crypto. Không lưu mật khẩu; mất mật khẩu không thể phục hồi. Giới hạn dữ liệu rõ 14 MiB, tệp nhập 20 MiB. Dữ liệu trên thiết bị, CSV và JSON thường không được mã hóa. Hộp nhập mật khẩu khi khôi phục là prompt trình duyệt, có thể hiện rõ ký tự. Khôi phục vẫn yêu cầu tải JSON rõ hiện tại; có thể hủy.

## V20.0.4
Cài đặt → Nhập dữ liệu → xem trước → chọn nhóm thay thế. Sao lưu mã hóa thủ công trước nếu cần bảo mật. Không hợp nhất bản sao.

## V20.0.5 STABLE
Bản củng cố ổn định, không thêm phân hệ. Sao lưu trước khi cập nhật. STABLE là tên mốc, chưa phải chứng nhận nghiệm thu. Xem TEST-REPORT.md.

## V30.0.0
Bổ sung nhật ký sinh hoạt tự nguyện, quản lý học tập, flashcard ôn tập thủ công, liên kết học tập với mục tiêu/dự án/ghi chú, tổng hợp tuần/tháng/năm. Dữ liệu mới dùng Schema 8 với trường tùy chọn. Không nhập dữ liệu sức khỏe nhạy cảm trên thiết bị dùng chung; bản sao thường không mã hóa. Không có chẩn đoán, thông báo nền hoặc đồng bộ sức khỏe. Triển khai bằng cách giải nén vào thư mục gốc GitHub Pages, sao lưu trước khi nâng cấp.

## V30.0.3
Bản sao nhập được kiểm tra cấu trúc, giới hạn độ sâu 40 và 500.000 nút. Không thay đổi Schema 8. Sao lưu trước khi nâng cấp.

## V30.0.5 STABLE
Bản bảo trì: kiểm tra ID liên nhóm và bảo vệ khi đọc IndexedDB lỗi. Sao lưu trước khi cập nhật. Xem TEST-REPORT.md về giới hạn kiểm thử.
