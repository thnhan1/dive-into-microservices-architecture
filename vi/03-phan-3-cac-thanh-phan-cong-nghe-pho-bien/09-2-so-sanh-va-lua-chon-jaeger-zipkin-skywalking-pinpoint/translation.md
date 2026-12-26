
Trong kiến trúc Microservices, một yêu cầu có thể liên quan đến nhiều lần gọi dịch vụ; log và hệ thống giám sát truyền thống khó có thể cung cấp góc nhìn toàn diện về chuỗi gọi. Hệ thống truy vết phân tán (Distributed Tracing) ra đời để giải quyết vấn đề này: bằng cách theo dõi toàn bộ vòng đời của một yêu cầu và tạo ra sơ đồ chuỗi gọi đầy đủ, nó nâng cao đáng kể hiệu quả điều tra và xử lý sự cố.

## 1. Jaeger

**Đặc tính:**

Jaeger là dự án ươm tạo của CNCF (Cloud Native Computing Foundation), lấy cảm hứng từ Google Dapper và OpenZipkin. Nó cung cấp một giải pháp Distributed Tracing hoàn chỉnh, bao gồm thu thập dữ liệu, lưu trữ, truy vấn và trực quan hóa. Jaeger sử dụng OpenTracing API để thu thập dữ liệu, hỗ trợ nhiều ngôn ngữ lập trình, trong đó Java là một trong những ngôn ngữ được hỗ trợ trọng tâm. Các thành phần cốt lõi gồm Agent, Collector, Query, UI và Client Libraries.

**Kịch bản áp dụng (Applicable Scenarios):**

- Ứng dụng Cloud-native và môi trường container hóa (Kubernetes).
- Các dự án cần tương thích với chuẩn OpenTracing.
- Đội ngũ có yêu cầu cao về khả năng trực quan hóa dữ liệu và truy vấn.
- Hệ thống phân tán quy mô lớn cần hỗ trợ Microservices đa ngôn ngữ.

**Sơ đồ kiến trúc (Architecture)**

