# Phân tích toàn diện các phương pháp, framework kỹ thuật và nền tảng Service Governance trong Microservices

## 1. Lời nói đầu

Service Governance trong microservices sử dụng một loạt phương pháp và bộ công cụ kỹ thuật để quản lý độ tin cậy và tính ổn định của dịch vụ, đảm bảo hệ thống vận hành bền vững và ổn định.

## 2. Phân loại các phương pháp và nền tảng Service Governance thường dùng

### Các phương pháp Service Governance thường dùng

Dựa theo chức năng, các phương pháp Service Governance có thể được chia thành các nhóm sau:

- **Chịu lỗi và phục hồi (Fault Tolerance & Recovery)**: Tập trung vào việc phát hiện và xử lý sự cố, ngăn lỗi lan truyền. Các phương pháp chính gồm Circuit Breaking (ngắt mạch), Degradation (giảm cấp), Retry & Timeout (thử lại và quá hạn), và Service Isolation (cô lập dịch vụ).
- **Kiểm soát lưu lượng (Traffic Control)**: Quản lý lưu lượng request, ngăn quá tải. Các phương pháp chính gồm Rate Limiting (giới hạn lưu lượng), System Adaptation (tự thích ứng hệ thống) và Load Balancing (cân bằng tải).
- **Giám sát và quan sát (Monitoring & Observability)**: Theo dõi các chỉ số qua hệ thống monitoring và quan sát sâu tình trạng hệ thống qua APM, Distributed Tracing và metrics monitoring.
- **Kiểm thử phòng ngừa (Preventive Testing)**: Chủ động phát hiện vấn đề tiềm ẩn và kiểm thử hệ thống microservices thông qua Health Check và Chaos Engineering.

### Nền tảng công cụ quản trị

- **Quản lý tài nguyên (Resource Management)**: Cô lập dịch vụ hoặc tài nguyên, giới hạn phạm vi ảnh hưởng của lỗi. Phương pháp chính gồm quản lý tài nguyên bằng Docker và Kubernetes.
- **Nền tảng quản trị hợp nhất (Unified Governance Platform)**: Service Mesh như Istio, API Gateway (Nginx), nền tảng Service Governance như PolarisMesh.

## 3. Giải thích chi tiết các phương pháp Service Governance thường dùng

### 3.1 Nhóm chịu lỗi và phục hồi (Fault Tolerance & Recovery)

#### 1. Service Circuit Breaking (Ngắt mạch dịch vụ)

Trong hệ thống phân tán, lỗi khi gọi giữa các dịch vụ — như chập chờn mạng (network jitter), dịch vụ sập hoặc phản hồi quá chậm — là điều bình thường chứ không phải ngoại lệ. Nếu một dịch vụ ứng dụng liên tục gọi tới một dịch vụ downstream đang gặp sự cố, các tài nguyên quan trọng của chính nó (thread, bộ nhớ, kết nối database) có thể nhanh chóng bị cạn kiệt, đẩy lỗi ngược lên upstream và gây ra hiện tượng **hiệu ứng tuyết lở (cascading failure)**.

Để ngăn hiệu ứng tuyết lở, ta cần một cơ chế giúp **thất bại nhanh (fail fast)** và chặn phản ứng dây chuyền. Mẫu thiết kế **Circuit Breaker** là một cơ chế bảo vệ cực kỳ quan trọng, lấy cảm hứng từ “cầu chì” trong kỹ thuật điện: khi dòng điện quá lớn, cầu chì sẽ tự đứt để bảo vệ toàn bộ mạch điện khỏi bị cháy.

Tư tưởng cốt lõi của Circuit Breaker có thể tóm gọn như sau:

> Liên tục giám sát kết quả các lời gọi tới một dịch vụ cụ thể. Khi tỷ lệ lỗi (hoặc tỷ lệ slow call) vượt quá ngưỡng định trước, Circuit Breaker sẽ tự động “nhảy cầu dao” (trip), và trong một khoảng thời gian tiếp theo sẽ lập tức từ chối mọi request gửi tới dịch vụ đó, chuyển thẳng sang thực thi logic fallback đã thiết lập.

**Chi tiết cơ chế ngắt mạch dịch vụ:**

Khi tỷ lệ lỗi khi gọi dịch vụ downstream (timeout, exception...) trong một khoảng thời gian nhất định vượt ngưỡng, Circuit Breaker chuyển từ trạng thái **Closed (Đóng)** sang **Open (Mở)**. Ở trạng thái Open, mọi request gửi tới downstream đều bị chặn ngay lập tức, không còn gọi thực tế nữa mà trả về nhanh một lỗi hoặc dữ liệu dự phòng. Điều này giúp tránh lãng phí tài nguyên và cho dịch vụ downstream có khoảng thời gian “nghỉ thở” quý giá để tự phục hồi.

Sau một khoảng thời gian, Circuit Breaker chuyển sang trạng thái **Half-Open (Nửa mở)**, cho phép một lượng nhỏ request đi qua. Nếu các request “thăm dò” này thành công, chứng tỏ dịch vụ downstream đã hồi phục và Circuit Breaker quay lại trạng thái **Closed**; ngược lại, nếu vẫn thất bại, nó quay trở lại trạng thái **Open**. Cơ chế này đảm bảo tính đàn hồi và khả năng tự phục hồi cho dịch vụ.

