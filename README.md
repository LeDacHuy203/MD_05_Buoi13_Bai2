# Bài 2 — Vận dụng cơ bản: "Bật Radar cho Spring Boot (Actuator)"

## 1. Thêm Dependency vào `build.gradle` (Gradle)

Xem file mẫu đầy đủ: [build.gradle](./build.gradle)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'

    // 1. Cung cấp hệ thống endpoint quản trị /actuator/* và thu thập metrics cơ bản
    implementation 'org.springframework.boot:spring-boot-starter-actuator'

    // 2. Cầu nối Micrometer -> xuất dữ liệu theo định dạng text chuẩn Prometheus tại /actuator/prometheus
    implementation 'io.micrometer:micrometer-registry-prometheus'
}
```
*(Không cần khai báo version thủ công vì plugin `io.spring.dependency-management` của Spring Boot BOM tự quản lý phiên bản tương thích.)*

---

## 2. Cấu hình `application.yml` (Mở Prometheus, đóng endpoint nguy hiểm)

Xem file mẫu đầy đủ: [application.yml](./application.yml)

```yaml
spring:
  application:
    name: ecommerce-backend

management:
  endpoints:
    web:
      exposure:
        # Nguyên tắc Least Privilege (Whitelist): CHỈ mở các endpoint thực sự cần thiết
        include: health,prometheus
        # Tường minh chặn các endpoint nhạy cảm / nguy hiểm (defense-in-depth)
        exclude: env,shutdown,heapdump,beans,configprops
  endpoint:
    health:
      show-details: when_authorized       # Không lộ chi tiết DB/Disk ra ngoài khi chưa xác thực
    shutdown:
      enabled: false                      # Tắt hoàn toàn khả năng tắt server từ xa qua HTTP
    env:
      enabled: false                      # Tắt hoàn toàn endpoint có nguy cơ lộ biến môi trường
  metrics:
    tags:
      application: ${spring.application.name}   # Gắn sẵn label application cho Prometheus & Grafana
```

### Tại sao phải đóng `/actuator/shutdown` và `/actuator/env`?
- **`/actuator/shutdown`:** Cho phép gửi `POST /actuator/shutdown` để **tắt sập toàn bộ ứng dụng** từ xa (rủi ro DoS nghiêm trọng nếu lọt ra ngoài).
- **`/actuator/env`:** Liệt kê toàn bộ biến môi trường, cấu hình hệ thống, đường dẫn, tên host DB/Redis — cực kỳ nguy hiểm nếu lộ thông tin nhạy cảm (*Information Disclosure*).
- **Tuyệt đối tránh** cấu hình `include: "*"` trên môi trường production.

> **Điểm cộng bảo mật (Production):** Có thể cấu hình thêm `management.server.port: 8081` (chỉ mở trong mạng nội bộ / firewall chặn từ Internet) để tách riêng cổng quản trị `/actuator/*` khỏi cổng API nghiệp vụ `8080`.

---

## 3. Giải đáp câu bẫy: Dependency còn thiếu là gì?

- **Dependency còn thiếu:**
  ```groovy
  implementation 'io.micrometer:micrometer-registry-prometheus'
  ```
- **Giải thích cơ chế:**
  - Nếu **chỉ** thêm `spring-boot-starter-actuator`, Spring Boot chỉ cung cấp endpoint `/actuator/metrics` trả về dữ liệu dạng **JSON** (phải gọi từng metric lẻ như `/actuator/metrics/jvm.memory.used`), còn endpoint `/actuator/prometheus` sẽ **không tồn tại (trả lỗi `404 Not Found`)** vì không có `PrometheusMeterRegistry` trong classpath.
  - Khi bổ sung **`io.micrometer:micrometer-registry-prometheus`**, Spring Boot Auto-Configuration tự động khởi tạo `PrometheusMeterRegistry` và kích hoạt endpoint **`/actuator/prometheus`** xuất toàn bộ metrics theo **định dạng text chuẩn Prometheus / OpenMetrics** để Prometheus server cào (scrape) định kỳ.

---

## 4. Kiểm chứng sau khi chạy ứng dụng

```bash
# 1. Endpoint Prometheus trả về 200 OK dạng text/plain chuẩn Prometheus
curl -i http://localhost:8080/actuator/prometheus | head -n 15
# Kỳ vọng:
# HTTP/1.1 200
# Content-Type: text/plain;version=0.0.4;charset=utf-8
# # HELP jvm_memory_used_bytes The amount of used memory
# # TYPE jvm_memory_used_bytes gauge
# jvm_memory_used_bytes{application="ecommerce-backend",area="heap",...} ...

# 2. Các endpoint nguy hiểm bị đóng (trả về 404 Not Found)
curl -I http://localhost:8080/actuator/env         # -> 404 Not Found
curl -X POST -I http://localhost:8080/actuator/shutdown  # -> 404 Not Found
```
