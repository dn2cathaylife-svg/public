# AGENT.md — Hướng dẫn cho AI làm việc với repo này

## 1. Mục đích repository

Repository này dùng để lưu trữ và xuất bản **các trang HTML tĩnh** lên **GitHub Pages**.

- **GitHub Repo:** `https://github.com/dn2cathaylife-svg/public`
- **Public URL (GitHub Pages):** `https://dn2cathaylife-svg.github.io/public/`
- **Nhánh deploy:** `main` (thư mục gốc `/`)

Mọi file `.html` được commit lên nhánh `main` sẽ được phục vụ trực tiếp dưới dạng trang web tĩnh tại:
- File ở root: `https://dn2cathaylife-svg.github.io/public/<ten-file>.html`
- File trong thư mục con: `https://dn2cathaylife-svg.github.io/public/<thu-muc>/` (khi có `index.html` bên trong)

## 2. Nguyên tắc kỹ thuật

- **Thuần tĩnh (Static only):** Chỉ sử dụng HTML, CSS, JavaScript chạy phía trình duyệt. Không thêm bước build phức tạp (Webpack, Vite, Next.js, Node backend...) trừ khi người dùng yêu cầu rõ ràng.
- **Tự chứa (Self-contained) khi có thể:** Với các trang đơn lẻ, ưu tiên gộp CSS/JS trực tiếp trong file `.html` để dễ quản lý và chia sẻ. Nếu trang có nhiều tài nguyên (ảnh, script lớn), gom vào một thư mục riêng (`<ten-trang>/index.html`, `<ten-trang>/assets/...`).
- **Đường dẫn tương đối (Bắt buộc):**
  - GitHub Pages host repo này dưới subpath `/public/`.
  - **KHÔNG** dùng đường dẫn gốc bắt đầu bằng `/` (ví dụ `/assets/a.png` sẽ bị lỗi 404).
  - **LUÔN** dùng đường dẫn tương đối (`./assets/a.png` hoặc `assets/a.png`).
- **Tương thích tốt:**
  - Khai báo `<meta charset="UTF-8">` và `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
  - Thiết kế responsive (hiển thị tốt trên cả desktop và mobile).
  - Nếu dùng thư viện CDN, chọn CDN uy tín và cố định phiên bản.

## 3. Quy ước đặt tên

- Tên file và thư mục dùng **chữ thường, không dấu, phân cách bằng dấu gạch ngang (`kebab-case`)**, ví dụ: `huong-dan-su-dung.html`, `landing-page/index.html`.
- Tránh khoảng trắng và ký tự đặc biệt trong tên file để URL sạch và không bị mã hóa `%20`.

## 4. Quy trình khi thêm hoặc sửa trang HTML

1. **Tạo/sửa file HTML** theo đúng yêu cầu của người dùng.
2. **Cập nhật `index.html`:**
   - Thêm (hoặc cập nhật) mục tương ứng trong mảng `PAGES` bên trong thẻ `<script>` của `index.html`:
     ```js
     {
       title: "Tiêu đề trang",
       path: "./ten-file.html",
       description: "Mô tả ngắn gọn.",
       tag: "Nhóm nội dung",
       updated: "YYYY-MM-DD"
     }
     ```
   - Nếu người dùng yêu cầu trang **ẩn / không liệt kê trên trang chủ (unlisted)**, bỏ qua bước cập nhật `PAGES`.
3. **Kiểm tra an toàn thông tin:**
   - Đây là repo **public**. Tuyệt đối không commit thông tin nhạy cảm, dữ liệu cá nhân, mật khẩu, token hoặc API key.
4. **Thông báo đường dẫn kết quả:**
   - Sau khi hoàn tất, cung cấp đường dẫn dự kiến sau khi push: `https://dn2cathaylife-svg.github.io/public/<duong-dan-tuong-doi>`.
