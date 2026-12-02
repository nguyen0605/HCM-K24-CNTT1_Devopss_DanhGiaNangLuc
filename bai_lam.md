# Bài làm DevOps – ShopLite

Họ tên: Vũ Đăng Nguyên
Mã sinh viên:N24DTCN056
Lớp:HCM-K24
Repository: https://github.com/nguyen0605/HCM-K24-CNTT1_Devopss_DanhGiaNangLuc.git

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo không tìm thấy thư mục build (`./app`) | `junior/docker-compose.yml` đặt `build: ./app`, trỏ nhầm vào `junior/app` không tồn tại | Đổi thành `build: ../app` | `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | `postgres` thoát ngay với mã lỗi `1` (`exited (1)`) | Chưa có file `junior/.env` nên `${DB_PASSWORD}` bị rỗng | Tạo file `junior/.env` từ `junior/.env.example` | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml ps` |
| 3 | `api` không kết nối được tới PostgreSQL (`Connection refused` / không phân giải được host `postgres`) | `postgres` ở network `data`, `api` chỉ ở network `backend`; đồng thời `DB_PORT` bị đặt sai thành `"5433"` | Thêm network `data` cho `api` và đổi `DB_PORT` thành `"5432"` | `curl http://localhost:8090/actuator/health` (kiểm tra `db` có `status: UP`) |
| 4 | Truy cập `http://localhost:8090` bị từ chối kết nối | `gateway` map port `"8090:8080"` trong khi `junior/nginx/default.conf` cấu hình `listen 80;` | Đổi port mapping của `gateway` thành `"8090:80"` | `curl -i http://localhost:8090/api/products` trả về `200` |
| 5 | `api` khởi động trước khi `postgres` sẵn sàng; chưa có healthcheck | `depends_on` chỉ chờ container start, thiếu `healthcheck` cho `postgres` và `api` | Thêm `healthcheck` cho `postgres` (`pg_isready`) và `api` (`wget` `/actuator/health`), dùng `condition: service_healthy` cho `api` và `gateway` | `docker compose -f junior/docker-compose.yml ps` hiển thị `healthy` cho cả `postgres` và `api` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. `runs-on: ubuntu-lastest` (sai chính tả) $\rightarrow$ sửa thành `ubuntu-latest`.
2. Thiếu `permissions` (`contents: read`, `packages: write`) để `GITHUB_TOKEN` có quyền push image lên GHCR.
3. Bước `Test` chạy `./gradlew test` ở thư mục gốc (không có `gradlew`) $\rightarrow$ thêm `working-directory: app` và `chmod +x gradlew && ./gradlew test`.
4. `registry: ghcr.com` (sai tên miền GHCR) $\rightarrow$ sửa thành `registry: ghcr.io`.
5. `file: Dockerfile` (sai đường dẫn tính từ root) $\rightarrow$ sửa thành `file: ./app/Dockerfile`.
6. `${{ github.repository_owner }}` có thể chứa chữ hoa (vi phạm chuẩn tag Docker/GHCR) $\rightarrow$ thêm bước chuyển sang chữ thường (`tr '[:upper:]' '[:lower:]'`) trước khi gắn tag `ghcr.io/<owner>/shoplite-api:<tag>`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán và sửa lỗi hệ thống `junior/` (mục 4.3.1) | Sửa `build: ../app`, `DB_PORT: "5432"`, nối `api` vào network `data`, đổi port `gateway` thành `"8090:80"`, thêm `healthcheck` và `condition: service_healthy`, tạo `junior/.env` | Giữ toàn bộ vì đúng nguyên nhân gốc rễ, giữ nguyên tên service và tách biệt network `data`/`backend` |
| 2 | Sửa lỗi pipeline `.github/workflows/release.yml` (mục 4.3.2) | Sửa `ubuntu-latest`, thêm `permissions` (`packages: write`), `working-directory: app` cho Gradle test, đổi `ghcr.io`, sửa `file: ./app/Dockerfile`, lowercase `repository_owner` | Giữ toàn bộ vì giải quyết đủ lỗi syntax, quyền GHCR, đường dẫn build và chuẩn tên image chữ thường |
