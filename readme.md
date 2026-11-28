# Public Static HTML Repository

Repository dùng để lưu trữ và xuất bản các file HTML tĩnh lên GitHub Pages (`.github.io`).

- **URL trang chủ:** `https://dn2cathaylife-svg.github.io/public/`
- **Repository:** `https://github.com/dn2cathaylife-svg/public`

## Cấu trúc thư mục

```text
public/
├── index.html          # Trang chủ liệt kê các trang HTML đã xuất bản
├── readme.md           # Tài liệu hướng dẫn sử dụng repo
├── agent.md            # Hướng dẫn ngữ cảnh và quy ước cho AI agent
├── <ten-trang>.html    # Các trang HTML tĩnh đơn lẻ
└── <ten-du-an>/        # (Tùy chọn) Thư mục cho trang có kèm CSS/JS/ảnh riêng
    └── index.html
```

## Cách bật GitHub Pages

1. Push code lên nhánh `main` của repository.
2. Vào **Settings** → **Pages** trên GitHub.
3. Trong mục **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` — thư mục `/ (root)`
4. Nhấn **Save** và chờ vài chục giây để GitHub build và cấp URL `https://dn2cathaylife-svg.github.io/public/`.

## Cách thêm một file hoặc link mới

1. Tạo file mới (ví dụ `bao-cao.html` hoặc `bao-cao/index.html`).
2. Mở `index.html` và thêm một mục vào đầu mảng `ITEMS` (mọi mục khi click sẽ tự động mở ở tab mới):

```js
const ITEMS = [
  {
    title: "Báo cáo tháng",
    path: "./bao-cao.html",
    description: "Tóm tắt số liệu hoạt động.",
    tag: "Báo cáo",
    updated: "2026-11-28"
  }
];
```

3. Commit và push lên GitHub:

```bash
git add .
git commit -m "Add bao-cao.html"
git push origin main
```

4. Truy cập trang tại: `https://dn2cathaylife-svg.github.io/public/bao-cao.html`

## Lưu ý

- **Repo này là công khai (Public):** Không đưa API key, mật khẩu, hoặc dữ liệu nội bộ nhạy cảm vào bất kỳ file nào.
- **Đường dẫn tương đối:** Luôn dùng đường dẫn tương đối (`./style.css`, `./images/logo.png`) thay vì đường dẫn bắt đầu bằng `/` (`/style.css`) vì trang được host dưới subpath `/public/`.
