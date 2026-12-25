# HEO QUAY HIẾU

Website giới thiệu và đặt hàng trực tuyến cho **HEO QUAY HIẾU**.

## Tính năng

- Danh sách sản phẩm và giá bán.
- Giỏ hàng và form đặt hàng.
- Liên hệ qua điện thoại và Zalo.
- Thông tin cửa hàng và đường dẫn Google Maps.
- Khu vực quản lý đơn hàng, sản phẩm và dữ liệu lưu trên trình duyệt.
- Nhạc nền và nút đọc giới thiệu/mô tả sản phẩm (phụ thuộc hỗ trợ âm thanh, giọng đọc và kết nối của thiết bị/trình duyệt).

## Chạy website

Website là trang HTML tĩnh, không cần cài đặt máy chủ riêng.

1. Đặt file `index_v9_nhac_giong_doc.html` trong thư mục gốc repository.
2. Đổi tên file thành `index.html` để GitHub Pages tự nhận trang chủ.
3. Push mã nguồn lên nhánh `main`.
4. Trong GitHub, mở **Settings → Pages** và chọn **GitHub Actions** nếu chưa được chọn.
5. Workflow `deploy.yml` sẽ tự chạy khi có push lên `main`.

## Lưu ý dữ liệu

Dữ liệu quản trị được lưu bằng `localStorage` trên trình duyệt đang sử dụng. Dữ liệu không tự đồng bộ giữa các thiết bị hoặc người dùng và không thay thế cơ sở dữ liệu máy chủ. Không lưu thông tin bí mật hoặc dữ liệu thanh toán nhạy cảm trong website tĩnh.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
