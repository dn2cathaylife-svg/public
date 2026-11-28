# AGENT.md — Hướng dẫn & Quy tắc cho AI làm việc với repo này

## 1. Mục đích repository

Repository này dùng để lưu trữ và xuất bản **các trang/file tĩnh** lên **GitHub Pages**.

- **GitHub Repo:** `https://github.com/dn2cathaylife-svg/public`
- **Public URL (GitHub Pages):** `https://dn2cathaylife-svg.github.io/public/`
- **Trang mục lục (Directory):** `https://dn2cathaylife-svg.github.io/public/thanhtucathaydshtml.html`
- **Thư mục chứa các file HTML nội dung:** `resources/`
- **Nhánh deploy:** `main` (thư mục gốc `/`)

Mọi file được commit lên nhánh `main` sẽ được phục vụ trực tiếp tại:
- File HTML đơn lẻ trong `resources/`: `https://dn2cathaylife-svg.github.io/public/resources/<ten-file>.html`
- Trang dạng thư mục con trong `resources/`: `https://dn2cathaylife-svg.github.io/public/resources/<thu-muc>/` (khi có `index.html` bên trong)

---

## 2. Cấu trúc trang gốc (`index.html`), trang mục lục (`thanhtucathaydshtml.html`) và thư mục `resources/`

### A. `index.html` (Root Page)
- `index.html` chỉ hiển thị nội dung tối giản: **`Liên hệ Thanh Tú`**.
- **Không** thêm danh sách link, **không** gắn liên kết trỏ tới `thanhtucathaydshtml.html` hay các file khác vào `index.html` trừ khi người dùng yêu cầu trực tiếp.

### B. Thư mục `resources/` (Nơi lưu các file HTML trong danh sách)
- **Bắt buộc:** Toàn bộ các file HTML được liệt kê trong danh sách đều phải lưu trong thư mục `resources/` (ví dụ `resources/<ten-file>.html` hoặc `resources/<ten-trang>/index.html`).
- Không đặt các file HTML nội dung trực tiếp ở thư mục gốc `/` (thư mục gốc chỉ giữ `index.html`, `thanhtucathaydshtml.html`, `agent.md`, `readme.md`).

### C. `thanhtucathaydshtml.html` (Trang mục lục — Directory Page)
`thanhtucathaydshtml.html` là **trang mục lục chính** của toàn bộ repository, nơi liệt kê tất cả file trong `resources/` và link ngoài để người dùng click mở nhanh.

#### Quy tắc hiển thị & tương tác
- **Mở ở tab mới (Bắt buộc):** Mọi link/card trong `thanhtucathaydshtml.html` phải có `target="_blank" rel="noopener noreferrer"` để khi click luôn mở ở tab mới.
- **Không phá vỡ cấu trúc sẵn có:** Giữ nguyên bố cục, chức năng tìm kiếm, lọc theo `tag` và nút `Copy link` trong `thanhtucathaydshtml.html`. Chỉ thêm/sửa/xóa dữ liệu trong mảng `ITEMS` trừ khi người dùng yêu cầu đổi giao diện.

#### Quy tắc đồng bộ mảng `ITEMS`
Mỗi khi **thêm, đổi tên, di chuyển hoặc xóa** bất kỳ file công khai trong `resources/` hay link nào trong repo, AI **bắt buộc phải cập nhật đồng bộ mảng `ITEMS`** trong thẻ `<script>` của `thanhtucathaydshtml.html` (trừ khi người dùng yêu cầu rõ ràng là file ẩn / unlisted):

```js
const ITEMS = [
  {
    title: "Tên hiển thị dễ hiểu",
    path: "./resources/ten-file.html", // File trong repo: LUÔN trỏ vào ./resources/...; Link ngoài: dùng "https://..."
    description: "Mô tả ngắn gọn.",    // Tùy chọn nhưng nên có
    tag: "Phân loại",                  // Tùy chọn (vd: "HTML", "Báo cáo", "Tài liệu", "Link")
    updated: "YYYY-MM-DD"              // Ngày tạo/cập nhật mới nhất
  }
];
```

- **Thứ tự sắp xếp:** Đặt mục mới thêm hoặc vừa cập nhật lên **đầu mảng `ITEMS`** để luôn hiển thị trước tiên.
- **Đường dẫn tương đối:** Với file nội bộ trong repo, luôn viết dạng `./resources/ten-file.html` hoặc `./resources/thu-muc/` (không dùng `/resources/ten-file.html` vì sẽ lỗi 404 do host dưới subpath `/public/`).
- **Xóa file trong `resources/` (Bắt buộc):** Mỗi khi xóa bất kỳ file HTML (hoặc thư mục trang) nào trong `resources/`, **bắt buộc phải xóa luôn mục (entry) tương ứng trong mảng `ITEMS` của `thanhtucathaydshtml.html`** ngay trong cùng lần cập nhật để tránh link chết (404). Nếu phát hiện entry nào trong `ITEMS` trỏ tới file không còn tồn tại trong `resources/`, cũng phải dọn bỏ.

---

## 3. Nguyên tắc kỹ thuật cho các file trong repo

- **Thuần tĩnh (Static only):** Chỉ sử dụng HTML, CSS, JavaScript chạy phía trình duyệt. Không thêm bước build phức tạp (Webpack, Vite, Next.js, backend...) trừ khi người dùng yêu cầu.
- **Tự chứa (Self-contained) khi có thể:** Với trang đơn lẻ, ưu tiên gộp CSS/JS trực tiếp trong file `resources/<ten-file>.html`. Nếu có nhiều tài nguyên (ảnh, CSS/JS riêng), gom vào thư mục con (`resources/<ten-trang>/index.html`, `resources/<ten-trang>/assets/...`).
- **Đường dẫn tương đối:** Không dùng đường dẫn gốc bắt đầu bằng `/` bên trong các file HTML/CSS/JS.
- **Tương thích tốt:** Khai báo `<meta charset="UTF-8">` và `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, thiết kế responsive.

---

## 4. Quy ước đặt tên

- Tên file và thư mục dùng **chữ thường, không dấu, phân cách bằng dấu gạch ngang (`kebab-case`)**, ví dụ: `resources/huong-dan-su-dung.html`, `resources/bao-cao-q1/index.html`.
- Tránh khoảng trắng và ký tự đặc biệt để URL sạch và không bị mã hóa `%20`.

---

## 5. Checklist trước khi hoàn tất một update

1. File HTML nội dung mới/sửa đã được đặt trong thư mục `resources/`, tuân thủ đường dẫn tương đối và hoạt động độc lập.
2. Giữ nguyên `index.html` chỉ hiển thị `Liên hệ Thanh Tú`; mảng `ITEMS` trong `thanhtucathaydshtml.html` đã được thêm/cập nhật tương ứng với đường dẫn `./resources/...` (và mở ở tab mới).
3. **Đồng bộ khi xóa:** Nếu có xóa file HTML/thư mục trong `resources/`, đã xóa luôn entry tương ứng trong `ITEMS` của `thanhtucathaydshtml.html` và đảm bảo không còn link chết (404).
4. **An toàn thông tin:** Repo này là **public** — tuyệt đối không commit mật khẩu, token, API key hay dữ liệu nội bộ nhạy cảm.
5. Báo lại cho người dùng đường dẫn public sau khi push: `https://dn2cathaylife-svg.github.io/public/resources/<duong-dan>`.
