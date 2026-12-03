# BÀI TẬP LỚN - LẬP TRÌNH WEB


## THÔNG TIN SINH VIÊN

| Thông tin | Nội dung |
|---|---|
| Họ và tên | Bùi Duy Linh |
| Mã sinh viên | K235480106041 |
| Lớp | K59.KTP |
| Học phần | Lập trình Web |
| Tên miền chính | duylinhk59kmt.id.vn |
| Môi trường Linux | WSL (Ubuntu 24.04) |
| Tên dự án | BTL_Web_BuiDuyLinh_K235480106041 |

---

## TỔNG QUAN HỆ THỐNG

Hệ thống được triển khai hoàn toàn bằng Docker Compose trên WSL (Ubuntu 24.04), gồm 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

Người dùng truy cập qua Internet bằng các tên miền phụ (sub-domain) của `duylinhk59kmt.id.vn`. Lưu lượng đi qua Cloudflare Tunnel (`cloudflared`) vào bên trong mạng Docker, không cần mở cổng (port forwarding) trên router.

**Danh sách tên miền phụ sử dụng:**

| Tên miền phụ | Dịch vụ đích | Mục đích |
|---|---|---|
| web1.duylinhk59kmt.id.vn | nginx:80 | Website 1 (Bài 1) |
| web2.duylinhk59kmt.id.vn | nginx:80 | Website 2 (Bài 1) |
| api.duylinhk59kmt.id.vn | nginx:80 | Website gọi API và proxy tới Node-RED (Bài 2) |
| nodered.duylinhk59kmt.id.vn | nodered:1880 | Giao diện lập trình Node-RED |
| phpmyadmin.duylinhk59kmt.id.vn | phpmyadmin:80 | Quản trị cơ sở dữ liệu MariaDB |

**Sơ đồ luồng dữ liệu:**

```text
Trình duyệt (Internet)
        |
        v  HTTPS
   Cloudflare (DNS + Tunnel)
        |
        v
   cloudflared (container)
        |
        +--> nginx:80 ----------> web1 / web2 / api (theo server_name)
        |        |
        |        +-- /api/ --> proxy_pass --> nodered:1880 (RESTful API)
        |
        +--> nodered:1880        (giao diện lập trình Node-RED)
        |
        +--> phpmyadmin:80 ----> mariadb:3306
```

**Cấu trúc thư mục dự án:**

```text
BTL_Web_BuiDuyLinh_K235480106041/
├── docker-compose.yml
├── README.md
├── images/
├── nginx/
│   ├── nginx.conf
│   └── html/
│       ├── web1/
│       │   └── index.html
│       ├── web2/
│       │   └── index.html
│       └── api/
│           ├── index.html
│           └── script.js
├── nodered/
│   └── data/
└── mariadb/
    └── data/
```

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

---

## Bước 1. Thiết lập môi trường hệ điều hành Linux bằng WSL

### 1.1. Mở Command Prompt (CMD) với quyền Administrator

Nhấn phím Windows, gõ `cmd`, chuột phải vào **Command Prompt** và chọn **Run as administrator**.

Mở Command Prompt bằng quyền Administrator

### 1.2. Cài đặt WSL và Ubuntu 24.04

Chạy lệnh dưới đây trong CMD để cài đặt WSL cùng bản phân phối Ubuntu 24.04:

```bat
wsl --install -d Ubuntu-24.04
```

<img width="1917" height="1078" alt="image" src="images/image_001.png" />

Chạy lệnh cài đặt WSL và Ubuntu 24.04 trong CMD

Sau khi cài xong, khởi động lại máy tính nếu hệ thống yêu cầu.

### 1.3. Khởi tạo tài khoản người dùng Ubuntu

Sau khi máy khởi động lại, mở **Ubuntu 24.04**. Nhập tên người dùng (username) và mật khẩu (password) cho tài khoản Linux.

<img width="1917" height="1078" alt="image" src="images/image_002.png" />

Tạo tài khoản người dùng khi chạy Ubuntu lần đầu

### 1.4. Kiểm tra phiên bản WSL

Mở CMD và chạy:

```bat
wsl -l -v
```
<img width="1917" height="1078" alt="image" src="images/image_003.png" />


### 1.5. Truy cập vào Ubuntu từ CMD và cập nhật hệ thống

Trong CMD, gõ lệnh sau để vào môi trường Ubuntu:

```bat
wsl -d Ubuntu-24.04
```

Cập nhật danh sách gói và nâng cấp hệ thống:

```bash
sudo apt update && sudo apt upgrade -y
```

<img width="1917" height="1078" alt="image" src="images/image_004.png" />

Cập nhật hệ thống Ubuntu bằng apt update và apt upgrade

### 1.6. Bật systemd cho WSL

Docker Engine chạy ổn định nhất khi WSL bật systemd. Mở file cấu hình:

```bash
sudo nano /etc/wsl.conf
```

Thêm nội dung sau, rồi lưu file (`Ctrl + O`, `Enter`, `Ctrl + X`):

```ini
[boot]
systemd=true
```

<img width="1917" height="1078" alt="image" src="images/image_005.png" />

Cấu hình bật systemd trong file /etc/wsl.conf


Kiểm tra systemd đã chạy (kết quả phải là `systemd`):

```bash
ps -p 1 -o comm=
```

<img width="1917" height="1078" alt="image" src="images/image_006.png" />

Kiểm tra systemd đã hoạt động trong WSL

---

## Bước 2. Cài đặt Docker và Docker Compose

