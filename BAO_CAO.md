# Báo cáo Bài tập lớn DevOps — VIMARU News Portal

## 1. Thông tin chung

- **Môn học:** DevOps
- **Đề tài:** Triển khai ứng dụng VIMARU News Portal theo kiến trúc Microservice
- **Thành viên nhóm:**
  - *(Điền họ tên — MSSV — Vai trò)*
- **Link GitHub Repository:** *(Điền URL repo GitHub)*
- **Link Demo Online (Mốc 5):** *(Điền tên miền thật nếu có thực hiện, hoặc ghi "Không thực hiện")*

---

## 2. Mô tả kiến trúc hệ thống

Hệ thống gồm 3 microservice độc lập giao tiếp qua giao thức HTTP:

| Service | Công nghệ | Cổng nội bộ | Vai trò |
| --- | --- | --- | --- |
| `frontend` | React 18, Vite 5, Nginx Alpine | `80` (host `3000`) | Giao diện người dùng & trang quản trị; trong Docker kiêm reverse proxy chuyển tiếp `/api/auth/*` và `/api/*`. |
| `backend` | Node.js 20, Express 4 | `4000` | REST API tin tức & thông tin nhà trường; đọc/ghi dữ liệu JSON (`data/news.json`, `data/pages.json`). |
| `auth-service` | Node.js 20, Express 4, JWT | `5000` | Kiểm tra `ADMIN_PASSWORD` và cấp token JWT cho quản trị viên. |

### Cơ chế xác thực JWT giữa 3 service

1. Quản trị viên gửi mật khẩu từ `frontend` tới `POST /api/auth/login` (`auth-service`).
2. `auth-service` kiểm tra mật khẩu, ký JWT bằng `JWT_SECRET` (thời hạn `JWT_EXPIRES_IN=2h`) và trả về cho `frontend`.
3. `frontend` lưu token trong `sessionStorage` và gửi kèm header `Authorization: Bearer <token>` khi gọi `POST/PUT/DELETE /api/news`.
4. `backend` tự xác thực chữ ký JWT bằng **cùng khóa bí mật `JWT_SECRET`** mà không cần gọi lại `auth-service`.

### Sơ đồ giao tiếp trong Docker Compose

```text
Browser ──► frontend:80 (Nginx)
               ├── /api/auth/* ──► auth-service:5000
               ├── /api/*      ──► backend:4000 ──► Volume: backend_data (/app/data)
               └── /*          ──► React SPA (dist/)
```

---

## 3. Minh chứng thực hiện các mốc

### Mốc 0 — Chạy ứng dụng không cần Docker

- Cài đặt dependencies bằng `npm ci` cho cả 3 thư mục (`auth-service`, `backend`, `frontend`).
- Build frontend thành công với Vite (`vite v5.4.21`, xuất thư mục `dist/`).
- Kết quả smoke test API bằng Node.js thuần (v24.15.0):
  - `GET http://127.0.0.1:5000/api/health` → `{"status":"ok","service":"vimaru-auth-service"}`
  - `GET http://127.0.0.1:4000/api/health` → `{"status":"ok","service":"vimaru-news-backend"}`
  - `GET http://127.0.0.1:4000/api/pages` → trả về keys `school, faculties, institutes`
  - `GET http://127.0.0.1:4000/api/news?limit=10` → `total: 4`
  - `POST http://127.0.0.1:5000/api/auth/login` → cấp JWT hợp lệ (`expiresIn=2h`)
  - `POST http://127.0.0.1:4000/api/news` (không có token) → bị chặn với **HTTP 401**
  - `POST` + `DELETE /api/news` (kèm JWT) → tạo mới (`id=5`) và xóa thành công
  - `GET http://127.0.0.1:3000/` (Vite preview) → **HTTP 200**, chứa `<div id="root">`
- **Ảnh chụp minh chứng:** *(Chèn ảnh terminal 3 service + giao diện trình duyệt)*

### Mốc 1 — Đưa mã nguồn lên GitHub

- Đã tạo `.gitignore` loại trừ `node_modules/`, `dist/`, `.env` (giữ `.env.example`), log và file hệ thống.
- Đã tổ chức commit rõ ràng theo từng phần việc (mã nguồn gốc, cấu hình Docker & Compose, CI/CD & triển khai nâng cao, tài liệu & báo cáo).
- **Ảnh chụp minh chứng:** *(Chèn ảnh cấu trúc repo, danh sách commit, Pull Request đã review & merge trên GitHub)*

### Mốc 2 — Đóng gói bằng Docker & Docker Compose