Xem chi tiết hơn tại bài viết: [服务治理：熔断器介绍以及hystrix-go的使用](https://www.cnblogs.com/jiujuan/p/17327387.html)

**Các tình huống ứng dụng điển hình:**

Circuit Breaking không áp dụng cho mọi trường hợp; các kịch bản điển hình gồm:

- **Dịch vụ phụ thuộc rõ ràng không khả dụng**: Khi qua monitoring hoặc log biết chắc một dịch vụ downstream (như dịch vụ điểm thưởng) đã sập hoàn toàn, Circuit Breaker can thiệp nhanh để dịch vụ đơn hàng upstream không chờ vô hạn và bị ứ đọng request.
- **Dịch vụ phụ thuộc có độ trễ cao**: Database hoặc API bên thứ ba phản hồi cực chậm làm thread pool của bên gọi bị treo hàng loạt. Circuit Breaker giúp giải phóng thread nhanh chóng, đảm bảo bên gọi vẫn hoạt động cơ bản.
- **Gọi dịch vụ bên thứ ba không kiểm soát được**: Khi gọi cổng thanh toán, API bản đồ... ngoài tầm kiểm soát, Circuit Breaker là lớp phòng thủ bắt buộc để tránh sự bất ổn của bên thứ ba kéo sập nghiệp vụ cốt lõi.
- **Dung lượng dịch vụ downstream đã bão hòa**: Khi downstream đang quá tải, tiếp tục gửi request chỉ làm tình hình tồi tệ hơn. Circuit Breaker tạo ra một “thời gian làm mát” (cool-down period) để bảo vệ nó.

**Lưu ý khi sử dụng:**

- **Kết hợp với chiến lược Degradation (giảm cấp)**: Ngắt mạch bản chất chỉ là “từ chối request”; điều quan trọng hơn là phải có **logic fallback** phía sau để cung cấp dịch vụ có suy giảm nhưng vẫn dùng được cho người dùng (ví dụ trả về dữ liệu cache, trang tĩnh hoặc thông báo xếp hàng).
- **Thiết lập timeout và retry hợp lý**: Circuit Breaker phải đi cùng timeout hợp lý. Đồng thời phải cực kỳ thận trọng với retry, vì retry dồn dập ở sát ngưỡng ngắt mạch sẽ gia tăng áp lực lên hệ thống, gây ra **“bão retry” (retry storm)**.
- **Phân biệt lỗi nghiệp vụ và lỗi hệ thống**: Thông thường chỉ kích hoạt ngắt mạch với lỗi cấp hệ thống (lỗi mạng, timeout); các lỗi logic nghiệp vụ (như “tên người dùng không tồn tại”) không nên tính vào thống kê ngắt mạch.
- **Trực quan hóa và cảnh báo**: Mọi thay đổi trạng thái của Circuit Breaker (đặc biệt từ `CLOSED` sang `OPEN`) phải được giám sát và cảnh báo rõ ràng để Dev/Ops phát hiện và can thiệp ngay lập tức.

#### 2. Service Degradation (Giảm cấp dịch vụ)

Trong quá trình vận hành hệ thống phân tán, ta luôn đối mặt với một thực tế: tài nguyên là hữu hạn, còn sự cố là không thể tránh khỏi.

Khi hệ thống quá tải, dịch vụ phụ thuộc ngừng hoạt động hoặc có lưu lượng đột biến, ngay cả khi đã có Circuit Breaker và Rate Limiting, hệ thống vẫn có thể rơi vào trạng thái “suy giảm sức khỏe”. Lúc này ta phải đánh đổi: để cả hệ thống sụp đổ vì một vài thành phần lỗi, hay chủ động hy sinh một phần chức năng phụ để bảo vệ tính liên tục của nghiệp vụ cốt lõi?

**Service Degradation** chính là câu trả lời — tuyến phòng thủ vững chắc cuối cùng giúp hệ thống cốt lõi tiếp tục tồn tại và phục vụ khi xảy ra sự cố cục bộ.

Service Degradation là chiến lược hy sinh chức năng không cốt lõi để đảm bảo tính sẵn sàng cho chức năng cốt lõi. Nó được kích hoạt trong hai trường hợp: **giảm cấp thụ động (passive degradation)** và **giảm cấp chủ động (active degradation)**.

- **Giảm cấp thụ động**: Thường được kích hoạt bởi sự kiện lỗi như Circuit Breaker mở hoặc timeout. Ví dụ: khi gọi dịch vụ gợi ý thất bại, trang web có thể tạm ẩn mục “Có thể bạn thích” mà không ảnh hưởng đến việc xem chi tiết sản phẩm.
- **Giảm cấp chủ động**: Là quyết định nghiệp vụ, thường dùng vào mùa cao điểm như lễ hội mua sắm Double 11 — chủ động tạm tắt bình luận sản phẩm hoặc tra cứu điểm thưởng để dồn toàn lực cho luồng đặt hàng và thanh toán cốt lõi.

**Các chiến lược Service Degradation:**

1. **Theo cách thức kích hoạt**

- **Giảm cấp thủ công (Manual Degradation)**: Dev/Ops kích hoạt qua console quản trị, trung tâm cấu hình hoặc API. Thường dùng cho các tình huống dự đoán trước, như trước giờ mở bán flash sale.
- **Giảm cấp tự động (Automatic Degradation)**: Hệ thống tự kích hoạt dựa trên quy tắc định sẵn khi:
  - Trạng thái Circuit Breaker chuyển sang `OPEN`.
  - Chỉ số hệ thống vượt ngưỡng (ví dụ CPU > 90%, RT trung bình > 3000ms).
  - Monitoring phát hiện dịch vụ phụ thuộc không khả dụng.

2. **Theo thao tác đọc/ghi và chức năng**

- **Giảm cấp dịch vụ đọc (Read Degradation)**: Áp dụng cho các thao tác truy vấn.
  - *Trả về dữ liệu cache*: Khi DB hoặc downstream không khả dụng, trả về dữ liệu cũ đã cache (ví dụ điểm đánh giá sản phẩm từ ngày hôm qua).
  - *Trả về giá trị tĩnh/mặc định*: Trả về ngay giá trị mặc định (ví dụ tạm hiển thị hạng thành viên “Thường”, danh sách gợi ý mặc định).
  - *Trả về kết quả rỗng*: Trải nghiệm tốt hơn việc báo lỗi (ví dụ ẩn luôn khối “Có thể bạn thích”).
- **Giảm cấp dịch vụ ghi (Write Degradation)**:
  - *Chuyển đồng bộ thành bất đồng bộ*: Đẩy request ghi vào Message Queue hoặc thread pool xử lý bất đồng bộ, trả về ngay “Yêu cầu đã được tiếp nhận, đang xử lý” (ví dụ cộng điểm sau khi đặt hàng, ghi log).
  - *Đơn giản hóa luồng*: Bỏ qua các bước không bắt buộc (ví dụ khi đăng ký tài khoản tạm bỏ qua bước gửi email chào mừng).
  - *Ghi log và bù dữ liệu sau (compensation)*: Lưu thao tác ghi vào file cục bộ hoặc DB, chờ hệ thống phục hồi rồi xử lý bù.
- **Giảm cấp chức năng (Feature Degradation)**: Tắt hẳn một chức năng không cốt lõi. Ví dụ: nền tảng video vào giờ cao điểm hạ chất lượng phát mặc định từ 1080P xuống 720P.

3. **Các chiến lược khác**

- Giảm cấp theo nhiều chiều: theo API, theo nhóm người dùng (ưu tiên giảm cấp người dùng miễn phí trước), theo khu vực địa lý, v.v.

**Lưu ý khi sử dụng Service Degradation:**

1. **Lập kế hoạch trước: xây dựng phương án giảm cấp rõ ràng**
   - *Xác định luồng cốt lõi và không cốt lõi*: Phải thống nhất với bộ phận nghiệp vụ đâu là chức năng bắt buộc (giao dịch, thanh toán) và đâu là chức năng có thể tạm gác (gợi ý, đánh giá).
   - *Thiết kế trải nghiệm người dùng thân thiện*: Không nên im lặng hoàn toàn; đôi khi cần thông báo phù hợp như “Hệ thống đang bận, tạm hiển thị dữ liệu đã lưu” để trải nghiệm tốt hơn báo lỗi thô.
   - *Rà soát và diễn tập phương án*: Giống như diễn tập phòng cháy chữa cháy, định kỳ kiểm tra và chạy thử phương án giảm cấp để chắc chắn nó hoạt động khi cần.
2. **Kiểm soát trong sự cố: chính xác và có thể điều khiển**
   - *Giảm cấp phân tầng (layered degradation)*: Tránh “cắt một nhát hết sạch”. Có thể chia nhiều cấp độ:
     - Cấp 1: Tắt A/B testing, một phần gợi ý cá nhân hóa.
     - Cấp 2: Tắt hệ thống đánh giá, hỏi đáp.
     - Cấp 3: Bất đồng bộ hóa thao tác ghi, thao tác đọc chỉ trả về cache.
   - *Cấu hình động*: Công tắc và chính sách giảm cấp phải quản lý qua Config Center, hỗ trợ đẩy thay đổi thời gian thực mà không cần khởi động lại dịch vụ.
   - *Kiểm soát chi tiết (fine-grained)*: Hỗ trợ giảm cấp theo API, nhóm người dùng, khu vực, v.v.
3. **Khôi phục sau sự cố: có thể đảo ngược và đảm bảo toàn vẹn dữ liệu**
   - *Khôi phục thủ công và tự động*: Khi áp lực hệ thống giảm, khôi phục dịch vụ từng bước có kế hoạch (thủ công hoặc theo quy tắc tự động khi chỉ số về mức bình thường).
   - *Bù dữ liệu và nhất quán dữ liệu*: Với giảm cấp ghi (đặc biệt khi bất đồng bộ hóa), bắt buộc phải thiết kế cơ chế bù dữ liệu tin cậy để các “tác vụ chờ” được xử lý đầy đủ sau khi hệ thống phục hồi.

#### 3. Service Isolation (Cô lập dịch vụ)

Trong kiến trúc microservices, các dịch vụ liên kết thành chuỗi gọi phức tạp. Nếu không có cơ chế cô lập hợp lý, sự cố ở một dịch vụ có thể kéo sập cả hệ thống — biểu hiện qua thread pool đầy, cạn kết nối, tranh chấp CPU/RAM gay gắt và cuối cùng làm tê liệt toàn bộ luồng.

Do đó, mục tiêu của Service Isolation và quản trị tài nguyên là phân chia rõ ràng tài nguyên hữu hạn, ngăn lỗi cục bộ biến thành thảm họa toàn cục.

**Tư tưởng cốt lõi của Service Isolation:**

Chia tài nguyên hệ thống (thread, CPU, bộ nhớ...) thành nhiều đơn vị độc lập và phân bổ các dịch vụ hoặc tác vụ khác nhau vào từng đơn vị riêng biệt để tránh ảnh hưởng lẫn nhau. Khi một dịch vụ gặp lỗi làm cạn kiệt tài nguyên trong đơn vị của nó, tài nguyên ở các đơn vị khác vẫn khả dụng, qua đó khoanh vùng phạm vi ảnh hưởng của lỗi và ngăn hiệu ứng tuyết lở cấp hệ thống.

<img width="475" height="148" alt="资源隔离单元化" src="https://github.com/user-attachments/assets/ff5240b1-1139-421a-abdf-e3e9a88e90fa" />

Tư tưởng này tương tự thiết kế **“khoang kín nước” (bulkhead)** trên tàu thủy: con tàu được chia thành nhiều khoang kín nước độc lập. Dù một khoang bị thủng và ngập nước, các khoang còn lại vẫn tạo đủ lực nổi để con tàu không bị chìm.

Hình minh họa khoang kín nước (nguồn: Baidu Baike / 混知漫画):

<img width="671" height="710" alt="水密隔舱" src="https://github.com/user-attachments/assets/25b5cff8-8a28-4e38-9aab-1ae82603661f" />

**Các chiến lược Service Isolation:**

1. **Cô lập Thread Pool (Thread Pool Isolation)**

Cấp cho mỗi dịch vụ (hoặc nhóm dịch vụ) một thread pool riêng biệt. Mọi lời gọi tới dịch vụ đó chỉ chạy trong thread pool dành riêng của nó, hoàn toàn tách biệt với các dịch vụ khác.

Cách triển khai:
- **Cô lập bằng Thread Pool**: Cấp thread pool riêng cho từng lời gọi dịch vụ; request quá hạn sẽ bị loại bỏ nhanh.
- **Cô lập bằng Semaphore**: Giới hạn số lượng lời gọi đồng thời, phù hợp với thao tác nhẹ và thời gian thực thi ngắn.

Công cụ thường dùng:
- Hystrix (cài đặt cô lập thread pool kinh điển)
- Resilience4j (cung cấp chế độ cô lập dựa trên semaphore)
- Spring Boot (tùy chỉnh chiến lược thread pool qua `ThreadPoolTaskExecutor`)

2. **Cô lập Connection Pool (Connection Pool Isolation)**

Tạo các connection pool riêng cho các dịch vụ hoặc mục đích khác nhau. Ví dụ phổ biến nhất là tách biệt datasource connection pool cho DB đọc và DB ghi, cũng như tách HTTP connection pool — ngăn các truy vấn chậm làm cạn kiệt toàn bộ kết nối DB và ảnh hưởng thao tác ghi cốt lõi.

3. **Cô lập theo nhóm dịch vụ và tài nguyên (Service Group & Resource Isolation)**

Phân chia instance dịch vụ thành các cluster hoặc nhóm khác nhau ở mức vật lý hoặc logic. Ví dụ: triển khai cluster cấu hình cao riêng cho dịch vụ giao dịch cốt lõi, và cluster cấu hình thấp hơn cho hệ thống quản trị nội bộ. Thường thực hiện qua API Gateway và tầng Service Mesh.

Ngoài ra, Docker và Kubernetes cung cấp nhiều khả năng cô lập tài nguyên và tiến trình như giới hạn CPU/RAM tối thiểu cho container, cô lập tiến trình mức OS (như `cgroups`), cũng như cô lập ở cấp Pod và Namespace.

<img width="371" height="219" alt="负载均衡与单元化" src="https://github.com/user-attachments/assets/fdcc6147-4f7c-45e1-853d-ba90b8ed754f" />

**Lưu ý khi sử dụng:**

- **Thiết lập tham số cô lập hợp lý**:
  - *Kích thước thread pool*: Không phải càng lớn càng tốt. Có thể tham khảo công thức: `Số thread = Số core CPU * Tỷ lệ sử dụng CPU mục tiêu * (1 + Thời gian chờ TB / Thời gian tính toán TB)`, đồng thời hiệu chỉnh theo kết quả load test.
  - *Kích thước semaphore*: Cũng cần load test để tìm mức đồng thời hợp lý (thường lớn hơn một chút so với số request đồng thời trung bình của dịch vụ).
- **Kết hợp linh hoạt các chiến lược cô lập**:
  - Với dịch vụ phụ thuộc nhanh và ổn định (như local cache): dùng cô lập bằng semaphore.
  - Với dịch vụ phụ thuộc chậm và kém ổn định (như HTTP API bên thứ ba): dùng cô lập bằng thread pool.
  - Với nghiệp vụ cốt lõi và database: dùng cô lập theo cluster và connection pool.
- **Phối hợp chặt chẽ với Circuit Breaker**: Khi thread pool đầy hoặc semaphore cạn kiệt, đó chính là tín hiệu lỗi rõ ràng — nên kích hoạt Circuit Breaker mở ngay để tránh retry và xếp hàng ồ ạt.
- **Giám sát và cảnh báo đầy đủ**: Theo dõi chặt các chỉ số của từng đơn vị cô lập:
  - *Thread pool*: số thread đang hoạt động, độ dài hàng đợi, số request bị từ chối.
  - *Semaphore*: số đồng thời hiện tại, số thread đang chờ, số bị từ chối.
  Khi các chỉ số bất thường (ví dụ liên tục từ chối request) phải cảnh báo ngay.

#### 4. Timeout và Retry (Quá hạn và thử lại)

Trong hệ thống phân tán, mạng luôn không đáng tin cậy. Lập trình viên thường mắc sai lầm khi giả định mạng ổn định, độ trễ bằng 0 và băng thông vô hạn. Thực tế là lời gọi mạng có thể thất bại, quá hạn hoặc trả về kết quả không xác định.

Timeout và Retry là tuyến phòng thủ cơ bản nhất trước sự bất định đó:
- **Timeout**: Đặt một giới hạn thời gian rõ ràng cho mọi thao tác mạng. Nếu hết thời gian mà chưa hoàn thành, coi như thất bại ngay lập tức và giải phóng tài nguyên (thread, connection) để tránh chờ vô hạn. Cốt lõi là **giới hạn thiệt hại**.
- **Retry**: Thừa nhận rằng một số lỗi chỉ mang tính tạm thời (chập chờn mạng thoáng qua, downstream GC ngắn hạn) và tự động gửi lại request để tăng khả năng thành công.

Hai cơ chế này phải đi cùng nhau: retry mà không có timeout là cực kỳ nguy hiểm, còn timeout mà không có retry đôi khi lại quá mong manh.

**Cơ chế Timeout:**

Bản chất của timeout là sự đánh đổi giữa “nhận được kết quả thành công” và “tránh chờ đợi quá lâu”. Cần thiết lập timeout ở mọi khâu của lời gọi phân tán:
- Client call timeout: thời gian tối đa cho toàn bộ lời gọi RPC/HTTP.
- Connection timeout: thời gian tối đa để thiết lập kết nối TCP với downstream.
- Socket read timeout: thời gian chờ tối đa để đọc dữ liệu từ kết nối đã mở.
- Database query timeout: thời gian tối đa để thực thi một câu lệnh SQL.

Khi timeout xảy ra, bên gọi phải hủy chờ ngay, giải phóng tài nguyên và đánh dấu request thất bại (kết quả này có thể được đưa vào thống kê của Circuit Breaker hoặc kích hoạt fallback). Timeout toàn cục nên lớn hơn tổng timeout các thành phần con (ví dụ: connection timeout + read timeout).

**Cơ chế Retry:**

- **Simple Retry (thử lại đơn giản)**: Khi lỗi xảy ra, lập tức thử lại một số lần cố định. Nhược điểm: rất dễ gây **bão retry (retry storm)**. Nếu downstream chậm vì quá tải, retry tức thì sẽ đổ thêm lượng lưu lượng gấp đôi, gấp nhiều lần và làm nó sập nhanh hơn.
- **Retry có chiến lược Backoff (khuyến nghị)**: Khoảng nghỉ giữa các lần retry tăng dần:
  - **Exponential Backoff (lùi mũ)**: Khoảng thời gian chờ tăng theo cấp số nhân (1s, 2s, 4s, 8s...), giúp phân tán request và cho downstream thời gian hồi phục. Đây là chiến lược phổ biến nhất.
  - **Random Jitter (nhiễu ngẫu nhiên)**: Cộng thêm một độ lệch ngẫu nhiên vào khoảng chờ cố định để tránh nhiều client cùng retry đúng một thời điểm, gây hiệu ứng **thundering herd (đàn gia súc giẫm đạp)**.
- Các tham số backoff gồm: độ trễ ban đầu, hệ số nhân, độ trễ tối đa và biên độ random jitter.

**Lưu ý khi sử dụng:**

- **Luôn kết hợp với Circuit Breaker**: Nếu retry nhiều lần vẫn lỗi, nghĩa là downstream có thể đã hỏng nghiêm trọng chứ không còn lỗi tạm thời. Lúc này Circuit Breaker phải chuyển sang `OPEN` để ngắt mọi request (kể cả retry).
- **Chỉ retry đối với thao tác lũy đẳng (idempotent)**:
  - *Có thể retry*: truy vấn GET, truy vấn theo khóa chính, phép tính toán học...
  - *Không được retry*: thao tác ghi không lũy đẳng (nếu bắt buộc phải có cơ chế idempotency bằng business ID duy nhất).
  - *Tuyệt đối không retry* với lỗi 4xx (lỗi logic nghiệp vụ).
- **Thiết lập timeout toàn cục theo nguyên tắc từ trên xuống**: Timeout của upstream phải lớn hơn tổng timeout của downstream (ví dụ: `Frontend > Gateway > Service A > Service B`).
- **Dùng backoff để tránh retry storm**: Không dùng retry tức thì không có khoảng nghỉ trong môi trường production.
- **Ưu tiên chuyển sang instance khác khi retry**: Khi gọi một instance thất bại, lần retry nên chọn một instance khỏe mạnh khác thay vì cố bám vào instance đang lỗi.
- **Ghi log và giám sát tỷ lệ retry**: Tỷ lệ retry tăng vọt thường là dấu hiệu cảnh báo sớm về sự cố của dịch vụ downstream.

#### 5. Failover, Failfast và Failback

- **Failover (Chuyển đổi dự phòng)**: Với dịch vụ có tính idempotent, khi lời gọi gặp lỗi trong một cluster HA, hệ thống tự động chuyển sang gọi bản sao (replica) khác để đảm bảo tính sẵn sàng cao của toàn dịch vụ.
- **Failfast (Thất bại nhanh)**: Với dịch vụ không có tính idempotent, dùng Failover có thể gây gọi trùng và sinh dữ liệu bẩn. Trong trường hợp này nên dùng chiến lược Failfast để báo lỗi ngay và để bên gọi tự xử lý.
- **Failback (Khôi phục lỗi)**: Thường không đứng độc lập mà kết hợp với các chiến lược khác (mặc định thường là `Failfast + Failback`). Khi lời gọi lỗi, đẩy message vào hàng đợi (MQ) để hệ thống tự động retry bất đồng bộ kèm giới hạn số lần tối đa. Điều kiện: dịch vụ cũng phải có tính idempotent.

#### Kết hợp các cơ chế chịu lỗi

Sử dụng đơn lẻ một chiến lược thường không giải quyết triệt để vấn đề; thực tế cần phối hợp:
- **Timeout + Retry**: Tránh chờ lâu đồng thời tăng tỷ lệ thành công trong phạm vi hợp lý.
- **Circuit Breaker + Degradation**: Khi downstream không khả dụng thì fail fast và dùng logic dự phòng thay thế.
- **Circuit Breaker + Isolation**: Ngăn một dịch vụ làm sập toàn bộ thread pool.

### 3.2 Kiểm soát lưu lượng (Traffic Control)

Trong hệ thống phân tán, cần ghi nhớ một nguyên tắc quan trọng: tài nguyên là hữu hạn. Đặc biệt trong môi trường đồng thời cao (high concurrency), năng lực xử lý CPU, dung lượng bộ nhớ, số kết nối DB hay băng thông mạng đều có giới hạn.

Trong dịch vụ Internet, tải cao, lưu lượng đột biến hoặc request độc hại đều gây áp lực lên dịch vụ. Nếu thả mặc các đợt sóng lưu lượng tràn vào, tài nguyên có thể cạn kiệt tức thì, khiến dịch vụ phản hồi chậm thậm chí sụp đổ hoàn toàn và kéo theo **hiệu ứng tuyết lở**. Do đó ta cần một cơ chế dự phòng và kiểm soát ở tầng lưu lượng — đó chính là **Traffic Control (Kiểm soát lưu lượng)**.

Tư tưởng cốt lõi:

> Giới hạn số lượng request đi qua trong một đơn vị thời gian để giữ tải hệ thống ở điểm cân bằng có thể kiểm soát, qua đó đảm bảo dịch vụ vẫn ổn định khi tải cao và không bị đánh sập bởi lưu lượng đột biến.

Nếu Circuit Breaking là cơ chế “cứu chữa trong sự cố” và “cô lập lỗi”, thì Traffic Control là cơ chế “phòng ngừa từ trước” và “bảo vệ quá tải” — cả hai cùng tạo thành trụ cột cho sự ổn định của hệ thống.

#### Các thuật toán kiểm soát lưu lượng thường dùng

- **Thuật toán Counter (Fixed Window — Cửa sổ cố định)**

Chia trục thời gian thành các khung cố định (ví dụ 60 giây) và đặt một bộ đếm cho mỗi khung. Mỗi khi có request đi vào, bộ đếm tăng thêm 1. Nếu vượt ngưỡng trong khung đó, các request sau bị từ chối. Khi sang khung mới, bộ đếm đặt lại về 0.

<img width="676" height="166" alt="计数器算法（固定窗口）" src="https://github.com/user-attachments/assets/aef6f243-6329-431b-aa6a-a23f6f5a9178" />

- **Thuật toán Sliding Window (Cửa sổ trượt)**

Chia khung thời gian cố định thành nhiều lát thời gian (sub-window) mịn hơn. Khi thời gian trôi đi, cửa sổ trượt về phía trước và loại bỏ bộ đếm của các lát đã hết hạn. Tổng số request hiện tại là tổng các bộ đếm của mọi lát nằm trong cửa sổ.

<img width="650" height="244" alt="滑动窗口算法" src="https://github.com/user-attachments/assets/c65c338b-8586-4e2d-a392-4167a7c56d48" />

- **Thuật toán Leaky Bucket (Thùng rò)**

Hình dung một chiếc thùng có lỗ rò cố định ở đáy. Request chảy vào thùng như nước với tốc độ bất kỳ; nếu thùng đầy, request dư thừa sẽ tràn ra (bị từ chối). Trong khi đó lỗ ở đáy cho nước thoát ra (xử lý request) với tốc độ không đổi.

<img width="427" height="290" alt="漏桶算法" src="https://github.com/user-attachments/assets/854adeb6-90eb-4d18-a5fd-55c8d96d20b4" />

- **Thuật toán Token Bucket (Thùng thẻ bài)**

Hệ thống sinh ra thẻ bài (token) và thả đều đặn vào một chiếc thùng có dung lượng cố định. Khi request tới, nó phải lấy được một token từ thùng thì mới được xử lý; nếu thùng hết token, request bị từ chối.

<img width="523" height="426" alt="令牌桶算法" src="https://github.com/user-attachments/assets/b16abfa9-27eb-493d-a392-4167a7c56d48" />

Xem mô tả chi tiết và mã nguồn thuật toán tại: [常用流量控制算法](https://www.cnblogs.com/jiujuan/p/16264022.html)

#### Thuật toán tự thích ứng hệ thống (System Adaptive Algorithms)

Thuật toán tự thích ứng giúp hệ thống tự điều chỉnh hành vi dựa trên trạng thái vận hành hiện tại (tải, độ trễ, tỷ lệ lỗi...) nhằm duy trì sự ổn định, tính sẵn sàng và hiệu năng.

Quy trình triển khai:
- **Giám sát và đo lường**: Theo dõi liên tục các chỉ số quan trọng như QPS, độ trễ, mức sử dụng CPU/RAM, tỷ lệ lỗi...
- **Thiết lập ngưỡng**: Đặt trước các ngưỡng hiệu năng (ngưỡng tải cao, ngưỡng phản hồi thấp...).
- **Điều chỉnh chiến lược**: Khi chỉ số chạm hoặc vượt ngưỡng, hệ thống tự kích hoạt cơ chế điều tiết phù hợp.

Các thuật toán tự thích ứng phổ biến:
- Thuật toán tự thích ứng dựa trên TCP-BBR (`go-kratos`)
- Cơ chế giảm tải tự thích ứng (adaptive load shedding) dựa trên trung bình trượt (`go-zero`)

#### Rate Limiting phân tầng và phân tán

Không nên chỉ giới hạn lưu lượng ở một tầng duy nhất mà cần triển khai đa tầng:

- **Tầng API Gateway (giới hạn toàn cục)**
  - `Nginx`: mô-đun `limit_req`, `limit_conn` hỗ trợ giới hạn tốc độ theo Leaky Bucket.
  - `Kong API Gateway`: plugin rate limiting linh hoạt theo user, IP, API Key...
- **Tầng ứng dụng (Application Service)**
  - `Resilience4j`: cung cấp Circuit Breaker, Rate Limiter, Retry, Bulkhead (semaphore) gọn nhẹ.
  - `Sentinel`: lấy lưu lượng làm trung tâm, cung cấp Rate Limiting, Circuit Breaking, bảo vệ tự thích ứng hệ thống với quy tắc có hiệu lực thời gian thực và giao diện console thân thiện.
  - `bucket4j`: thư viện rate limiting bằng Java dựa trên thuật toán Token Bucket.
- **Rate Limiting phân tán**
  - `Redis + Lua script`: đếm nguyên tử (atomic) để giới hạn lưu lượng toàn cục cho cụm microservices.

## 4. Giới thiệu toàn diện về Observability và Monitoring

Trong hệ thống Service Governance, nếu Circuit Breaking, Rate Limiting và Degradation là “cơ chế phòng thủ”, thì **Observability (khả năng quan sát)** chính là “thiên lý nhãn”. Nhờ giám sát thời gian thực thông qua **metrics, logging và tracing**, ta có thể nắm bắt tình trạng hệ thống và nhanh chóng khoanh vùng sự cố thay vì “thầy bói xem voi”.

Observability biến hệ thống từ hộp đen thành hộp trắng nhờ 3 trụ cột dữ liệu:

- **Metrics (Chỉ số)**: Các thước đo định lượng dạng chuỗi thời gian (time-series), phù hợp cho giám sát và cảnh báo thời gian thực (CPU, RAM, thời gian phản hồi...). Công cụ mã nguồn mở phổ biến: **Prometheus** kết hợp **Alertmanager**.
- **Logging (Nhật ký)**: Các bản ghi văn bản rời rạc có dấu thời gian mô tả chi tiết sự kiện xảy ra, cung cấp ngữ cảnh phong phú nhất để điều tra và phân tích nguyên nhân sau sự cố.
- **Tracing (Truy vết)**: Đường dẫn ngữ cảnh xuyên suốt các lời gọi liên dịch vụ từ khi nhận request đến khi hoàn tất, rất quan trọng để phát hiện nút thắt cổ chai độ trễ và hiểu mối quan hệ phụ thuộc.

Ba trụ cột này không tồn tại riêng lẻ mà bổ trợ lẫn nhau: Dev/Ops phát hiện xu hướng bất thường qua **metrics**, khoanh vùng chuỗi dịch vụ nghi ngờ qua **distributed tracing**, và tìm ra nguyên nhân gốc rễ qua **logging** chi tiết.

Xem chi tiết hơn tại bài viết: [微服务架构学习与思考(14)：监控和可观测性详细介绍](https://www.cnblogs.com/jiujuan/p/17495270.html)

## 5. Các công cụ, framework và nền tảng triển khai Service Governance

Việc triển khai Service Governance dựa trên nhiều công cụ, framework và nền tảng khác nhau từ chịu lỗi đến giám sát.

### 5.1 Các framework mã nguồn mở: Resilience4j, Sentinel, bucket4j

- **Resilience4j**: Là thư viện chịu lỗi gọn nhẹ thay thế Hystrix, hỗ trợ tích hợp Spring Boot. Sử dụng decorator pattern linh hoạt cho functional interface, Lambda và method reference. Các phiên bản mới hỗ trợ `Resilience4j-Spring-Cloud3`, bổ sung cấu hình `CommonThreadPoolBulkhead` và đăng ký event consumer mặc định. Tính năng cốt lõi gồm Circuit Breaker, Retry (exponential backoff & jitter), Bulkhead và RateLimiter. Ưu điểm: thiết kế mô-đun dễ kiểm thử; nhược điểm: không có dashboard tích hợp sẵn (cần dùng Grafana).
- **Sentinel**: Framework kiểm soát lưu lượng mã nguồn mở của Alibaba, tích hợp tốt với Spring Cloud Alibaba. Cung cấp Rate Limiting (QPS/số thread), Circuit Breaking và bảo vệ tự thích ứng hệ thống. Quy tắc áp dụng thời gian thực, console quản trị thân thiện.
- **bucket4j**: Thư viện giới hạn tốc độ bằng Java dựa trên thuật toán Token Bucket.

### 5.2 Service Mesh: Istio, Linkerd

**Service Mesh** là một tầng hạ tầng cung cấp bảo mật zero-trust, khả năng quan sát và quản lý lưu lượng nâng cao cho ứng dụng mà không cần sửa đổi mã nguồn. Nó được ví là “kỷ nguyên thứ hai của kiến trúc microservices” khi tách rời logic quản trị khỏi ứng dụng và đưa xuống tầng hạ tầng chuyên biệt.

#### Istio + Envoy (tiêu chuẩn thực tế của Service Mesh)

[Istio](https://github.com/istio) là Service Mesh phổ biến, mạnh mẽ và đáng tin cậy nhất. Được Google, IBM và Lyft sáng lập năm 2016, Istio là một dự án đã tốt nghiệp (graduated project) của CNCF.

Istio không xâm lấn mã nguồn ứng dụng, hỗ trợ đa ngôn ngữ liền mạch, và cung cấp các năng lực:
- Cân bằng tải tự động cho lưu lượng HTTP, gRPC, WebSocket và TCP.
- Kiểm soát lưu lượng chi tiết bằng quy tắc định tuyến, retry, failover và fault injection.
- Tầng chính sách và API cấu hình mở rộng hỗ trợ kiểm soát truy cập, rate limiting và quota.
- Bảo mật giao tiếp service-to-service bằng mTLS, xác thực và phân quyền dựa trên danh tính mạnh mẽ.
- Tự động thu thập metrics, logging và tracing cho toàn bộ lưu lượng (bao gồm ingress và egress).

Ưu điểm: hệ sinh thái phong phú; nhược điểm: đường cong học tập dốc.

Về mặt logic, Istio chia thành **Data Plane (Mặt phẳng dữ liệu)** và **Control Plane (Mặt phẳng điều khiển)**:
- **Data Plane**: Gồm các proxy thông minh (**Envoy**) làm nhiệm vụ trung gian kiểm soát toàn bộ giao tiếp mạng giữa các microservices và thu thập dữ liệu telemetry.
- **Control Plane**: Quản lý và cấu hình các proxy để định tuyến lưu lượng và thực thi chính sách.

Istio hỗ trợ hai chế độ Data Plane:
- **Sidecar mode**: Triển khai một Envoy proxy đi kèm mỗi Pod trong cluster (hoặc mỗi dịch vụ chạy trên VM).
- **Ambient mode (không xâm lấn)**: Sử dụng L4 proxy trên mỗi node và tùy chọn L7 Envoy proxy theo namespace.

<img width="1130" height="634" alt="Istio architecture in sidecar" src="https://github.com/user-attachments/assets/a36bdbd4-9c84-42b2-9d14-914506d09648" />

(https://istio.io/latest/docs/ops/deployment/architecture/ , Istio architecture in sidecar mode)

Đơn cluster (single-cluster):

<img width="858" height="790" alt="istio single-cluster" src="https://github.com/user-attachments/assets/8542b8cd-83c5-4060-a88b-cf7e540b2568" />

Đa cluster (multi-cluster):

<img width="1197" height="789" alt="istio multi-cluster" src="https://github.com/user-attachments/assets/9b50dea8-0a13-47f4-bebe-db11f98e85b2" />

#### Service Mesh Linkerd

[Linkerd](https://github.com/linkerd/linkerd2/) là một Service Mesh siêu nhẹ và ưu tiên bảo mật (security-first) dành cho Kubernetes, giúp vận hành dịch vụ đơn giản và an toàn hơn mà không cần sửa mã nguồn.

Linkerd cũng gồm hai thành phần cơ bản là **Control Plane** và **Data Plane** (các micro-proxy trong suốt chạy dưới dạng sidecar cạnh mỗi instance dịch vụ, gọi là quá trình “meshing/injecting”), cùng công cụ dòng lệnh CLI.

Kiến trúc Linkerd:

<img width="872" height="746" alt="Linkerd’s architecture" src="https://github.com/user-attachments/assets/f0d71014-855e-4c33-8a07-9b340d75193f" />

(Nguồn: https://linkerd.io/2.18/reference/architecture/)

Các tính năng nổi bật của Linkerd:
- Proxy cho HTTP, HTTP/2, gRPC với đầy đủ metrics, load balancing, retry...
- Proxy TCP và tự động nhận diện giao thức (hỗ trợ TLS, WebSocket, HTTP tunnel).
- Retry và timeout cho HTTP/gRPC.
- Hoạt động với mọi Ingress Controller tùy chọn.
- Tự động bật mTLS cho toàn bộ giao tiếp giữa các ứng dụng trong mesh.
- Telemetry và monitoring tự động.
- Load balancing tự động giữa các endpoint đích.
- Tự động inject proxy vào Pod dựa trên annotation.
- Chính sách phân quyền (authorization policy).
- Dashboard và bộ chỉ số tích hợp sẵn trong cluster.
- Hỗ trợ Distributed Tracing.
- Định tuyến request động dựa trên thuộc tính HTTP.
- Hỗ trợ Gateway API.
- Chế độ High Availability (HA) cho Control Plane.
- Rate Limiting, hỗ trợ IPv6 và `iptables-nft`.
- Phân tách lưu lượng (canary, blue/green deployment).

Xem thêm tại: [Linkerd 特性](https://linkerd.io/2.18/features/)

### 5.3 Nền tảng Service Governance PolarisMesh (Tencent)

**PolarisMesh** là nền tảng Service Governance mã nguồn mở của Tencent, hỗ trợ đa ngôn ngữ và đa framework. PolarisMesh cũng hoạt động dựa trên sự phối hợp giữa **Control Plane** (quản lý, đẩy dữ liệu dịch vụ/cấu hình và chính sách lưu lượng/ngắt mạch) và **Data Plane** (cài đặt phía client theo dạng plugin, tải theo nhu cầu).

Năm nhóm tính năng chính:
- **Quản lý dịch vụ**: Service Discovery, Service Registry, Health Check và quản lý metadata.
- **Quản lý lưu lượng**: định tuyến động, cân bằng tải và giới hạn truy cập (rate limiting).
- **Chịu lỗi (Fault Tolerance)**: ngắt mạch dịch vụ (service circuit breaking) và ngắt mạch node (node circuit breaking).
- **Quản lý cấu hình**: thay đổi, kiểm tra hợp lệ, quản lý phiên bản và phát hành canary.
- **Observability**: giao diện giám sát lưu lượng nghiệp vụ, sự kiện hệ thống và lịch sử thao tác.

> Chi tiết tính năng: https://polarismesh.cn/docs/%E5%8C%97%E6%9E%81%E6%98%9F%E6%98%AF%E4%BB%80%E4%B9%88/%E5%8A%9F%E8%83%BD%E7%89%B9%E6%80%A7/

Sơ đồ kiến trúc chức năng của PolarisMesh:

<img width="994" height="586" alt="服务治理平台北极星 polarismesh 架构功能图" src="https://github.com/user-attachments/assets/2ef48302-a26c-4a4e-90a6-c8c619cf51fe" />

(Nguồn: tài liệu PolarisMesh https://polarismesh.cn/docs/%E5%8C%97%E6%9E%81%E6%98%9F%E6%98%AF%E4%BB%80%E4%B9%88/%E7%AE%80%E4%BB%8B/)

> Tài liệu PolarisMesh: https://polarismesh.cn/docs

### 5.4 API Gateway

API Gateway đóng vai trò trung gian và điểm vào thống nhất (single entry point) giữa client (PC, mobile...) và các dịch vụ backend, cung cấp định tuyến, cân bằng tải, quản lý API và giám sát.

- Các API Gateway xây dựng trên nền tảng Nginx: **OpenResty**, **Kong**, **APISIX**. Xem chi tiết: [微服务网关-开源 API 网关01-以 Nginx 为基础的 API 网关详细介绍](https://www.cnblogs.com/jiujuan/p/16810290.html)
- Với hệ sinh thái Spring Cloud (Java), có thể dùng **Zuul 2**, **Spring Cloud Gateway**. Xem chi tiết: https://www.cnblogs.com/jiujuan/p/16814545.html

### 5.5 Hệ thống giám sát (Monitoring Systems)

#### Prometheus + Grafana

- [Prometheus](https://github.com/prometheus/prometheus) là giải pháp giám sát mã nguồn mở hàng đầu cho ứng dụng, hệ thống và dịch vụ (thu thập, lưu trữ, truy vấn metrics).
- [Alertmanager](https://github.com/prometheus/alertmanager) là trình quản lý cảnh báo của Prometheus, thường kết hợp với [Grafana](https://grafana.com/) để trực quan hóa dữ liệu và cấu hình cảnh báo.
- Ngoài ra còn có [PrometheusAlert](https://github.com/feiyu563/PrometheusAlert) hỗ trợ gửi cảnh báo qua WeChat, DingTalk và SMS.

Hướng dẫn cài đặt Prometheus + Grafana + Alertmanager: https://www.cnblogs.com/jiujuan/p/13262380.html

#### Nightingale (夜莺)

[Nightingale](https://github.com/ccfos/nightingale) là dự án giám sát mã nguồn mở thiên về **engine cảnh báo, xử lý và điều phối sự kiện cảnh báo**. Nó kết nối với các kho dữ liệu có sẵn (VictoriaMetrics, Elasticsearch...) giống Grafana, nhưng nếu Grafana mạnh về trực quan hóa thì Nightingale mạnh về cảnh báo.

<img width="818" height="386" alt="夜莺的工作逻辑示意图" src="https://github.com/user-attachments/assets/0b68b58c-46a6-4385-91b5-e4fcd5573cd7" />

Nightingale không tự thu thập dữ liệu; khuyến nghị dùng [Categraf](https://github.com/flashcatcloud/categraf) làm collector đi kèm.

#### VictoriaMetrics

[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics/) (viết tắt: VM) là giải pháp giám sát và cơ sở dữ liệu chuỗi thời gian (TSDB) nhanh, hiệu quả, tiết kiệm chi phí và dễ mở rộng. Ban đầu được thiết kế làm long-term remote storage cho Prometheus, nay VM đã có thể thay thế hoàn toàn Prometheus.

VM tương thích hoàn toàn với file cấu hình Prometheus, PromQL, các API và định dạng dữ liệu, đồng thời có hiệu năng và mức tối ưu tài nguyên vượt trội.

- GitHub: [VictoriaMetrics - github](https://github.com/VictoriaMetrics/VictoriaMetrics)
- Tài liệu: [docs.victoriametrics.com](https://docs.victoriametrics.com/victoriametrics)

#### Hệ thống APM (Application Performance Monitoring)

Xem bài viết ở Chương 3: [常用链路追踪系统Jaeger、Zipkin、SkyWalking、Pinpoint对比分析和选型](https://github.com/jiujuan/dive-into-microservices-architecture/blob/main/%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86%20%E5%BE%AE%E6%9C%8D%E5%8A%A1%E6%9E%B6%E6%9E%84%E5%B8%B8%E7%94%A8%E6%8A%80%E6%9C%AF%E7%BB%84%E4%BB%B6/09.2-%E5%B8%B8%E7%94%A8%E9%93%BE%E8%B7%AF%E8%BF%BD%E8%B8%AA%E7%B3%BB%E7%BB%9FJaeger%E3%80%81Zipkin%E3%80%81SkyWalking%E3%80%81Pinpoint%E5%AF%B9%E6%AF%94%E5%88%86%E6%9E%90%E5%92%8C%E9%80%89%E5%9E%8B.md)

## 6. Tham khảo

- 微服务治理之自适应降载 https://zhuanlan.zhihu.com/p/436468045 ，go-zero，万俊峰Kevin
- 自适应限流技术 基于 TCP-BBR https://www.infoq.cn/article/e6ohg7ljtttwszj0sdhi
- https://github.com/bucket4j/bucket4j bucket4j
- https://github.com/istio istio github
- https://istio.io/latest/docs/ istio 文档
  - https://istio.io/latest/zh/docs/overview/what-is-istio/ Istio 是什么
  - https://istio.io/latest/docs/ops/deployment/deployment-models/
  - https://istio.io/latest/docs/ops/deployment/architecture/ istio架构相关文档
  - https://istio.io/latest/zh/docs/ambient/architecture/ Ambient 模式的架构
  - https://istio.io/latest/zh/docs/tasks/observability/kiali/ kiali 网格可视化
- https://github.com/linkerd/linkerd2/ linkerd github
- https://linkerd.io/2.18/getting-started/ linkerd docs
- polarismesh.cn 服务治理平台北极星 polaris mesh
- https://polarismesh.cn/docs 服务治理平台北极星 polarismesh docs
- https://github.com/prometheus/prometheus 开源监控告警平台 prometheus
- https://github.com/prometheus/alertmanager Prometheus 报警管理器
- https://grafana.com/ grafana 数据可视化
- https://prometheus.io/docs/introduction/overview/ Prometheus 文档
- https://github.com/ccfos/nightingale nightingale夜莺监控系统
- https://github.com/ccfos/nightingale/blob/main/README_zh.md nightingale夜莺readme
- https://github.com/flashcatcloud/categraf 数据采集器
- https://github.com/feiyu563/PrometheusAlert PrometheusAlert 开源的运维告警中心消息转发系统
- https://github.com/VictoriaMetrics/VictoriaMetrics VictoriaMetrics监控系统github
- https://docs.victoriametrics.com/victoriametrics VictoriaMetrics监控系统文档 docs