### 2.1. Cài các gói phụ trợ và thêm khóa GPG của Docker

```bash
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```
<img width="1917" height="1078" alt="image" src="images/image_007.png" />


Cài gói phụ trợ và thêm khóa GPG của Docker

### 2.2. Thêm kho (repository) của Docker vào apt

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```

<img width="1917" height="1078" alt="image" src="images/image_008.png" />


Thêm kho Docker và cập nhật danh sách gói

### 2.3. Cài đặt Docker Engine và Docker Compose plugin

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

<img width="1917" height="1078" alt="image" src="images/image_009.png" />


Cài đặt Docker Engine và Docker Compose plugin

### 2.4. Cho phép người dùng hiện tại chạy Docker không cần sudo

```bash
sudo usermod -aG docker $USER
```
Kiểm tra dịch vụ Docker đang chạy:

```bash
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
```

<img width="1917" height="1078" alt="image" src="images/image_010.png" />

Dịch vụ Docker đang ở trạng thái active (running)

### 2.5. Kiểm tra phiên bản và chạy thử container

```bash
docker --version
docker compose version
docker run hello-world
```

<img width="1917" height="1078" alt="image" src="images/image_011.png" />

Kiểm tra phiên bản Docker, Docker Compose và chạy hello-world thành công

---

## Bước 3. Tạo cấu trúc thư mục dự án

Tên thư mục gốc chứa họ tên và mã sinh viên: `BTL_Web_BuiDuyLinh_K235480106041`.

```bash
cd ~
mkdir -p BTL_Web_BuiDuyLinh_K235480106041
cd BTL_Web_BuiDuyLinh_K235480106041
```

Tạo các thư mục con cho Nginx, Node-RED, MariaDB và thư mục ảnh minh chứng:

```bash
mkdir -p nginx/html/web1 nginx/html/web2 nginx/html/api nodered/data mariadb/data images
```
<img width="1917" height="1078" alt="image" src="images/image_012.png" />


Cấp quyền cho thư mục dữ liệu của Node-RED (container Node-RED chạy với UID 1000):

```bash
sudo chown -R 1000:1000 nodered/data
```

Cài công cụ `tree` và xem cấu trúc thư mục:

```bash
sudo apt install -y tree
tree -a
```
<img width="1917" height="1078" alt="image" src="images/image_013.png" />


Cấu trúc thư mục dự án BTL_Web_BuiDuyLinh_K235480106041

---

## Bước 4. Đưa tên miền duylinhk59kmt.id.vn về Cloudflare

### 4.1. Trang quản trị tên miền tại nhà đăng ký


Đăng nhập trang quản trị của nhà cung cấp nơi đăng ký tên miền `duylinhk59kmt.id.vn` để kiểm tra tên miền đang hoạt động.

<img width="1917" height="1078" alt="image" src="images/image_014.png" />

Trang quản trị tên miền duylinhk59kmt.id.vn tại nhà đăng ký

### 4.2. Đăng ký tài khoản Cloudflare và thêm tên miền

Truy cập `https://dash.cloudflare.com`, đăng ký hoặc đăng nhập tài khoản. Chọn **Add a domain** (Onboard a domain), nhập `duylinhk59kmt.id.vn`, chọn gói **Free**.

<img width="1917" height="1078" alt="image" src="images/image_015.png" />

Thêm tên miền duylinhk59kmt.id.vn vào Cloudflare

### 4.3. Đổi Nameserver về Cloudflare

Cloudflare cung cấp 2 nameserver. Quay lại trang quản trị tên miền ở nhà đăng ký, vào mục quản lý DNS/Nameserver và thay bằng 2 nameserver của Cloudflare.

Cloudflare cung cấp 2 nameserver cần cấu hình

<img width="1917" height="1078" alt="image" src="images/image_016.png" />

Đổi nameserver tại nhà đăng ký tên miền sang nameserver của Cloudflare

### 4.4. Xác nhận tên miền ở trạng thái Active

Chờ vài phút đến vài giờ để DNS cập nhật. Tại Cloudflare, bấm **Check nameservers now** cho đến khi tên miền hiển thị trạng thái **Active**.

<img width="1917" height="1078" alt="image" src="images/image_017.png" />

Tên miền duylinhk59kmt.id.vn ở trạng thái Active trên Cloudflare

---

## Bước 5. Tạo Cloudflare Tunnel và lấy token

### 5.1. Tạo tunnel

Tại Cloudflare Dashboard, vào **Networking → Tunnels** rồi chọn **Create a tunnel**. Chọn loại **Cloudflared**, đặt tên tunnel là `tunnel-btl-k235480106041`.

<img width="1917" height="1078" alt="image" src="images/image_018.png" />

Tạo Cloudflare Tunnel tên tunnel-btl-k235480106041

### 5.2. Lấy token của tunnel

Ở bước **Install and run connectors**, chọn môi trường **Docker**. 

<img width="1917" height="1077" alt="image" src="images/image_019.png" />

Lấy token của tunnel (môi trường Docker)

### 5.3. Cấu hình Public Hostname (định tuyến tên miền phụ)

Chuyển sang tab **Public Hostname** (Published application routes) của tunnel và thêm lần lượt 5 tên miền phụ như sau (Type luôn chọn **HTTP**):

| Subdomain | Domain | Service (URL) |
|---|---|---|
| web1 | duylinhk59kmt.id.vn | http://nginx:80 |
| web2 | duylinhk59kmt.id.vn | http://nginx:80 |
| api | duylinhk59kmt.id.vn | http://nginx:80 |
| nodered | duylinhk59kmt.id.vn | http://nodered:1880 |
| phpmyadmin | duylinhk59kmt.id.vn | http://phpmyadmin:80 |

