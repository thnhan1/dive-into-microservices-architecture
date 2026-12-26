Giới thiệu các bước xây dựng Microservices


## 1. Lời mở đầu
Trong bài viết [Hệ sinh thái kỹ thuật Microservices](https://www.cnblogs.com/jiujuan/p/13301055.html), tôi đã liệt kê các công nghệ cần thiết để xây dựng kiến trúc Microservices.

Tuy nhiên, bài viết đó mới chỉ dừng ở mức giới thiệu tổng thể các công nghệ liên quan, chứ chưa giải thích cụ thể từng công việc cần làm khi bắt tay vào xây dựng một Microservice. Bài viết này sẽ làm rõ những vấn đề đó.

## 2. Xây dựng Microservices

### 2.1 Quy trình cơ bản

#### Quy trình cơ bản

Thông thường, khi xây dựng một Microservice đơn giản, chúng ta có 3 thành phần: một client, một server và một Service Registry (trung tâm đăng ký dịch vụ).

1. Viết chương trình phía server; khi khởi động, server sẽ đăng ký dịch vụ mà nó cung cấp lên Service Registry.
2. Viết chương trình phía client; khi khởi động, client sẽ truy vấn Service Registry để tìm dịch vụ mình cần.
3. Sau khi tìm thấy dịch vụ, client sẽ gọi tới dịch vụ do server cung cấp.

Chỉ với 3 bước này là bạn đã dựng xong một Microservice đơn giản.

Trong 3 bước trên, có một khâu quan trọng cần chú ý: định nghĩa dịch vụ.

#### Định nghĩa dịch vụ (Service Definition)

Làm thế nào để định nghĩa một dịch vụ bằng một ngôn ngữ dùng chung cho nhiều ngôn ngữ lập trình và nhiều lập trình viên khác nhau? Đó chính là **IDL** (Interface Definition Language).

Trong Microservices, mô hình request cơ bản nhất là: `Request <-> Response`. Vậy làm sao định nghĩa định dạng dữ liệu của phần request và phần response?

Thực tế, những "người khổng lồ" đã chuẩn bị sẵn công cụ cho chúng ta, đó là [Protocol Buffers](https://developers.google.com/protocol-buffers/docs/overview) và [Thrift](https://thrift.apache.org/docs/). Đây là 2 ngôn ngữ IDL phổ biến nhất hiện nay.

Ở đây chúng ta chọn Protocol Buffers. Đây là một định dạng tuần tự hóa dữ liệu có cấu trúc gọn nhẹ, độc lập với ngôn ngữ lập trình và nền tảng, dễ mở rộng. Hiệu năng và hiệu quả của nó vượt trội hơn hẳn so với JSON hay XML. Tuy nhiên, vì lưu trữ ở dạng nhị phân (binary) nên khả năng đọc trực tiếp của con người sẽ kém hơn.

Ví dụ về định nghĩa một dịch vụ cùng định dạng thông điệp request và response:
```go
// 定义一个服务
service Simple{
    rpc SimpleService (SimpleRequest) returns (SimpleResponse){};
}

// 定义发送请求信息
message SimpleRequest{
    string data = 1;
}

// 定义响应信息
message SimpleResponse{
    int32 code = 1;
    string value = 2;
}
```
Sau đó, dùng lệnh `protoc` để sinh mã nguồn cho ngôn ngữ tương ứng nhằm thực hiện tuần tự hóa dữ liệu.

Tôi thường dùng ngôn ngữ Go nên sẽ sinh mã Go.

#### Giao thức truyền tải dịch vụ (Transport Protocol)

Sau khi đã định nghĩa xong dịch vụ và tuần tự hóa dữ liệu, ta sẽ truyền dữ liệu đi bằng cách nào?

Dùng trực tiếp TCP hay dùng giao thức tầng ứng dụng?
Ở tầng ứng dụng có giao thức HTTP, hoặc bạn cũng có thể tự định nghĩa giao thức riêng. Nếu không có yêu cầu đặc biệt, thông thường người ta sẽ chọn HTTP; hiện nay còn có giao thức HTTP/2. Ví dụ, framework RPC gRPC sử dụng HTTP/2.

### 2.2 Đăng ký / khám phá dịch vụ (Service Registry / Discovery)

Trong 3 bước cơ bản ở trên có một trung tâm đăng ký dịch vụ (Service Registry). Nó có tác dụng gì?

Nếu một công ty phát triển nghiệp vụ theo kiến trúc Microservices thì sẽ có rất nhiều dịch vụ cùng cung cấp API. Làm thế nào để lưu trữ danh sách tất cả các dịch vụ này để client dễ dàng tìm thấy và sử dụng?
1. Giúp client dễ dàng tra cứu dịch vụ.
2. Khi thông tin dịch vụ thay đổi, có thể thông báo ngay cho client.

Service Registry ra đời để đáp ứng nhu cầu đó cho cả client và server.
Server đăng ký dịch vụ vào Service Registry, client đăng ký theo dõi (subscribe) dịch vụ và nhận thông báo khi có thay đổi.

Ngoài ra, client có thể cache danh sách dịch vụ ở local để khi mất kết nối tạm thời với Service Registry thì vẫn có thể tiếp tục gọi dịch vụ.

Các phần mềm Service Registry phổ biến:
1. [etcd](https://github.com/etcd-io/etcd)
2. [consul](https://github.com/hashicorp/consul)
3. [zookeeper](https://zookeeper.apache.org/)

Tôi thường dùng [etcd](https://github.com/etcd-io/etcd), đây cũng là thành phần được Kubernetes (K8s) sử dụng.

### 2.3 Giám sát dịch vụ (Service Monitoring)

Tại sao cần giám sát?
Khi dịch vụ đang chạy gặp sự cố, đội ngũ IT cần biết ngay lập tức để khắc phục, chứ không thể đợi đến khi người dùng không dùng được nữa mới phát hiện. Lúc đó nghiệp vụ của công ty có thể bị thiệt hại, trải nghiệm sản phẩm suy giảm và dẫn đến mất người dùng.
Vì vậy, giám sát dịch vụ là biện pháp bắt buộc: chủ động cảnh báo tới lập trình viên khi có sự cố để họ xử lý kịp thời.

Trên thực tế, giám sát chính là hạ tầng cơ bản của IT. Dù là ứng dụng Monolith trước đây hay kiến trúc Microservices hiện nay, giám sát luôn là mắt xích không thể thiếu.

Công cụ giám sát phổ biến hiện nay là [Prometheus](https://prometheus.io/), một sản phẩm thuộc CNCF.

Tất nhiên vẫn còn nhiều công cụ giám sát khác; bạn có thể tham khảo, so sánh rồi lựa chọn giải pháp phù hợp với doanh nghiệp của mình.

### 2.4 Truy vết chuỗi gọi dịch vụ (Distributed Tracing)

Đã có giám sát dịch vụ ở trên rồi, tại sao vẫn cần thêm Distributed Tracing?

Nếu bạn dùng kiến trúc Monolith, khi xảy ra sự cố, chỉ cần hệ thống giám sát cơ bản là đủ xử lý vì kiến trúc đơn giản và số tầng gọi dịch vụ ít.

Nhưng với kiến trúc Microservices, một dịch vụ có thể gọi tới vài dịch vụ khác, và những dịch vụ đó lại tiếp tục gọi tới các dịch vụ khác nữa. Trong mối quan hệ gọi chuỗi phức tạp như vậy, khi sự cố xảy ra bạn không thể chỉ kiểm tra một microservice mà phải rà soát toàn bộ các dịch vụ nằm trên chuỗi gọi đó.

Đây chính là lúc Distributed Tracing phát huy tác dụng.

Các hệ thống truy vết phân tán hiện nay đều bắt nguồn từ bài báo khoa học [Google Dapper](https://static.googleusercontent.com/media/research.google.com/zh-CN//archive/papers/dapper-2010-1.pdf).

Bạn có thể xem bài báo Dapper tại đây: [Dapper.pdf](https://static.googleusercontent.com/media/research.google.com/zh-CN//archive/papers/dapper-2010-1.pdf)

### 2.5 Quản trị dịch vụ (Service Governance)

Tại sao cần quản trị dịch vụ?

Vì trong quá trình vận hành các API của Microservices sẽ phát sinh hàng loạt vấn đề, chẳng hạn:
1. Giữa bên gọi (caller) và bên được gọi (callee), nếu bên được gọi tạm thời mất kết nối mạng thì xử lý thế nào?
2. Nếu một microservice đột nhiên tăng vọt lượng truy cập, làm ảnh hưởng và kéo chậm các microservice liên quan, phải làm sao?
3. Nếu lượng truy cập tiếp tục tăng khiến microservice A sập, kéo theo các dịch vụ B và C liên quan dần trở nên không khả dụng, xử lý thế nào?
4. Nếu máy chủ của một dịch vụ bị sập, độ trễ cao hoặc ngừng hoạt động thì giải quyết ra sao?
... ...

Để giải quyết những vấn đề này trong quá trình vận hành Microservices, các cơ chế quản trị dịch vụ đã ra đời.

#### Timeout và Retry dịch vụ

**Timeout (Hết thời gian chờ)**:
Nếu trong một khoảng thời gian quy định mà phía bên kia không phản hồi, request được coi là timeout. Khi xác định bị timeout, hệ thống có thể xử lý tiếp như thử lại (retry) hoặc ghi nhận lỗi trực tiếp.

**Retry (Thử lại)**:
Do mạng không ổn định khiến lời gọi thất bại hoặc bị timeout, hệ thống có thể gửi lại request để tăng tỷ lệ gọi thành công.

Thông thường, **Timeout** và **Retry** được kết hợp sử dụng cùng nhau.

#### Giới hạn lưu lượng (Rate Limiting)

Trường hợp 1: Nếu lưu lượng tới một API nào đó tăng đột biến và ảnh hưởng đến các dịch vụ khác, có thể áp dụng giới hạn lưu lượng để kiểm soát tải.

Trường hợp 2: Giới hạn số lần gọi tối đa cho một dịch vụ hoặc request cụ thể, ví dụ `100 request/s`.

#### Ngắt mạch (Circuit Breaking)

Ngắt mạch (Circuit Breaking) nghĩa là tạm thời ngắt lời gọi tới một dịch vụ bị lỗi để các dịch vụ khác không bị ảnh hưởng dây chuyền.

Khi lưu lượng quá lớn, hệ thống gặp ngoại lệ hoặc tải (load) quá cao dẫn đến tạm thời không khả dụng, các lời gọi API sẽ thất bại. Nếu tỷ lệ lỗi vượt quá ngưỡng quy định, cơ chế ngắt mạch sẽ kích hoạt để bảo vệ các API microservice khác.

Nó giống hệt cơ chế của cầu dao điện (circuit breaker) ngoài đời thực: khi dòng điện quá tải, cầu dao sẽ tự ngắt và sau đó có thể khôi phục lại.

#### Giảm cấp dịch vụ (Service Degradation)

Khi lưu lượng truy cập tăng vượt ngưỡng cấu hình, hệ thống có thể tạm thời hạ cấp hoặc ngưng cung cấp các dịch vụ phụ, không cốt lõi để dồn tài nguyên bảo vệ các API cốt lõi không bị ảnh hưởng.

#### Cách ly phụ thuộc (Dependency Isolation)

Tại sao cần cách ly? Cũng nhằm mục đích khi một dịch vụ ngừng hoạt động thì không làm ảnh hưởng tới các dịch vụ khác.

Ví dụ: dịch vụ A gọi dịch vụ B, dịch vụ B gọi dịch vụ C. Nếu lúc này lượng truy cập vào C tăng vọt hoặc máy chủ C sập khiến B bị treo (hang) khi chờ C, tài nguyên trên B sẽ tăng dần cho đến khi B cũng không thể phục vụ được nữa. Để tránh tình trạng này, ta cần cách ly dịch vụ C nhằm ngăn ngừa lỗi dây chuyền (cascading failure).

Cách tiếp cận này có một mô hình thiết kế chuyên biệt: **Cô lập kiểu vách ngăn (Bulkhead Isolation)**.

Trong ngành đóng tàu, người ta dùng các vách ngăn để chia thân tàu thành nhiều khoang độc lập. Nhờ vậy, nếu một khoang bị thủng và tràn nước vào thì chỉ khoang đó bị ảnh hưởng, các khoang khác vẫn an toàn. Mô hình này đã được mượn từ ngành đóng tàu để áp dụng vào kỹ thuật phần mềm.

**Mô hình vách ngăn (Bulkhead Pattern)**:
> Cô lập các tài nguyên then chốt như connection pool, bộ nhớ và CPU cho từng workload hoặc dịch vụ riêng biệt. Cách làm này ngăn không cho một dịch vụ đơn lẻ chiếm dụng toàn bộ tài nguyên và gây sập các dịch vụ khác. Mục tiêu chính là tăng khả năng chống chịu (resilience) của hệ thống bằng cách ngăn chặn lỗi dây chuyền.

#### Fallback

Khái niệm `fallback` dù dịch là chế độ dự phòng, chế độ khẩn cấp hay cơ chế quay lui thì cũng đều chưa thật sự sát nghĩa hoàn toàn.

Khi xảy ra timeout, retry, ngắt mạch hoặc giới hạn lưu lượng ở trên, để nhanh chóng khôi phục dịch vụ hoặc hạn chế ảnh hưởng đến trải nghiệm người dùng, ta có thể cung cấp cơ chế fallback. Các chiến lược fallback phổ biến gồm:

1. **Xử lý tùy chỉnh (Custom Fallback)**:
Trong tình huống này, có thể dùng dữ liệu mặc định, dữ liệu cache cục bộ để tạm thời duy trì hoặc gọi sang dịch vụ dự phòng lấy dữ liệu. Phù hợp với các luồng nghiệp vụ quan trọng ảnh hưởng trực tiếp tới trải nghiệm người dùng, như dịch vụ thông tin cửa hàng/sản phẩm.

2. **fail-silent**:
Trả về giá trị rỗng hoặc giá trị mặc định. Phù hợp với các tính năng có thể giảm cấp, như gợi ý sản phẩm — dữ liệu rỗng cũng không ảnh hưởng nhiều đến trải nghiệm người dùng.

3. **fail-fast (Thất bại nhanh)**:
Ném ngoại lệ (exception) ngay lập tức. Phù hợp với các kịch bản không phụ thuộc cứng vào dữ liệu, như xử lý timeout cho dịch vụ không cốt lõi.

4. **failsafe (An toàn khi lỗi)**:
Khi gặp ngoại lệ thì bỏ qua trực tiếp. Thường dùng cho các thao tác ghi log.

5. **failback (Tự động phục hồi khi lỗi)**:
Ghi lại request bị lỗi ở background và định kỳ gửi lại. Thường dùng cho các tác vụ như gửi thông báo (notification).

6. **failover (Tự động chuyển đổi dự phòng)**:
Khi gặp lỗi, tự động thử gọi sang máy chủ khác.

### 2.6 API Gateway

Tại sao cần Gateway và Gateway có những vai trò gì?

Microservices Gateway đóng vai trò là điểm vào (entry point) duy nhất cho toàn bộ các API request của hệ thống. Nó giúp tách biệt các dịch vụ API ở backend, tổng hợp API và xử lý tập trung các yêu cầu từ người dùng.

Các chức năng mà Gateway thường đảm nhiệm (bên cạnh rate limiting, circuit breaking, monitoring...) còn bao gồm:
1. Cơ chế danh sách đen/trắng (Blacklist/Whitelist)
2. Xác thực / đăng nhập tập trung (Unified Authentication)
3. Xử lý vấn đề CORS (Cross-Origin)
4. Chặn và ghi log (Log Interception)
5. Kiểm soát phân quyền (Access Control)
6. Các chức năng quản trị dịch vụ: rate limiting, circuit breaking, v.v.
7. Cân bằng tải (Load Balancing)
8. Phát hành từng phần / canary (Gray Release)

Các phần mềm Gateway phổ biến:
- [kong](https://github.com/Kong/kong)
- [apisix](https://github.com/apache/incubator-apisix)
- [nginx+lua](https://github.com/nginx/nginx)

Ba giải pháp trên đều được xây dựng dựa trên nền tảng Nginx + Lua.

Ngoài ra còn có [traefik](https://docs.traefik.io/), Spring Cloud Gateway, v.v.


### 2.7 Framework Microservices

Một thành phần quan trọng khác là framework dùng để viết Microservices.
Hiện nay, hai ngôn ngữ phổ biến nhất để xây dựng Microservices là Go và Java.

Các framework Microservices cho Go:
- [go-kit](https://github.com/go-kit/kit)
- [go-chassis](https://github.com/go-chassis/go-chassis)
- [go-zero](https://github.com/tal-tech/go-zero)

Các framework Microservices cho Java:
- [dubbo](https://github.com/apache/dubbo)
- [Spring Cloud](https://github.com/spring-cloud)

### 2.8 Trung tâm cấu hình (Config Center)
Cuối cùng, khi số lượng microservice tăng lên, số lượng file cấu hình cũng phình theo (cấu hình database, cấu hình server, quy tắc phân phối, v.v.). Lúc này bạn sẽ cần thiết lập một trung tâm cấu hình (Config Center).

Các Config Center phổ biến:
- [Apollo](https://github.com/ctripcorp/apollo)
- [Nacos](https://github.com/alibaba/Nacos)


## 3. Tài liệu tham khảo
- [服务容错模式](https://tech.meituan.com/2016/11/11/service-fault-tolerant-pattern.html)
- [复原模式 (Resiliency Patterns)](https://docs.microsoft.com/zh-cn/azure/architecture/patterns/category/resiliency)
- [azure microservices](https://docs.microsoft.com/zh-cn/azure/architecture/microservices/)
- [azure gateway](https://docs.microsoft.com/zh-cn/azure/architecture/microservices/design/gateway)

Loạt bài viết học tập về kiến trúc Microservices:
- [微服务架构学习与思考(01)：什么是微服务？微服务的优势和劣势](https://www.cnblogs.com/jiujuan/p/13280473.html)
- [微服务架构学习与思考(02)：微服务实施的前提条件？有哪些问题需要思考？](https://www.cnblogs.com/jiujuan/p/13284412.html)
- [微服务架构学习与思考(03)：微服务总体架构图解](https://www.cnblogs.com/jiujuan/p/13295147.html)
- [微服务架构学习与思考(04)：微服务技术体系](https://www.cnblogs.com/jiujuan/p/13301055.html)
- [微服务架构学习与思考(05)：微服务架构适用场景分析](https://www.cnblogs.com/jiujuan/p/13762969.html)
- [微服务架构学习与思考(06)：如何构建微服务？](https://www.cnblogs.com/jiujuan/p/14070123.html)
- [微服务架构学习与思考(07)：企业团队组织架构如何变革？](https://www.cnblogs.com/jiujuan/p/14321594.html)