- `auth-service/Dockerfile`: `node:20-alpine`, `npm ci --omit=dev`, chạy user non-root `node`, tích hợp `HEALTHCHECK`.
- `backend/Dockerfile` + `.dockerignore`: `node:20-alpine`, copy `src/` và `data/` với `--chown=node:node`, `DATA_DIR=/app/data`, chạy user `node`, tích hợp `HEALTHCHECK`.
- `frontend/Dockerfile` + `.dockerignore` + `nginx.conf`: multi-stage build (Node 20 build → Nginx Alpine serve), proxy `/api/auth/` → `auth-service:5000` và `/api/` → `backend:4000` bằng DNS nội bộ Docker `127.0.0.11` (giúp container vẫn khởi động được khi chạy độc lập), có endpoint `/healthz` cho healthcheck.
- `docker-compose.yml`: mạng bridge `vimaru-net`, named volume `backend_data` lưu bền vững JSON database, `depends_on` theo `service_healthy`, giới hạn xoay vòng log (`json-file`, `max-size: 10m`, `max-file: 3`), đọc biến môi trường từ `.env`.
- **Ảnh chụp minh chứng:** *(Chèn ảnh `docker images`, `docker compose ps`, test gọi API qua port 3000)*

### Mốc 3 — Triển khai trên Windows

- **Môi trường:** Windows, Docker Desktop (Server `29.10.1`, Docker Compose `v5.8.1`, `x86_64`, WSL2 backend).
- **Kích thước Docker images sau build:**
  - `btl-frontend:latest`: `102MB` (multi-stage Node 20 → Nginx Alpine)
  - `btl-backend:latest`: `205MB` (Node 20 Alpine)
  - `btl-auth-service:latest`: `205MB` (Node 20 Alpine)
- **Kết quả kiểm thử thực tế qua `docker compose up -d --build --wait`:**
  - Cả 3 container đều đạt trạng thái `(healthy)`: `vimaru-auth-service` (`5000`), `vimaru-backend` (`4000`), `vimaru-frontend` (`3000`).
  - Direct healthchecks: `/api/health` trên port `5000` và `4000` đều trả về `{"status":"ok",...}`.
  - Frontend SPA & Health (port `3000`): `/` → HTTP `200`, `/tin-tuc` → HTTP `200`, `/healthz` → `ok (text/plain)`.
  - Reverse proxy qua port `3000`:
    - `GET /api/pages` → keys `school, faculties, institutes`
    - `GET /api/news?limit=10` → `total: 4`
    - `POST /api/auth/login` → cấp JWT hợp lệ (`expiresIn=2h`)
    - `POST /api/news` (không token) → bị chặn HTTP `401`
    - `POST` (`id=5`) → `PUT` (`DockerTestUpdated`) → `DELETE` (`id=5`) kèm JWT → thành công (xác nhận chung `JWT_SECRET` và quyền ghi vào volume `backend_data` dưới user non-root `node`).
- **Ảnh chụp minh chứng:** *(Chèn ảnh `docker compose up -d --build`, `docker compose ps`, giao diện web trên trình duyệt Windows)*

### Mốc 4 — Triển khai trên Linux (WSL2 Debian)

- **Môi trường:** WSL2 Debian (Version 2).
- **Trạng thái kiểm tra:** Docker CLI trong WSL2 đã trỏ tới binary của Docker Desktop, nhưng chưa bật WSL Integration cho distro `Debian` (`The command 'docker' could not be found in this WSL 2 distro`).
- **Cách kích hoạt để hoàn tất kiểm thử & chụp minh chứng Mốc 4:**
  1. Mở **Docker Desktop → Settings → Resources → WSL Integration**.
  2. Bật công tắc cho **Debian** rồi bấm **Apply & Restart**.
  3. Mở terminal WSL2 Debian và chạy:
     ```bash
     cd /mnt/c/Users/blabl/Downloads/BTL
     docker compose up -d --build --wait
     docker compose ps
     curl -sf http://127.0.0.1:3000/healthz
     curl -sf http://127.0.0.1:3000/api/health
     ```

#### Bảng đối chiếu Mốc 3 (Windows) và Mốc 4 (Linux)

| Tiêu chí | Windows (Mốc 3) | Linux / WSL2 (Mốc 4) | Ghi chú khác biệt |
| --- | --- | --- | --- |
| Đường dẫn & line ending | `C:\...`, dễ dính `CRLF` nếu cấu hình git chưa chuẩn | `/mnt/c/...` hoặc `~/...`, chuẩn `LF` | Script shell (`.sh`) có thể lỗi nếu bị CRLF |
| Kích hoạt Docker | Docker Desktop mặc định kết nối `desktop-linux` pipe | Cần bật **WSL Integration** cho distro `Debian` (hoặc cài Docker Engine riêng) | Phát hiện thực tế khi kiểm thử trên máy |
| Phân quyền file / volume | Không gặp lỗi UID/GID khi mount từ Windows | Chặt chẽ về UID/GID Linux | Đã khắc phục bằng named volume `backend_data` và `COPY --chown=node:node` |
| Bind mount performance | Chậm hơn nếu source nằm trên ổ NTFS truy cập qua WSL2 | Nhanh hơn khi đặt repo trong filesystem Linux (`~`) | — |
| Kết quả chạy & API | PASS toàn bộ (3/3 healthy, proxy + JWT CRUD OK) | *(Điền kết quả sau khi bật WSL Integration)* | Hoạt động đồng nhất nhờ đóng gói Docker |