Tên `nginx`, `nodered`, `phpmyadmin` chính là tên dịch vụ trong `docker-compose.yml`; container `cloudflared` nằm cùng mạng Docker nên phân giải được các tên này.

<img width="1917" height="1078" alt="image" src="images/image_020.png" />

Thêm Public Hostname web1.duylinhk59kmt.id.vn trỏ tới http://nginx:80

<img width="1917" height="1078" alt="image" src="images/image_021.png" />


Thêm Public Hostname web2.duylinhk59kmt.id.vn trỏ tới http://nginx:80

<img width="1917" height="1078" alt="image" src="images/image_022.png" />


Thêm Public Hostname nodered.duylinhk59kmt.id.vn trỏ tới http://nodered:1880


<img width="1917" height="1078" alt="image" src="images/image_023.png" />


Thêm Public Hostname phpmyadmin.duylinhk59kmt.id.vn trỏ tới http://phpmyadmin:80

<img width="1917" height="1078" alt="image" src="images/image_024.png" />



Danh sách Public Hostname đã cấu hình trên tunnel

---

## Bước 6. Viết file docker-compose.yml

Trong thư mục dự án, tạo file `docker-compose.yml`:

```bash
cd ~/BTL_Web_BuiDuyLinh_K235480106041
nano docker-compose.yml
```

```yaml
name: btl_web_buiduylinh_k235480106041

services:
  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      - nodered
    networks:
      - btl_net

  nodered:
    image: nodered/node-red:latest
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "1880:1880"
    volumes:
      - ./nodered/data:/data
    networks:
      - btl_net

  mariadb:
    image: mariadb:11
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=Linh@K235480106041
      - MARIADB_DATABASE=btl_web
      - MARIADB_USER=linh
      - MARIADB_PASSWORD=Linh@2026
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./mariadb/data:/var/lib/mysql
    networks:
      - btl_net

  phpmyadmin:
    image: phpmyadmin:latest
    restart: unless-stopped
    environment:
      - PMA_HOST=mariadb
      - PMA_PORT=3306
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    networks:
      - btl_net

  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token eyJhIjoiMmRiMmIxNzg4Zjk5MmQyM2Q4MGI0NzU2NDJiNDA5NjciLCJ0IjoiYjVlMjFhYzAtZGUyNS00NWQ3LWE0NWEtZTgzYTFkYTZkZWE0IiwicyI6Ik1EaGhOV1V4TjJVdE56UTRZaTAwTmpJMkxUa3pOall0T1dJd05EYzNNREF4Wm1FNCJ9
    depends_on:
      - nginx
    networks:
      - btl_net

networks:
  btl_net:
    driver: bridge
```

Lưu file bằng `Ctrl + O`, `Enter`, `Ctrl + X`.

<img width="1917" height="1078" alt="image" src="images/image_025.png" />


Nội dung file docker-compose.yml trong trình soạn thảo nano

**Giải thích các dịch vụ:**

- `nginx`: máy chủ web, chạy 2 website tĩnh theo tên miền (virtual host), đồng thời là reverse proxy ở Bài 2.

- `nodered`: nền tảng lập trình luồng (flow), dùng làm Backend API ở Bài 2.

- `mariadb`: hệ quản trị cơ sở dữ liệu, dữ liệu lưu bền vững ở thư mục `./mariadb/data`.

- `phpmyadmin`: giao diện web quản trị MariaDB, kết nối tới host `mariadb`.

- `cloudflared`: tạo đường hầm bảo mật đưa các dịch vụ trong Docker ra Internet qua tên miền thật.

- `networks: btl_net`: mạng nội bộ chung để các container gọi nhau bằng tên dịch vụ.

- `restart: unless-stopped`: tự khởi động lại container khi lỗi hoặc khi WSL/Docker khởi động lại.

Kiểm tra cú pháp file bằng lệnh:

```bash
docker compose config --quiet && echo "docker-compose.yml hop le"
```

<img width="1917" height="1078" alt="image" src="images/image_026.png" />

Kiểm tra cú pháp file docker-compose.yml hợp lệ

---

## Bước 7. Cấu hình Nginx (Virtual Host) cho 02 website

### 7.1. Tạo file nginx.conf

```bash
nano nginx/nginx.conf
```

Nội dung file cấu hình (mỗi khối `server` ứng với một tên miền phụ, Nginx phân biệt dựa vào `server_name`):

