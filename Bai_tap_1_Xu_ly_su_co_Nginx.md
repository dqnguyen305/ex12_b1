# Bài tập 1: Xử lý sự cố sập Nginx

## 1. Nguyên nhân

Trong cấu hình `app.conf`, dòng `proxy_pass` bị thiếu dấu chấm phẩy (`;`) ở cuối:

```nginx
proxy_pass http://localhost:8080
```

Do thiếu dấu kết thúc chỉ thị, Nginx gặp lỗi khi đọc đến dòng `proxy_set_header` tiếp theo và báo:

```text
nginx: [emerg] unexpected "proxy_set_header"
```

## 2. Cấu hình đã sửa

Đã thêm dấu chấm phẩy vào cuối dòng `proxy_pass`:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 3. Kiểm tra và nạp lại cấu hình

Kiểm tra cú pháp cấu hình:

```bash
sudo nginx -t
```

Chỉ reload khi lệnh kiểm tra báo cấu hình hợp lệ:

```bash
sudo systemctl reload nginx
```

Lệnh reload nạp cấu hình mới mà không cần dừng Nginx.
