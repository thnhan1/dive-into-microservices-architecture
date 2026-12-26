# Hiểu sâu về kiến trúc Microservices

`dive-into-microservice-architecture` — 《深入理解微服务架构》 (*Hiểu sâu về kiến trúc Microservices*)

Các ghi chép và bài viết tổng hợp về mọi khía cạnh của kiến trúc Microservices (bản dịch tiếng Việt).

## Mục lục

### Phần 1: Khái niệm cơ bản và lịch sử phát triển Microservices
- [00 - Khái niệm cơ bản và lịch sử phát triển kiến trúc Microservices](../01-phan-1-khai-niem-co-ban-va-lich-su-phat-trien/00-khai-niem-co-ban-va-lich-su-phat-trien-microservices/translation.md)
- [01.1 - Từ Monolith đến Microservices? Ưu điểm và nhược điểm](../01-phan-1-khai-niem-co-ban-va-lich-su-phat-trien/01-1-tu-monolith-den-microservices-uu-va-nhuoc-diem/translation.md)
- [01.2 - So sánh kiến trúc SOA và kiến trúc Microservices](../01-phan-1-khai-niem-co-ban-va-lich-su-phat-trien/01-2-so-sanh-kien-truc-soa-va-microservices/translation.md)
- [02 - Điều kiện tiên quyết và các vấn đề cần suy nghĩ khi triển khai Microservices](../01-phan-1-khai-niem-co-ban-va-lich-su-phat-trien/02-dieu-kien-tien-quyet-va-van-de-can-suy-nghi-khi-trien-khai/translation.md)

### Phần 2: Sơ đồ kiến trúc tổng thể và hệ thống công nghệ
- [03 - Sơ đồ kiến trúc tổng thể Microservices](../02-phan-2-so-do-kien-truc-tong-the-va-he-thong-cong-nghe/03-so-do-kien-truc-tong-the-microservices/translation.md)
- [04 - Hệ thống công nghệ Microservices và tech stack Go / Java](../02-phan-2-so-do-kien-truc-tong-the-va-he-thong-cong-nghe/04-he-thong-cong-nghe-va-tech-stack-go-java/translation.md)
- [05 - Phân tích các kịch bản áp dụng kiến trúc Microservices](../02-phan-2-so-do-kien-truc-tong-the-va-he-thong-cong-nghe/05-phan-tich-cac-kich-ban-ap-dung-microservices/translation.md)
- [06 - Các bước xây dựng Microservices](../02-phan-2-so-do-kien-truc-tong-the-va-he-thong-cong-nghe/06-cac-buoc-xay-dung-microservices/translation.md)

### Phần 3: Các thành phần công nghệ phổ biến
- [08 - Service Registry (Đăng ký và khám phá dịch vụ)](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/08-service-registry-va-service-discovery/translation.md)
- [09.1 - Hệ thống Distributed Tracing — nghiên cứu bài báo Google Dapper](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/09-1-distributed-tracing-nghien-cuu-bai-bao-dapper/translation.md)
- [09.2 - So sánh và lựa chọn Jaeger, Zipkin, SkyWalking, Pinpoint](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/09-2-so-sanh-va-lua-chon-jaeger-zipkin-skywalking-pinpoint/translation.md)
- [10 - API Gateway mã nguồn mở 01 — Dựa trên Nginx](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/10-api-gateway-ma-nguon-mo-01-dua-tren-nginx/translation.md)
- [11 - API Gateway mã nguồn mở 02 — Dựa trên Java](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/11-api-gateway-ma-nguon-mo-02-dua-tren-java/translation.md)
- [13 - Giới thiệu Distributed Config Center](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/13-gioi-thieu-distributed-config-center/translation.md)
- [14 - Giới thiệu chi tiết về Monitoring và Observability](../03-phan-3-cac-thanh-phan-cong-nghe-pho-bien/14-gioi-thieu-chi-tiet-monitoring-va-observability/translation.md)

