## 1. **Liên quan đến độ phức tạp nghiệp vụ:**

Về căn bản, việc tách khó bắt nguồn từ sự "tăng entropy" tích tụ qua nhiều năm phát triển của ứng dụng Monolith — logic nghiệp vụ, nợ kỹ thuật (technical debt), luồng dữ liệu và thiết kế đều bị gắn chặt (high coupling) với nhau, tạo thành một "quả cầu bùn khổng lồ" (Big Ball of Mud).

Hệ thống Monolith cũ kỹ gánh vác nhiều năm tiến hóa nghiệp vụ của công ty. Trải qua thời gian dài, mục đích thiết kế ban đầu của nhiều tính năng, các giải pháp tạm thời (workarounds), thậm chí cả những đoạn code đã bị bỏ dùng nhưng vẫn còn nằm đó mà chẳng ai biết nếu xóa đi sẽ xảy ra chuyện gì;

Nhiều năm phát triển khiến logic nghiệp vụ gắn chặt và ranh giới mờ nhạt. Quy tắc nghiệp vụ, quy trình và quản lý trạng thái nằm rải rác khắp các module, tạo thành "code mì Ý" (spaghetti code) với các phụ thuộc ngầm và luồng nghiệp vụ đan xen chằng chịt.

![“意大利面条式”代码](https://github.com/user-attachments/assets/10c96a16-9cc4-4d77-8171-0d6eb71df0c1)

Chưa kể: một số quy tắc nghiệp vụ ngầm bị thất lạc khi nhân sự nghỉ việc và cũng không có tài liệu ghi chép lại.

Chưa kể: một số yêu cầu khẩn cấp cần đưa lên môi trường chạy thật gấp nên được xử lý bằng giải pháp tạm thời, nhưng sau đó không được chỉnh sửa lại kịp thời, để lại những rủi ro tiềm ẩn khó lường.

Việc nhận diện các ranh giới năng lực nghiệp vụ rõ ràng, gắn kết cao và kết nối lỏng trở nên cực kỳ khó khăn. Cải tạo hệ thống đòi hỏi phải gánh rủi ro rất lớn.

**Hiện tượng biểu hiện:**

"Kéo một sợi tóc động cả cơ thể": một chỉnh sửa tưởng chừng độc lập có thể gây ra phản ứng dây chuyền không ngờ tới; ví dụ sửa một thư viện hàm dùng chung, chỉ động một chút code cũng có thể khiến các module khác phát sinh lỗi.

**Ảnh hưởng đến việc tách dịch vụ:**

Khó xác định ranh giới và độ hạt (granularity) hợp lý cho Microservices. Khi tách rất dễ cắt nhầm logic nghiệp vụ, dẫn đến các dịch vụ phải tương tác với nhau dày đặc và phức tạp chỉ để duy trì luồng nghiệp vụ cũ, rốt cuộc lại làm tăng độ phức tạp và độ trễ (latency).

## 2. **Độ phức tạp kỹ thuật:**

**Cơ sở dữ liệu dùng chung (Shared Database):**

Đây là một trong những rào cản kỹ thuật lớn nhất. Toàn bộ dữ liệu của hệ thống Monolith trước đây nằm tập trung trong một cơ sở dữ liệu duy nhất, giữa các bảng có rất nhiều khóa ngoại (foreign key), phép JOIN phức tạp và transaction. Tách dịch vụ đồng nghĩa với việc phải tách mô hình dữ liệu, xử lý bài toán nhất quán dữ liệu phân tán (distributed data consistency), tái cấu trúc tầng truy cập dữ liệu và triển khai giao dịch phân tán (distributed transaction).

**Mã nguồn gắn chặt (Tightly Coupled Code):**

Các class, module và thư viện phụ thuộc sâu vào nhau (gọi cứng/hardcoded, cấu hình, biến toàn cục, v.v.). Việc nhận diện và gỡ bỏ các phụ thuộc này rất tốn thời gian, công sức và dễ gây lỗi, đòi hỏi thời gian dài để phân tích và tách dần.

Nguyên nhân của sự gắn chặt là sau nhiều năm phát triển nghiệp vụ, tính năng ngày càng nhiều, code ngày càng phình to và sự phụ thuộc chéo cũng ngày càng dày đặc.

**Nợ kỹ thuật (Technical Debt):**

Nợ kỹ thuật tích tụ trong ứng dụng Monolith phức tạp gồm: thư viện và framework lỗi thời, code không theo chuẩn, thiếu kiểm thử tự động (test cases), v.v. Tất cả những vấn đề này đều sẽ bộc lộ trong quá trình tách Microservices và cần được giải quyết từng cái một.

**Độ phức tạp hạ tầng (Infrastructure Complexity):**

Microservices kéo theo một loạt công nghệ mới: khám phá dịch vụ (service discovery), trung tâm cấu hình (config center), API Gateway, truy vết phân tán (distributed tracing), tổng hợp log (log aggregation), container hóa, điều phối container (như Kubernetes/K8s), giám sát và cảnh báo (monitoring & alerting), v.v. Độ phức tạp khi triển khai, vận hành và gỡ lỗi tăng theo cấp số nhân.

**Giao tiếp mạng (Network Communication):**

Các lời gọi hàm cục bộ (local method calls) biến thành lời gọi qua mạng, phát sinh hàng loạt vấn đề mới như độ trễ, hết thời gian chờ (timeout), thử lại (retry), ngắt mạch (circuit breaking), suy giảm dịch vụ (degradation), tuần tự hóa/giải tuần tự hóa (serialization/deserialization), v.v.

**Ảnh hưởng đến việc tách dịch vụ:**

Chi phí và rủi ro cải tạo kỹ thuật cực lớn. Tách cơ sở dữ liệu chẳng khác nào "phẫu thuật tim", tách mã nguồn chẳng khác nào "bóc tách dây thần kinh". Đường cong học tập và gánh nặng bảo trì hạ tầng mới tăng vọt. Hiệu năng có thể suy giảm do chi phí mạng và điều phối phân tán.

## 3. **Độ phức tạp trong giao tiếp và hợp tác:**

**Điều chỉnh cơ cấu đội ngũ:**

Chuyển từ một đội ngũ lớn (hoặc các đội chia theo chức năng) sang nhiều đội ngũ nhỏ liên chức năng (cross-functional) chuyên trách từng miền nghiệp vụ (theo Định luật Conway) đòi hỏi cải cách tổ chức. Chi phí giao tiếp và phối hợp giữa các đội Microservices nhỏ độc lập tăng lên đáng kể.

> Việc điều chỉnh cơ cấu đội ngũ cũ thực chất còn hàm ẩn sự tái cấu trúc cơ cấu quyền lực cũ — một "sợi dây ngầm" vô hình không nhìn thấy được nhưng có thể là lực cản lớn nhất. Vì vậy việc triển khai Microservices từng bước thường cần lãnh đạo cấp cao như CTO trực tiếp đứng ra thúc đẩy.
> "Sợi dây ngầm" này tự động vận hành, tồn tại ngay trong bản chất con người.

**Định nghĩa và quản trị API (Interface Contract & Governance):**

Các dịch vụ cần hợp đồng API rõ ràng và ổn định. Việc định nghĩa, quản lý phiên bản (versioning), thông báo thay đổi và đảm bảo tương thích ngược trở thành thách thức then chốt. Thiếu quản trị hiệu quả sẽ khiến API hỗn loạn và tái diễn tình trạng gắn chặt giữa các dịch vụ.

**Quyền sở hữu và trách nhiệm (Ownership & Responsibility):**

Cần xác định rõ đội ngũ sở hữu (Owner team) và ranh giới trách nhiệm của từng dịch vụ (phát triển, kiểm thử, triển khai, vận hành, giám sát, xử lý sự cố), phải có định nghĩa rõ ràng và sự đồng thuận chung.

## 4. **Đánh mất sự thấu hiểu sâu sắc về nghiệp vụ:**

**Thất lạc tri thức:**

Yêu cầu nghiệp vụ ban đầu và các quyết định thiết kế có thể không được ghi chép đầy đủ, hoặc nhân sự chủ chốt đã nghỉ việc, dẫn đến hiểu sai hoặc mơ hồ về một số logic nghiệp vụ phức tạp. Điểm này tương tự phần độ phức tạp nghiệp vụ ở trên.

**Mô hình miền không rõ ràng:**

Trong Monolith có thể không tồn tại một mô hình miền rõ ràng được thiết kế bài bản; các khái niệm nghiệp vụ bị pha tạp, trách nhiệm không phân minh.

Khi tách sang kiến trúc Microservices, chúng ta cần hiểu sâu các khái niệm, quy trình và quy tắc nghiệp vụ để chuẩn bị cho việc phân chia ranh giới nghiệp vụ và thiết kế mô hình miền hợp lý.

Khi hiểu nghiệp vụ không rõ, việc tách dễ trở nên bất hợp lý — chẳng hạn tách dựa trên sự thuận tiện kỹ thuật hoặc chia theo bề nổi tính năng, thay vì dựa trên hiểu biết sâu về nghiệp vụ, năng lực nghiệp vụ và ngữ cảnh giới hạn (Bounded Context).

**Hệ quả của việc tách không hợp lý:**

Các dịch vụ sau khi tách không phản ánh đúng ranh giới năng lực nghiệp vụ, dẫn đến phụ thuộc vô lý hoặc trùng lặp logic giữa các dịch vụ, không xây dựng được kiến trúc Microservices thực sự hướng theo giá trị nghiệp vụ và mô hình miền.

## 5. **Một số vấn đề khác:**

- **Điều phối và cộng tác dịch vụ (Service Orchestration & Choreography):** Một yêu cầu nghiệp vụ có thể cần phối hợp qua nhiều dịch vụ mới hoàn tất. Làm sao điều phối các dịch vụ này một cách hiệu quả, tin cậy và nhất quán là một bài toán khó (Saga, Orchestration, Choreography).
- **Độ phức tạp cố hữu của hệ phân tán:** Phân vùng mạng (network partition), lỗi nút mạng (node failure), mất gói tin, lệch đồng hồ hệ thống là những thách thức vốn có của hệ phân tán — điều không tồn tại hoặc dễ xử lý trong Monolith.
- **Kiểm chứng hành vi đầu-cuối (End-to-End Verification):** Đảm bảo tổ hợp các Microservice sau khi tách cho hành vi tổng thể giống hệt thời Monolith (hoặc đáp ứng đúng yêu cầu nghiệp vụ mới) là rất khó, đòi hỏi hệ thống kiểm thử đầu-cuối và giám sát mạnh mẽ.
- **Đánh đổi giữa hiệu năng và tính nhất quán dữ liệu:** Trong môi trường phân tán, cái giá của tính nhất quán mạnh (strong consistency) rất đắt (độ trễ cao, tính sẵn sàng thấp). Làm sao đạt được tính nhất quán cuối cùng (eventual consistency) trong phạm vi nghiệp vụ chấp nhận được đòi hỏi thiết kế tỉ mỉ.
- **Vấn đề tổ hợp dịch vụ:** Dù từng dịch vụ được chia hợp lý, nếu cách tổ hợp chúng không tốt thì hệ thống tổng thể vẫn có thể kém tin cậy, hiệu năng thấp, dữ liệu sai lệch hoặc đứt gãy luồng nghiệp vụ, làm xấu trải nghiệm người dùng.

## Một số phương pháp giải quyết:

Dưới đây là tóm tắt các phương pháp giải quyết.

### 1. **Ứng phó độ phức tạp nghiệp vụ & nâng cao sự thấu hiểu nghiệp vụ:**

   - **Domain-Driven Design (DDD):** **Đây là phương pháp luận cốt lõi!** Dành thời gian phân tích miền sâu sắc, nhận diện ngữ cảnh giới hạn (Bounded Context), xây dựng mô hình miền rõ ràng (Entity, Value Object, Aggregate, Domain Service, Domain Event). Đây là nền tảng lý thuyết để tách Microservices, đảm bảo ranh giới dịch vụ khớp với năng lực nghiệp vụ.
   - **Event Storming (Bão sự kiện):** Tổ chức workshop liên chức năng (chuyên gia nghiệp vụ, product, dev, QA), rà soát quy trình nghiệp vụ, command, event, policy và aggregate từ góc nhìn hướng sự kiện để nhanh chóng xác định Bounded Context và ranh giới dịch vụ tiềm năng.
   - **Tách tăng dần (Incremental Decomposition):** **Tuyệt đối tránh tách theo kiểu "Big Bang"!** Tách "Big Bang" là việc cố gắng tách toàn bộ module chức năng thành Microservices trong một lần duy nhất thay vì tiến hóa từng bước. Cách này thường đẩy độ phức tạp lên quá cao, khó kiểm soát và phát sinh nhiều sự cố ngoài ý muốn; dễ tách cả những module vốn không phù hợp để tách. Hãy áp dụng **mẫu Strangler Fig** (xây dựng dịch vụ mới bên ngoài hệ thống cũ và thay thế dần chức năng cũ) hoặc **mô hình chạy song song cũ-mới**. Ưu tiên tách các miền con có giá trị cao, ít phụ thuộc và ranh giới rõ ràng trước (như thanh toán, thông báo), rồi tiến dần từ rìa vào lõi.
   - **Ánh xạ năng lực nghiệp vụ (Business Capability Mapping):** Phân tích các năng lực nghiệp vụ cốt lõi của tổ chức, ánh xạ các tính năng của Monolith vào những năng lực đó làm cơ sở ứng viên để tách dịch vụ.
   - **Tài liệu hóa và quản lý tri thức:** Yêu cầu bắt buộc ghi chép chi tiết các quyết định tách dịch vụ, hợp đồng dịch vụ và mô hình miền. Xây dựng kho tri thức và cộng đồng nội bộ để thúc đẩy chia sẻ và kế thừa kiến thức.

### 2. **Ứng phó độ phức tạp kỹ thuật:**

   - **Chiến lược tách cơ sở dữ liệu:**
     * **Ưu tiên tách theo chiều dọc:** Tách các bảng thuộc các miền nghiệp vụ khác nhau sang các database instance hoặc schema độc lập.
     * **Tách dữ liệu hướng theo mô hình miền:** Mỗi Microservice sở hữu cơ sở dữ liệu riêng, chỉ chứa dữ liệu cần cho Aggregate của nó. Cấm các dịch vụ truy cập trực tiếp vào database của nhau.
     * **Đồng bộ dữ liệu và tính nhất quán cuối cùng:** Dùng Domain Event + Message Queue (như Kafka) để đồng bộ thay đổi dữ liệu. Áp dụng mẫu Saga để quản lý giao dịch liên dịch vụ. Cân nhắc thận trọng các yêu cầu về tính nhất quán mạnh.
     * **API Composition / CQRS:** Đối với các truy vấn cần dữ liệu xuyên miền, sử dụng API Composition (tổng hợp qua lời gọi dịch vụ) hoặc CQRS (tách biệt trách nhiệm lệnh và truy vấn) để tránh JOIN phân tán.

   - **Chiến lược tách mã nguồn:**
     * **Đảo ngược phụ thuộc (Dependency Inversion):** Đưa interface vào sử dụng, phụ thuộc vào trừu tượng hóa thay vì triển khai cụ thể.
     * **Modular Monolith (Monolith mô-đun hóa):** Trước khi tách vật lý, hãy ép buộc mô-đun hóa ngay bên trong Monolith (interface rõ ràng, cấm phụ thuộc không cần thiết xuyên module) để chuẩn bị cho bước tách dịch vụ.
     * **Tái cấu trúc mã nguồn (Refactoring):** Liên tục refactor để loại bỏ sự gắn chặt (như trạng thái toàn cục, phương thức tĩnh).

   - **Đón nhận Cloud-Native và chuỗi công cụ trưởng thành:**
     * **Infrastructure as Code (IaC):** Dùng Terraform, Pulumi để tự động hóa quản lý hạ tầng.
     * **Container hóa và điều phối:** Docker + Kubernetes trở thành tiêu chuẩn, đơn giản hóa triển khai, co giãn và vận hành.
     * **Service Mesh:** Istio, Linkerd xử lý độ phức tạp giao tiếp giữa các dịch vụ (cân bằng tải, ngắt mạch, thử lại, telemetry).
     * **Khả năng quan sát (Observability):** Log tập trung (ELK, Loki), giám sát chỉ số (Prometheus, Grafana), truy vết phân tán (Jaeger, Zipkin) là những thành phần bắt buộc.
     * **Kiểm thử tự động:** Tăng mạnh độ phủ và mức độ tự động hóa cho unit test, integration test (kiểm thử ranh giới dịch vụ), contract test (Pact, Spring Cloud Contract), component test và end-to-end test.

   - **Đưa công nghệ mới vào từng bước:** Không thay thế toàn bộ tech stack cùng một lúc. Ưu tiên giải quyết những điểm đau nhất trước, rồi mới dần áp dụng container hóa, service mesh, v.v.

### 3. **Ứng phó độ phức tạp trong giao tiếp và hợp tác:**

   - **Thích ứng theo Định luật Conway:** **Điều chỉnh cơ cấu tổ chức cho khớp với kiến trúc mục tiêu.** Xây dựng các "đội ngũ hai chiếc bánh pizza" liên chức năng, full-stack, nắm trọn vòng đời của dịch vụ.
   - **Hợp đồng API và quản trị rõ ràng:**
     * **Định nghĩa tiêu chuẩn:** Dùng đặc tả OpenAPI/Swagger cho REST API, dùng AsyncAPI cho API bất đồng bộ. Quản lý phiên bản chặt chẽ (Semantic Versioning).
     * **Kiểm thử hợp đồng (Contract Testing):** Bắt buộc áp dụng Consumer-Driven Contract Testing để đảm bảo bên cung cấp và bên tiêu thụ đồng nhất kỳ vọng, ngăn ngừa thay đổi phá vỡ tương thích (breaking changes).
     * **API Gateway:** Đóng vai trò điểm vào thống nhất, xử lý định tuyến, xác thực, giới hạn lưu lượng, ghi log và che giấu cấu trúc dịch vụ nội bộ.
     * **Danh mục/Trung tâm đăng ký dịch vụ (Service Catalog / Registry):** Hỗ trợ khám phá dịch vụ và quản lý metadata.

   - **Xác định rõ quyền sở hữu và thay đổi văn hóa:** Mỗi dịch vụ phải có đội Owner rõ ràng chịu trách nhiệm "từ lúc khai sinh đến khi nghỉ hưu". Thúc đẩy văn hóa DevOps, cùng chia sẻ trách nhiệm và phản hồi nhanh.
   - **Cải thiện cơ chế giao tiếp:** Tổ chức họp đồng bộ liên đội định kỳ, chia sẻ kỹ thuật, tạo kênh giao tiếp chung. Khuyến khích văn hóa cộng tác thay vì đổ lỗi.

### 4. **Đảm bảo tổ hợp đúng đắn sau khi tách:**

   - **Thiết kế kỹ lưỡng tương tác giữa các dịch vụ:**
     * **Đồng bộ vs Bất đồng bộ:** Ưu tiên giao tiếp bất đồng bộ hướng sự kiện (Message Queue) để tăng tính tách rời và khả năng chịu lỗi. Chỉ dùng lời gọi đồng bộ (REST, gRPC) khi thực sự cần thiết.
     * **Mẫu Saga:** Là lựa chọn hàng đầu để quản lý giao dịch phân tán liên dịch vụ; cần hiểu rõ độ phức tạp của các giao dịch bù trừ (compensating transactions).
     * **Tránh Monolith phân tán:** Cảnh giác với tình trạng gọi dịch vụ quá dày đặc và phụ thuộc vòng tròn. Cốt lõi của tách dịch vụ là gắn kết cao, kết nối lỏng.

   - **Chiến lược kiểm thử mạnh mẽ:**
     * **Kiểm thử đầu-cuối (End-to-End Test):** Bao phủ các hành trình người dùng và luồng nghiệp vụ then chốt. Tuy nhiên cần kiểm soát số lượng hợp lý (tốn kém và dễ vỡ), ưu tiên dựa nhiều hơn vào các tầng kiểm thử bên dưới.
     * **Chaos Engineering:** Chủ động tiêm lỗi vào môi trường production hoặc tương đương production (như độ trễ mạng, sập dịch vụ) để kiểm chứng khả năng phục hồi và chịu lỗi của hệ thống.

   - **Giám sát và cảnh báo toàn diện:**
     * **Các chỉ số vàng (Golden Signals):** Giám sát độ trễ (latency), lưu lượng (traffic), tỷ lệ lỗi (error rate) và mức độ bão hòa (saturation) của từng dịch vụ.
     * **Truy vết phân tán (Distributed Tracing):** Theo dõi trọn vẹn đường đi của một request qua các dịch vụ để nhanh chóng định vị điểm nghẽn hiệu năng và điểm lỗi.
     * **Giám sát chỉ số nghiệp vụ:** Theo dõi xem các luồng nghiệp vụ cốt lõi có hoàn tất bình thường không (ví dụ tỷ lệ tạo đơn hàng thành công).
     * **Cảnh báo thông minh:** Thiết lập ngưỡng cảnh báo chính xác, có ý nghĩa, tránh bão cảnh báo (alert fatigue).

   - **Mô hình hóa và tối ưu hiệu năng:** Kiểm thử và mô hình hóa hiệu năng trên các đường dẫn quan trọng (critical paths), tối ưu số lần gọi mạng, tuần tự hóa dữ liệu và chiến lược cache.

## Tổng kết:

Việc tách từ Monolith sang Microservices là một công trình kỹ thuật hệ thống phức tạp, về bản chất là **sự chuyển đổi đồng bộ của kiến trúc nghiệp vụ, kiến trúc kỹ thuật và cơ cấu tổ chức**. Độ khó của nó bắt nguồn từ:

- **Gỡ bỏ gánh nặng lịch sử:** Tiến hành bóc tách như phẫu thuật ngoại khoa đối với logic nghiệp vụ và triển khai kỹ thuật gắn chặt tích tụ qua nhiều năm.
- **Đối mặt độ phức tạp hệ phân tán:** Bước từ thế giới Monolith tương đối đơn giản sang thế giới hệ phân tán đầy bất định.
- **Thay đổi tổ chức và văn hóa:** Đòi hỏi sự chuyển biến căn bản trong cơ cấu đội ngũ, cách thức cộng tác và quy trình phát triển/vận hành.

**Các yếu tố then chốt để tách Microservices thành công:**

- 1. **Hướng theo nghiệp vụ, mô hình miền đi trước:** Hiểu sâu nghiệp vụ và quy trình, xây dựng mô hình nghiệp vụ và mô hình miền có ranh giới rõ ràng, dùng DDD làm kim chỉ nam cho việc tách dịch vụ.
- 2. **Chia để trị, lặp lại từng bước:** Áp dụng chiến lược tách tăng dần và tiến hóa, ưu tiên giải quyết điểm đau trước, triển khai từng bước nhỏ và chắc chắn.
- 3. **Đầu tư hạ tầng, trao quyền bằng công cụ:** Xây dựng nền tảng CI/CD tự động hóa mạnh mẽ, khả năng quan sát, nền tảng triển khai/vận hành và kiểm thử; thúc đẩy DevOps.
- 4. **Tổ chức thích ứng, văn hóa nâng đỡ:** Điều chỉnh cơ cấu đội ngũ phù hợp với phát triển Microservices, xây dựng văn hóa kỹ sư cộng tác, hỗ trợ lẫn nhau và cùng chịu trách nhiệm.
- 5. **Xây dựng chất lượng từ bên trong, ưu tiên khả năng chịu lỗi:** Đưa kiểm thử, giám sát và thiết kế chịu lỗi xuyên suốt toàn bộ quá trình.

Không có viên đạn bạc (silver bullet) nào cả — chỉ có sự đầu tư bền bỉ, quyết định thận trọng, lặp lại và học hỏi liên tục mới có thể làm chủ thành công hành trình chuyển đổi từ kiến trúc Monolith phức tạp sang kiến trúc Microservices.
