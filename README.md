# VIMARU News Portal — Bài tập lớn DevOps

Triển khai ứng dụng web **VIMARU News Portal** theo kiến trúc microservice gồm 3 service tách rời: `frontend`, `backend`, và `auth-service` (giữ nguyên mã nguồn nghiệp vụ, tập trung vào quy trình DevOps).

## Kiến trúc hệ thống

```text
Trình duyệt người dùng
        │
        ▼ (http://localhost:3000)
┌──────────────────────────┐
│  frontend (React/Nginx)  │  ← serve file tĩnh SPA & reverse proxy /api/*
└──────┬─────────────┬─────┘
       │ /api/auth/* │ /api/*
       ▼             ▼
┌──────────────┐  ┌──────────────────┐
│ auth-service │  │     backend      │  ← đọc/ghi JSON database (volume: backend_data)
│  (port 5000) │  │   (port 4000)    │
└──────────────┘  └──────────────────┘
       └──── chung JWT_SECRET ────┘
```

> **Lưu ý quan trọng:** `auth-service` và `backend` **bắt buộc** dùng cùng một giá trị `JWT_SECRET` để `backend` tự xác thực token JWT do `auth-service` cấp mà không cần gọi ngược lại `auth-service`.

## Cấu trúc thư mục

```text
.
├── auth-service/          # Microservice cấp JWT (Express, port 5000) + Dockerfile
├── backend/               # REST API tin tức & trang tĩnh (Express, port 4000) + Dockerfile
├── frontend/              # React/Vite SPA + Nginx reverse proxy + Dockerfile
├── deploy/                # Cấu hình triển khai nâng cao (Mốc 5 & điểm cộng)
│   ├── Caddyfile          #   Caddy Reverse Proxy + HTTPS tự động (Let's Encrypt)
│   ├── docker-compose.prod.yml
│   ├── docker-compose.monitoring.yml  # Dozzle (log) + Uptime Kuma (giám sát)
│   └── nginx-vps.conf     #   Cấu hình Nginx + Certbot tham khảo
├── .github/workflows/ci.yml  # CI/CD GitHub Actions (kiểm tra code, build, smoke test)
├── docker-compose.yml     # Chạy đồng thời cả 3 service + volume + healthcheck
├── .env.example           # Mẫu biến môi trường cho Docker Compose
├── .gitignore
├── BAO_CAO.md             # Khung báo cáo nộp kèm đầy đủ mục yêu cầu
└── README.md
```

## Mốc 0 — Chạy không cần Docker (Node.js thuần)

Yêu cầu: Node.js >= 20. Mở 3 cửa sổ terminal riêng biệt:

```bash
# Terminal 1: auth-service (port 5000)
cd auth-service
npm ci
npm start

# Terminal 2: backend (port 4000)
cd backend
npm ci
npm start

# Terminal 3: frontend (port 3000)
cd frontend
npm ci
npm run dev
# Hoặc build & preview:
# npm run build && npx vite preview --host 127.0.0.1 --port 3000
```

Mật khẩu quản trị mặc định: `admin123` (cấu hình trong `.env` của `auth-service`).

## Mốc 2, 3, 4 — Chạy bằng Docker Compose (Windows & Linux/WSL2)

1. Tạo file `.env` từ mẫu:
   - Linux / WSL2: `cp .env.example .env`
   - Windows PowerShell: `Copy-Item .env.example .env`
2. Build và khởi chạy đồng thời 3 service:
   ```bash
   docker compose up -d --build
   ```
3. Kiểm tra trạng thái & healthcheck:
   ```bash
   docker compose ps
   ```
4. Truy cập:
   - Frontend: http://localhost:3000 (đã proxy `/api/*` và `/api/auth/*`)
   - Backend health: http://localhost:4000/api/health
   - Auth-service health: http://localhost:5000/api/health
5. Dừng hệ thống:
   ```bash
   docker compose down        # Giữ lại dữ liệu JSON trong volume backend_data
   docker compose down -v     # Xóa cả volume dữ liệu
   ```

### Build & chạy độc lập từng service (Mốc 2)

```bash
docker network create vimaru-manual

docker build -t vimaru-auth ./auth-service
docker run -d --name auth-service --network vimaru-manual -p 5000:5000 \
  -e JWT_SECRET=vimaru-jwt-secret-change-me -e ADMIN_PASSWORD=admin123 vimaru-auth

docker build -t vimaru-backend ./backend
docker run -d --name backend --network vimaru-manual -p 4000:4000 \
  -e JWT_SECRET=vimaru-jwt-secret-change-me vimaru-backend

docker build -t vimaru-frontend ./frontend
docker run -d --name frontend --network vimaru-manual -p 3000:80 vimaru-frontend
```

## Mốc 5 — Triển khai VPS với tên miền & HTTPS (tùy chọn)

1. Trỏ bản ghi DNS `A` của tên miền về IP public của VPS.
2. Mở firewall các cổng `80` (HTTP) và `443` (HTTPS).
3. Trên VPS, clone repo, tạo `.env` từ `.env.example`, cập nhật `DOMAIN`, `ADMIN_PASSWORD`, và `JWT_SECRET` (chuỗi ngẫu nhiên mạnh).
4. Khởi chạy với Caddy (tự cấp SSL Let's Encrypt):
   ```bash
   docker compose -f docker-compose.yml -f deploy/docker-compose.prod.yml up -d --build
   ```

*(Nếu muốn dùng Nginx + Certbot cài trực tiếp trên host, xem file tham khảo `deploy/nginx-vps.conf`.)*

## Điểm cộng: Giám sát & Logging

Khởi chạy kèm **Dozzle** (xem log container real-time) và **Uptime Kuma** (giám sát uptime/healthcheck):

```bash
docker compose -f docker-compose.yml -f deploy/docker-compose.monitoring.yml up -d
```

- Dozzle: http://localhost:8080
- Uptime Kuma: http://localhost:3001 (thêm monitor HTTP tới `http://frontend/healthz`, `http://backend:4000/api/health`, `http://auth-service:5000/api/health`)

## Quy trình GitHub & Pull Request (Mốc 1)

Repo được khởi tạo với các nhánh/commit tách bạch theo phần việc. Để hoàn tất Mốc 1 trên GitHub:

1. Tạo repository mới trên GitHub (ví dụ: `vimaru-news-portal-devops`).
2. Thêm remote và đẩy nhánh `main` lên GitHub:
   ```bash
   git remote add origin https://github.com/<tai-khoan>/<ten-repo>.git
   git push -u origin main
   ```
3. Đẩy các nhánh tính năng (nếu muốn demo PR trực tiếp trên GitHub), mở Pull Request trên GitHub, thực hiện **Review / Approve** và **Merge** vào `main`.
4. Kiểm tra tab **Actions** trên GitHub để xác nhận pipeline CI (`.github/workflows/ci.yml`) chạy xanh.