### Phần 4: Quản trị và độ ổn định Microservices
- [4.0 - Tổng quan về quản trị dịch vụ Microservices](../04-phan-4-quan-tri-va-do-on-dinh-microservices/4-0-tong-quan-quan-tri-dich-vu-microservices/translation.md)
- [4.1 - Phân tích toàn diện phương pháp, framework và nền tảng quản trị Microservices](../04-phan-4-quan-tri-va-do-on-dinh-microservices/4-1-phuong-phap-framework-va-nen-tang-quan-tri-microservices/translation.md)
- [4.2 - Tổng hợp các thuật toán Rate Limiting phổ biến](../04-phan-4-quan-tri-va-do-on-dinh-microservices/4-2-tong-hop-cac-thuat-toan-rate-limiting-pho-bien/translation.md)
- [4.3 - Giới thiệu Circuit Breaker và cách sử dụng hystrix-go](../04-phan-4-quan-tri-va-do-on-dinh-microservices/4-3-gioi-thieu-circuit-breaker-va-cach-dung-hystrix-go/translation.md)

### Phần 5: Phân tích vấn đề nhất quán dữ liệu
- [5.1 - Định lý phân tán CAP, BASE, PACELC và phân loại mô hình nhất quán](../05-phan-5-phan-tich-van-de-nhat-quan-du-lieu/5-1-dinh-ly-cap-base-pacelc-va-mo-hinh-nhat-quan/translation.md)
- [5.2 - Tìm hiểu toàn diện giao dịch cục bộ, giao dịch phân tán và các giải pháp triển khai](../05-phan-5-phan-tich-van-de-nhat-quan-du-lieu/5-2-giao-dich-cuc-bo-giao-dich-phan-tan-va-cac-giai-phap/translation.md)
- [Vấn đề nhất quán dữ liệu trong kiến trúc Microservices](../05-phan-5-phan-tich-van-de-nhat-quan-du-lieu/van-de-nhat-quan-du-lieu-trong-microservices/translation.md)

### Phần 6: Các Anti-pattern phổ biến trong thiết kế
- [6.1 - Giới thiệu các Anti-pattern phổ biến khi thiết kế Microservices](../06-phan-6-cac-anti-pattern-pho-bien-trong-thiet-ke/6-1-cac-anti-pattern-pho-bien-trong-thiet-ke-microservices/translation.md)

### Phần 7: DevOps và CI/CD
- [7.1 - Giới thiệu và giá trị của DevOps](../07-phan-7-devops-va-cicd/7-1-gioi-thieu-va-gia-tri-cua-devops/translation.md)
- [7.2 - Các bước triển khai DevOps](../07-phan-7-devops-va-cicd/7-2-cac-buoc-trien-khai-devops/translation.md)
- [7.3 - Giải thích chi tiết khái niệm và công nghệ CI/CD](../07-phan-7-devops-va-cicd/7-3-giai-thich-chi-tiet-khai-niem-va-cong-nghe-cicd/translation.md)
- [7.4 - Thực hành triển khai CI/CD với Gitea](../07-phan-7-devops-va-cicd/7-4-thuc-hanh-cicd-voi-gitea/translation.md)

### Các bài chuyên đề khác
- [07 - Chuyển đổi cơ cấu tổ chức nhóm trong doanh nghiệp](../07-chuyen-doi-co-cau-to-chuc-nhom-doanh-nghiep/translation.md)
- [12 - Quá trình tiến hóa từ Monolith lên kiến trúc Microservices](../12-qua-trinh-tien-hoa-tu-monolith-len-microservices/translation.md)
- [15 - Nguyên tắc, thời điểm, phương pháp và vấn đề thường gặp khi chia tách Microservices](../15-nguyen-tac-thoi-diem-phuong-phap-va-van-de-chia-tach-microservices/translation.md)

### Hỏi đáp (Q&A)
- [Hỏi đáp 01 - Công ty nhỏ có cần kiến trúc Microservices không?](../hoi-dap-01-cong-ty-nho-co-can-kien-truc-microservices-khong/translation.md)
- [Hỏi đáp 02 - Tại sao chia tách ứng dụng Monolith cũ phức tạp sang Microservices lại khó đến vậy?](../hoi-dap-02-tai-sao-chia-tach-monolith-cu-phuc-tap-lai-kho-den-vay/translation.md)
