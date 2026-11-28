# AGENT.md — Hướng dẫn & Quy tắc cho AI làm việc với repo này

## 1. Mục đích repository

Repository này dùng để lưu trữ và xuất bản **các trang/file tĩnh** lên **GitHub Pages**.

- **GitHub Repo:** `https://github.com/dn2cathaylife-svg/public`
- **Public URL (GitHub Pages):** `https://dn2cathaylife-svg.github.io/public/`
- **Nhánh deploy:** `main` (thư mục gốc `/`)

Mọi file được commit lên nhánh `main` sẽ được phục vụ trực tiếp tại:
- File ở root: `https://dn2cathaylife-svg.github.io/public/<ten-file>.html`
- File trong thư mục con: `https://dn2cathaylife-svg.github.io/public/<thu-muc>/` (khi có `index.html` bên trong)

---

## 2. Rule bắt buộc cho `index.html` (Root Page)

`index.html` là **trang mục lục gốc (root page)** của toàn bộ repository, nơi liệt kê tất cả file và link có trong repo để người dùng click mở nhanh.

### Quy tắc hiển thị & tương tác
- **Mở ở tab mới (Bắt buộc):** Mọi link/card trong `index.html` phải có `target="_blank" rel="noopener noreferrer"` để khi click luôn mở ở tab mới.
- **Không phá vỡ cấu trúc sẵn có:** Giữ nguyên bố cục, chức năng tìm kiếm, lọc theo `tag` và nút `Copy link` trong `index.html`. Chỉ thêm/sửa/xóa dữ liệu trong mảng `ITEMS` trừ khi người dùng yêu cầu đổi giao diện.

### Quy tắc đồng bộ mảng `ITEMS`
Mỗi khi **thêm, đổi tên, di chuyển hoặc xóa** bất kỳ file công khai hay link nào trong repo, AI **bắt buộc phải cập nhật đồng bộ mảng `ITEMS`** trong thẻ `<script>` của `index.html` (trừ khi người dùng yêu cầu rõ ràng là file ẩn / unlisted):

```js
const ITEMS = [
  {
    title: "Tên hiển thị dễ hiểu",
    path: "./ten-file.html",          // File trong repo: LUÔN dùng đường dẫn tương đối; Link ngoài: dùng "https://..."
    description: "Mô tả ngắn gọn.",   // Tùy chọn nhưng nên có
    tag: "Phân loại",                 // Tùy chọn (vd: "HTML", "Báo cáo", "Tài liệu", "Link")
    updated: "YYYY-MM-DD"             // Ngày tạo/cập nhật mới nhất
  }
];
```

- **Thứ tự sắp xếp:** Đặt mục mới thêm hoặc vừa cập nhật lên **đầu mảng `ITEMS`** để luôn hiển thị trước tiên.
- **Đường dẫn tương đối:** Với file nội bộ trong repo, luôn viết dạng `./ten-file.html` hoặc `./thu-muc/` (không dùng `/ten-file.html` vì sẽ lỗi 404 do host dưới subpath `/public/`).
- **Xóa mục cũ:** Khi xóa file khỏi repo, xóa luôn entry tương ứng trong `ITEMS` để tránh link chết (404).

---

## 3. Nguyên tắc kỹ thuật cho các file trong repo

- **Thuần tĩnh (Static only):** Chỉ sử dụng HTML, CSS, JavaScript chạy phía trình duyệt. Không thêm bước build phức tạp (Webpack, Vite, Next.js, backend...) trừ khi người dùng yêu cầu.
- **Tự chứa (Self-contained) khi có thể:** Với trang đơn lẻ, ưu tiên gộp CSS/JS trực tiếp trong file `.html`. Nếu có nhiều tài nguyên (ảnh, CSS/JS riêng), gom vào thư mục con (`<ten-trang>/index.html`, `<ten-trang>/assets/...`).
- **Đường dẫn tương đối:** Không dùng đường dẫn gốc bắt đầu bằng `/` bên trong các file HTML/CSS/JS.
- **Tương thích tốt:** Khai báo `<meta charset="UTF-8">` và `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, thiết kế responsive.

---

## 4. Quy ước đặt tên

- Tên file và thư mục dùng **chữ thường, không dấu, phân cách bằng dấu gạch ngang (`kebab-case`)**, ví dụ: `huong-dan-su-dung.html`, `bao-cao-q1/index.html`.
- Tránh khoảng trắng và ký tự đặc biệt để URL sạch và không bị mã hóa `%20`.

---

## 5. Checklist trước khi hoàn tất một update

1. File mới/sửa đã tuân thủ đường dẫn tương đối và hoạt động độc lập.
2. Mảng `ITEMS` trong `index.html` đã được thêm/cập nhật/xóa tương ứng (và mở ở tab mới).
3. **An toàn thông tin:** Repo này là **public** — tuyệt đối không commit mật khẩu, token, API key hay dữ liệu nội bộ nhạy cảm.
4. Báo lại cho người dùng đường dẫn public sau khi push: `https://dn2cathaylife-svg.github.io/public/<duong-dan>`.
