# PHATECO Cladding & HTHA Demonstration

Ứng dụng web một trang của PHATECO, dùng để trao đổi kỹ thuật với khách hàng và đào tạo nội bộ về kiểm tra siêu âm (UT) thiết bị có lớp cladding và tổn thương do hydro (HTHA).

Địa chỉ: https://clad-htha.phateco.vn

## Nội dung

- **Tìm hiểu:** cladding và khối mẫu demo, chọn kỹ thuật, mối hàn có clad (đầu dò 45°/60°/70° kèm A-scan), TOFD · PAUT · TFM, AUBT và phân tích phổ (5–20 MHz).
- **Triển khai:** đề xuất phương án A/B/C, check sheet thu thập dữ liệu, bảng thống nhất, bản vẽ khối mẫu tự sinh, lộ trình 16 bước, in biểu mẫu (PDF qua hộp thoại in, Word .doc).
- **Tham khảo:** nguyên lý, cơ sở, lịch sử và hướng phát triển của từng phương pháp; giới thiệu.

## Cấu trúc

- `index.html`: toàn bộ ứng dụng (HTML, CSS, JavaScript, logo nhúng sẵn). Không cần build.
- `CNAME`: tên miền riêng cho GitHub Pages.

Dữ liệu người dùng nhập chỉ lưu trong trình duyệt (localStorage); dùng chức năng Xuất/Nhập dữ liệu ở tab In biểu mẫu để sao lưu.

## Lưu ý

Toàn bộ thông số khối mẫu, tín hiệu và hình ảnh mô phỏng là dữ liệu giả định để minh hoạ. Kết quả cần kỹ sư UT Level III rà soát và đối chiếu với tiêu chuẩn, phiên bản áp dụng trong hợp đồng.

© 2026 PHATECO. Liên hệ: nddung@phateco.com · admin@phateco.com
