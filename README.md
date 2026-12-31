# Bài 3: Khám sức khỏe máy chủ với Node Exporter

## 1. Các volume cần mount

Container có góc nhìn riêng, tách khỏi máy chủ. Để Node Exporter đọc được thông số thật, cần gắn các thư mục sau của Linux vào container (xem [docker-compose.yml](docker-compose.yml)):

| Trên Host | Trong container | Dùng để đọc |
|---|---|---|
| `/proc` | `/host/proc` | CPU, RAM, load, tiến trình, danh sách mount |
| `/sys` | `/host/sys` | Thiết bị phần cứng, ổ đĩa, nhiệt độ |
| `/` | `/rootfs` | Dung lượng ổ cứng còn trống của các phân vùng |

- Chỉ mount thôi chưa đủ. Phải thêm `--path.procfs`, `--path.sysfs`, `--path.rootfs` để Node Exporter đọc từ các thư mục này.
- Tất cả đều gắn `ro` (chỉ đọc) để container không sửa được máy chủ.
- `rslave` giúp container thấy cả các ổ đĩa được mount thêm sau khi nó đã chạy.

## 2. Bổ sung `prometheus.yml`

File [prometheus.yml](prometheus.yml):

```yaml
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
```

Hai container cùng mạng Docker nên gọi nhau bằng tên service. Không dùng `localhost`, vì nó trỏ về chính container Prometheus (lỗi ở Bài 1).

## 3. Bẫy: cổng mặc định và rủi ro bảo mật

**Cổng mặc định là `9100`**, đường dẫn `/metrics`.

**Public cổng này ra Internet mà không có mật khẩu là có rủi ro.** Mặc định Node Exporter không có xác thực và không mã hóa, nên ai biết IP cũng xem được:

- phiên bản kernel, hệ điều hành và tên máy, giúp kẻ tấn công tìm lỗ hổng phù hợp;
- phân vùng ổ cứng, card mạng, mức tải CPU/RAM, giúp chọn thời điểm tấn công;
- ngoài ra, việc gọi `/metrics` liên tục có thể làm tốn tài nguyên máy chủ.

Cách xử lý trong bài này:

- `node-exporter` chỉ dùng `expose`, **không** dùng `ports`, nên cổng 9100 không mở trên VPS.
- Prometheus chỉ mở tại `127.0.0.1:9090`, vì nó cũng không có mật khẩu mặc định.

Nếu Prometheus nằm ở máy khác, cần mở cổng 9100 thì phải: chỉ cho phép IP của Prometheus qua firewall, hoặc dùng VPN, hoặc bật TLS và basic auth bằng `--web.config.file`. Lưu ý: cổng publish bằng `ports` của Docker thường **không bị `ufw` chặn**, nên chặn bằng firewall của nhà cung cấp VPS hoặc chuỗi `DOCKER-USER`.

## 4. Chạy và kiểm tra (trên VPS Linux)

```bash
docker compose up -d
docker compose exec prometheus wget -qO- http://node-exporter:9100/metrics | grep node_memory_MemAvailable_bytes
```

Từ máy cá nhân, mở giao diện Prometheus qua SSH tunnel: `ssh -L 9090:localhost:9090 user@IP_VPS`, rồi vào http://localhost:9090/targets. Job `node` phải có `State: UP`. Job `backend` sẽ `DOWN` nếu chưa chạy ứng dụng Spring Boot ở cổng 8080.

Một số truy vấn PromQL:

```promql
# % CPU đang dùng
100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# % RAM đang dùng
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# % ổ cứng đang dùng ở phân vùng gốc
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
```

## 5. Giới hạn

- Cấu hình này dành cho **máy chủ Linux**. Trên Docker Desktop (Windows/macOS), số liệu là của máy ảo Linux bên trong, không phải của máy thật.
- Số liệu **card mạng** (`node_network_*`) là của container, vì Node Exporter dùng mạng riêng. Muốn đo mạng thật phải dùng `network_mode: host`, khi đó cổng 9100 mở trên VPS và bắt buộc phải chặn bằng firewall.
