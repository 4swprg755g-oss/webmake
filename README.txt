IZC MOD SKIN — bản web KHÔNG CẦN KEY (offline UI)
=================================================
Cách dùng: giải nén, mở index.html bằng trình duyệt (hoặc đưa cả thư mục lên hosting tĩnh).

Đã vá so với bản gốc:
- Bỏ cổng nhập key: vào thẳng giao diện.
- Hàm kiểm tra key trả về "ok" (99 lượt), tự tạo phiên tạm.
- Tắt lớp khoá máy WebCrypto/WebAuthn (hw.js) để không chờ /api/dev/nonce.
- Sửa 2 ảnh demo bị 404 thành ảnh trong suốt.
- Đổi tiêu đề trang.

LƯU Ý: phần TẠO FILE vẫn gọi máy chủ gốc /api/gen (cần key hợp lệ ở phía server).
Trang này mở và duyệt cấu hình bình thường; khi bấm tạo file, máy chủ có thể đòi key.
