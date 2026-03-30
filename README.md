🌐 Trang web cá nhân – Spring Boot & Thymeleaf
Đây là một trang web giới thiệu cá nhân được xây dựng bằng Spring Boot và Thymeleaf. Dự án phục vụ mục đích giới thiệu thông tin cá nhân hoặc portfolio cơ bản.

🛠️ Công nghệ sử dụng
Back-end: Spring Boot

Giao diện động: Thymeleaf

Giao diện tĩnh: HTML, CSS, JavaScript (đặt trong thư mục /static)

Cấu trúc dự án: Theo chuẩn Spring Boot, dễ mở rộng và bảo trì
```
src/
└── main/
    ├── java/
    │   └── fr.tran.huynh/
    │       ├── HuynhApplication.java     # Lớp khởi động chính của ứng dụng Spring Boot
    │       └── controllers/
    │           └── PagesController.java  # Controller xử lý các request trang web
    └── resources/
        ├── static/                       # Thư mục chứa tài nguyên tĩnh (CSS, JS, ảnh, file)
        │   ├── css/                      # Tệp tin CSS
        │   ├── js/                       # Tệp JavaScript
        │   ├── img/                      # Hình ảnh sử dụng trong giao diện
        │   └── files/                    # Các tài liệu, tệp tải về
        └── templates/
            └── pages/
                └── home.html             # Giao diện trang chủ (HTML Thymeleaf)
```
🚀 Chức năng
Trang chủ giới thiệu cá nhân/portfolio

Giao diện đơn giản, dễ tùy chỉnh

Có thể triển khai dễ dàng lên các nền tảng hỗ trợ Spring Boot như Render, Heroku,...