```nginx
# Website 1 - web1.duylinhk59kmt.id.vn
server {
    listen 80;
    server_name web1.duylinhk59kmt.id.vn;

    root /usr/share/nginx/html/web1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Website 2 - web2.duylinhk59kmt.id.vn
server {
    listen 80;
    server_name web2.duylinhk59kmt.id.vn;

    root /usr/share/nginx/html/web2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_027.png" />


Nội dung file nginx.conf cấu hình 2 virtual host

### 7.2. Tạo giao diện Website 1

```bash
nano nginx/html/web1/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 1 - Bùi Duy Linh - K235480106041</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #333;
    }
    .card {
      background: #fff;
      width: 90%;
      max-width: 560px;
      padding: 32px;
      border-radius: 12px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, .3);
    }
    h1 { color: #1e3c72; margin-bottom: 8px; }
    h2 { font-size: 18px; color: #2a5298; margin-bottom: 20px; }
    table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
    td { padding: 10px; border-bottom: 1px solid #ddd; }
    td:first-child { font-weight: bold; width: 40%; }
    .footer { font-size: 13px; color: #777; text-align: center; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 1</h1>
    <h2>Bài tập lớn - Hạ tầng máy chủ và triển khai đa tên miền</h2>
    <table>
      <tr><td>Họ và tên</td><td>Bùi Duy Linh</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106041</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
      <tr><td>Tên miền</td><td>web1.duylinhk59kmt.id.vn</td></tr>
    </table>
    <p class="footer">Chạy trên Nginx - Docker - WSL - Cloudflare Tunnel</p>
  </div>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="images/image_028.png" />

Mã nguồn index.html của Website 1

### 7.3. Tạo giao diện Website 2

```bash
nano nginx/html/web2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 - Bùi Duy Linh - K235480106041</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #134e5e, #71b280);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #333;
    }
    .card {
      background: #fff;
      width: 90%;
      max-width: 560px;
      padding: 32px;
      border-radius: 12px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, .3);
    }
    h1 { color: #134e5e; margin-bottom: 8px; }
    h2 { font-size: 18px; color: #2e7d5b; margin-bottom: 20px; }
    ul { margin: 0 0 20px 20px; line-height: 1.8; }
    .info p { padding: 6px 0; border-bottom: 1px solid #ddd; }
    .footer { font-size: 13px; color: #777; text-align: center; margin-top: 16px; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 2</h1>
    <h2>Bài tập lớn - Hạ tầng máy chủ và triển khai đa tên miền</h2>
    <div class="info">
      <p><b>Họ và tên:</b> Bùi Duy Linh</p>
      <p><b>Mã sinh viên:</b> K235480106041</p>
      <p><b>Lớp:</b> K59.KTP</p>
      <p><b>Học phần:</b> Lập trình Web</p>
      <p><b>Tên miền:</b> web2.duylinhk59kmt.id.vn</p>
    </div>
    <h2 style="margin-top:20px;">Các dịch vụ đã triển khai</h2>
    <ul>
      <li>Nginx (Web Server / Reverse Proxy)</li>
      <li>Node-RED (Backend API)</li>
      <li>MariaDB và phpMyAdmin (Cơ sở dữ liệu)</li>
      <li>Cloudflared (Cloudflare Tunnel)</li>
    </ul>
    <p class="footer">Website thứ hai chạy độc lập với Website 1 trên cùng một máy chủ Nginx</p>
  </div>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="images/image_029.png" />

Mã nguồn index.html của Website 2

---

## Bước 8. Khởi chạy hệ thống microservices

### 8.1. Chạy toàn bộ dịch vụ

```bash
cd ~/BTL_Web_BuiDuyLinh_K235480106041

docker compose up -d
```

<img width="1917" height="1078" alt="image" src="images/image_030.png" />

Docker Compose kéo image và khởi chạy các dịch vụ

### 8.2. Kiểm tra trạng thái các container

```bash
docker compose ps
```

Cả 5 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) phải ở trạng thái `running` (Up).

<img width="1917" height="1078" alt="image" src="images/image_031.png" />

Cả 5 container đang chạy (docker compose ps)

### 8.3. Kiểm tra log của cloudflared

```bash
docker compose logs cloudflared --tail 30
```

Dòng log có nội dung `Registered tunnel connection` cho biết tunnel đã kết nối thành công tới Cloudflare.

<img width="1917" height="1078" alt="image" src="images/image_032.png" />

Log cloudflared báo đã đăng ký kết nối tunnel thành công

### 8.4. Kiểm tra cấu hình Nginx

```bash
docker compose exec nginx nginx -t
```

<img width="1917" height="1078" alt="image" src="images/image_033.png" />

Nginx kiểm tra cấu hình thành công (syntax is ok)

### 8.5. Kiểm tra nhanh bằng curl trong WSL

```bash
curl -H "Host: web1.duylinhk59kmt.id.vn" http://localhost

curl -H "Host: web2.duylinhk59kmt.id.vn" http://localhost
```

Hai lệnh trả về 2 nội dung HTML khác nhau, chứng tỏ Nginx đã phân tách đúng 2 virtual host.

<img width="1917" height="1078" alt="image" src="images/image_034.png" />

Dùng curl kiểm tra Nginx trả về 2 website khác nhau theo Host

### 8.6. Kiểm tra trạng thái tunnel trên Cloudflare

Tại Cloudflare Zero Trust, vào mục **Tunnels**, tunnel `tunnel-btl-k235480106041` phải hiển thị trạng thái **HEALTHY**.

<img width="1917" height="1078" alt="image" src="images/image_035.png" />

Tunnel hiển thị trạng thái HEALTHY trên Cloudflare

---

## Bước 9. Kiểm tra kết quả trên trình duyệt bằng tên miền thật

### 9.1. Website 1

Mở trình duyệt, truy cập `https://web1.duylinhk59kmt.id.vn`.

<img width="1917" height="1078" alt="image" src="images/image_036.png" />

Website 1 hiển thị trên trình duyệt qua tên miền web1.duylinhk59kmt.id.vn

### 9.2. Website 2

Truy cập `https://web2.duylinhk59kmt.id.vn`.

<img width="1917" height="1078" alt="image" src="images/image_037.png" />

Website 2 hiển thị trên trình duyệt qua tên miền web2.duylinhk59kmt.id.vn

### 9.3. Giao diện Node-RED

Truy cập `https://nodered.duylinhk59kmt.id.vn`.

<img width="1917" height="1078" alt="image" src="images/image_038.png" />

Giao diện Node-RED truy cập qua tên miền nodered.duylinhk59kmt.id.vn

### 9.4. Giao diện phpMyAdmin

Truy cập `https://phpmyadmin.duylinhk59kmt.id.vn`, đăng nhập bằng tài khoản `root` và mật khẩu đã khai báo trong `docker-compose.yml`.

<img width="1917" height="1078" alt="image" src="images/image_039.png" />

Trang đăng nhập phpMyAdmin qua tên miền phpmyadmin.duylinhk59kmt.id.vn

---

## Bước 10. Tổng kết và bài học kinh nghiệm (Bài tập 1)

### Kết quả đạt được

- Dựng thành công môi trường Linux (Ubuntu 24.04) trên WSL 2, cài đặt Docker Engine và Docker Compose.

- Khởi chạy đồng thời 5 dịch vụ: nginx, nodered, mariadb, phpmyadmin, cloudflared chỉ bằng một file `docker-compose.yml`.

- Cấu hình Nginx chạy độc lập 2 website theo 2 tên miền phụ khác nhau (`web1`, `web2`).

- Đưa hệ thống ra Internet bằng tên miền thật `duylinhk59kmt.id.vn` thông qua Cloudflare Tunnel, không cần mở cổng trên router.

### Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | Lệnh `docker` báo `permission denied while trying to connect to the Docker daemon socket` | Người dùng chưa thuộc nhóm `docker` | Chạy `sudo usermod -aG docker $USER`, sau đó `wsl --shutdown` và mở lại Ubuntu |
| 2 | `systemctl` báo `System has not been booted with systemd` | WSL chưa bật systemd | Thêm `systemd=true` vào `/etc/wsl.conf`, chạy `wsl --shutdown` rồi mở lại |
| 3 | Tên miền chưa vào được, Cloudflare báo `Pending Nameserver Update` | Nameserver tại nhà đăng ký chưa cập nhật xong | Kiểm tra đúng 2 nameserver của Cloudflare và chờ DNS lan truyền |
| 4 | Truy cập tên miền báo lỗi Cloudflare 1033 hoặc 502 Bad Gateway | Container `cloudflared` chưa chạy hoặc gõ sai tên dịch vụ ở Public Hostname | Kiểm tra `docker compose logs cloudflared`, sửa Service thành `http://nginx:80` |
| 5 | Node-RED báo lỗi `EACCES: permission denied, mkdir '/data/...'` | Thư mục `nodered/data` không thuộc UID 1000 | Chạy `sudo chown -R 1000:1000 nodered/data` rồi `docker compose restart nodered` |
| 6 | Cả 2 tên miền đều ra cùng một website | Nginx dùng nhầm khối `server` mặc định do sai `server_name` | Sửa đúng `server_name`, chạy `nginx -t` rồi `nginx -s reload` |

### Bài học rút ra

- Docker Compose giúp mô tả toàn bộ hạ tầng bằng một file duy nhất, dễ sao chép, khởi chạy lại và kiểm soát phiên bản.

- Các container trong cùng một mạng Docker gọi nhau bằng tên dịch vụ, không dùng `localhost`.

- Nginx phân biệt nhiều website trên cùng một cổng nhờ `server_name` (dựa vào header `Host`).

- Cloudflare Tunnel là giải pháp công khai dịch vụ ra Internet an toàn, kèm HTTPS miễn phí, không cần IP tĩnh hay mở cổng.

- Luôn dùng `nginx -t` để kiểm tra cấu hình trước khi nạp lại và đọc log container (`docker compose logs`) khi có lỗi.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API


**Ý tưởng API tự thiết kế:** API `GET /api/hocbong` trả về danh sách sinh viên kèm điểm, xếp loại và mức học bổng. Thuật toán xử lý trong Node-RED:

- Nhận tham số tùy chọn `min` (điểm tối thiểu, từ 0 đến 10) để lọc sinh viên.

- Xếp loại và tính học bổng theo điểm: từ 9.0 trở lên là Xuất sắc (5.000.000 đồng), từ 8.0 đến dưới 9.0 là Giỏi (3.000.000 đồng), từ 7.0 đến dưới 8.0 là Khá (1.500.000 đồng), dưới 7.0 không có học bổng.

- Sắp xếp danh sách theo số tiền học bổng giảm dần.

- Trả về JSON đúng định dạng: `ok`, `msg`, `dssv` (mảng gồm `name`, `diem`, `xeploai`, `money`).

**Endpoint:** `https://api.duylinhk59kmt.id.vn/api/hocbong`

---

## Bước 1. Truy cập Node-RED

Đảm bảo hệ thống Bài 1 đang chạy:

```bash
cd ~/BTL_Web_BuiDuyLinh_K235480106041
docker compose ps
```

Mở trình duyệt, truy cập `https://nodered.duylinhk59kmt.id.vn`.

<img width="1917" height="1078" alt="image" src="images/image_040.png" />

Giao diện Node-RED với flow trống trước khi xây dựng API

---

## Bước 2. Xây dựng API bằng Node-RED

### 2.1. Kéo node http in

Từ bảng **Palette** bên trái, kéo node **http in** vào vùng làm việc. Nhấp đúp để cấu hình:

- **Method:** `GET`

- **URL:** `/api/hocbong`

- **Name:** `GET /api/hocbong`

<img width="1917" height="1078" alt="image" src="images/image_041.png" />

Cấu hình node http in với method GET và URL /api/hocbong

### 2.2. Kéo node function và viết thuật toán

Kéo node **function** vào, nhấp đúp, đặt **Name** là `Tinh hoc bong`, dán đoạn mã sau vào tab **On Message**:

```javascript
// Du lieu goc: danh sach sinh vien va diem
const dsGoc = [
    { name: "Nguyễn Văn An",   diem: 9.2 },
    { name: "Trần Thị Bình",   diem: 8.5 },
    { name: "Lê Hoàng Cường",  diem: 7.4 },
    { name: "Phạm Minh Đức",   diem: 6.8 },
    { name: "Bùi Duy Linh",    diem: 8.9 },
    { name: "Hoàng Thu Hà",    diem: 9.6 },
    { name: "Vũ Quang Huy",    diem: 7.9 }
];

// 1. Doc tham so loc ?min=... (neu co)
let min = 0;
if (msg.payload && msg.payload.min !== undefined && msg.payload.min !== "") {
    min = parseFloat(msg.payload.min);
    if (isNaN(min) || min < 0 || min > 10) {
        msg.statusCode = 400;
        msg.payload = {
            ok: 0,
            msg: "Tham số min không hợp lệ (phải là số từ 0 đến 10)",
            dssv: []
        };
        return msg;
    }
}

// 2. Ham xep loai va tinh hoc bong
function tinhHocBong(diem) {
    if (diem >= 9.0) return { xeploai: "Xuất sắc", money: 5000000 };
    if (diem >= 8.0) return { xeploai: "Giỏi",     money: 3000000 };
    if (diem >= 7.0) return { xeploai: "Khá",      money: 1500000 };
    return { xeploai: "Trung bình", money: 0 };
}

// 3. Loc, tinh toan, sap xep theo hoc bong giam dan
const dssv = dsGoc
    .filter(sv => sv.diem >= min)
    .map(sv => {
        const kq = tinhHocBong(sv.diem);
        return { name: sv.name, diem: sv.diem, xeploai: kq.xeploai, money: kq.money };
    })
    .sort((a, b) => b.money - a.money || b.diem - a.diem);

// 4. Tra ve JSON
msg.statusCode = 200;
msg.payload = {
    ok: 1,
    msg: "thành công",
    dssv: dssv
};
return msg;
```

<img width="1917" height="1078" alt="image" src="images/image_042.png" />

Mã thuật toán trong node function tính học bổng

### 2.3. Kéo node http response

Kéo node **http response** vào, nhấp đúp và cấu hình:

- **Status code:** để trống (dùng `msg.statusCode` từ node function).

- **Headers:** thêm `Content-Type` với giá trị `application/json; charset=utf-8`.

- **Name:** `Tra ve JSON`

<img width="1917" height="1078" alt="image" src="images/image_043.png" />

Cấu hình node http response trả về JSON

### 2.4. Nối dây và Deploy

Nối lần lượt: **http in → function → http response**. Bấm nút **Deploy** màu đỏ ở góc trên bên phải để áp dụng.

<img width="1917" height="1078" alt="image" src="images/image_044.png" />

Flow hoàn chỉnh gồm http in, function, http response sau khi Deploy

### 2.5. Kiểm tra API trực tiếp trên Node-RED (bằng curl trong WSL)

```bash
curl http://localhost:1880/api/hocbong

curl "http://localhost:1880/api/hocbong?min=8.5"

curl "http://localhost:1880/api/hocbong?min=abc"
```
<img width="1917" height="1078" alt="image" src="images/image_045.png" />

Gọi API trực tiếp tới Node-RED bằng curl, nhận JSON đúng định dạng

---

## Bước 3. Cấu hình Nginx Reverse Proxy định tuyến API

### 3.1. Mở file nginx.conf và thêm khối server mới

```bash
cd ~/BTL_Web_BuiDuyLinh_K235480106041

nano nginx/nginx.conf
```

Thêm vào cuối file khối `server` cho tên miền `api.duylinhk59kmt.id.vn`:

```nginx
# Website gọi API - api.duylinhk59kmt.id.vn
server {
    listen 80;
    server_name api.duylinhk59kmt.id.vn;

    root /usr/share/nginx/html/api;
    index index.html;

    # Giao diện web (HTML + JavaScript)
    location / {
        try_files $uri $uri/ =404;
    }

    # Định tuyến mọi yêu cầu /api/... tới dịch vụ Node-RED
    location /api/ {
        proxy_pass http://nodered:1880;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

<img width="1917" height="1078" alt="image" src="images/image_046.png" />

Khối server api trong nginx.conf có location /api/ và proxy_pass

**Giải thích cách tránh lỗi CORS và Mixed Content:**

- Trang web và API cùng nằm dưới một tên miền `api.duylinhk59kmt.id.vn`, nên trình duyệt coi đây là cùng nguồn gốc (same-origin) và không phát sinh lỗi CORS.

- JavaScript gọi API bằng đường dẫn tương đối `/api/hocbong`, nên luôn dùng cùng giao thức HTTPS với trang web, không bị lỗi Mixed Content.

- Nginx (`proxy_pass`) chuyển yêu cầu tới `http://nodered:1880` bên trong mạng Docker, người dùng không cần biết địa chỉ thật của Node-RED.

### 3.2. Kiểm tra và nạp lại cấu hình Nginx

```bash
docker compose exec nginx nginx -t

docker compose exec nginx nginx -s reload
```

<img width="1917" height="1078" alt="image" src="images/image_047.png" />

Kiểm tra và reload cấu hình Nginx thành công

### 3.3. Thêm Public Hostname cho api trên Cloudflare Tunnel

Vào tunnel `tunnel-btl-k235480106041` trên Cloudflare, thêm Public Hostname mới:

| Subdomain | Domain | Service (URL) |
|---|---|---|
| api | duylinhk59kmt.id.vn | http://nginx:80 |

<img width="1917" height="1078" alt="image" src="images/image_048.png" />

Thêm Public Hostname api.duylinhk59kmt.id.vn trỏ tới http://nginx:80

---

## Bước 4. Lập trình Frontend gọi API bằng JavaScript (fetch)

### 4.1. Tạo file giao diện index.html

```bash
nano nginx/html/api/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bài tập 2 - API Học bổng - Bùi Duy Linh - K235480106041</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; background: #eef2f7; color: #333; padding: 24px; }
    .container { max-width: 860px; margin: 0 auto; }
    .info {
      background: #fff; padding: 20px 24px; border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,.1); margin-bottom: 20px;
    }
    .info h1 { color: #1e3c72; font-size: 22px; margin-bottom: 10px; }
    .info p { line-height: 1.8; }
    .box {
      background: #fff; padding: 20px 24px; border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,.1);
    }
    .box h2 { font-size: 18px; color: #2a5298; margin-bottom: 14px; }
    .form { display: flex; gap: 10px; margin-bottom: 14px; flex-wrap: wrap; }
    .form input { padding: 9px 12px; border: 1px solid #bbb; border-radius: 6px; width: 220px; }
    .form button {
      padding: 9px 18px; border: none; border-radius: 6px;
      background: #2a5298; color: #fff; cursor: pointer;
    }
    .form button:hover { background: #1e3c72; }
    #status { margin-bottom: 12px; font-weight: bold; }
    .ok { color: #1a8a3b; }
    .error { color: #c62828; }
    table { width: 100%; border-collapse: collapse; }
    th, td { padding: 10px; border: 1px solid #ddd; text-align: left; }
    th { background: #2a5298; color: #fff; }
    td.money { text-align: right; }
    tr:nth-child(even) { background: #f6f8fb; }
  </style>
</head>
<body>
  <div class="container">
    <div class="info">
      <h1>BÀI TẬP LỚN - LẬP TRÌNH WEB</h1>
      <p><b>Họ và tên:</b> Bùi Duy Linh</p>
      <p><b>Mã sinh viên:</b> K235480106041</p>
      <p><b>Lớp:</b> K59.KTP</p>
      <p><b>Học phần:</b> Lập trình Web</p>
      <p><b>Tên miền:</b> api.duylinhk59kmt.id.vn</p>
    </div>

    <div class="box">
      <h2>Danh sách học bổng (dữ liệu từ API Node-RED)</h2>
      <div class="form">
        <input type="number" id="min" min="0" max="10" step="0.1" placeholder="Điểm tối thiểu (0 - 10)">
        <button id="btnLoc">Lọc</button>
        <button id="btnTatCa">Hiển thị tất cả</button>
      </div>
      <div id="status"></div>
      <table>
        <thead>
          <tr>
            <th>STT</th>
            <th>Họ và tên</th>
            <th>Điểm</th>
            <th>Xếp loại</th>
            <th>Học bổng (VNĐ)</th>
          </tr>
        </thead>
        <tbody id="tbody"></tbody>
      </table>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="images/image_049.png" />

Mã nguồn index.html của trang gọi API

### 4.2. Tạo file JavaScript script.js (fetch API)

```bash
nano nginx/html/api/script.js
```

```javascript
const tbody = document.getElementById("tbody");
const statusEl = document.getElementById("status");
const minInput = document.getElementById("min");

// Hàm gọi API và hiển thị dữ liệu
async function taiDuLieu(min) {
  // Dùng đường dẫn tương đối để cùng nguồn gốc (không lỗi CORS / Mixed Content)
  let url = "/api/hocbong";
  if (min !== "") {
    url += "?min=" + encodeURIComponent(min);
  }

  statusEl.className = "";
  statusEl.textContent = "Đang tải dữ liệu...";
  tbody.innerHTML = "";

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (data.ok !== 1) {
      statusEl.className = "error";
      statusEl.textContent = "Lỗi: " + data.msg;
      return;
    }

    statusEl.className = "ok";
    statusEl.textContent = "Kết quả: " + data.msg + " (" + data.dssv.length + " sinh viên)";

    data.dssv.forEach(function (sv, index) {
      const tr = document.createElement("tr");
      const cells = [
        index + 1,
        sv.name,
        sv.diem,
        sv.xeploai,
        sv.money.toLocaleString("vi-VN")
      ];
      cells.forEach(function (value, i) {
        const td = document.createElement("td");
        td.textContent = value;
        if (i === 4) td.className = "money";
        tr.appendChild(td);
      });
      tbody.appendChild(tr);
    });
  } catch (error) {
    statusEl.className = "error";
    statusEl.textContent = "Không kết nối được API: " + error.message;
  }
}

document.getElementById("btnLoc").addEventListener("click", function () {
  taiDuLieu(minInput.value);
});

document.getElementById("btnTatCa").addEventListener("click", function () {
  minInput.value = "";
  taiDuLieu("");
});

// Tự động tải dữ liệu khi mở trang
taiDuLieu("");
```

<img width="1917" height="1078" alt="image" src="images/image_050.png" />

Mã nguồn script.js sử dụng fetch API

---

## Bước 5. Kiểm tra kết quả vận hành thực tế

### 5.1. Kiểm tra endpoint API trả về JSON

Mở trình duyệt, truy cập trực tiếp `https://api.duylinhk59kmt.id.vn/api/hocbong`.

<img width="1917" height="1078" alt="image" src="images/image_051.png" />

Endpoint https://api.duylinhk59kmt.id.vn/api/hocbong trả về dữ liệu JSON

### 5.2. Kiểm tra API với tham số lọc

Truy cập `https://api.duylinhk59kmt.id.vn/api/hocbong?min=8.5`.

<img width="1917" height="1078" alt="image" src="images/image_052.png" />

Endpoint API với tham số min=8.5 chỉ trả về sinh viên từ 8.5 điểm trở lên

### 5.3. Kiểm tra trường hợp tham số sai

Truy cập `https://api.duylinhk59kmt.id.vn/api/hocbong?min=abc`, API trả về `ok: 0` kèm thông báo lỗi.

<img width="1917" height="1078" alt="image" src="images/image_053.png" />

Endpoint API trả về ok bằng 0 khi tham số min không hợp lệ

### 5.4. Giao diện web hiển thị dữ liệu từ API

Truy cập `https://api.duylinhk59kmt.id.vn`. Trang hiển thị thông tin sinh viên và bảng học bổng nạp từ API bằng `fetch`.

<img width="1917" height="1078" alt="image" src="images/image_054.png" />

Giao diện web hiển thị bảng học bổng lấy từ API qua JavaScript

Nhập điểm tối thiểu `8.5` rồi bấm **Lọc**.

<img width="1917" height="1078" alt="image" src="images/image_055.png" />

Giao diện web sau khi lọc điểm tối thiểu 8.5

### 5.5. Kiểm tra không có lỗi CORS và Mixed Content

Nhấn `F12` mở **Developer Tools**, chọn tab **Network**, tải lại trang. Yêu cầu `hocbong` có mã trạng thái `200`, tab **Console** không có lỗi CORS hoặc Mixed Content.

<img width="1917" height="1078" alt="image" src="images/image_056.png" />

Tab Console trong DevTools không có lỗi CORS hoặc Mixed Content

### 5.6. Kiểm tra lại hệ thống tổng thể

```bash
docker compose ps
```

<img width="1917" height="1078" alt="image" src="images/image_057.png" />

Toàn bộ 5 dịch vụ vẫn hoạt động ổn định sau khi hoàn thành Bài tập 2

---

## Bước 6. Tổng kết và bài học kinh nghiệm (Bài tập 2)

### Kết quả đạt được

- Xây dựng thành công RESTful API `GET /api/hocbong` bằng Node-RED với 3 node `http in`, `function`, `http response`.

- Thuật toán tự thiết kế: lọc theo điểm, xếp loại, tính học bổng, sắp xếp giảm dần và kiểm tra tham số đầu vào.

- Cấu hình Nginx Reverse Proxy (`location` và `proxy_pass`) để định tuyến `/api/` tới Node-RED.

- Frontend dùng `fetch` API hiển thị dữ liệu JSON thành bảng trực quan trên tên miền thật `api.duylinhk59kmt.id.vn`.

### Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | API trả về `404 Not Found` | Chưa bấm Deploy hoặc URL trong node `http in` thiếu dấu `/` ở đầu | Sửa URL thành `/api/hocbong` và bấm Deploy |
| 2 | Nginx báo `502 Bad Gateway` khi gọi `/api/` | Sai tên dịch vụ trong `proxy_pass` hoặc Node-RED chưa chạy | Dùng đúng `http://nodered:1880`, kiểm tra bằng `docker compose ps` |
| 3 | Tên miền `api` báo lỗi Cloudflare 1033 hoặc không truy cập được | Chưa thêm Public Hostname cho `api` | Thêm Public Hostname `api.duylinhk59kmt.id.vn` trỏ tới `http://nginx:80` |
| 4 | Chữ tiếng Việt trong JSON bị lỗi font | Thiếu charset UTF-8 ở header phản hồi | Thêm header `Content-Type: application/json; charset=utf-8` trong node `http response` |
| 5 | Sửa `nginx.conf` nhưng website không đổi | Chưa nạp lại cấu hình Nginx | Chạy `nginx -t` rồi `nginx -s reload` |
| 6 | Lo ngại lỗi CORS và Mixed Content khi gọi API | Gọi API bằng địa chỉ tuyệt đối `http://...:1880` từ trang HTTPS | Dùng đường dẫn tương đối `/api/hocbong` và định tuyến qua Nginx cùng tên miền |

### Bài học rút ra

- Node-RED cho phép xây dựng nhanh API RESTful bằng mô hình luồng; node `function` viết bằng JavaScript xử lý được thuật toán linh hoạt.

- Với phương thức GET, các tham số truy vấn (`?min=...`) được Node-RED đặt trong `msg.payload`.

- Reverse Proxy (`location` và `proxy_pass`) giúp gộp giao diện web và API về cùng một nguồn gốc, giải quyết triệt để lỗi CORS và Mixed Content.

- Luôn kiểm tra dữ liệu đầu vào (validation) và trả về mã trạng thái cùng thông báo lỗi rõ ràng (`ok: 0`).

- Khi xảy ra lỗi, cần kiểm tra tuần tự theo chuỗi: Trình duyệt, Cloudflare Tunnel, Nginx, Node-RED, để khoanh vùng nguyên nhân nhanh chóng.

---