- **Ảnh chụp minh chứng:** *(Chèn ảnh terminal WSL2 chạy `docker compose ps` + kết quả curl)*

### Mốc 5 (tùy chọn) — Triển khai online có tên miền thật

- Đã chuẩn bị sẵn cấu hình production `deploy/docker-compose.prod.yml` và `deploy/Caddyfile` (tự động cấp chứng chỉ SSL HTTPS qua Let's Encrypt) cùng phương án thay thế `deploy/nginx-vps.conf`.
- *(Điền thông tin VPS, nhà cung cấp DNS, bản ghi A record và chèn ảnh truy cập qua HTTPS nếu thực hiện.)*

### Phần điểm cộng nâng cao

- **CI/CD (GitHub Actions):** `.github/workflows/ci.yml` tự động cài dependencies, kiểm tra cú pháp Node.js (`node --check`), build frontend Vite, kiểm tra `docker compose config`, build cả 3 Docker image và chạy smoke test toàn bộ stack qua Compose.
- **Reverse Proxy / HTTPS:** `frontend/nginx.conf` (proxy nội bộ) + `deploy/Caddyfile` & `deploy/docker-compose.prod.yml` (HTTPS Let's Encrypt).
- **Giám sát & Logging:** Healthcheck cho cả 3 container, cấu hình log rotation (`json-file`), và overlay `deploy/docker-compose.monitoring.yml` gồm **Dozzle** (xem log real-time) và **Uptime Kuma** (giám sát uptime).

---

## 4. Khó khăn gặp phải và cách khắc phục

1. **Đường dẫn API và thiếu cấu hình proxy trong `frontend/Dockerfile` & `frontend/nginx.conf`:**
   - *Vấn đề:* `frontend/Dockerfile` gốc đặt `ARG VITE_AUTH_BASE_URL=/auth`, nhưng `frontend/src/services/api.js` lại gọi `${AUTH_BASE_URL}/auth/login` (sẽ thành `/auth/auth/login`), trong khi `auth-service` phục vụ tại `/api/auth/login`. Đồng thời `frontend/nginx.conf` ban đầu chưa có `proxy_pass` cho `/api/` và `/auth/`.
   - *Khắc phục:* Thống nhất `VITE_API_BASE_URL=/api` và `VITE_AUTH_BASE_URL=/api`, bổ sung `location /api/auth/` và `location /api/` trong `frontend/nginx.conf` sử dụng Docker DNS `resolver 127.0.0.11` và biến upstream để vừa chạy tốt trong Compose, vừa không bị crash khi chạy container frontend độc lập.

2. **Phân quyền ghi dữ liệu JSON khi chạy container với user non-root (`node`):**
   - *Vấn đề:* `backend` phải ghi vào `data/news.json`; khi chạy bằng `USER node` (không phải root) có thể gặp lỗi `EACCES: permission denied` nếu thư mục thuộc quyền `root`.
   - *Khắc phục:* Dùng `COPY --chown=node:node data ./data` trong `backend/Dockerfile` và gắn named volume `backend_data:/app/data` trong `docker-compose.yml` để đảm bảo quyền ghi và lưu bền vững dữ liệu trên cả Windows lẫn Linux.

3. **Vite preview trên Windows mặc định lắng nghe IPv6 / `localhost`:**
   - *Vấn đề:* Khi kiểm tra bằng `http://127.0.0.1:3000/`, `vite preview` không kết nối được do bind mặc định trên host localhost/IPv6 và port mặc định `4173`.
   - *Khắc phục:* Truyền rõ cờ `--host 127.0.0.1 --port 3000 --strictPort` khi test ở Mốc 0.

4. **Nginx trả sai `Content-Type` cho `/healthz`:**
   - *Vấn đề:* Dùng `add_header Content-Type text/plain;` kết hợp `return 200 "ok\n";` khiến Nginx vẫn gửi header mặc định `application/octet-stream` (PowerShell đọc thành mảng byte).
   - *Khắc phục:* Thay bằng `default_type text/plain;` trong `location = /healthz` của `frontend/nginx.conf`.

5. **WSL2 Debian chưa bật Docker Desktop WSL Integration:**
   - *Vấn đề:* Khi gọi `docker compose` bên trong WSL2 Debian, báo lỗi `The command 'docker' could not be found in this WSL 2 distro`.
   - *Khắc phục:* Bật tùy chọn **Docker Desktop → Settings → Resources → WSL Integration → Debian**.

6. **Hiển thị ảnh thumbnail tin tức (lưu ý từ mã nguồn gốc):**
   - *Ghi nhận:* `backend/data/news.json` trỏ đến đường dẫn `/images/news/*.jpg`, nhưng mã nguồn gốc không có thư mục `frontend/public/images/news/`. Tuân thủ yêu cầu đề bài ("không viết thêm tính năng nghiệp vụ"), nhóm giữ nguyên mã nguồn dữ liệu gốc và ghi nhận đây không phải lỗi triển khai.
