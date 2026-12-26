
## 1. Hệ sinh thái kỹ thuật Microservices
Hình dưới đây liệt kê hệ sinh thái kỹ thuật của Microservices:

![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200714192039539-1038488973.png)

## 2. Tech stack Microservices với Golang

### Sơ đồ tư duy tech stack Microservices với Go

![image](https://img2023.cnblogs.com/blog/650581/202311/650581-20231110174011014-599130233.png)


### Framework Microservices

- [go-micro](https://github.com/micro/go-micro)
- [go-kit](https://github.com/go-kit/kit)

Các công ty tại Trung Quốc như Bilibili, TAL Education (好未来) và Douyu (斗鱼) cũng đã mã nguồn mở các framework Microservices viết bằng Golang:

- [kratos](https://github.com/go-kratos/kratos) — do Bilibili phát triển
- [jupiter](https://github.com/douyu/jupiter) — do Douyu phát triển
- [go-zero](https://github.com/zeromicro/go-zero) — do TAL Education (好未来) phát triển

### API Gateway

- [kong](https://github.com/Kong/kong)
- [nginx](https://github.com/nginx/nginx)+lua
- [traefik](https://docs.traefik.io)
- [apisix](https://github.com/apache/incubator-apisix)

### Đăng ký và khám phá dịch vụ (Service Registry & Discovery)

- [consul](https://github.com/hashicorp/consul)
- [etcd](https://github.com/etcd-io/etcd)
- [zookeeper](https://zookeeper.apache.org)

### Trung tâm cấu hình (Config Center)

- [Apollo](https://github.com/ctripcorp/apollo)
- [Nacos](https://github.com/alibaba/Nacos)


### Quản trị dịch vụ (Service Governance)

Circuit Breaker (Ngắt mạch):
- [hystrix-go](https://github.com/afex/hystrix-go)

Kiểm soát lưu lượng (Traffic Control):
- [sentinel-golang](https://github.com/alibaba/sentinel-golang)

Giúp bảo vệ tính ổn định của Microservices từ nhiều khía cạnh như giới hạn lưu lượng (rate limiting), điều chỉnh lưu lượng (traffic shaping), ngắt mạch và giảm cấp (circuit breaking & degradation), bảo vệ tải hệ thống (system load protection).

### Giám sát chuỗi gọi (Distributed Tracing)

- [zipkin](https://zipkin.io/)
- [pinpoint](https://github.com/pinpoint-apm/pinpoint)
- [skywalking](https://skywalking.apache.org/)
- [jaeger](https://www.jaegertracing.io/)

### Giám sát log, nghiệp vụ và hệ thống

- [prometheus](https://prometheus.io/)

- [ELK](https://www.elastic.co/)

### CI/CD

- [jenkins](https://www.jenkins.io)
- [drone](https://drone.io/)
- [gitlab CI/CD](https://about.gitlab.com/solutions/continuous-integration/)
- [github](https://github.com/)


> Để học kỹ thuật Golang và Microservices, bạn có thể tham khảo [lộ trình học tập tại đây](https://github.com/jiujuan/go-collection).

## 3. Tech stack Microservices với Java

Khi phát triển Microservices bằng Java, hai lựa chọn phổ biến nhất là Spring Cloud và Dubbo.

### Spring Cloud

[Spring Cloud](https://github.com/spring-cloud) được xây dựng trên nền tảng Spring, với sự hậu thuẫn kỹ thuật từ hai công ty lớn là Pivotal và Netflix. Cốt lõi của nó chính là mã nguồn do Netflix đóng góp; cũng chính Netflix là công ty đã xây dựng trọn bộ hệ sinh thái Microservices và góp phần giúp kiến trúc Microservices trở nên phổ biến như ngày nay.

#### Framework Spring Cloud của Pivotal

[Spring Cloud](https://github.com/spring-cloud) là phiên bản do Pivotal tích hợp Netflix hoặc viết lại các framework tương ứng của họ.

![SpringCloud（Pivotal）组件](https://github.com/user-attachments/assets/c99391d5-f514-46e8-99d1-d8c3c68c5b09)


Spring vốn là một bộ giải pháp trọn gói ("all-in-one") cho phát triển ứng dụng doanh nghiệp, và Spring Cloud cũng kế thừa đặc điểm đó. Nó bao gồm rất nhiều thành phần kỹ thuật kết hợp thành một bộ công cụ hoàn chỉnh cho phát triển Microservices:

- **Circuit Breaker (Ngắt mạch)**: Hystrix, CircuitBreaker.

- **Service Registry & Discovery**: Netflix Eureka. Tất nhiên bạn cũng có thể chọn các giải pháp khác như Consul, etcd, ZooKeeper, v.v.

- **Load Balancing (Cân bằng tải)**: Ribbon, LoadBalancer.

- **REST Client**: Feign, OpenFeign.

- **API Gateway**: Gateway cũ là Zuul. Bạn cũng có thể chọn các giải pháp khác như Spring Cloud Gateway, Kong, Nginx+Lua, APISIX, OpenResty, v.v.

- **Distributed Tracing**: Spring Cloud Sleuth để gắn instrumentation và gửi dữ liệu. Ngoài ra còn có Zipkin, Pinpoint, SkyWalking, Jaeger, v.v.

- **Thành phần Messaging**: Spring Cloud Stream và Spring Cloud Bus. Các message middleware khác gồm: RocketMQ, Kafka, RabbitMQ.

- **Config Center**: Spring Cloud Config. Có thể thay thế bằng Apollo, Nacos, v.v.

- **Kiểm soát bảo mật**: Spring Cloud Security, OAuth2, JWT, v.v.


Địa chỉ [https://spring.io/projects/spring-cloud](https://spring.io/projects/spring-cloud) liệt kê các framework khác nhau trong hệ sinh thái Spring Cloud (trang tài liệu chính thức).

#### Spring Cloud của Alibaba

Dựa trên nền tảng Spring Cloud, Alibaba đã phát triển framework Microservices riêng của mình là [spring-cloud-alibaba](https://github.com/alibaba/spring-cloud-alibaba).
- [spring-cloud-alibaba wiki](https://github.com/alibaba/spring-cloud-alibaba/wiki)

##### Các tính năng chính

- **Giới hạn lưu lượng và giảm cấp dịch vụ (Rate Limiting & Degradation)**: Mặc định hỗ trợ tích hợp cho WebServlet, WebFlux, OpenFeign, RestTemplate, Spring Cloud Gateway, Zuul, Dubbo và RocketMQ. Cho phép thay đổi quy tắc giới hạn/giảm cấp theo thời gian thực thông qua console khi đang chạy, đồng thời hỗ trợ xem biểu đồ giám sát metrics.
- **Đăng ký và khám phá dịch vụ (Service Registry & Discovery)**: Tuân thủ chuẩn của Spring Cloud và mặc định tích hợp hỗ trợ Ribbon.
- **Quản lý cấu hình phân tán**: Hỗ trợ cấu hình bên ngoài (externalized configuration) trong hệ thống phân tán và tự động làm mới khi cấu hình thay đổi. Năng lực hướng sự kiện/thông điệp (message-driven) được xây dựng dựa trên Spring Cloud Stream.
- **Giao dịch phân tán (Distributed Transactions)**: Sử dụng annotation `@GlobalTransactional` để giải quyết bài toán giao dịch phân tán một cách hiệu quả mà không xâm lấn mã nguồn nghiệp vụ.
- **Alibaba Cloud OSS (Object Storage Service)**: Dịch vụ lưu trữ đám mây quy mô lớn, an toàn, chi phí thấp và độ tin cậy cao của Alibaba Cloud, hỗ trợ lưu trữ và truy cập mọi loại dữ liệu từ mọi ứng dụng, mọi lúc, mọi nơi.
- **Lập lịch tác vụ phân tán (Distributed Task Scheduling)**: Cung cấp dịch vụ lập lịch tác vụ định kỳ (dựa trên biểu thức Cron) với độ chính xác đến từng giây, độ tin cậy và tính sẵn sàng cao. Hỗ trợ mô hình thực thi tác vụ phân tán như Grid Task — phân phối đều lượng lớn tác vụ con tới tất cả các Worker (`schedulerx-client`).
- **Alibaba Cloud SMS**: Dịch vụ SMS phủ sóng toàn cầu, hỗ trợ doanh nghiệp nhanh chóng xây dựng kênh tiếp cận khách hàng.

> Qua mô tả trên, có thể thấy framework này tích hợp một số dịch vụ của Alibaba Cloud.

##### Các thành phần

[Sentinel](https://github.com/alibaba/Sentinel): Lấy lưu lượng làm điểm đột phá, bảo vệ tính ổn định của dịch vụ qua nhiều khía cạnh như kiểm soát lưu lượng, ngắt mạch giảm cấp, bảo vệ tải hệ thống.

[Nacos](https://github.com/alibaba/Nacos): Nền tảng khám phá dịch vụ động, quản lý cấu hình và quản lý dịch vụ giúp dễ dàng xây dựng các ứng dụng Cloud Native.

[RocketMQ](https://rocketmq.apache.org/): Hệ thống nhắn tin phân tán mã nguồn mở, dựa trên công nghệ cụm phân tán có tính sẵn sàng cao, cung cấp dịch vụ publish/subscribe có độ trễ thấp và độ tin cậy cao.

[Dubbo](https://github.com/apache/dubbo): Apache Dubbo™ là framework RPC hiệu năng cao cho Java.

[Seata](https://github.com/seata/seata): Sản phẩm mã nguồn mở của Alibaba, cung cấp giải pháp giao dịch phân tán hiệu năng cao và dễ sử dụng cho Microservices.

[Alibaba Cloud ACM](https://www.aliyun.com/product/acm): Sản phẩm trung tâm cấu hình ứng dụng giúp quản lý tập trung và đẩy (push) cấu hình trong môi trường kiến trúc phân tán.

Alibaba Cloud OSS: Dịch vụ lưu trữ đối tượng (Object Storage Service) của Alibaba Cloud với dung lượng lớn, bảo mật, chi phí thấp và độ tin cậy cao, cho phép lưu trữ và truy cập mọi loại dữ liệu ở bất cứ đâu.

Alibaba Cloud SchedulerX: Sản phẩm lập lịch tác vụ phân tán do nhóm middleware của Alibaba phát triển, cung cấp tác vụ định kỳ dựa trên Cron với độ chính xác đến từng giây và độ sẵn sàng cao.

Alibaba Cloud SMS: Dịch vụ SMS phủ sóng toàn cầu giúp doanh nghiệp nhanh chóng xây dựng kênh liên lạc tới khách hàng.

> Cũng tích hợp một số dịch vụ thương mại của Alibaba Cloud.

### Dubbo
Nhìn từ danh sách thành phần của `spring-cloud-alibaba` ở trên, Dubbo là một framework con trong đó.
Dubbo có năng lực quản trị dịch vụ rất phong phú và tài liệu khá hoàn chỉnh ([Tài liệu tiếng Trung](http://dubbo.apache.org/zh-cn/docs/user/quick-start.html), [Tài liệu tiếng Anh](http://dubbo.apache.org/en-us/docs/user/quick-start.html)) — đây là một lợi thế lớn của nó.

Dubbo cung cấp các chức năng như điều phối, khám phá dịch vụ, giám sát, quản trị dịch vụ, v.v.
Ưu điểm:
- Dubbo hỗ trợ gọi RPC nên hiệu năng giao tiếp giữa các dịch vụ rất tốt.
- Hỗ trợ nhiều giao thức tuần tự hóa (serialization) như Hessian, HTTP, WebService.
- Trang quản trị Dubbo Admin mạnh mẽ, cung cấp quy tắc định tuyến, cấu hình động, kiểm soát truy cập, điều chỉnh trọng số, cân bằng tải, v.v.
- Có sức ảnh hưởng lớn tại Trung Quốc, tài liệu từ cộng đồng tiếng Trung tương đối đầy đủ.

Nhược điểm:
- Nó chỉ là một tập con, một framework con trong hệ sinh thái Microservices (chủ yếu tập trung vào quản trị dịch vụ và RPC).
- Chủ yếu được sử dụng nhiều tại các công ty Trung Quốc; trước đây Alibaba từng tạm ngừng bảo trì nhưng hiện đã khởi động lại.

Sau khi tạm ngừng bảo trì một thời gian, Alibaba đã tái khởi động dự án và hiến tặng Dubbo cho Apache Foundation.

### So sánh Dubbo và Spring Cloud
![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200714192202818-1795575891.png)


Dubbo tập trung vào RPC và quản trị dịch vụ, còn Spring Cloud là một bộ giải pháp trọn gói (hay một hệ sinh thái Microservices) với đầy đủ tính năng và cộng đồng bảo trì tích cực.
Spring Cloud được dùng rộng rãi cả trong lẫn ngoài Trung Quốc, trong khi Dubbo chủ yếu phổ biến ở các công ty Trung Quốc.

### Tổng kết framework Microservices cho Java
Xét trên toàn bộ hệ sinh thái Microservices, Dubbo chỉ là một phần trong đó. Spring Cloud là một hệ thống Microservices hoàn chỉnh và là giải pháp tổng thể. Cộng đồng Spring Cloud rất lớn mạnh và năng động.



## Tài liệu tham khảo
- https://spring.io/projects/spring-cloud
- https://github.com/spring-cloud
- https://github.com/spring-projects/spring-cloud
- https://github.com/alibaba/spring-cloud-alibaba/blob/master/README-zh.md
- https://blog.csdn.net/karamos/article/details/80127976 — Giải thích chi tiết tối ưu hóa framework Dubbo tại NetEase Kaola (网易考拉海购Dubbok框架优化详解)
- https://www.zhihu.com/question/45413135 — Ưu và nhược điểm của Spring Cloud và Dubbo là gì?
- https://www.cnblogs.com/xishuai/p/dubbo-and-spring-cloud.html — Lựa chọn framework Microservices Java (Dubbo hay Spring Cloud?)
