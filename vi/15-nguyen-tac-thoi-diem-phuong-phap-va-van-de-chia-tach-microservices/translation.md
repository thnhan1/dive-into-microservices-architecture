## Lời nói đầu

Thông thường, kiến trúc kỹ thuật sẽ thay đổi linh hoạt theo quy mô nghiệp vụ, số lượng thành viên trong đội ngũ, tốc độ tích tụ nợ kỹ thuật (technical debt), v.v. Tất nhiên, yếu tố chính thúc đẩy sự thay đổi kiến trúc vẫn là tốc độ phát triển nghiệp vụ.

Trong các bài viết trước như [Hành trình tiến hóa từ kiến trúc Monolith đến kiến trúc Microservices](https://www.cnblogs.com/jiujuan/p/17066590.html) [Bài viết 2](https://mp.weixin.qq.com/s/ec_uqKjzWeUJhJABEUPdUg), có một sơ đồ tiến hóa kiến trúc như sau:

![巨型单体到微服务架构演进图](https://img2024.cnblogs.com/blog/650581/202506/650581-20250611014549593-831657714.png)
(Quá trình tiến hóa từ Monolith khổng lồ đến kiến trúc Microservices)

Sơ đồ tiến hóa kiến trúc này minh họa hướng đi tổng thể của sự thay đổi và tiến hóa kiến trúc. Để tiến lên kiến trúc Microservices, ở giữa có trải qua nhiều lần chuyển biến và phát triển.

> Tất nhiên, sơ đồ này có một điểm còn thiếu: phía sau kiến trúc ứng dụng Monolith lớn thiếu một sơ đồ kiến trúc Modular Monolith (Monolith mô-đun hóa), tức là tách Monolith lớn thành một Monolith được tổ chức theo từng module rõ ràng.

Ở cuối sơ đồ là kiến trúc Microservices với rất nhiều dịch vụ nhỏ (Microservices). Xung quanh việc tách dịch vụ cũng có rất nhiều câu hỏi, ta có thể dùng phương pháp tư duy 5W1H, 6why để liên tục truy vấn và suy ngẫm:

- Tại sao phải thực hiện tách Microservices?
- Nên tách các Microservices này như thế nào? Nếu tách thì tuân theo nguyên tắc nào và chiến lược nào?
- Tách nhỏ đến mức nào thì được coi là một Microservice phù hợp?
- Làm thế nào để xác định ranh giới (boundary) của Microservice?
- Thời điểm nào là thích hợp để tách Microservices?

Đây đều là những câu hỏi quan trọng chúng ta cần cân nhắc khi tách Microservices.

## Tại sao phải thực hiện tách (phân chia) dịch vụ

Lý do tại sao phải tách Microservices đã được giải thích trong các bài viết trước:
[Ưu điểm và nhược điểm của Microservices](https://github.com/jiujuan/dive-into-microservices-architecture/blob/main/01.1-%E5%8D%95%E4%BD%93%E5%BA%94%E7%94%A8%E5%88%B0%E5%BE%AE%E6%9C%8D%E5%8A%A1%EF%BC%9F%E4%BB%80%E4%B9%88%E6%98%AF%E5%BE%AE%E6%9C%8D%E5%8A%A1%EF%BC%9F%E5%BE%AE%E6%9C%8D%E5%8A%A1%E7%9A%84%E4%BC%98%E5%8A%BF%E5%92%8C%E5%8A%A3%E5%8A%BF%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F.md). [Bài viết 2](https://mp.weixin.qq.com/s/UTZwpVr6uXcjOXmVQUNIrA).

Các ưu điểm của Microservices:

1. Biên dịch nhanh hơn: mỗi Microservice có lượng mã nguồn nhỏ hơn, dễ biên dịch và triển khai.
2. Khả năng bảo trì cao hơn: từng Microservice ít tính năng, ít code, có thể nhanh chóng chỉnh sửa và phát hành vì mỗi đội ngũ chịu trách nhiệm độc lập một mảng chức năng. Tốc độ bàn giao tính năng mới nhanh hơn, có thể triển khai độc lập.
3. Khả năng mở rộng tốt hơn: có thể linh hoạt tăng hoặc giảm quy mô máy chủ theo nhu cầu nghiệp vụ vì các module Microservice độc lập với nhau.
4. Độ tin cậy cao hơn: có thể triển khai nhiều dịch vụ độc lập.
5. Ranh giới nghiệp vụ rõ ràng: tách thành nhiều dịch vụ độc lập theo từng chức năng nghiệp vụ khác nhau.
6. Nâng cao hiệu suất phát triển: sau khi tách nghiệp vụ, module nhỏ lại, chỉ trong một đội ngũ đã có thể tự viết code, kiểm thử và phát hành độc lập, giúp tăng tốc độ R&D.
7. Đa dạng hóa công nghệ (polyglot / heterogeneous technology): đáp ứng các yêu cầu nghiệp vụ khác nhau.

Và nhiều lợi ích khác. Tất nhiên, sau khi tách cũng kéo theo không ít thách thức, cũng đã được trình bày trong bài [Ưu điểm và nhược điểm của Microservices]([https://www.cnblogs.com/jiujuan/p/13280473.html](https://github.com/jiujuan/dive-into-microservices-architecture/blob/main/01.1-%E5%8D%95%E4%BD%93%E5%BA%94%E7%94%A8%E5%88%B0%E5%BE%AE%E6%9C%8D%E5%8A%A1%EF%BC%9F%E4%BB%80%E4%B9%88%E6%98%AF%E5%BE%AE%E6%9C%8D%E5%8A%A1%EF%BC%9F%E5%BE%AE%E6%9C%8D%E5%8A%A1%E7%9A%84%E4%BC%98%E5%8A%BF%E5%92%8C%E5%8A%A3%E5%8A%BF%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F.md)).

## Các nguyên tắc tách Microservices

Để việc tách Microservices hợp lý hơn, trong quá trình thực hiện cần tuân thủ một số nguyên tắc cơ bản.

### 1. Nguyên tắc đơn trách nhiệm (Single Responsibility Principle)

Nguyên tắc này không chỉ áp dụng khi tách Microservices mà còn trong rất nhiều thiết kế phần mềm khác.

Nguyên tắc đơn trách nhiệm chỉ ra rằng một Microservice chỉ chịu trách nhiệm cho một năng lực nghiệp vụ rõ ràng và tập trung làm tốt đúng một việc. Thay đổi nội bộ của một dịch vụ không làm ảnh hưởng đến dịch vụ khác.
Ví dụ trong hệ thống thương mại điện tử: dịch vụ đơn hàng chỉ xử lý vòng đời đơn hàng, dịch vụ thanh toán chỉ xử lý quy trình thanh toán, dịch vụ sản phẩm chỉ xử lý quy trình sản phẩm.

![microservice-arch-shop-service-ex](https://img2024.cnblogs.com/blog/650581/202504/650581-20250406000350256-272669282.png)

### 2. Gắn kết cao, kết nối lỏng (High Cohesion, Low Coupling)

**Gắn kết cao (High Cohesion)**:

Các tính năng sản phẩm và trách nhiệm có mức độ liên quan cao được gom lại với nhau; chức năng bên trong dịch vụ gắn bó chặt chẽ, dữ liệu và hành vi được tập trung.
Giữa các dịch vụ cố gắng giảm thiểu sự phụ thuộc.

**Kết nối lỏng (Low Coupling)**:

Mỗi Microservice tồn tại độc lập, giảm thiểu tối đa sự phụ thuộc lẫn nhau. Các dịch vụ tương tác giao tiếp thông qua API hoặc sự kiện bất đồng bộ (chẳng hạn dùng REST API hoặc Message Queue), và mỗi dịch vụ có kho lưu trữ dữ liệu độc lập.

![高内聚低耦合](https://img2024.cnblogs.com/blog/650581/202504/650581-20250405202805802-161793281.png)

### 3. Phụ thuộc một chiều (Unidirectional Dependency)

Giữa các Microservice nên tránh phụ thuộc hai chiều (bidirectional dependency) và phụ thuộc vòng tròn (circular dependency). Vì điều đó sẽ khiến quan hệ giữa các dịch vụ trở nên phức tạp hơn, mỗi lần nâng cấp sẽ ảnh hưởng quá nhiều dịch vụ và làm tăng xác suất xảy ra sự cố.

![双向依赖](https://img2024.cnblogs.com/blog/650581/202504/650581-20250405210006315-1260804179.png)

![环形依赖](https://img2024.cnblogs.com/blog/650581/202504/650581-20250405210506612-847922371.png)

Nếu gặp phải trường hợp này thì xử lý thế nào:

- 1. Tách riêng dịch vụ mà cả hai cùng phụ thuộc ra thành một dịch vụ thứ ba — đưa các năng lực dùng chung xuống tầng dưới.
- 2. Tách rời bất đồng bộ (asynchronous decoupling), ví dụ đưa message middleware vào xử lý.

### 4. Cô lập cơ sở dữ liệu (Database Isolation)

Mỗi Microservice tự quản lý dữ liệu của mình, sở hữu cơ sở dữ liệu độc lập, tránh chia sẻ trực tiếp database hoặc kho lưu trữ dữ liệu với các dịch vụ khác. Điều này nhằm tránh sự phụ thuộc chặt chẽ (coupling) do dùng chung dữ liệu gây ra, dù đồng thời nó cũng làm phát sinh bài toán quản lý tính nhất quán dữ liệu (data consistency).

Nếu cần chia sẻ dữ liệu, hãy trao đổi dữ liệu với các dịch vụ khác thông qua API hoặc sự kiện (event).

> Tuy nhiên trong quá trình tách, do nhu cầu truy vấn tổng hợp (aggregate query) của nghiệp vụ, đôi khi người ta vẫn xây dựng riêng một hệ thống lưu trữ dữ liệu phục vụ truy vấn tổng hợp. Lúc này cần chú ý phân tích kỹ yêu cầu nghiệp vụ và sự phù hợp khi chọn công nghệ.

![最小共享数据](https://img2024.cnblogs.com/blog/650581/202504/650581-20250406001006021-1716158076.png)

### 5. Định luật Conway (Conway's Law)

Việc phân chia Microservices phải phù hợp với cơ cấu tổ chức đội ngũ, đảm bảo tính độc lập và tự chủ của đội ngũ, giảm sự phụ thuộc công việc giữa các đội và giảm chi phí phối hợp liên đội.

Một đội ngũ phụ trách một hoặc nhiều Microservice; không chỉ đảm bảo tự chủ về mặt phát triển mà từng Microservice cũng nên độc lập, tự chủ và không có quá nhiều phụ thuộc, để một tính năng của Microservice có thể được hoàn tất tối đa trong phạm vi một đội ngũ.

### 6. Nguyên tắc tiến hóa (Evolutionary Principle)

Việc tách Microservices không cần hoàn thành ngay trong một lần; đó là một quá trình diễn ra từng bước, cần lựa chọn phong cách kiến trúc phù hợp theo tình hình phát triển nghiệp vụ rồi mới tiến hành tách.

Tách từng bước, liên tục tiến hóa. Cần tránh tách quá nhiều dịch vụ cùng lúc khiến độ phức tạp của kiến trúc tăng vọt.

**Khi tách một ứng dụng Monolith lớn sang kiến trúc Microservices, ta có thể chia thành nhiều giai đoạn và nhiều bước.**

Ví dụ: trước tiên tách theo chiều dọc thành nhiều ứng dụng, sau đó tách mỗi ứng dụng thành các module lớn, rồi tiếp tục tách các module lớn thành các dịch vụ nhỏ hơn.

Hoặc có thể phân chia thô (coarse-grained) trước, rồi tùy theo nhu cầu phát triển nghiệp vụ và tình hình đội ngũ R&D mới tách mịn hơn (fine-grained).

Hoặc có thể bắt đầu thực hành tách từ những tính năng nghiệp vụ ít quan trọng hơn rồi mới mở rộng dần.

Hoặc có thể bắt đầu từ những phần dễ tách nhất, chẳng hạn tách dịch vụ log hoặc dịch vụ cấu hình thành Microservice độc lập, rồi dần tách các phần khác.

Trong quá trình đó, cũng có thể vì tách quá mịn mà phải gộp dịch vụ lại thành dịch vụ có độ hạt (granularity) lớn hơn. Vì vậy tách Microservices đôi khi là một quá trình lặp đi lặp lại.

> "Hợp lâu tất phân, phân lâu tất hợp."

## Thời điểm đưa kiến trúc Microservices vào và tách dịch vụ

Thời điểm tách Microservices thực chất chính là câu hỏi: trong hoàn cảnh nào thì thích hợp áp dụng kiến trúc Microservices? Tôi có vài bài viết trước đó để tham khảo:

- Hai mục "các kịch bản phù hợp với Microservices" và "các yếu tố cân nhắc khi đưa Microservices vào" trong bài [Học tập và suy ngẫm về kiến trúc Microservices (05): Phân tích kịch bản áp dụng kiến trúc Microservices](https://www.cnblogs.com/jiujuan/p/13762969.html)
- [Học tập và suy ngẫm về kiến trúc Microservices (02): Điều kiện tiên quyết để triển khai Microservices? Có những vấn đề nào cần suy ngẫm?](https://www.cnblogs.com/jiujuan/p/13284412.html)
- [Công ty nhỏ có cần dùng kiến trúc Microservices không?](https://mp.weixin.qq.com/s/tCSjHNdKKoKV6Pu6CptK0w)

Thời điểm phân chia Microservices và áp dụng kiến trúc Microservices cần được cân nhắc tổng hợp dựa trên:

- Thứ nhất: giai đoạn phát triển của nghiệp vụ
- Thứ hai: độ phức tạp của nghiệp vụ
- Thứ ba: tình hình đội ngũ lập trình viên
- Thứ tư: hình thái nghiệp vụ

Chi tiết cụ thể vui lòng xem 3 bài viết trên.

## Các chiều kích và phương pháp tách Microservices

**Các chiều kích tách Microservices** có thể suy nghĩ từ:

- 1. 4 chiều kích lớn: **nghiệp vụ, kỹ thuật, dữ liệu, cơ cấu tổ chức**.
- 2. Chiều kích **chức năng (functional)** và **phi chức năng (non-functional)** — tương tự mục 1 ở trên: chiều kích chức năng gồm chức năng nghiệp vụ và chức năng kỹ thuật (ví dụ hệ thống đẩy thông báo, hệ thống giám sát); phi chức năng thường gắn chặt với kỹ thuật (ví dụ khả năng mở rộng, hiệu năng cao, bảo mật, đa dạng công nghệ, v.v.).

### Chiều kích nghiệp vụ

Phân chia miền nghiệp vụ (business domain) từ góc độ nghiệp vụ và xác định rõ ranh giới miền nghiệp vụ.

#### Phương pháp tách 1: Phân tích tính năng nghiệp vụ và quy trình nghiệp vụ để chia miền

Dựa vào việc phân tích tính năng và quy trình nghiệp vụ để phân chia miền nghiệp vụ, từ đó đạt được mục tiêu tách Microservices.

Điều này đòi hỏi chúng ta phải nắm rõ bức tranh tổng thể của nghiệp vụ, từng tính năng, quy trình cốt lõi và quy trình phụ. Nếu chưa nắm rõ thì cần tiến hành phân tích nghiệp vụ.

Các phương pháp phân tích nghiệp vụ phổ biến gồm 3 cách dưới đây:

![业务分析方法](https://img2024.cnblogs.com/blog/650581/202504/650581-20250409183831065-1153841930.png)

- **Phân tích theo kịch bản (Scenario Analysis)**: bắt đầu phân tích từ các kịch bản nghiệp vụ.
- **Phân tích theo ca sử dụng (Use Case Analysis)**: bắt đầu phân tích từ các vai trò (actors) xử lý nghiệp vụ.
- **Phân tích theo quy trình (Process Analysis)**: bắt đầu phân tích từ luồng nghiệp vụ. Ví dụ từ A đến B cần qua những bước nào, làm gì trước, làm gì sau, có quy tắc gì.

Trong đó phân tích kịch bản và phân tích ca sử dụng khá giống nhau — đều xem xét quá trình tương tác của các vai trò trong những tình huống khác nhau, chỉ khác góc nhìn tiếp cận: một bên theo góc độ kịch bản, một bên theo góc độ vai trò.

Sau khi phân tích xong nghiệp vụ và quy trình, tiến hành phân chia miền nghiệp vụ.

Ví dụ với quy trình mua sắm thương mại điện tử quen thuộc:

Người dùng xem sản phẩm -> bấm mua -> thêm vào giỏ hàng (hoặc thanh toán trực tiếp) -> thanh toán -> tạo đơn hàng

Dựa theo quy trình này, có thể chia thành miền người dùng, miền sản phẩm, miền đơn hàng, miền thanh toán, v.v.

#### Phương pháp tách 2: Dựa theo DDD (Domain-Driven Design) để chia miền nghiệp vụ

Trong phương pháp DDD (Thiết kế hướng miền), có một số khái niệm liên quan đến phân tích miền nghiệp vụ phức tạp:

- Miền (Domain), miền cốt lõi (Core Domain), miền dùng chung (Generic Subdomain), miền hỗ trợ (Supporting Subdomain), miền con (Subdomain)
- Ngữ cảnh giới hạn (Bounded Context)
- Ánh xạ ngữ cảnh (Context Mapping)
- Ngôn ngữ thống nhất (Ubiquitous Language)
- Thực thể (Entity), đối tượng giá trị (Value Object), cụm (Aggregate), gốc cụm (Aggregate Root), đối tượng miền (Domain Object), dịch vụ miền (Domain Service)
- Mô hình hóa miền (Domain Modeling)

![DDD中的一些概念](https://img2024.cnblogs.com/blog/650581/202504/650581-20250408212933611-2127856955.png)

Những khái niệm này đóng vai trò định hướng cho việc phân chia miền nghiệp vụ. Tất nhiên cần kết hợp thêm với các khái niệm khác trong DDD.

Để phân chia tốt miền nghiệp vụ, điều quan trọng nhất là xây dựng được mô hình miền (Domain Model).

> Mô hình miền là sự trừu tượng hóa một miền nghiệp vụ có ranh giới xác định, phản ánh nghiệp vụ, người dùng và các hoạt động của người dùng trong miền đó, không liên quan đến kỹ thuật. Mô hình miền đảm bảo logic nghiệp vụ trong miền đều nằm gọn trong cùng một mô hình.

Làm sao để xây dựng mô hình miền? **Các phương pháp mô hình hóa miền thường dùng** gồm:

- **Event Storming (Bão sự kiện)**
- **Mô hình hóa bốn màu (Four-Color Modeling)**
- **Phân tích ca sử dụng (Use Case Analysis)**

##### Giới thiệu Event Storming

Event Storming là một phương pháp cộng tác hiệu quả theo hình thức workshop để phân tích và khám phá nghiệp vụ phức tạp, giúp rà soát nhanh và trực quan logic nghiệp vụ, nhận diện các sự kiện miền, lệnh, aggregate và các thành phần then chốt khác.
Nó bắt nguồn từ DDD, nhằm giúp các đội ngũ liên chức năng cộng tác hiệu quả để nhanh chóng khám phá nghiệp vụ phức tạp, xây dựng miền và phân chia ranh giới hệ thống.
"Storming" là tập hợp các lập trình viên và chuyên gia miền lại cùng brainstorm phân tích nghiệp vụ và trao đổi thảo luận. Nó lấy "sự kiện miền" (Domain Event) làm trung tâm để phân tích quy trình nghiệp vụ và xây dựng mô hình miền.

Event Storming sử dụng giấy ghi chú (sticky notes) nhiều màu sắc khác nhau để phân biệt các thành phần. Một số khái niệm cốt lõi gồm:

- **Sự kiện miền (Domain Event)**: sự thật nghiệp vụ đã xảy ra, phản ánh thay đổi trạng thái nghiệp vụ. Thường đặt tên theo dạng danh từ + động từ bị động. Ví dụ: Đơn hàng đã được tạo.
- **Lệnh (Command)**: hành động kích hoạt sự kiện, thường do người dùng hoặc hệ thống kích hoạt. Đặt tên theo dạng động từ + danh từ. Ví dụ: Gửi đơn hàng.
- **Aggregate / Aggregate Root**: tập hợp các logic nghiệp vụ gồm Entity và Value Object, duy trì tính nhất quán của quy tắc nghiệp vụ. Ví dụ: Aggregate Đơn hàng (chứa chi tiết đơn hàng, thông tin người dùng, v.v.).
- **Hệ thống bên ngoài (External System)**: phụ thuộc bên ngoài tương tác với hệ thống hiện tại, chẳng hạn dịch vụ bên thứ ba. Ví dụ: nền tảng gửi SMS.
- **Tác nhân (Actor)**: chủ thể kích hoạt lệnh và tương tác với hệ thống, có thể là người dùng, hệ thống hoặc tác vụ định kỳ. Ví dụ: người dùng, cổng thanh toán.
- **Mô hình đọc (Read Model)**: góc nhìn thông tin hỗ trợ ra quyết định, cung cấp dữ liệu cần thiết cho tác nhân. Ví dụ: góc nhìn theo dõi đơn hàng (hiển thị trạng thái, thời gian).
- **Chính sách (Policy)**: quy tắc nghiệp vụ định nghĩa logic phản hồi khi một sự kiện xảy ra, có thể sinh ra lệnh mới. Ví dụ: sau khi thanh toán thành công thì thông báo cho người dùng.
- **Ngữ cảnh giới hạn (Bounded Context)**: ranh giới của miền nghiệp vụ, phân chia phạm vi của các mô hình miền khác nhau, thường tương ứng với ranh giới Microservice.

Có thể thấy các khái niệm ở đây tương tự hoặc trùng khớp với nhiều khái niệm trong DDD.

**Các bước đơn giản để triển khai Event Storming**:

**1. Chuẩn bị**:

- Người tham gia: chuyên gia miền, lập trình viên, product manager và các bên liên quan nghiệp vụ/kỹ thuật.
- Công cụ: giấy ghi chú nhiều màu, bảng trắng, bút lông bảng.
- Địa điểm: tường phòng họp rộng để dễ cộng tác và trực quan hóa quy trình.

**2. Nhận diện sự kiện miền**:

- Quy trình: cả nhóm brainstorm xung quanh luồng nghiệp vụ, liệt kê các sự kiện chính và sắp xếp theo trục thời gian.
- Quy tắc: sự kiện phải đáp ứng điều kiện "đã xảy ra" và "làm thay đổi trạng thái nghiệp vụ"; loại bỏ sự kiện kỹ thuật hoặc thao tác truy vấn.

**3. Gắn kết lệnh và tác nhân**:

- Gắn nhãn lệnh kích hoạt cho từng sự kiện (ví dụ người dùng đã đăng ký) và xác định tác nhân thực hiện (ví dụ người dùng, hệ thống).
- Xử lý các tình huống ngoại lệ hoặc nghịch đảo, thảo luận các kịch bản thất bại như thanh toán thất bại.

**4. Phân chia Bounded Context và Aggregate**:

- Bounded Context: gom nhóm các sự kiện dựa trên ngữ nghĩa nghiệp vụ (như quản lý người dùng, xử lý đơn hàng) để tạo thành các miền độc lập.
- Thiết kế Aggregate: trích xuất danh từ từ lệnh và sự kiện (như "đơn hàng", "người dùng"), tổ hợp thành Aggregate và xác định ranh giới Aggregate Root.

**5. Xây dựng mô hình miền**:

- Tinh chỉnh mô hình: định nghĩa Entity, Value Object, Domain Service; kiểm chứng xem mô hình có hỗ trợ đầy đủ mọi quy trình nghiệp vụ hay không.
- Đầu ra: sơ đồ ánh xạ ngữ cảnh (Context Map) và bảng ngôn ngữ thống nhất (Ubiquitous Language).

Hai phương pháp mô hình hóa còn lại là mô hình hóa bốn màu và phân tích ca sử dụng, bạn đọc có thể tự tìm hiểu thêm.

#### Phương pháp tách 3: Dựa theo độ ổn định và tần suất thay đổi của nghiệp vụ

Trong hệ thống nghiệp vụ, cần phân biệt phần thay đổi và phần ít thay đổi.

Phần ít thay đổi có độ ổn định tương đối cao, có thể làm thành dịch vụ dùng chung.

Phần thay đổi thường xuyên cũng có thể tách riêng thành dịch vụ độc lập.

Ví dụ trong hệ thống thương mại điện tử: các module thông tin người dùng, thông tin sản phẩm thường có độ ổn định cao; trong khi các trang sự kiện vận hành, khuyến mãi thay đổi rất thường xuyên.

#### Phương pháp tách 4: Nghiệp vụ cốt lõi và nghiệp vụ phi cốt lõi

Nghiệp vụ cốt lõi là các dịch vụ chính cần đảm bảo tính sẵn sàng cao (high availability); còn nghiệp vụ phi cốt lõi khi gặp tắc nghẽn có thể suy giảm dịch vụ (degradation).

Đây là cách phân chia tương đối thô, có thể dùng làm một góc nhìn để cân nhắc tách dịch vụ.

Người ta còn gọi đây là dịch vụ trên luồng chính (main path / core workflow) và dịch vụ trên luồng phụ.

Ví dụ trong hệ thống thương mại điện tử: tìm kiếm sản phẩm -> xem chi tiết sản phẩm -> thêm vào giỏ hàng -> đặt hàng thanh toán -> dịch vụ thanh toán. Đây là luồng chính của giao dịch sản phẩm, cũng là quy trình cốt lõi nhất, bắt buộc phải vận hành với độ tin cậy cao.

Trong khi đó, việc xem chi tiết đơn hàng sau khi mua là nghiệp vụ phi cốt lõi.

### Chiều kích kỹ thuật

Nếu phân chia từ chiều kích kỹ thuật, ta có thể cân nhắc các khía cạnh sau:

**Hiệu năng cao, độ tin cậy, tính bảo mật, khả năng mở rộng, tính đa dạng công nghệ, tính dùng chung, độ ổn định.**

Ngoài ra còn có **các chức năng mà kỹ thuật cung cấp cho nghiệp vụ**, chẳng hạn hệ thống đẩy thông báo, hệ thống cache phân tán, hệ thống giám sát (monitoring), v.v. Tất nhiên đây đều là những hệ thống tương đối lớn.

**Hiệu năng cao**

Tách riêng các tính năng hoặc module có yêu cầu hiệu năng cao hoặc chịu áp lực tải lớn, tránh để vấn đề hiệu năng ảnh hưởng đến các dịch vụ khác và làm tắc nghẽn toàn bộ chuỗi gọi dịch vụ.

Ví dụ các hệ thống có lượng truy cập đột biến rất lớn trong thương mại điện tử: hệ thống săn sale, flash sale (seckill).

**Độ tin cậy**

Tách riêng các tính năng hoặc module yêu cầu độ tin cậy cao, định nghĩa thành **dịch vụ cốt lõi**, cô lập khỏi các dịch vụ phi cốt lõi trong chuỗi để đảm bảo tính sẵn sàng cao cho dịch vụ cốt lõi.

Ví dụ trong luồng mua sắm, giao dịch sản phẩm là dịch vụ cốt lõi cần độ sẵn sàng cao; còn xem chi tiết đơn hàng sau giao dịch có thể coi là dịch vụ phi cốt lõi.

**Tính dùng chung**

Tinh lọc các chức năng được đa số nghiệp vụ sử dụng thường xuyên, tách thành dịch vụ nền tảng hoặc dịch vụ dùng chung.

Ví dụ các tính năng trong Microservices như: giới hạn lưu lượng (rate limiting), xác thực/phân quyền, cô lập, thu thập log, bảo mật, v.v.

Ngoài ra còn các hệ thống dùng chung lớn hơn như hệ thống đẩy thông báo, hệ thống cache, hệ thống giám sát.

**Độ ổn định**

Tách các dịch vụ ít thay đổi và ổn định thành dịch vụ độc lập, hoặc các dịch vụ thay đổi quá thường xuyên cũng có thể tách thành dịch vụ độc lập.

### Chiều kích cơ cấu tổ chức

Chiều kích này dựa trên Định luật Conway:

> "Tổ chức thiết kế hệ thống sẽ tạo ra một thiết kế tương đồng với cấu trúc giao tiếp giữa các thành viên trong tổ chức đó."

Nói đơn giản, kiến trúc phần mềm của một công ty thường phản ánh cơ cấu tổ chức của công ty đó. Ví dụ:

- Nếu công ty có nhiều đội ngũ độc lập cùng phát triển các module nghiệp vụ khác nhau, hệ thống cuối cùng thường là sự kết hợp của nhiều dịch vụ độc lập (như kiến trúc Microservices — cũng có thể hiểu là dùng giải pháp kỹ thuật để khớp với cách thức cộng tác của tổ chức).
- Nếu công ty chỉ có một đội ngũ tập trung cao độ, hệ thống thường có xu hướng theo kiến trúc Monolith.

> Định luật Conway nhấn mạnh: "Nếu bạn muốn thay đổi kiến trúc hệ thống, trước tiên hãy điều chỉnh cơ cấu tổ chức."

Quy mô đội ngũ Microservices thường được giữ ở mức "đội ngũ hai chiếc bánh pizza" (6–10 người). Việc phát triển, kiểm thử, triển khai và vận hành Microservice đều có thể hoàn tất trong nội bộ một đội ngũ; Microservice tự chủ thì đội ngũ cũng độc lập và tự chủ.

### Chiều kích dữ liệu

Chiều kích dữ liệu đi liền với việc tách nghiệp vụ: dữ liệu được tách theo nghiệp vụ, mỗi nghiệp vụ sau khi tách sẽ có cơ sở dữ liệu độc lập của riêng mình.

## Các vấn đề thường gặp khi tách Microservices

### 1. Độ hạt (granularity) của dịch vụ bị tách quá mức, quá nhỏ

Chữ "Micro" (vi mô) trong Microservices rất dễ khiến người ta nghĩ đến những dịch vụ cực nhỏ. Thực ra "Micro" chỉ là tính từ mô tả độ hạt của dịch vụ — nó có thể nhỏ, vừa hoặc lớn; miễn là dịch vụ sau khi tách phải phù hợp với kỹ thuật, đà phát triển nghiệp vụ và đội ngũ.

**Vấn đề**:

Nếu chạy theo chữ "Micro" quá mức, tách cả một class đơn lẻ hay một chức năng nhỏ thành dịch vụ độc lập, sẽ dẫn đến hàng loạt dịch vụ tí hon, số lượng dịch vụ bùng nổ; việc triển khai, gỡ lỗi, bảo trì đều phức tạp hơn; chi phí vận hành tăng vọt; gọi liên dịch vụ dày đặc gây suy giảm hiệu năng; mỗi đội ngũ phải bảo trì quá nhiều dịch vụ...

Ngược lại, nếu tách quá thô thì chưa giải phóng được sự phụ thuộc giữa các miền nghiệp vụ, một dịch vụ bị phình to và khó mở rộng độc lập.

Cần phải cân bằng tốt giữa độ hạt của dịch vụ và độ phức tạp của hệ thống.

**Giải pháp**:

- 1. **Tuân thủ nguyên tắc gắn kết cao**: tránh tách dịch vụ quá mịn; một dịch vụ nên bao phủ trọn vẹn một miền nghiệp vụ hoặc một miền con (subdomain).
- 2. **Tách từng bước và cải tiến lặp lại**: không cần hoàn tất tách trong một lần; có thể bắt đầu từ độ hạt lớn rồi tiến hóa dần xuống độ hạt nhỏ phù hợp, hoặc bắt đầu từ nghiệp vụ phi cốt lõi rồi điều chỉnh theo phản hồi thực tế.

### 2. Chia sẻ dữ liệu hoặc mã nguồn giữa các dịch vụ

**Vấn đề**:

Nhiều dịch vụ sau khi tách vẫn đọc trực tiếp cùng một bảng database hoặc dùng chung kho mã nguồn (ví dụ package JAR dùng chung), dẫn đến kết nối chặt (high coupling), phá vỡ tính độc lập và tự chủ của dịch vụ.

**Giải pháp**:

- 1. **Cơ sở dữ liệu độc lập**: mỗi dịch vụ sở hữu database riêng, cô lập dữ liệu.
- 2. **Truy cập dữ liệu qua API**: nếu cần dữ liệu của dịch vụ khác, hãy lấy thông qua API hoặc đăng ký nhận sự kiện (event subscription).

### 3. Tách quá sớm hoặc mù quáng áp dụng kiến trúc Microservices

**Vấn đề**:

Không phải hệ thống nào cũng phù hợp với kiến trúc Microservices. Khi yêu cầu nghiệp vụ chưa rõ ràng hoặc quy mô chưa đủ lớn mà đã vội vàng đưa Microservices vào, sẽ khiến tốc độ bàn giao nghiệp vụ chậm lại, đội ngũ bị quá tải vì phải duy trì quá nhiều dịch vụ.

**Giải pháp**:

- 1. **Tách theo hướng tiến hóa**: thường bắt đầu từ Monolith rồi tách dần: Monolith lớn -> nhiều ứng dụng -> kiến trúc Microservices.
- 2. **Thời điểm áp dụng Microservices**: xem lại mục **Thời điểm đưa kiến trúc Microservices vào và tách dịch vụ** ở trên.

### 4. Monolith phân tán (Distributed Monolith — ranh giới dịch vụ không rõ ràng)

**Vấn đề**:

Các dịch vụ tuy đã tách riêng về mặt vật lý, nhưng về mặt logic lại phụ thuộc chặt chẽ với nhau (như chia sẻ dữ liệu, gọi đồng bộ liên tục), dẫn đến nhiều phụ thuộc khi triển khai, đánh mất lợi thế triển khai và mở rộng độc lập của Microservices; chi phí bảo trì không giảm mà còn tăng.

**Giải pháp**:

- 1. **Áp dụng Domain-Driven Design (DDD)**: trước khi tách, dùng DDD để mô hình hóa miền và rà soát quy trình nghiệp vụ nhằm xác định rõ ranh giới và trách nhiệm, đảm bảo dịch vụ tự chủ.
- 2. **Giao tiếp bất đồng bộ**: sử dụng kiến trúc hướng sự kiện (như Kafka) để tách rời các dịch vụ và giảm phụ thuộc trực tiếp.

### 5. Tách một lần duy nhất và bỏ qua sự tiến hóa kiến trúc

**Vấn đề**:

Cố gắng tách xong toàn bộ dịch vụ ngay trong một lần, hoặc sau khi tách xong thì cho rằng mọi thứ đã ổn thỏa và không cần điều chỉnh nữa. Thực tế, nghiệp vụ và quy mô đội ngũ sẽ tiếp tục thay đổi, có thể khiến ranh giới dịch vụ cũ không còn phù hợp.

**Giải pháp**:

- 1. **Tách tiến hóa**: bắt đầu từ nghiệp vụ cốt lõi (như đơn hàng, thanh toán) rồi tinh chỉnh dần, hoặc bắt đầu thực hành từ nghiệp vụ phi cốt lõi.
- 2. **Mẫu Strangler Fig (Kẻ bóp nghẹt)**: từng bước xây dựng dịch vụ mới ở bên ngoài hệ thống cũ và thay thế dần các tính năng cũ.

## Tài liệu tham khảo

- 《[微服务架构设计模式](https://book.douban.com/subject/33425123/)》 (*Microservices Patterns*) — Tác giả: Chris Richardson
- 《[领域驱动设计：软件核心复杂性应对之道](https://book.douban.com/subject/5344973/ "领域驱动设计：软件核心复杂性应对之道")》 (*Domain-Driven Design*) — Tác giả: Eric Evans
- https://www.eventstorming.com/ Trang web giới thiệu về Event Storming
- 《[微服务实战](https://book.douban.com/subject/35055826/)》 (*Microservices in Action*) — Tác giả: Morgan Bruce / Paulo A. Pereira
