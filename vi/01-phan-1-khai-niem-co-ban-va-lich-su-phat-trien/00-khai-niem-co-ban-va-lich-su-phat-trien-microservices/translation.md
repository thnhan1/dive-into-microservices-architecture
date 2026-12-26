
## I. Các khái niệm cơ bản về kiến trúc Microservices

### 1.1 Kiến trúc Microservices là gì?

Kiến trúc Microservices là một phong cách kiến trúc kỹ thuật; xét từ góc độ kiến trúc ứng dụng, nó chia một ứng dụng thành nhiều dịch vụ nhỏ và tự chủ (autonomous). Mỗi dịch vụ tập trung vào một chức năng nghiệp vụ độc lập, và các dịch vụ giao tiếp, phối hợp với nhau thông qua các giao thức gọn nhẹ (như HTTP (theo chuẩn URL của RESTful API), gRPC).

![Tổ hợp các dịch vụ nhỏ](https://github.com/user-attachments/assets/0a9e64b8-0c96-4fbe-9232-d7d5aa714a52)


Định nghĩa từ Wikipedia:

> Microservices (vi dịch vụ) là một phong cách kiến trúc phần mềm dựa trên các khối chức năng nhỏ (Small Building Blocks) tập trung vào một trách nhiệm và chức năng duy nhất, sử dụng phương thức mô-đun hóa để kết hợp thành các ứng dụng lớn phức tạp. Mỗi khối chức năng giao tiếp với nhau thông qua tập API độc lập với ngôn ngữ lập trình (Language-Independent/Language agnostic).

Định nghĩa của Martin Fowler, Nhà khoa học trưởng tại ThoughtWorks:

> Kiến trúc Microservices là một mẫu kiến trúc (architectural pattern) đề xuất chia một ứng dụng đơn lẻ thành một nhóm các dịch vụ nhỏ; các dịch vụ phối hợp và tương tác lẫn nhau để mang lại giá trị cuối cùng cho người dùng. Mỗi dịch vụ chạy trong một tiến trình (process) độc lập, và thường giao tiếp với nhau bằng các cơ chế truyền thông gọn nhẹ. Mỗi dịch vụ được xây dựng xoay quanh một nghiệp vụ cụ thể và có thể được triển khai độc lập lên môi trường production.

Từ góc độ triển khai kỹ thuật, mỗi Microservice cung cấp các chức năng nghiệp vụ đã đóng gói của mình thông qua một hoặc nhiều network endpoint hoặc API. Các Microservices giao tiếp với nhau qua mạng, từ đó tạo thành một hệ thống dịch vụ phân tán (distributed service system).

Khác với kiến trúc Monolith (đơn khối) truyền thống, Microservices nhấn mạnh tính "phi tập trung" (decentralization), cho phép mỗi dịch vụ tự chọn tech stack, giải pháp lưu trữ dữ liệu riêng, đồng thời hỗ trợ triển khai tự động và co giãn linh hoạt (elastic scaling), nhờ đó giải quyết các vấn đề của ứng dụng Monolith như phình to, khó mở rộng và cô lập lỗi kém. Cốt lõi của nó là phân chia các dịch vụ "nhỏ và chuyên biệt", xác định ranh giới dịch vụ theo miền nghiệp vụ (business domain), để mỗi dịch vụ trở thành một "đơn vị nghiệp vụ" có thể tiến hóa độc lập.

Trong kỹ thuật có một nguyên tắc kiến trúc là: **High Cohesion, Low Coupling** (tính gắn kết cao, mức độ phụ thuộc thấp). Nguyên tắc này cũng có thể áp dụng cho việc tách nghiệp vụ: "tính gắn kết cao, mức độ phụ thuộc thấp". Phương pháp tách nghiệp vụ được nhắc đến và áp dụng rộng rãi nhất hiện nay là lý thuyết DDD (Domain-Driven Design - Thiết kế hướng miền), bao gồm các khái niệm domain (Core Domain - miền cốt lõi, Generic Domain - miền dùng chung), subdomain (miền con), Bounded Context (ngữ cảnh giới hạn) và Context Mapping (ánh xạ ngữ cảnh). Vậy cụ thể cách chia business domain và subdomain như thế nào? Làm sao để mô hình hóa domain và nghiệp vụ? Chúng ta cần hiểu rõ quy trình nghiệp vụ và vận dụng các phương pháp như phân tích Use Case, Event Storming để phân tích quy trình và mô hình hóa nghiệp vụ.

### 1.2 Đặc điểm của kiến trúc Microservices
  
- Triển khai độc lập và tự chủ: Mỗi dịch vụ có thể được phát triển, kiểm thử và triển khai riêng lẻ; hỗ trợ Canary Release (phát hành từng phần) và Blue-Green Deployment (triển khai Xanh-Lá), giúp rút ngắn chu kỳ ra mắt và giảm thiểu rủi ro khi phát hành.

- Giao tiếp gọn nhẹ: Sử dụng các giao thức như HTTP, gRPC, hỗ trợ cả gọi đồng bộ (RPC hoặc HTTP) và gọi bất đồng bộ qua message (như Message Queue Kafka).
  
- Đa dạng công nghệ (Technology Heterogeneity): Các dịch vụ khác nhau có thể lựa chọn ngôn ngữ như Java, Python, Go và cơ sở dữ liệu tương ứng (SQL/NoSQL) tùy theo nhu cầu để có tech stack phù hợp nhất. Tất nhiên, việc thống nhất tech stack cũng có những lợi ích riêng của nó.
  
- Cô lập lỗi (Fault Isolation): Mỗi dịch vụ được triển khai độc lập, tránh tình trạng một dịch vụ gặp sự cố dẫn đến sụp đổ dây chuyền (avalanche/cascading failure) toàn hệ thống. Kết hợp với các kỹ thuật như Circuit Breaker (ngắt mạch, ví dụ Hystrix), Rate Limiting (giới hạn lưu lượng, ví dụ Sentinel), khả năng chịu lỗi của hệ thống được nâng cao đáng kể.

- Tăng tốc độ bàn giao (Delivery Speed): Mỗi nhóm Microservice có thể độc lập phát triển, kiểm thử và triển khai dịch vụ của mình, tránh phải chờ đợi và điều phối đồng bộ giữa nhiều bên như trong ứng dụng Monolith lớn truyền thống.

## II. Lịch sử phát triển của kiến trúc Microservices

### 2.1 Kỷ nguyên kiến trúc Monolith (Đơn khối)

#### Đại đơn khối (Big Monolith)

Ở giai đoạn đầu khi quy mô nghiệp vụ còn nhỏ, việc phát triển ứng dụng thường áp dụng mô hình "all-in-one", tức kiến trúc ứng dụng Monolith lớn. Một số ứng dụng ban đầu thậm chí có cấu trúc kiểu "mã spaghetti" (spaghetti code), nhưng mô hình kiến trúc ứng dụng nghiệp vụ phổ biến và điển hình nhất ở giai đoạn đầu là MVC: toàn bộ chức năng được tích hợp trong một codebase duy nhất, triển khai đơn giản nhưng khả năng mở rộng cực kỳ kém.
Khi quy mô nghiệp vụ mở rộng, độ phức tạp của mã nguồn tăng vọt; sửa một chức năng có thể gây lỗi toàn cục, đồng thời thời gian biên dịch và triển khai cũng kéo dài hơn nhiều.

Trường hợp điển hình: Một nền tảng thương mại điện tử thời kỳ đầu bị sập toàn bộ hệ thống do lưu lượng truy cập tăng đột biến trong dịp khuyến mãi, khiến các hệ thống khác của nền tảng cũng không thể sử dụng được.

#### Monolith mô-đun hóa (Modular Monolith)

Ở giai đoạn này, một ứng dụng Monolith lớn được chia thành vài mô-đun lớn, nhưng vẫn chạy trong cùng một tiến trình (process). Thông qua **"cấu trúc package"** hoặc **"cấu trúc layer"** để cải thiện những vấn đề mà ứng dụng Monolith lớn gặp phải.

#### Ứng dụng Monolith theo chiều dọc (Vertical Monolith)

Chia một ứng dụng Monolith lớn duy nhất theo chiều dọc dựa trên cấu trúc quy trình nghiệp vụ thành một vài sản phẩm ứng dụng lớn; các ứng dụng giao tiếp với nhau thông qua RESTful API.

Ví dụ: Trong hệ thống thương mại điện tử, hệ thống Monolith lớn ban đầu được chia theo chiều dọc thành các hệ thống ứng dụng lớn như hệ thống mua sắm cho người dùng (frontend), hệ thống nhà bán hàng (merchant) và hệ thống thanh toán (payment).

![Sơ đồ tiến hóa của đại đơn khối](https://github.com/user-attachments/assets/2e41d63f-6aeb-4fd8-9672-afd4a90b9ca9)

(Quá trình tiến hóa kiến trúc của đại đơn khối)


### 2.2 Kỷ nguyên kiến trúc hướng dịch vụ SOA

Khi quy mô hệ thống CNTT không ngừng mở rộng, nhiều phòng ban hoạt động cục bộ, phát sinh nhiều hệ thống trùng lặp, và việc tích hợp liên hệ thống ngày càng khó khăn. Lúc này, hệ thống CNTT doanh nghiệp cần một phương thức chuẩn hóa, có thể tái sử dụng để tích hợp hệ thống và tái sử dụng năng lực nghiệp vụ. Từ đó, kiến trúc hướng dịch vụ SOA (Service-Oriented Architecture) ra đời.

SOA xây dựng các hệ thống CNTT doanh nghiệp linh hoạt, gắn kết lỏng lẻo (loosely coupled) bằng cách đóng gói các chức năng nghiệp vụ thành dịch vụ, rồi tích hợp thông qua Enterprise Service Bus (ESB - trục dịch vụ doanh nghiệp). Mục tiêu của nó là nâng cao khả năng tái sử dụng, khả năng kết hợp và khả năng tích hợp của hệ thống.

Nói cách khác, đây là mẫu kiến trúc xây dựng ứng dụng dưới dạng các đơn vị thành phần mô-đun hóa (gọi là dịch vụ), tái sử dụng các thành phần phần mềm thông qua giao diện dịch vụ (service interface) để đạt được khả năng tương tác chéo (interoperability), trong đó giao tiếp giữa các dịch vụ sử dụng các giao diện chuẩn chung và một số giao thức nhất định.

Các tiêu chuẩn và giao thức Web Service liên quan đến SOA gồm:

- SOAP (Simple Object Access Protocol - Giao thức truy cập đối tượng đơn giản): Giao thức trao đổi thông điệp dựa trên XML qua mạng máy tính, thường chạy trên HTTP. Định nghĩa quy cách truyền thông điệp giữa bên yêu cầu dịch vụ (service requester) và bên cung cấp dịch vụ (service provider).

- XML: Một ngôn ngữ đánh dấu dùng để mô tả dữ liệu trong thông điệp giao tiếp giữa các dịch vụ dưới dạng tài liệu.
- HTTP: Giao thức dùng để truyền tải thông điệp yêu cầu và phản hồi giữa client và server.
- WSDL (Web Services Description Language - Ngôn ngữ mô tả dịch vụ web): Ngôn ngữ mô tả dựa trên XML dùng để mô tả dịch vụ, bao gồm định nghĩa triển khai dịch vụ và định nghĩa giao diện dịch vụ như public interface, kiểu dữ liệu thông điệp, định dạng thông điệp, v.v.
- UDDI (Universal Description, Discovery, and Integration - Mô tả, khám phá và tích hợp hợp nhất): Giao thức đăng ký dựa trên XML, dùng để công bố WSDL và cho phép bên thứ ba tìm thấy các dịch vụ này. Vai trò này tương đương với trung tâm đăng ký và khám phá dịch vụ (Service Registry & Discovery) trong Microservices.

ESB (Enterprise Service Bus - Trục dịch vụ doanh nghiệp):

Trách nhiệm của ESB: Thực hiện định tuyến thông điệp (message routing), chuyển đổi giao thức (protocol transformation), chuyển đổi dữ liệu (data transformation), cũng như kiểm soát bảo mật, ghi log, v.v.

![Sơ đồ kiến trúc SOA đơn giản](https://github.com/user-attachments/assets/76e30093-3c0e-4080-af27-d303f4bf4dfb)

(Sơ đồ kiến trúc SOA đơn giản)


### 2.3 Kỷ nguyên kiến trúc Microservices

Sự phát triển của kiến trúc Microservices bắt nguồn từ quá trình tiến hóa của nhiều công nghệ và khái niệm khác nhau; chẳng hạn, các nghiên cứu về hệ thống phân tán, công nghệ đối tượng phân tán (distributed objects) và middleware đã đặt nền móng cho sự ra đời của Microservices.

#### Lược sử phát triển lý thuyết về Microservices

> Khái niệm này lần đầu được Peter Rodgers đề xuất vào năm 2005 (gọi là "Micro-Web-Services"), nhưng trong một thời gian dài bị coi là một biến thể gọn nhẹ của SOA.
>
> Tại hội nghị kiến trúc Venice năm 2011, thuật ngữ "Microservices" lần đầu tiên được đưa ra.
>
> Năm 2012, James Lewis của ThoughtWorks công bố bài viết *Microservices - Java, the Unix Way*, đề xuất các nguyên tắc như đơn trách nhiệm (Single Responsibility), định luật Conway (Conway's Law), lần đầu tách khỏi khuôn khổ SOA và ủng hộ triết lý Unix.
>
> Năm 2014, Martin Fowler và James Lewis đồng tác giả bài viết *Microservices: A Definition of this New Architectural Term*, xác định rõ sáu nguyên tắc thiết kế của Microservices, định nghĩa khái niệm Microservices hiện đại và vạch rõ ranh giới với SOA, đặt nền móng lý thuyết vững chắc.

#### Những thực tiễn sớm và sự trỗi dậy của các framework

1. Netflix xây dựng kiến trúc Microservices trên AWS để giải quyết bài toán lượng lớn người dùng truy cập đồng thời, đồng thời mã nguồn mở hóa các thành phần như Eureka (đăng ký dịch vụ), Ribbon (cân bằng tải), v.v.

2. Spring Cloud tích hợp bộ công cụ của Netflix, ra mắt framework phát triển Microservices trọn gói (all-in-one), giúp hạ thấp rào cản tiếp cận.

3. Dubbo của Alibaba tối ưu hóa quản trị dịch vụ (service governance) thông qua RPC, chứng minh tính khả thi của kiến trúc Microservices trong các kịch bản thương mại điện tử.

#### Container hóa thúc đẩy phát triển

Sự xuất hiện của công nghệ container Docker đã giải quyết một số bài toán cốt lõi khi triển khai Microservices:

- **Tính nhất quán môi trường**: Container image đóng gói luôn cả các phụ thuộc ở tầng OS, loại bỏ vấn đề kiểu "chạy tốt trên máy local nhưng lỗi trên production".
  
- **Cô lập tài nguyên**: Cơ chế cgroups đảm bảo tài nguyên giữa các dịch vụ được cô lập, không tranh chấp lẫn nhau.

- **Triển khai hiệu quả**: Đặc tính khởi động trong vài giây của container giúp việc phát hành thường xuyên hàng trăm Microservices trở nên khả thi.

#### Sự phát triển của Cloud Native

**Kubernetes**:

Kubernetes giải quyết bài toán quản lý container, cung cấp các tính năng như tự động mở rộng (auto-scaling up), tự động thu gọn (scale down), khám phá dịch vụ (service discovery), tự phục hồi (self-healing) và khôi phục sau sự cố (fault recovery). K8s đã trở thành tiêu chuẩn thực tế (de facto standard) trong quản lý cụm (cluster) Microservices.

**Service Mesh (Lưới dịch vụ)**:

Khi số lượng Microservices bùng nổ, nhược điểm xâm lấn mã nguồn của các SDK (như Spring Cloud) dần bộc lộ rõ:
- Khó hỗ trợ đa ngôn ngữ
- Tính xâm lấn vào mã nguồn (code intrusion)
- Mã quản trị dịch vụ bị gắn chặt với mã nghiệp vụ

Để giải quyết các vấn đề này, Service Mesh đã ra đời. Nó sử dụng Sidecar proxy để quản lý tập trung việc điều phối lưu lượng (traffic management), truy vết chuỗi gọi (distributed tracing) và xác thực bảo mật, giải quyết bài toán quản trị trong môi trường đa ngôn ngữ, đa công nghệ.

- Data Plane (Envoy): Chặn lưu lượng dịch vụ, thực hiện cân bằng tải, ngắt mạch (circuit breaking), v.v.
- Control Plane (Istio): Phân phối chính sách (policy), hỗ trợ các tính năng nâng cao như Canary Release, Fault Injection (tiêm lỗi), v.v.

Mô hình kiến trúc này trừu tượng hóa việc giao tiếp và quản trị dịch vụ thành một tầng hạ tầng độc lập, giúp lập trình viên tập trung hoàn toàn vào logic nghiệp vụ.

**Serverless**:

Kiến trúc Serverless tiếp tục đơn giản hóa vận hành (Ops), giúp lập trình viên tập trung vào logic nghiệp vụ, đưa Microservices bước vào kỷ nguyên triển khai "không máy chủ".


## III. Nhìn lại và tiến hóa: Từ cơn sốt chia tách đến thiết kế lý trí

Trong các thực tiễn Microservices giai đoạn đầu, việc chia tách quá mức dẫn đến "phân mảnh dịch vụ" (service fragmentation) và "bùng nổ số lượng dịch vụ", gây ra hàng loạt vấn đề như chuỗi gọi (call chain) quá dài, khó đảm bảo tính nhất quán của transaction và vận hành phức tạp.

Những năm gần đây, để xác định ranh giới Microservices, giới kỹ thuật thường dùng **DDD (Domain-Driven Design - Thiết kế hướng miền)** để định hướng phân chia ranh giới dịch vụ, kết hợp với các kỹ thuật như Event Sourcing để giải quyết bài toán distributed transaction.

Đồng thời, chiến lược gộp dịch vụ (service merging) cũng bắt đầu nổi lên: thông qua phân tích lưu lượng và đánh giá mức độ liên kết nghiệp vụ, người ta gộp các dịch vụ có tần suất sử dụng thấp lại để giảm chi phí vận hành và quản lý Microservices, thúc đẩy Microservices chuyển từ "tách vì muốn tách" sang "dẫn dắt bởi giá trị nghiệp vụ".
Việc tách hay gộp Microservices cần thay đổi linh hoạt theo sự phát triển của nghiệp vụ.


## IV. Triển vọng tương lai: Điểm đến tiếp theo của Microservices ở đâu?

### 4.1 Xu hướng công nghệ

**Quản trị thông minh**: Ứng dụng các thuật toán AI để tối ưu hóa định tuyến dịch vụ (như cân bằng tải động dựa trên dự báo lưu lượng) và tự phục hồi sự cố (học máy nhận diện mẫu bất thường và tự động cô lập), xây dựng hệ thống Microservices "tự trị" (autonomous).

**Kết hợp với Edge Computing (Điện toán biên)**: Trong các kịch bản IoT và xe kết nối (V2X/IoV), Microservices mở rộng xuống các nút biên (edge nodes), sử dụng kiến trúc lai "Trung tâm - Biên" để đạt độ trễ phản hồi thấp. Ứng dụng điển hình là dịch vụ ra quyết định cục bộ trên hệ thống lái tự động phối hợp với nền tảng huấn luyện trên đám mây.

**Kỷ nguyên Serverless 2.0**: Kết hợp với Function as a Service (FaaS), độ mịn (granularity) của Microservices tiếp tục được tinh chỉnh nhỏ hơn nữa, hiện thực hóa mô hình "hướng sự kiện + thực thi theo nhu cầu" (event-driven + on-demand), giảm lãng phí tài nguyên và nâng cao hiệu suất phát triển.

### 4.2 Giá trị thương mại: Động cơ cốt lõi thúc đẩy chuyển đổi số

Microservices đã nâng tầm từ kiến trúc kỹ thuật lên thành chiến lược doanh nghiệp:

Bằng cách tách năng lực nghiệp vụ thành các "tài sản dịch vụ" có thể tái sử dụng, doanh nghiệp có thể nhanh chóng lắp ghép các ứng dụng mới (chẳng hạn nền tảng bán lẻ mới dựa trên các dịch vụ người dùng, sản phẩm, thanh toán để nhanh chóng ra mắt tuyến kinh doanh mới), hiện thực hóa mô hình "Kiến trúc như một dịch vụ" (Architecture as a Service).

## V. Kết luận

Từ "tảng đá lớn" của kiến trúc Monolith đến những "viên gạch LEGO" của Microservices, cuộc tiến hóa kiến trúc kéo dài nhiều năm này về bản chất là lời đáp của công nghệ đối với nhu cầu nghiệp vụ: khi nghiệp vụ cần đổi mới linh hoạt, mở rộng đàn hồi và cô lập lỗi, Microservices đã ra đời.

Nó không chỉ là một bộ phương pháp thiết kế kiến trúc kỹ thuật, mà còn là tư duy thiết kế "chia để trị" (divide and conquer), thúc đẩy lập trình viên chuyển từ "xây dựng một ứng dụng đơn lẻ" sang "hệ sinh thái các dịch vụ".

Trong làn sóng Cloud Native và chuyển đổi số, kiến trúc Microservices đang mở rộng từ lĩnh vực Internet sang nhiều ngành công nghiệp rộng lớn hơn, trở thành con đường tất yếu trong quá trình nâng cấp kiến trúc công nghệ của doanh nghiệp.
