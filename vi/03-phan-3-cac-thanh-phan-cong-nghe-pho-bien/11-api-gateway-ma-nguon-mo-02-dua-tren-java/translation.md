Học và suy ngẫm về kiến trúc Microservices (11): API Gateway mã nguồn mở 02 - Giới thiệu chi tiết các API Gateway dựa trên Java


## Một. Gateway Zuul

[Zuul](https://github.com/Netflix/zuul) là gateway mã nguồn mở phát triển bằng ngôn ngữ Java do Netflix tạo ra, là một trong các thành phần của Spring Cloud. Zuul có 2 phiên bản lớn:

- Zuul 1: [zuul1 wiki](https://github.com/Netflix/zuul/wiki/Getting-Started)

- Zuul 2: [zuul2 wiki](https://github.com/Netflix/zuul/wiki/Getting-Started-2.0)

### 1.1 Kiến trúc Zuul 1

Zuul 1 được xây dựng dựa trên Servlet, áp dụng mô hình chặn (blocking) và đa luồng (multi-threading): mỗi luồng xử lý một kết nối. Thao tác I/O được thực hiện bằng cách chọn một worker thread từ thread pool để chạy I/O, và request thread sẽ bị chặn (block) cho đến khi worker thread hoàn thành. Khi hoàn tất, worker thread thông báo lại cho request thread. Như hình dưới:

![image-20221020180421586](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190152800-221395324.png)

(netflix blog: https://netflixtechblog.com/zuul-2-the-netflix-journey-to-asynchronous-non-blocking-systems-45947377fb5c)

Với mô hình xử lý luồng này, khi API backend bị tăng độ trễ hoặc phát sinh lỗi dẫn đến thử lại (retry), số lượng luồng cũng tăng theo. Điều này gây quá tải cho máy chủ; để khắc phục, người ta phải xây dựng cơ chế giới hạn/bảo vệ (như Hystrix) nhằm giữ ổn định cho hệ thống.

Trong Zuul 1, các chức năng của gateway được triển khai thông qua **Filter** trong chu kỳ yêu cầu (request cycle), như hình dưới:

![image-20221020192446102](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190153167-912748975.png)

​         (from: https://github.com/Netflix/zuul/wiki/How-it-Works)

### 1.2 Kiến trúc Zuul 2

Zuul 2 tái cấu trúc mạnh mẽ từ Zuul 1, chuyển sang mô hình xử lý bất đồng bộ (asynchronous) và hướng sự kiện (event-driven). Vòng đời của request và response được xử lý thông qua sự kiện và callback. Không còn dùng một luồng cho mỗi request như Zuul 1 nên không tốn chi phí duy trì số lượng luồng lớn — chỉ cần một file descriptor và một listener. Hơn nữa, khi xảy ra độ trễ backend hay "bão thử lại" (retry storm), thay vì tạo thêm thread mới, Zuul 2 chỉ đưa sự kiện vào hàng đợi (queue), chi phí thấp hơn nhiều so với đa luồng.

![image-20221020191710767](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190153196-1406260698.png)

(netflix blog: https://netflixtechblog.com/zuul-2-the-netflix-journey-to-asynchronous-non-blocking-systems-45947377fb5c)

> Về mô hình lập trình I/O mạng hiệu năng cao, bạn có thể xem bài viết trước của tôi [tại đây](https://www.cnblogs.com/jiujuan/p/16586900.html).

Rất nhiều chức năng trong Zuul 2 đều được triển khai qua **Filter** trong chu kỳ yêu cầu (request cycle):

![image-20221020192540998](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190152959-287651388.png)

​     (from: https://github.com/Netflix/zuul/wiki/How-It-Works-2.0)

Filter:

> Filter (bộ lọc) là hạt nhân xử lý logic nghiệp vụ của Zuul 2, có thể chạy ở các giai đoạn khác nhau của chu kỳ request-response. Gồm 3 loại Filter:
>
> 1. **Inbound Filters**: Bộ lọc đầu vào, chạy trước khi yêu cầu được chuyển đến dịch vụ gốc (origin); có thể dùng để xác thực danh tính, định tuyến và chỉnh sửa/trang trí yêu cầu.
> 2. **Endpoint Filters**: Bộ lọc điểm cuối, có thể dùng để trả về phản hồi tĩnh; nếu không, `ProxyEndpoint` tích hợp sẵn sẽ định tuyến yêu cầu tới dịch vụ gốc.
> 3. **Outbound Filters**: Bộ lọc đầu ra, chạy sau khi yêu cầu được xử lý xong; dùng để đo đạc (metrics), chỉnh sửa phản hồi hoặc thêm custom header.

Xem thêm cách sử dụng Zuul 2 Filter tại [Filter wiki](https://github.com/Netflix/zuul/wiki/Filters).

> **Lưu ý**: Trong Zuul 2, Filter được viết bằng ngôn ngữ **Groovy**, có thể cập nhật động (dynamic reload) mà không cần khởi động lại máy chủ.

### 1.3 Đặc tính của Zuul 2

- Core Features
  - [Service Discovery](https://github.com/Netflix/zuul/wiki/Core-Features#service-discovery)
  - [Load Balancing](https://github.com/Netflix/zuul/wiki/Core-Features#load-balancing)
  - [Connection Pooling](https://github.com/Netflix/zuul/wiki/Core-Features#connection-pooling)
  - [Status Categories](https://github.com/Netflix/zuul/wiki/Core-Features#status-categories)
  - [Retries](https://github.com/Netflix/zuul/wiki/Core-Features#retries)
  - [Request Passport](https://github.com/Netflix/zuul/wiki/Core-Features#request-passport)
  - [Request Attempts](https://github.com/Netflix/zuul/wiki/Core-Features#request-attempts)
  - [Origin Concurrency Protection](https://github.com/Netflix/zuul/wiki/Core-Features#origin-concurrency-protection)
  - [HTTP/2](https://github.com/Netflix/zuul/wiki/Core-Features#http2)
  - [Mutual TLS](https://github.com/Netflix/zuul/wiki/Core-Features#mutual-tls)
  - [Proxy Protocol](https://github.com/Netflix/zuul/wiki/Core-Features#proxy-protocol)
  - [GZip](https://github.com/Netflix/zuul/wiki/Core-Features#gzip)
- [Push Messaging](https://github.com/Netflix/zuul/wiki/Push-Messaging)

## Hai. Spring Cloud Gateway

### 2.1 Giới thiệu

[Spring Cloud Gateway 3.1.x](https://spring.io/projects/spring-cloud-gateway) hướng tới việc cung cấp một cách đơn giản và hiệu quả để định tuyến tới các API, đồng thời cung cấp các chức năng xuyên suốt (cross-cutting concerns) như bảo mật, giám sát và tính chống chịu (resilience).

Nó được xây dựng trên hệ sinh thái Spring, gồm Spring 5, Spring Boot 2 và Project Reactor (Spring WebFlux).

Framework Spring WebFlux sử dụng Netty — một framework giao tiếp hiệu năng cao theo mô hình Reactor — ở tầng dưới.

> Trang chủ: [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)
>
> GitHub: [spring-cloud-gateway 3.1.x](https://github.com/spring-cloud/spring-cloud-gateway/tree/3.1.x)
>
> Spring Cloud Gateway được tạo ra để thay thế gateway Zuul vì tiến độ phát triển của Zuul 2 bị chậm trễ.

### 2.2 Đặc tính của Spring Cloud Gateway

Features:

1. Xây dựng trên Spring Framework 5, Project Reactor và Spring Boot 2.0
2. Có thể khớp định tuyến (route matching) theo bất kỳ thuộc tính nào của request
3. `Predicates` và `Filters` gắn với từng route cụ thể, dễ viết và mở rộng
4. Tích hợp sẵn Circuit Breaker (bộ ngắt mạch)
5. Tích hợp sẵn `Spring Cloud DiscoveryClient`
6. Dễ dàng tự viết `Predicates` và `Filters`
7. Cung cấp các tính năng nâng cao của gateway: định tuyến động (dynamic routing), giới hạn lưu lượng (rate limiting), viết lại đường dẫn (route rewriting)

Spring Cloud Gateway phối hợp cùng Eureka, Ribbon, Hystrix, v.v. để triển khai định tuyến chuyển tiếp, cân bằng tải, xác thực, ngắt mạch, viết lại route và giám sát log.



Các khái niệm quan trọng trong Spring Cloud Gateway:

(1) **Filter (Bộ lọc)**

Dùng để chặn (intercept) và chỉnh sửa yêu cầu (request), cũng như xử lý phản hồi (response) trả về.

(2) **Route (Định tuyến)**

Khối cấu hình cơ bản của gateway. Một Route gồm một ID, một URI đích, một tập hợp `Predicate` và một tập hợp `Filter`. Nếu các `Predicate` đánh giá đúng (true), route sẽ khớp và yêu cầu được gửi tới URI đích.

(3) **Predicate (Điều kiện khớp / Khẳng định)**

Điều kiện phán đoán để định tuyến chuyển tiếp; có thể dùng để khớp bất kỳ nội dung nào từ HTTP request như phương thức (method), header, đường dẫn (path), tham số (parameter), v.v. Nếu khớp thành công, yêu cầu sẽ được chuyển tới dịch vụ tương ứng.



`Predicate` là điều kiện khớp route; sau khi khớp xong, `Filter` sẽ thực hiện xử lý tinh chỉnh request và response. Kết hợp hai công cụ này với URI đích ta có một Route hoàn chỉnh để xử lý lưu lượng.

### 2.3 Quy trình xử lý của Gateway

Sơ đồ quy trình:

![image-20221020205002616](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190153252-1495532452.png)

1. Client gửi yêu cầu đến Spring Cloud Gateway.
2. Spring Cloud Gateway dùng `Gateway Handler Mapping` để tìm route khớp với yêu cầu, rồi gửi tới `Gateway Web Handler`.
3. `Gateway Web Handler` chuyển yêu cầu đi qua chuỗi bộ lọc (`Filter Chain`) đã chỉ định, sau đó gửi đến dịch vụ nghiệp vụ thực tế để thực thi và nhận kết quả trả về.
4. Sau khi logic nghiệp vụ chạy xong, kết quả lại đi ngược qua `Filter Chain` để xử lý bổ sung trước khi trả về client.

> Ghi chú: Đường nét đứt chia đôi các Filter trong sơ đồ biểu thị bộ lọc có thể chạy trước khi thực thi logic nghiệp vụ (pre-filter) hoặc sau khi hoàn tất (post-filter).
>
> Trước khi yêu cầu chuyển tiếp đến dịch vụ đích (Proxied Service), phần bên trái đường nét đứt có thể xử lý như kiểm tra quyền, kiểm tra tham số, giám sát lưu lượng, chuyển đổi giao thức, v.v.
>
> Sau khi backend xử lý xong nghiệp vụ, phần bên phải đường nét đứt có thể chỉnh sửa response header, xuất log, giám sát lưu lượng, v.v.

## Ba. Apache ShenYu (Thần Vũ)

### 3.1 Giới thiệu

Apache ShenYu là một API Gateway phản ứng (reactive), hiệu năng cao và dễ mở rộng, được phát triển bằng lập trình reactive trên Java.

> Trang chủ: [ShenYu](https://shenyu.apache.org/)
>
> Tài liệu: [ShenYu Doc](https://shenyu.apache.org/document)

### 3.2 Kiến trúc

Phiên bản ShenYu: `2.5.0`

#### Sơ đồ quy trình kiến trúc tổng thể

![image-20221021165518311](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190153273-1907575462.png)

(Nguồn: https://github.com/apache/shenyu)

- ShenYu Cluster
- ShenYu Admin — quản trị ShenYu gateway
- Plugin

Lưu lượng đi vào → ShenYu Cluster → Khớp điều kiện Predicate → Filter → Plugins

#### Một số khái niệm trong ShenYu

Plugin, Selector (bộ chọn) và Rule (quy tắc) — tất cả các yếu tố này đều có thể cấu hình và quản lý trên giao diện ShenYu Admin UI.

- **Plugin**: Apache ShenYu dùng tư tưởng thiết kế hướng plugin, hỗ trợ hot-plug (cắm nóng) và dễ mở rộng. Tích hợp sẵn nhiều plugin như RPC proxy, ngắt mạch và giới hạn lưu lượng, xác thực quyền, giám sát, v.v.
- **Selector (Bộ chọn)**: Mỗi plugin có thể thiết lập nhiều selector để sàng lọc sơ bộ lưu lượng.
- **Rule (Quy tắc)**: Mỗi selector có thể thiết lập nhiều rule để kiểm soát lưu lượng ở mức độ chi tiết hơn (fine-grained).

> Quy tắc thực thi của Plugin, Selector và Rule:
>
> Khi lưu lượng đi vào gateway Apache ShenYu, trước tiên nó kiểm tra xem có plugin tương ứng không và plugin đó có đang bật không;
>
> Tiếp theo kiểm tra xem lưu lượng có khớp với Selector của plugin đó không;
>
> Sau đó kiểm tra xem lưu lượng có khớp với Rule của Selector đó không.
>
> Nếu yêu cầu thỏa mãn điều kiện khớp thì plugin mới được thực thi; nếu không, plugin bị bỏ qua và chuyển sang xử lý plugin tiếp theo.

Sơ đồ UML cơ sở dữ liệu thể hiện mối quan hệ giữa chúng:

![image-20221021171444956](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190152956-233201849.png)

​               (Nguồn: https://shenyu.apache.org/zh/docs/design/database-design)

Lưu ý: một plugin có thể ứng với nhiều selector, một selector ứng với nhiều rule, và một rule ứng với nhiều điều kiện khớp.

### 3.3 Quản trị nền ShenYu Admin

Apache ShenYu Admin là hệ thống quản trị của gateway, cho phép trực quan hóa việc quản lý toàn bộ plugin, selector và rule, thiết lập người dùng, vai trò (role) và kiểm soát tài nguyên.

Mọi thay đổi này sẽ được đồng bộ dữ liệu thẳng vào bộ nhớ JVM của gateway.

Tài liệu sử dụng Admin: https://shenyu.apache.org/zh/docs/user-guide/admin-usage/data-permission

Giao diện quản trị:

![image-20221021184017058](https://img2022.cnblogs.com/blog/650581/202210/650581-20221021190153173-945098927.png)

### 3.3 Plugin

#### Plugin tích hợp sẵn

ShenYu tích hợp sẵn rất nhiều plugin và có thể cấu hình trực tiếp trên giao diện ShenYu Admin.

Ví dụ thiết lập plugin Hystrix để ngắt mạch bảo vệ dịch vụ: xem chi tiết các bước tại [tài liệu Hystrix plugin](https://shenyu.apache.org/zh/docs/plugin-center/fault-tolerance/hystrix-plugin).

Tài liệu các plugin tích hợp sẵn: https://shenyu.apache.org/zh/docs/plugin-center/http-process/contextpath-plugin.

#### Plugin tùy chỉnh

Tài liệu: https://shenyu.apache.org/zh/docs/developer/custom-plugin

### 3.4 Chức năng mở rộng

#### Mở rộng SPI

Ví dụ tùy biến chiến lược cân bằng tải bằng cách mở rộng `org.apache.shenyu.loadbalancer.spi.LoadBalancer`.

Tài liệu chi tiết: https://shenyu.apache.org/zh/docs/developer/spi/custom-load-balance

#### Mở rộng Plugin

Chính là tính năng plugin tùy chỉnh đã nhắc ở phần trên.

[Tài liệu plugin tùy chỉnh](https://shenyu.apache.org/zh/docs/developer/custom-plugin)

#### Filter tùy chỉnh

Dưới đây là một ví dụ mở rộng `org.springframework.web.server.WebFilter`. Xem tại -> [mở rộng Filter](https://shenyu.apache.org/zh/docs/developer/custom-filter)

### 3.5 Triển khai cụm (Cluster)

Cách thứ nhất:

Tận dụng khả năng cân bằng tải của Nginx để triển khai cụm, xem tài liệu -> [Cluster](https://shenyu.apache.org/zh/docs/deployment/deployment-cluster).



Cách thứ hai:

Dùng mô-đun Apache `shenyu-nginx`: https://github.com/apache/shenyu-nginx — theo README trên GitHub, mô-đun này vẫn đang ở giai đoạn thử nghiệm (tính đến 21/10/2022).

## Bốn. Tài liệu tham khảo

- https://github.com/Netflix/zuul/wiki/Getting-Started zuul1 wiki
- https://github.com/Netflix/zuul/wiki/Getting-Started-2.0 zuul2 wiki
- https://netflixtechblog.com/zuul-2-the-netflix-journey-to-asynchronous-non-blocking-systems-45947377fb5c
- https://github.com/Netflix/zuul/wiki/Filters tài liệu Filter của Zuul 2
- https://spring.io/projects/spring-cloud-gateway
- https://shenyu.apache.org/ Trang chủ ShenYu
- https://shenyu.apache.org/zh/docs/plugin-center/http-process/contextpath-plugin Tài liệu plugin ShenYu
- https://shenyu.apache.org/zh/docs/developer/custom-filter Mở rộng Filter trong ShenYu
- https://shenyu.apache.org/zh/docs/deployment/deployment-cluster Cụm ShenYu
