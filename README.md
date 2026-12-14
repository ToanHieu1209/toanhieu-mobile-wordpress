# Toàn Hiếu Mobile — Cửa hàng bán điện thoại tích hợp Chatbot CSKH

Website thương mại điện tử bán điện thoại chính hãng tích hợp Chatbot chăm sóc khách hàng (tìm kiếm sản phẩm trực tiếp từ WooCommerce) và nút liên hệ nhanh Zalo/Facebook, xây dựng trên nền tảng **WordPress**.

- **Website trực tuyến:** https://toanhieu1209.id.vn/
- **Nền tảng:** WordPress + WooCommerce
- **Giấy phép mã nguồn:** GNU General Public License v2.0 (GPL-2.0)

## Thành viên thực hiện
| STT | Họ và tên | Vai trò / Phần phụ trách |
| --- | --- | --- |
| 1 | Phạm Toàn Hiếu | Thiết lập WordPress, giao diện, WooCommerce, phát triển plugin Chatbot CSKH & triển khai tên miền |
| 2 | *(Bổ sung nếu có thêm thành viên)* | *(Phần phụ trách)* |

## Cấu trúc thư mục trong Repository
```text
.
├── README.md                                  # Tài liệu mô tả dự án
├── LICENSE                                    # Giấy phép mã nguồn mở GPL-2.0
├── .gitignore                                 # Chặn đưa wp-config.php, mật khẩu, backup lên Git
└── wp-content/
    └── plugins/
        └── toanhieu-chatbot-contact/          # Plugin tự phát triển: Chatbot CSKH & Nút Zalo/Facebook
            ├── toanhieu-chatbot-contact.php
            ├── README.md
            └── assets/
                ├── css/chatbot.css
                └── js/chatbot.js
```

## Tính năng chính
- **Cửa hàng bán điện thoại (WooCommerce):** Danh mục sản phẩm, biến thể màu sắc/dung lượng, giỏ hàng, mã giảm giá (`TOANHIEU10`), thanh toán đa phương thức (COD, chuyển khoản ngân hàng).
- **Plugin tự phát triển (`toanhieu-chatbot-contact`):**
  - Cụm nút nổi Zalo (`0969689299`), Facebook và Chatbot CSKH hiển thị responsive trên cả điện thoại và máy tính.
  - Chatbot tư vấn theo tầm giá/thương hiệu bằng AJAX truy vấn sản phẩm thật từ WooCommerce, kèm trả lời nhanh về bảo hành và trả góp.
  - Trang cấu hình riêng tại **WP Admin → Cài đặt → Toàn Hiếu CSKH**.
- **SEO & Đo lường:** Tích hợp Google Search Console, Google Analytics (qua Site Kit by Google), XML Sitemap và `robots.txt`.

## Lưu ý bảo mật Git
Repository này **chỉ lưu mã nguồn tùy biến** (plugin tự phát triển, child theme, tài liệu). Các tệp nhạy cảm như `wp-config.php`, `.env`, mật khẩu, cơ sở dữ liệu (`.sql`), bản sao lưu và thư mục `wp-content/uploads/` đã được loại trừ hoàn toàn trong `.gitignore`.

## Hướng dẫn cài đặt plugin từ repo
1. Nén thư mục `wp-content/plugins/toanhieu-chatbot-contact/` thành file `.zip` (hoặc copy thẳng vào `wp-content/plugins/` trên host).
2. Vào **WP Admin → Plugin** và kích hoạt **Toàn Hiếu Mobile - Chatbot CSKH & Nút Liên Hệ**.
3. Vào **Cài đặt → Toàn Hiếu CSKH** để cấu hình số Zalo, link Fanpage Facebook và mã ưu đãi.