![image](https://github.com/user-attachments/assets/7086a813-d50d-44fc-a124-7c75fe445db4)

(from: https://www.jaegertracing.io/docs/2.7/architecture/)


**Chi phí hiệu năng (Performance Overhead):**

- Phía thu thập dữ liệu (Agent/Client): Thường tích hợp qua bytecode enhancement (Java Agent) hoặc SDK, gây ảnh hưởng nhẹ đến hiệu năng ứng dụng, chủ yếu ở khâu truyền ngữ cảnh trace (trace context propagation) và tạo span.
- Collector: Áp lực ghi dữ liệu chủ yếu phụ thuộc vào lưu lượng trace thu thập được và hiệu năng ghi của hệ thống lưu trữ backend (Cassandra/Elasticsearch).
- Lưu trữ: Tiêu thụ I/O và CPU của Cassandra hoặc Elasticsearch. Ngoài ra hỗ trợ lưu trữ ClickHouse tương thích qua remote storage API.

**Lưu trữ backend (Storage Backends):**

(Jaeger 2.7)

Giới thiệu về lưu trữ backend:

Jaeger cần một backend lưu trữ bền vững (persistent storage). Cassandra, Elasticsearch và OpenSearch là các backend lưu trữ phân tán được hỗ trợ chính.

Đối với triển khai production quy mô lớn, đội ngũ Jaeger khuyến nghị sử dụng backend OpenSearch thay vì Cassandra.

Giới thiệu các hình thức lưu trữ khác:

- Lưu trữ từ xa (Remote Storage):

Jaeger hỗ trợ Remote Storage API v2 dựa trên gRPC, cho phép mở rộng hệ sinh thái Jaeger bằng các backend lưu trữ tùy chỉnh không được dự án hỗ trợ trực tiếp. Các backend này có thể được triển khai như một máy chủ gRPC từ xa.

Để sử dụng remote storage làm backend cho Jaeger, hãy chọn `grpc` làm loại lưu trữ và chỉ định địa chỉ máy chủ gRPC từ xa. Xem thêm tại [jaeger/internal/storage/v2/grpc](https://github.com/jaegertracing/jaeger/tree/v2.7.0/internal/storage/v2/grpc).

Một ví dụ remote storage backend phổ biến là [PostgreSQL do robbert229 cung cấp](https://github.com/robbert229/jaeger-postgresql).

- Lưu trữ dạng nén/lưu trữ dài hạn (Archive Storage):

Jaeger hỗ trợ hai loại lưu trữ trace: lưu trữ chính (primary storage) và lưu trữ dài hạn (archive storage).

Lưu trữ chính dùng để chứa toàn bộ dữ liệu trace được nạp vào, do đó cần một backend có khả năng mở rộng cao và thường đi kèm TTL ngắn (ví dụ 2 tuần) để tiết kiệm chi phí lưu trữ.
Tuy nhiên, đôi khi việc giữ lại một số dữ liệu trace lâu hơn sẽ rất hữu ích, chẳng hạn khi gắn với một sự cố hoặc nhiệm vụ cải thiện hiệu năng trong tương lai. Archive storage phục vụ mục đích này: có thể cấu hình thời gian lưu giữ dài hơn (thậm chí vô thời hạn), vì trace không tự động được lưu vào archive storage mà phải do người dùng chủ động kích hoạt từ giao diện Jaeger UI. Trong Jaeger v2, bạn có thể kết hợp linh hoạt các backend khác nhau cho vai trò primary storage và archive storage.


**Ưu điểm (Pros):**

- **Hỗ trợ gốc OpenTracing:** Tuân thủ chuẩn OpenTracing, khả năng tương thích đa nền tảng và đa ngôn ngữ tốt.
- **Thân thiện với Cloud-native:** Tích hợp sâu với Kubernetes, dễ triển khai và quản lý.
- **Tính năng phong phú:** Cung cấp giao diện UI mạnh mẽ, hỗ trợ sơ đồ phụ thuộc dịch vụ (service dependency graph), flame graph, bộ lọc trace, v.v.
- **Backend lưu trữ có thể hoán đổi (Pluggable):** Hỗ trợ Cassandra và Elasticsearch, người dùng tùy chọn theo nhu cầu.
- **Cộng đồng năng động:** Là dự án thuộc CNCF nên có sự hỗ trợ cộng đồng tích cực và phát triển liên tục.

**Nhược điểm (Cons):**

- **Triển khai và bảo trì phức tạp:** So với các giải pháp gọn nhẹ, Jaeger có nhiều thành phần hơn nên chi phí triển khai và vận hành (Ops) tương đối cao.
- **Tiêu tốn tài nguyên:** Đặc biệt trong các triển khai quy mô lớn, Collector và backend lưu trữ có thể cần nhiều tài nguyên.

**Lưu trữ dữ liệu:** Bản thân backend lưu trữ của Jaeger (Cassandra hoặc Elasticsearch) đảm bảo tính nhất quán cuối cùng (Eventual Consistency).

- **Cassandra:** Là hệ thống AP (Availability + Partition Tolerance), đánh đổi tính nhất quán để đổi lấy tính sẵn sàng cao và khả năng chịu phân vùng mạng. Dữ liệu được sao chép bất đồng bộ trong cụm và cuối cùng sẽ đạt trạng thái nhất quán.
- **Elasticsearch:** Thường được xem là hệ thống CP (Consistency + Partition Tolerance), nhưng cũng có một số đặc tính AP. Với dữ liệu truy vết, hệ thống thường ưu tiên tính sẵn sàng hơn vì sự thiếu nhất quán tạm thời ở dữ liệu lịch sử ít gây ảnh hưởng. Bản thân Jaeger không xử lý trực tiếp dữ liệu giao dịch; việc ghi trace mang tính "best-effort" (cố gắng hết sức), chấp nhận mất mát một lượng nhỏ dữ liệu, do đó thiết kế nghiêng về mô hình AP.

**Hỗ trợ Cluster (Cluster Support):** Có. Dịch vụ Collector và Query của Jaeger đều không lưu trạng thái (stateless), có thể mở rộng ngang (horizontal scaling) và triển khai dạng cụm. Backend lưu trữ của nó (Cassandra hoặc Elasticsearch) vốn là cơ sở dữ liệu phân tán, hỗ trợ sẵn triển khai dạng cụm.

## 2. Zipkin

**Chức năng và đặc tính:**

Zipkin là hệ thống Distributed Tracing mã nguồn mở, cung cấp chức năng thu thập, truy vấn và trực quan hóa dữ liệu truy vết.

- **Truy vết phân tán (Distributed Tracing):** Thu thập dữ liệu thời gian từ các dịch vụ để theo dõi yêu cầu xuyên qua nhiều ứng dụng, hiển thị thời gian xử lý của từng thành phần trong hệ thống phân tán.
- **Phân tích độ trễ (Latency Analysis):** Xác định vấn đề hiệu năng thông qua thời lượng (duration) của từng Span trong trace, giúp phát hiện điểm nghẽn (bottleneck).
- **Sơ đồ phụ thuộc (Dependency Diagram):** Tự động sinh sơ đồ phụ thuộc giữa các dịch vụ, trực quan hóa cách các dịch vụ tương tác với nhau.
- **Phát hiện lỗi (Error Detection):** Bắt và hiển thị các lỗi, ngoại lệ gắn liền với Span, hỗ trợ khắc phục sự cố.
- **API truy vấn và UI (Query API and UI):** Cung cấp giao diện Web để tìm kiếm, lọc và trực quan hóa trace, cùng API phục vụ truy cập bằng chương trình.
- **Lấy mẫu (Sampling):** Hỗ trợ nhiều chiến lược lấy mẫu để kiểm soát lượng dữ liệu thu thập.
- **Cấy mã đo đạc (Instrumentation):** Cung cấp thư viện cho nhiều ngôn ngữ (Java, Scala, Go, Node.js, Ruby, Python, PHP, v.v.), phần lớn do cộng đồng đóng góp.
- **Truyền ngữ cảnh B3 (B3 Propagation):** Phổ biến định dạng header HTTP B3, hiện được áp dụng rộng rãi trong cộng đồng tracing.

**Kịch bản áp dụng (Applicable Scenarios):**

- Hỗ trợ instrumentation cho nhiều ngôn ngữ, là lựa chọn tốt cho môi trường Microservices đa ngôn ngữ.
- Đội ngũ cần dựng nhanh hệ thống Distributed Tracing; hỗ trợ triển khai nhanh bằng Docker hoặc từ mã nguồn Java.
- Các dự án sẵn có trong hệ sinh thái Spring Cloud Sleuth (Sleuth hỗ trợ gốc Zipkin).
- Dự án Microservices quy mô nhỏ và vừa, yêu cầu tính năng tương đối đơn giản, chú trọng sự gọn nhẹ và dễ dùng.
- Mô hình dữ liệu đơn giản và chuẩn B3 trưởng thành giúp dễ tích hợp với các hệ thống cũ hoặc cơ chế instrumentation tùy chỉnh.

**Sơ đồ kiến trúc (Architecture)**

Zipkin gồm 4 thành phần:

- collector
- storage
- search
- web UI


Sơ đồ luồng truyền dữ liệu:

![image](https://github.com/user-attachments/assets/50b5dfba-a849-4375-98a5-c08dda2954f1)

Các Tracer nằm trong ứng dụng của bạn, ghi lại thời gian và metadata của các thao tác diễn ra.

Ví dụ: một web server có cấu hình tracer sẽ ghi lại thời điểm nhận yêu cầu và gửi phản hồi. Dữ liệu truy vết thu thập được gọi là **Span**.

Để đảm bảo an toàn cho dữ liệu truy vết và giảm thiểu chi phí hiệu năng, dữ liệu truyền trong cùng một kênh chỉ mang theo các ID nhằm thông báo cho bên nhận biết dữ liệu đang được truy vết.
Ví dụ: khi truy vết một thao tác HTTP, hệ thống chỉ thêm ID truyền ngữ cảnh vào phần HTTP headers thay vì gửi kèm các thông tin chi tiết như tên thao tác.


Dưới đây là sơ đồ tuần tự (sequence diagram) minh họa việc truy vết HTTP khi mã người dùng gọi tài nguyên `/foo`. Dữ liệu kết quả của một span đơn lẻ được gửi bất đồng bộ đến Zipkin sau khi mã người dùng nhận được phản hồi HTTP.

```java
┌─────────────┐ ┌───────────────────────┐  ┌─────────────┐  ┌──────────────────┐
│ User Code   │ │ Trace Instrumentation │  │ Http Client │  │ Zipkin Collector │
└─────────────┘ └───────────────────────┘  └─────────────┘  └──────────────────┘
       │                 │                         │                  │
           ┌─────────┐
       │ ──┤GET /foo ├─▶ │ ────┐                   │                 │
           └─────────┘         │ record tags
       │                 │ ◀───┘                   │                 │
                           ────┐
       │                 │     │ add trace headers │                  │
                           ◀───┘
       │                 │ ────┐                   │                  │
                               │ record timestamp
       │                 │ ◀───┘                   │                  │
                             ┌─────────────────┐
       │                 │ ──┤GET /foo         ├─▶ │                 │
                             │X-B3-TraceId: aa │     ────┐
       │                 │   │X-B3-SpanId: 6b  │   │     │           │
                             └─────────────────┘         │ invoke
       │                 │                         │     │ request   │
                                                         │
       │                 │                         │     │           │
                                 ┌────────┐          ◀───┘
       │                 │ ◀─────┤200 OK  ├─────── │                 │
                           ────┐ └────────┘
       │                 │     │ record duration   │                 │
            ┌────────┐     ◀───┘
       │ ◀──┤200 OK  ├── │                         │                 │
            └────────┘       ┌────────────────────────────────┐
       │                 │ ──┤ asynchronously report span     ├────▶ │
                             │                                │
                             │{                               │
                             │  "traceId": "aa",              │
                             │  "id": "6b",                   │
                             │  "name": "get",                │
                             │  "timestamp": 1483945573944000,│
                             │  "duration": 386000,           │
                             │  "annotations": [              │
                             │--snip--                        │
                             └────────────────────────────────┘

```

Danh sách thư viện instrumentation: https://zipkin.io/pages/tracers_instrumentation.
Ví dụ, thư viện cho Java là [Brave](https://github.com/openzipkin/brave) — một thư viện instrumentation dùng để bắt và báo cáo thông tin độ trễ thao tác phân tán đến Zipkin. Brave thường chặn các yêu cầu production để thu thập dữ liệu thời gian, liên kết và truyền ngữ cảnh truy vết. Mặc dù thông thường dữ liệu trace được gửi đến máy chủ Zipkin, plugin của bên thứ ba cũng có thể chuyển dữ liệu đến các dịch vụ khác như Amazon X-Ray.

Cách sử dụng Brave:
Đa số người dùng không gọi Brave trực tiếp mà dùng các thư viện hoặc framework tích hợp sẵn Brave thay cho họ: https://github.com/openzipkin/brave/tree/master/brave.

Mô-đun này bao gồm chức năng tạo và liên kết các tracer biểu diễn độ trễ công việc phân tán, cũng như thư viện truyền ngữ cảnh trace qua ranh giới mạng, ví dụ thông qua HTTP header.

Một cấu hình mẫu gửi dữ liệu trace (Spans) qua HTTP tới Zipkin (thay vì Kafka):

```java
// Configure a reporter, which controls how often spans are sent
//   (this dependency is io.zipkin.reporter2:zipkin-sender-okhttp3)
sender = OkHttpSender.create("http://127.0.0.1:9411/api/v2/spans");
//   (this dependency is io.zipkin.reporter2:zipkin-reporter-brave)
zipkinSpanHandler = AsyncZipkinSpanHandler.create(sender);

// Create a tracing component with the service name you want to see in Zipkin.
tracing = Tracing.newBuilder()
                 .localServiceName("my-service")
                 .addSpanHandler(zipkinSpanHandler)
                 .build();

// Tracing exposes objects you might need, most importantly the tracer
tracer = tracing.tracer();

// Failing to close resources can result in dropped spans! When tracing is no
// longer needed, close the components you made in reverse order. This might be
// a shutdown hook for some users.
tracing.close();
zipkinSpanHandler.close();
sender.close();
```
Xem thêm cách dùng Brave tại: [https://github.com/openzipkin/brave/tree/master/brave](https://github.com/openzipkin/brave/tree/master/brave)


**Chi phí hiệu năng (Performance Overhead):**

- **Chi phí Agent/Instrumentation:** Thường được xem là gọn nhẹ, tiêu tốn CPU ở mức vài phần trăm (ví dụ 2-5%), tùy thuộc vào độ sâu của instrumentation và tải công việc ứng dụng.

- **Chi phí Backend:** Bản thân `zipkin-server` tương đối nhẹ. Yếu tố hiệu năng chính nằm ở backend lưu trữ được chọn. Elasticsearch hoặc Cassandra khi mở rộng hợp lý có thể xử lý khối lượng dữ liệu lớn nhưng đòi hỏi đủ tài nguyên.

**Ưu điểm (Pros):**

- **Triển khai đơn giản:** Zipkin Server có thể chạy bằng một file JAR duy nhất, rào cản triển khai và vận hành thấp.
- **Dễ tích hợp:** Gắn kết sâu với hệ sinh thái Spring Cloud; Spring Cloud Sleuth cung cấp hỗ trợ sẵn có (out-of-the-box).
- **Gọn nhẹ:** Đối với dự án nhỏ và vừa, mức tiêu thụ tài nguyên của Zipkin tương đối thấp.
- **Đa dạng lưu trữ:** Cung cấp nhiều lựa chọn backend lưu trữ linh hoạt như in-memory, MySQL, Elasticsearch, Cassandra, v.v.

**Nhược điểm (Cons):**

- **Tính năng tương đối cơ bản:** So với Jaeger, giao diện UI và các tính năng nâng cao của Zipkin (như tự động sinh sơ đồ phụ thuộc dịch vụ) có phần khiêm tốn hơn.
- **Mức độ năng động của cộng đồng:** So với Jaeger và SkyWalking, cộng đồng Zipkin có phần kém sôi nổi hơn nhưng vẫn duy trì cập nhật.
- **Hiệu năng hạn chế ở cụm quy mô lớn:** Ghi đơn điểm có thể trở thành điểm nghẽn; triển khai cụm đòi hỏi cấu hình thêm cân bằng tải.
- **Khả năng trực quan hóa và phân tích hạn chế:** Các chức năng lọc nâng cao và tổng hợp dữ liệu còn khá cơ bản.

**Lưu trữ dữ liệu:**

Tính nhất quán dữ liệu của Zipkin phụ thuộc vào backend lưu trữ được chọn.

- **In-memory (bộ nhớ):** Thuần CP, phù hợp cho môi trường test và phát triển vì nhanh và đơn giản, nhưng dữ liệu không được lưu bền vững.

- **MySQL:** Là hệ thống CP, cơ sở dữ liệu quan hệ, thích hợp cho kịch bản cần lưu trữ bền vững và yêu cầu tính nhất quán cao.

- **Elasticsearch:** Là hệ thống AP, cung cấp tính nhất quán cuối cùng; trong môi trường phân tán, chấp nhận đánh đổi một phần nhất quán để đảm bảo tính sẵn sàng cao. Đây là công cụ tìm kiếm và phân tích phân tán dễ mở rộng, phù hợp khi cần truy xuất và phân tích nhanh lượng lớn dữ liệu trace.

- **Cassandra:** Cơ sở dữ liệu NoSQL có khả năng mở rộng rất cao, phù hợp với kịch bản cần xử lý lượng ghi lớn và tính sẵn sàng cao.


> Tóm lại, Zipkin phù hợp với dự án vừa và nhỏ hoặc hệ sinh thái Spring Cloud cần tích hợp nhanh Distributed Tracing. Việc triển khai và tích hợp đơn giản, nhưng độ sâu tính năng và khả năng hỗ trợ cụm lớn thua kém Jaeger hoặc SkyWalking. Nguyên tắc nhất quán dữ liệu thay đổi theo đặc tính backend lưu trữ, thường ưu tiên tính sẵn sàng cao và nhất quán cuối cùng.

**Hỗ trợ Cluster (Cluster Support):**

- **Cụm Collector:** Có thể chạy song song nhiều instance `zipkin-server` và phân phối dữ liệu trace qua load balancer, cung cấp khả năng mở rộng ngang cho khâu nạp dữ liệu.
- **Cụm tầng lưu trữ:** Khả năng mở rộng và sẵn sàng cao của lưu trữ Zipkin phụ thuộc hoàn toàn vào backend được chọn.
    - **Elasticsearch:** Dễ dàng mở rộng bằng cách thêm node vào cụm Elasticsearch, hỗ trợ replication và sharding.
    - **Cassandra:** Cơ sở dữ liệu NoSQL phân tán, thiết kế sẵn cho tính sẵn sàng cao và mở rộng tuyến tính.
    - **MySQL:** Do kiến trúc RDBMS truyền thống nên ít phù hợp với tracing quy mô lớn, nhưng có thể dựng cụm replication để tăng tính sẵn sàng.

## 3. SkyWalking

**Đặc tính:**

SkyWalking là hệ thống APM (Application Performance Monitoring) mã nguồn mở, đặc biệt tập trung vào kiến trúc Microservices, Cloud-native và container hóa. Nó cung cấp Distributed Tracing, phân tích telemetry của Service Mesh, tổng hợp metrics và cảnh báo (alerting). SkyWalking dùng công nghệ probe riêng (Java Agent) để thu thập dữ liệu không xâm lấn (non-intrusive), đồng thời hỗ trợ giao thức OpenTelemetry và Jaeger.

**Kịch bản áp dụng (Applicable Scenarios):**

- Kiến trúc Microservices cần giám sát APM toàn diện.
- Đội ngũ có nhu cầu cao về thu thập dữ liệu không xâm lấn.
- Kịch bản cần tích hợp và phân tích Service Mesh.
- Dự án chú trọng hỗ trợ và tài liệu từ cộng đồng tiếng Trung.

**Chi phí hiệu năng (Performance Overhead):**

- Phía thu thập dữ liệu (Agent): Java Agent không xâm lấn, thường ảnh hưởng rất nhỏ đến hiệu năng ứng dụng vì sử dụng bytecode enhancement để chèn mã động tại thời điểm chạy (runtime).
- Collector (OAP Server): Trung tâm xử lý và phân tích dữ liệu, tiêu tốn CPU và bộ nhớ khá lớn, nhất là khi phân tích topology dịch vụ và cảnh báo.
- Lưu trữ: Hỗ trợ Elasticsearch, H2 (dùng để kiểm thử), TiDB, v.v.; hiệu năng phụ thuộc vào backend được chọn.

**Ưu điểm (Pros):**

- **APM tất cả trong một:** Không chỉ có truy vết chuỗi gọi mà còn tích hợp metrics, cảnh báo, phân tích topology và nhiều tính năng APM khác.
- **Probe không xâm lấn:** Java Agent cho phép thu thập dữ liệu rất tiện lợi mà không cần sửa đổi bất kỳ dòng code nghiệp vụ nào.
- **Hỗ trợ Service Mesh:** Tích hợp và hỗ trợ rất tốt cho các Service Mesh như Istio.
- **Chỉ số giám sát phong phú:** Cung cấp các chỉ số hiệu năng ứng dụng toàn diện hơn Zipkin và Jaeger.
- **Cộng đồng tiếng Trung năng động:** Nguồn tài liệu và hỗ trợ cộng đồng rất phong phú đối với lập trình viên nói tiếng Trung.

**Nhược điểm (Cons):**

- **Đường cong học tập khá dốc:** Nhiều tính năng cũng đồng nghĩa việc cấu hình và sử dụng đòi hỏi chi phí học tập nhất định.
- **Tiêu tốn tài nguyên:** OAP Server và backend lưu trữ (nhất là Elasticsearch) đòi hỏi tài nguyên cao, cần hoạch định hợp lý.
- **Khả năng tùy biến tương đối thấp:** So với tính mở OpenTracing của Jaeger, định dạng dữ liệu và probe của SkyWalking mang tính đặc thù riêng (mặc dù vẫn hỗ trợ các giao thức khác).

**Lưu trữ dữ liệu:**

OAP Server của SkyWalking sẽ tổng hợp và phân tích dữ liệu thu thập được rồi mới ghi vào lưu trữ.

- **Elasticsearch:** Cung cấp tính nhất quán cuối cùng (AP), là lựa chọn lưu trữ production được SkyWalking khuyến nghị.
- Trong quá trình xử lý dữ liệu, để đảm bảo thông lượng (throughput) và tính sẵn sàng cao, OAP Server thường nghiêng về mô hình AP; dữ liệu có thể xuất hiện sự thiếu nhất quán tạm thời khi đang tổng hợp và ghi.

**Hỗ trợ Cluster (Cluster Support):** Có. OAP Server của SkyWalking hỗ trợ triển khai cụm, đạt tính sẵn sàng cao và mở rộng thông qua load balancer. Backend lưu trữ (như Elasticsearch) vốn là cụm phân tán.

## 4. Pinpoint

**Đặc tính:**

Pinpoint là công cụ APM (Application Performance Monitoring) mã nguồn mở, thiết kế chuyên biệt cho các hệ thống phân tán quy mô lớn. Nó cung cấp Distributed Tracing, sơ đồ topology lời gọi, giám sát hiệu năng thời gian thực và khả năng quan sát ở cấp độ mã nguồn (code-level visibility). Điểm nổi bật nhất của Pinpoint là tính **không xâm lấn**, sử dụng công nghệ Java Agent tự động thu thập dữ liệu mà không cần sửa bất kỳ dòng code nghiệp vụ nào, đặc biệt mạnh trong việc cung cấp thông tin thực thi chi tiết tới từng phương thức (method).

**Kịch bản áp dụng (Applicable Scenarios):**

- Các ứng dụng Java hiện hữu, đặc biệt là dự án không muốn sửa code để thêm chức năng truy vết.
- Đội ngũ cần phân tích hiệu năng và quan sát sâu ở cấp độ mã nguồn (như thời gian thực thi từng method).
- Kịch bản đòi hỏi cao về giám sát và cảnh báo theo thời gian thực.
- Hệ thống Java Microservices lớn và phức tạp.

**Chi phí hiệu năng (Performance Overhead):**

- Phía thu thập dữ liệu (Agent): Nhờ khả năng không xâm lấn mạnh mẽ, Pinpoint Agent ảnh hưởng rất nhỏ đến hiệu năng ứng dụng nhưng làm tăng mức tiêu thụ bộ nhớ JVM. Agent dùng thao tác bytecode động tại runtime để tự động theo dõi lời gọi method, truy vấn cơ sở dữ liệu, v.v.
- Collector (Collector Server): Chịu trách nhiệm nhận dữ liệu Agent gửi lên và lưu vào HBase. Khi lưu lượng lớn, Collector cần đủ tài nguyên CPU và bộ nhớ.
- Lưu trữ: Chủ yếu dùng HBase lưu dữ liệu trace thô, vì vậy hiệu năng cụm HBase ảnh hưởng trực tiếp tới hiệu năng tổng thể của Pinpoint.

**Ưu điểm (Pros):**

- **Không xâm lấn tối đa:** Không cần sửa một dòng code nghiệp vụ nào vẫn triển khai được Distributed Tracing và APM; chi phí triển khai và bảo trì rất thấp.
- **Quan sát cấp độ mã nguồn:** Truy vết được tới cấp lời gọi phương thức (method) và hiển thị thời gian thực thi của từng method, rất hữu ích khi định vị vấn đề hiệu năng tầng sâu.
- **Giám sát thời gian thực:** Cung cấp các chỉ số hiệu năng và sơ đồ chuỗi gọi theo thời gian thực.
- **Sơ đồ topology mạnh mẽ:** Tự động sinh sơ đồ topology gọi dịch vụ, trực quan hóa mối quan hệ phụ thuộc giữa các dịch vụ.
- **Chỉ số hiệu năng JVM:** Ngoài tracing còn cung cấp nhiều chỉ số giám sát JVM phong phú.

**Nhược điểm (Cons):**

- **Phụ thuộc lưu trữ:** Phụ thuộc chặt vào HBase làm backend lưu trữ; triển khai và vận hành HBase khá phức tạp, tốn nhiều tài nguyên.
- **Khả năng truy vấn:** Giao diện truy vấn so với Jaeger có phần hạn chế ở một số tính năng lọc và tổng hợp nâng cao.
- **Mức độ năng động của cộng đồng:** So với SkyWalking và Jaeger, cộng đồng Pinpoint có phần kém sôi nổi hơn.
- **Chủ yếu hướng tới Java:** Dù có hỗ trợ một số ngôn ngữ khác, thế mạnh và thiết kế cốt lõi của nó xoay quanh hệ sinh thái Java.

**Lưu trữ dữ liệu:** Backend lưu trữ HBase của Pinpoint là hệ thống AP (Availability + Partition Tolerance), đánh đổi tính nhất quán mạnh để lấy tính sẵn sàng cao và khả năng chịu phân vùng. Pinpoint ghi dữ liệu trace bất đồng bộ và thường không đòi hỏi tính tức thời cực cao, do đó nhất quán cuối cùng là chấp nhận được.

**Hỗ trợ Cluster (Cluster Support):** Có. Collector Server của Pinpoint có thể triển khai dạng cụm để cân bằng tải và đảm bảo sẵn sàng cao. Backend lưu trữ HBase vốn là cụm phân tán.

## 5. OpenTelemetry (Chuẩn hóa)

OpenTelemetry không phải là một phần mềm hệ thống truy vết cụ thể, mà là một **đặc tả và bộ công cụ thu thập, xử lý, xuất dữ liệu quan sát (Observability: traces, metrics, logs)**. Nó hướng tới trở thành chuẩn công nghiệp, thay thế cho OpenTracing và OpenCensus.

**Mối quan hệ với các hệ thống trên:**

- **Jaeger** và **Zipkin** đều đã công bố hỗ trợ gốc hoặc đang tích cực thích ứng với giao thức OpenTelemetry. Điều này nghĩa là bạn có thể dùng SDK của OpenTelemetry để thu thập dữ liệu, sau đó xuất sang backend Jaeger hoặc Zipkin để lưu trữ và phân tích.
- **SkyWalking** và **Pinpoint** cũng tương thích với giao thức OpenTelemetry và có thể tiếp nhận dữ liệu xuất từ OpenTelemetry.

**Ưu điểm:**

- **Trung lập với nhà cung cấp (Vendor-neutral):** Tránh bị khóa chặt vào một nhà cung cấp (vendor lock-in), có thể tự do chuyển đổi backend.
- **Chuẩn thống nhất:** Đơn giản hóa việc thu thập dữ liệu Observability, giảm chi phí tích hợp.
- **Xu hướng tương lai:** Khi ngày càng hoàn thiện, nó sẽ trở thành giải pháp thu thập dữ liệu Observability chủ đạo.

## Tổng kết và bảng so sánh

| Đặc tính | Jaeger | Zipkin | SkyWalking | Pinpoint |
| -------------- | ------------------------------------------ | ------------------------------------------ | ------------------------------------ | ----------------------------------- |
| **Định vị** | Hệ thống Distributed Tracing | Hệ thống Distributed Tracing | Hệ thống APM (Tracing + Metrics + Logs + Topology) | Hệ thống APM (Tracing + Quan sát cấp code + Topology) |
| **Thu thập dữ liệu** | OpenTracing API (SDK) | Spring Cloud Sleuth, Zipkin API | Java Agent không xâm lấn, hỗ trợ giao thức khác | Java Agent cực kỳ không xâm lấn |
| **Thân thiện Cloud-native** | Cao (dự án CNCF, tích hợp sâu Kubernetes) | Trung bình (dễ triển khai) | Cao (tập trung Cloud-native và container) | Trung bình (thân thiện ứng dụng Java) |
| **Độ phức tạp triển khai** | Trung bình cao | Thấp (chạy 1 file JAR) | Trung bình cao (OAP Server, UI, Storage) | Cao (phụ thuộc chặt HBase) |
| **Chi phí hiệu năng** | Trung bình (tùy backend lưu trữ) | Thấp (đơn điểm), Trung bình (cụm + ES/Cassandra) | Trung bình cao (OAP Server tiêu tốn khá lớn) | Trung bình thấp (Agent) / Cao (Collector + HBase) |
| **Lưu trữ chính** | Cassandra, Elasticsearch, OpenSearch, ClickHouse | MySQL, Elasticsearch, Cassandra, In-memory | Elasticsearch, H2, TiDB | HBase |
| **Độ phong phú tính năng** | Trực quan hóa trace, sơ đồ phụ thuộc, flame graph | Trực quan hóa và tìm kiếm trace cơ bản | APM toàn diện (Tracing, Metrics, Alert, Topology) | Quan sát cấp code, giám sát real-time, sơ đồ topology |
| **Độ năng động cộng đồng** | Cao (dự án năng động của CNCF) | Trung bình | Cao (đặc biệt cộng đồng tiếng Trung) | Trung bình |
| **Nguyên lý CAP** | Nghiêng về AP (phụ thuộc backend lưu trữ) | Phụ thuộc backend lưu trữ | Nghiêng về AP (phụ thuộc backend lưu trữ) | Nghiêng về AP (phụ thuộc HBase) |
| **Hỗ trợ Cluster** | Có (Collector, Query stateless; backend hỗ trợ) | Có (Server chạy nhiều instance; backend hỗ trợ) | Có (OAP Server stateless; backend hỗ trợ) | Có (Collector dựng cụm; HBase hỗ trợ) |

## Lựa chọn như thế nào?

Việc chọn hệ thống truy vết nào phụ thuộc vào nhu cầu cụ thể và tech stack hiện tại của bạn:

- **Nếu bạn đang xây dựng ứng dụng Cloud-native mới, muốn dùng chuẩn công nghiệp và cần khả năng trực quan hóa mạnh**, **Jaeger** là lựa chọn rất tốt, đặc biệt trong môi trường Kubernetes.
- **Nếu dự án chủ yếu dựa trên Spring Cloud và muốn tích hợp nhanh chóng, đơn giản**, **Zipkin** kết hợp Spring Cloud Sleuth là phương án tiện lợi nhất.
- **Nếu bạn cần giải pháp APM toàn diện** — không chỉ tracing mà còn metrics, alerting, service topology và ưu tiên probe không xâm lấn — **SkyWalking** sẽ là lựa chọn hàng đầu.
- **Nếu bạn có nhiều ứng dụng Java, nhu cầu phân tích hiệu năng cấp code rất cao và chấp nhận được độ phức tạp vận hành HBase**, **Pinpoint** là lựa chọn tối ưu.
- **Dù chọn backend nào, bạn vẫn rất nên bắt đầu áp dụng chuẩn và SDK của OpenTelemetry ở tầng code.** Điều này mang lại sự linh hoạt cực lớn khi nâng cấp tech stack hoặc chuyển đổi backend trong tương lai, tránh bị khóa chặt vào một nhà cung cấp.

Cuối cùng, lựa chọn tốt nhất cần cân nhắc tổng thể dựa trên quy mô đội ngũ, tech stack, độ phức tạp tính năng cần thiết và năng lực vận hành (Ops).

## Tài liệu tham khảo

- https://www.jaegertracing.io/docs/2.7/
- https://github.com/jaegertracing/jaeger/tree/v2.7.0/internal/storage/v2/grpc
- https://github.com/robbert229/jaeger-postgresql , remote storage cho Jaeger
- https://github.com/openzipkin/brave , bản triển khai Distributed Tracing bằng Java tương thích backend Zipkin
- https://github.com/openzipkin/b3-propagation, b3 propagation
