MNG Cloud Trusted 0.1.3
======================

Tệp: extension.zip
SHA-256: 4b1e10de1407570062401804666b9628187b5693c83f6f48acff1a5350a31153

Bản 0.1.3 pin khóa ký công khai mới. Các bản 0.1.2 trở về trước không thể
xác minh release 0.3.54 và sẽ báo lỗi chữ ký; phải thay bằng 0.1.3.

Cài mới hoặc nâng cấp
--------------------
1. Tải extension.zip và giải nén vào một thư mục cố định.
2. Mở chrome://extensions (Chromium/Chrome) hoặc trang quản lý tiện ích của
   Orion, bật Developer mode.
3. Nếu đã cài MNG Cloud Trusted bản cũ:
   - Cách an toàn nhất: gỡ tiện ích cũ, rồi chọn "Load unpacked" và trỏ tới
     thư mục vừa giải nén.
   - Hoặc thay toàn bộ tệp trong thư mục cũ bằng tệp mới, rồi bấm Reload.
4. Mở https://anh-cloud.duckdns.org/app/ và kiểm tra biểu tượng xác minh.
5. Trong popup của tiện ích, xác nhận phiên bản extension là 0.1.3 và release
   là 0.3.54.

Không cần dữ liệu đăng nhập cho tiện ích; tiện ích chỉ đọc metadata công khai
và băm trực tiếp các tệp tĩnh của ứng dụng.
