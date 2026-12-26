Phân tích các Anti-pattern phổ biến trong thiết kế kiến trúc Microservices

## Lời mở đầu

Kiến trúc Microservices đã trở thành mô hình chủ đạo trong phát triển phần mềm hiện đại. Nó tách các ứng dụng lớn thành nhiều service nhỏ, tự chủ để nâng cao tính linh hoạt, khả năng mở rộng và khả năng chịu lỗi của hệ thống.

Tuy nhiên, trong quá trình triển khai thực tế, các lập trình viên thường vô tình rơi vào nhiều Anti-pattern khác nhau. Những Anti-pattern này không những không phát huy được ưu thế của Microservices mà còn làm phát sinh thêm độ phức tạp, thậm chí khiến hệ thống khó bảo trì và tiến hóa hơn cả kiến trúc Monolith. Việc hiểu sâu các Anti-pattern này và nguyên nhân hình thành của chúng là điều tối quan trọng để xây dựng một hệ thống Microservices thực sự hiệu quả.

Bài viết này sẽ phân tích có hệ thống các Anti-pattern phổ biến nhất trong kiến trúc Microservices (phần mở đầu nêu tám loại, nội dung đi sâu phân tích sáu loại trọng tâm), từ mô tả vấn đề, phân tích nguyên nhân đến các chiến lược phòng tránh và giải pháp cụ thể, giúp đội ngũ phát triển tránh được những cái bẫy này trong quá trình thiết kế và triển khai kiến trúc, từ đó hiện thực hóa giá trị thực sự của kiến trúc Microservices.

## 1. Distributed Monolith (Monolith phân tán)

### 1.1 Mô tả vấn đề

Distributed Monolith (Monolith phân tán) là một trong những Anti-pattern phổ biến và nguy hiểm nhất trong kiến trúc Microservices. Nó chỉ việc hệ thống về bề ngoài được tách thành nhiều service, nhưng giữa các service tồn tại sự kết dính chặt (tight coupling), về bản chất vẫn tạo thành một Monolith phân tán.

Trong kiến trúc này, mặc dù mã nguồn được chia vào các repository hoặc service khác nhau, quan hệ gọi giữa các service lại chằng chịt phức tạp. Bất kỳ thay đổi nào ở một service cũng có thể ảnh hưởng đến các service khác, dẫn đến việc triển khai và phát hành bắt buộc phải phối hợp đồng bộ, hoàn toàn đánh mất ưu thế độc lập của Microservices.

Distributed Monolith thường biểu hiện ở việc các service nắm giữ trực tiếp tham chiếu dữ liệu của nhau, dùng chung bảng cơ sở dữ liệu, hoặc tương tác sâu thông qua các lời gọi đồng bộ point-to-point, tạo thành một mạng lưới phụ thuộc đan xen chặt chẽ.

Mối nguy hại của mô hình này là nó mang đồng thời nhược điểm của cả kiến trúc Monolith lẫn Microservices:

Vừa gánh chịu độ phức tạp của hệ thống phân tán (lời gọi mạng, quản trị service, distributed transaction), vừa đánh mất tính linh hoạt của Microservices (triển khai độc lập, mở rộng độc lập, tech stack độc lập). Khi bảo trì một hệ thống như vậy, đội ngũ thường nhận ra rằng sửa một tính năng cần phải sửa đồng thời nhiều service, còn khi triển khai lại phải thận trọng điều phối tính tương thích phiên bản giữa các service, cuối cùng khiến chu kỳ phát hành kéo dài và độ ổn định hệ thống suy giảm.

### 1.2 Nguyên nhân phát sinh

Distributed Monolith thường bắt nguồn từ sai lệch nhận thức và sai sót thực hành ở nhiều khía cạnh.

- Trước hết là quy hoạch kiến trúc thiếu bài bản:

Nhiều đội ngũ trong giai đoạn đầu tách service không thực hiện đầy đủ domain modeling và phân tích ranh giới, mà chỉ đơn giản tách theo tầng kỹ thuật (như tách tầng Web, tầng Persistence) hoặc theo cơ cấu tổ chức đội nhóm, chứ không thực sự hiểu rõ ranh giới nghiệp vụ và ngữ cảnh. Cách tách tùy tiện này tất yếu dẫn đến trách nhiệm giữa các service không rõ ràng và ranh giới mờ nhạt, gieo mầm cho sự kết dính chặt về sau.

- Tích tụ nợ kỹ thuật (technical debt):

Trong quá trình chuyển đổi sang Microservices, để hoàn thành nhanh nhiệm vụ, các đội ngũ thường áp dụng kiểu "refactor bằng copy-paste": sao chép trực tiếp logic nghiệp vụ từ mã nguồn Monolith cũ sang service mới, đồng thời giữ nguyên cấu trúc dùng chung cơ sở dữ liệu ban đầu.

Cách làm này trong ngắn hạn có vẻ như đã hoàn thành việc chuyển sang Microservices, nhưng thực chất chỉ đang dùng hình thức Microservices để duy trì cấu trúc nội tại của Monolith.

Một nguyên nhân quan trọng khác là thiếu tư duy và phương pháp luận Domain-Driven Design (DDD). Đội ngũ chưa hiểu sâu các khái niệm cốt lõi của lĩnh vực nghiệp vụ như Aggregate Root, Bounded Context..., dẫn đến việc phân chia ranh giới service không hợp lý.

### 1.3 Giải pháp

Cốt lõi để tránh Distributed Monolith là thiết lập ngay từ đầu các ranh giới domain rõ ràng và mô hình tương tác kết dính lỏng (loose coupling).

Trước khi chuyển đổi sang Microservices, đội ngũ nên đầu tư đủ thời gian để phân tích nghiệp vụ và domain modeling, sử dụng Event Storming hoặc các kỹ thuật cộng tác tương tự để nhận diện các khái niệm nghiệp vụ cốt lõi, các sự kiện nghiệp vụ chính và ranh giới Aggregate.

Bằng cách này, có thể đảm bảo mỗi service có một trách nhiệm nghiệp vụ rõ ràng, độc lập; các service tương tác với nhau thông qua các interface được định nghĩa tốt thay vì truy cập trực tiếp vào phần triển khai nội bộ của nhau.

Ở tầng kỹ thuật, cần thực thi nghiêm ngặt **nguyên tắc loose coupling giữa các service**:

Mỗi service sở hữu schema cơ sở dữ liệu độc lập, nghiêm cấm truy vấn trực tiếp cơ sở dữ liệu xuyên service;

Các service giao tiếp với nhau thông qua messaging bất đồng bộ hoặc API được định nghĩa rõ ràng;

Đưa API Gateway vào để thống nhất điểm vào của service, tránh việc các service gọi trực tiếp point-to-point lẫn nhau.

Ngoài ra, cần thiết lập cơ chế Contract Testing để đảm bảo mọi thay đổi interface giữa các service đều có thể được phát hiện và phối hợp kịp thời. Chỉ khi kết hợp đồng bộ các biện pháp mang tính hệ thống này, chúng ta mới thực sự xây dựng được một hệ thống Microservices có vòng đời độc lập.

## 2. Shared Database (Dùng chung cơ sở dữ liệu)

### 2.1 Mô tả vấn đề

Anti-pattern Shared Database (dùng chung cơ sở dữ liệu) xảy ra khi nhiều microservice cùng dùng chung một instance cơ sở dữ liệu hoặc cùng một nhóm bảng dữ liệu, vi phạm nguyên tắc cơ bản của kiến trúc Microservices rằng mỗi service phải sở hữu kho lưu trữ dữ liệu độc lập.

Trong mô hình này, Service A có thể đọc hoặc ghi trực tiếp vào bảng dữ liệu thuộc sở hữu của Service B. Ranh giới giữa các service bị phá vỡ hoàn toàn ở tầng dữ liệu, và bất kỳ thay đổi cấu trúc dữ liệu nào cũng có thể ảnh hưởng đến nhiều service.

Khi một service muốn tối ưu hóa mô hình truy cập dữ liệu của mình, nó buộc phải cân nhắc tác động đến các service khác, từ đó đánh mất khả năng tiến hóa độc lập.

Anti-pattern này dẫn đến hàng loạt vấn đề kỹ thuật nghiêm trọng:

- Tính nhất quán dữ liệu và ranh giới transaction trở nên mờ nhạt, khó đảm bảo tính nguyên tử (atomicity) cho các thay đổi dữ liệu xuyên service;

- Phát sinh sự kết dính ngầm (implicit coupling) giữa các service; việc tối ưu hiệu năng truy vấn của một service có thể làm ảnh hưởng đến chức năng của service khác;

- Việc tiến hóa database schema buộc phải điều phối tất cả các bên phụ thuộc, trở thành nút thắt cổ chai cho sự phát triển của hệ thống;

- Quan trọng hơn, đội ngũ sẽ dần hình thành thói quen "đi đường tắt", không còn nghiêm túc suy nghĩ về việc phân chia ranh giới service, khiến toàn bộ kiến trúc dần thoái hóa thành Distributed Monolith khoác áo Microservices.

### 2.2 Nguyên nhân phát sinh

Anti-pattern Shared Database thường có nguyên nhân lịch sử và các cân nhắc thực tế riêng.

Dưới góc độ lịch sử, nhiều hệ thống Microservices tiến hóa dần từ kiến trúc Monolith. Trong quá trình chuyển đổi, để giảm độ phức tạp và rủi ro của việc di chuyển dữ liệu, đội ngũ chọn cách giữ lại cơ sở dữ liệu dùng chung ban đầu và chỉ tách service ở tầng ứng dụng. Chiến lược cải tạo từng bước này tuy giảm rủi ro ngắn hạn nhưng lại gieo mầm nguy cơ cho việc bảo trì dài hạn.

Dưới góc độ thực tế, đôi khi đội ngũ dùng chung cơ sở dữ liệu như một giải pháp "tiện lợi" để xử lý truy vấn dữ liệu xuyên service.

Ví dụ, khi Service A cần hiển thị dữ liệu của Service B, cách nhanh nhất là để Service A truy vấn thẳng vào cơ sở dữ liệu của Service B thay vì lấy dữ liệu qua API do Service B cung cấp. Cách làm này trong ngắn hạn quả thực nâng cao hiệu suất phát triển, nhưng về dài hạn sẽ gây tổn hại nghiêm trọng đến sức khỏe kiến trúc hệ thống.

Ngoài ra, một số đội ngũ nhận thức chưa đầy đủ về độ phức tạp của quản lý dữ liệu trong Microservices, chưa ý thức được tầm quan trọng và sự cần thiết của việc mỗi service phải có kho lưu trữ dữ liệu độc lập.

### 2.3 Chiến lược phòng tránh

Chìa khóa để ngăn chặn Anti-pattern Shared Database là thiết lập cơ chế ràng buộc ở cả hai tầng: quy chế và kỹ thuật.

Ở tầng quy chế, cần đặt "mỗi service sở hữu cơ sở dữ liệu độc lập" thành một nguyên tắc kiến trúc bất khả xâm phạm, kiểm soát chặt chẽ trong code review và architecture review. Ngay khi phát hiện trường hợp truy cập trực tiếp cơ sở dữ liệu xuyên service, phải yêu cầu khắc phục lập tức.

Đồng thời, phổ biến các nguyên tắc cơ bản về quản lý dữ liệu Microservices trong đội ngũ để mọi lập trình viên đều hiểu rõ tại sao không được dùng chung cơ sở dữ liệu.

Ở tầng kỹ thuật, có thể áp dụng các biện pháp tại tầng truy cập cơ sở dữ liệu để củng cố ràng buộc này.

Ví dụ, sử dụng quản lý phân quyền người dùng cơ sở dữ liệu, cấp cho mỗi service một database user riêng và giới hạn chỉ được truy cập các bảng trong schema của chính nó; hoặc sử dụng tính năng multi-tenancy của các ORM framework để ngăn chặn truy cập dữ liệu vượt ranh giới ngay từ tầng kỹ thuật.

Đối với những tình huống thực sự cần hiển thị dữ liệu xuyên service, nên giải quyết bằng các cách chính thống như API aggregation, CQRS (Command Query Responsibility Segregation) hoặc sao chép dữ liệu (data replication), thay vì dùng chung cơ sở dữ liệu trực tiếp.

## 3. Quá mức Microservice hóa (Nanoservices)

### 3.1 Vấn đề

Quá mức Microservice hóa, còn gọi là Nanoservices hoặc quá tải Microservices, chỉ việc tách hệ thống thành quá nhiều service quá nhỏ, mỗi service chỉ chứa rất ít logic nghiệp vụ, thậm chí một tính năng đơn giản cũng bị chia thành hàng chục service con.

Cách làm này về bề ngoài có vẻ tuân thủ nguyên tắc của Microservices, nhưng thực chất lại đẩy độ phức tạp của kiến trúc Microservices lên đến cực đoan. Mỗi service đều cần chi phí hạ tầng riêng như cấu hình triển khai, giám sát cảnh báo, quản lý log, health check, load balancing... Khi số lượng service lên đến hàng chục thậm chí hàng trăm, những chi phí này sẽ tạo thành gánh nặng vận hành khổng lồ.

Tác hại của việc Microservice hóa quá mức là toàn diện:

- Thứ nhất, độ phức tạp của hệ thống phân tán tăng theo cấp số nhân cùng với số lượng service, khiến việc debug xuyên service và xác định sự cố trở nên cực kỳ khó khăn;
- Thứ hai, chuỗi lời gọi (call chain) giữa các service bị kéo dài; một thao tác nghiệp vụ có thể liên quan đến sự phối hợp của hàng chục service, khiến độ trễ mạng tích lũy làm suy giảm hiệu năng;
- Thứ ba, đội ngũ phải bảo trì một lượng lớn định nghĩa service, tài liệu interface và cấu hình triển khai, làm tăng mạnh tải nhận thức (cognitive load);
- Cuối cùng, quá nhiều lời gọi đồng bộ giữa các service sẽ khuếch đại nguy cơ lan truyền lỗi; sự cố ở một service có thể dẫn đến hiệu ứng tuyết lở (cascading failure) trên toàn bộ chuỗi lời gọi.

### 3.2 Phân tích nguyên nhân phát sinh

Quá mức Microservice hóa thường bắt nguồn từ việc hiểu và áp dụng giáo điều các nguyên tắc của Microservices.

Một số đội ngũ hoặc lãnh đạo kỹ thuật theo đuổi quá mức tính "thuần khiết" và "đơn trách nhiệm" (Single Responsibility) của service, cưỡng ép tách một tính năng vốn có tính gắn kết cao thành nhiều phần nhỏ hơn với suy nghĩ "càng nhỏ càng tốt".

Cách hiểu này đã bỏ qua mục tiêu cốt lõi của kiến trúc Microservices là nâng cao khả năng bảo trì và mở rộng của hệ thống, chứ không phải đơn giản là giảm số dòng code của từng service.

Một nguyên nhân quan trọng khác là thiếu đánh giá thực nghiệm về độ mịn (granularity) của service và thiếu phân tích chi phí - lợi ích.

Trong các dự án thực tế, đội ngũ thường không xây dựng khung đánh giá tính hợp lý của độ mịn service, mà chỉ quyết định phân chia dựa trên cảm tính hoặc bắt chước theo "thực tiễn của các công ty lớn". Một số tổ chức thậm chí còn đặt ra KPI sai lệch về "số lượng service", khiến đội ngũ tách service quá mức chỉ để chạy theo con số.

Ngoài ra, còn có trường hợp trong quá trình chuyển đổi sang Microservices không thiết lập cơ chế gộp lại (merge) service; khi nghiệp vụ phát triển, một số service lẽ ra nên được gộp lại nhưng do quán tính tổ chức nên vẫn bị giữ tách rời.

### 3.3 Giải pháp

Chìa khóa để tránh quá mức Microservice hóa là xây dựng hệ thống đánh giá độ mịn service khoa học và ý thức rõ về chi phí.

Trước hết, đội ngũ cần nhận thức rằng Microservices không phải là bữa trưa miễn phí; việc thêm mỗi service đều kéo theo chi phí hạ tầng và vận hành tương ứng.

Trước khi quyết định có tách thêm một service mới hay không, cần thực hiện phân tích chi phí - lợi ích rõ ràng, đánh giá tỷ lệ giữa lợi ích mang lại (triển khai độc lập, mở rộng độc lập, đa dạng tech stack) và chi phí phải gánh (tăng độ phức tạp vận hành, tăng chi phí phối hợp giữa các service).

Thứ hai, cần áp dụng chiến lược khám phá ranh giới service theo từng bước.

Ở giai đoạn đầu chuyển đổi sang Microservices, có thể giữ độ mịn service tương đối thô; khi hiểu sâu hơn về lĩnh vực nghiệp vụ, mới từng bước nhận diện những ranh giới cần tách tiếp. Khái niệm Bounded Context trong Domain-Driven Design là một tham chiếu rất tốt — một Bounded Context thường tương ứng với một lĩnh vực nghiệp vụ có tính gắn kết cao và không nên bị tách quá nhỏ. Đối với các module chức năng có ranh giới chưa rõ ràng, có thể tổ chức code theo dạng module bên trong service trước, đợi đến khi ranh giới rõ nét rồi mới cân nhắc tách ra.

## 4. Circular Dependency giữa các service (Phụ thuộc vòng)

### 4.1 Mô tả vấn đề

Circular Dependency (phụ thuộc vòng) giữa các service là tình trạng hai hoặc nhiều service hình thành quan hệ gọi lẫn nhau, tạo thành một vòng phụ thuộc có hướng.

Ví dụ, Service A gọi API của Service B và Service B lại gọi API của Service A; hoặc Service A gọi Service B, Service B gọi Service C, rồi Service C lại gọi Service A.

Phụ thuộc vòng vốn là vấn đề cần hết sức tránh trong kiến trúc Monolith, và trong kiến trúc Microservices nó còn gây ra hàng loạt vấn đề nghiêm trọng về runtime và quản trị.

Vấn đề trực tiếp nhất do phụ thuộc vòng gây ra là thế khó về thứ tự triển khai.

Nếu Service A phụ thuộc Service B thì Service B phải được triển khai trước Service A. Nhưng khi có phụ thuộc vòng, bạn không thể xác định service nào nên triển khai trước vì chúng phụ thuộc lẫn nhau. Lúc khởi động, nếu Service A khởi động trước và cố gọi Service B trong khi Service B chưa khởi động xong, lời gọi có thể thất bại;

và ngược lại cũng vậy. Hơn nữa, phụ thuộc vòng còn làm tăng độ kết dính của hệ thống, khiến việc kiểm thử, hiểu và tiến hóa từng service riêng lẻ trở nên khó khăn, vì kiểm thử bất kỳ bên nào cũng phải chạy đồng thời bên còn lại.

### 4.2 Nguyên nhân phát sinh

Phụ thuộc vòng thường bắt nguồn từ ranh giới domain mờ nhạt và việc hiểu chưa đầy đủ về nghiệp vụ.

Khi phân chia service, nếu hai lĩnh vực nghiệp vụ thực sự tồn tại nhu cầu gọi qua lại lẫn nhau, mà đội ngũ không đứng ở tầng trừu tượng cao hơn để xem xét mối quan hệ này, thì rất dễ hình thành vòng lặp.

Ví dụ, User Service có thể cần gọi Order Service để kiểm tra xem người dùng có đơn hàng chưa hoàn thành hay không, trong khi Order Service lại cần gọi User Service để lấy thông tin người dùng. Kiểu gọi hai chiều trông có vẻ hợp lý này sẽ tạo thành một vòng phụ thuộc.

Một nguyên nhân phổ biến khác là thiếu góc nhìn kiến trúc thống nhất và cơ chế quản lý phụ thuộc.

Khi số lượng service nhiều, mỗi đội ngũ có thể chỉ tập trung vào service mình phụ trách mà không nhìn tổng thể quan hệ phụ thuộc giữa các service. Khi một yêu cầu mới cần thêm lời gọi từ Service A sang Service B, và tình cờ một interface của Service B lại đang phụ thuộc Service A, phụ thuộc vòng sẽ hình thành một cách âm thầm.

Ngoài ra, một số thư viện dùng chung (shared library) hoặc component công cộng thiết kế không hợp lý cũng có thể vô tình đưa vào phụ thuộc vòng.

### 4.3 Chiến lược phòng tránh

Để phá vỡ và phòng ngừa phụ thuộc vòng, cần tác động đồng thời từ ba tầng: thiết kế kiến trúc, quy chuẩn mã nguồn và ràng buộc bằng công cụ.

Ở tầng thiết kế kiến trúc, nên loại bỏ vòng lặp bằng cách đưa vào tầng trung gian hoặc xem xét lại ranh giới domain. Với ví dụ User Service và Order Service ở trên, có thể tạo một domain service độc lập (như Customer Service hoặc User Order Aggregation Service) để xử lý thống nhất logic nghiệp vụ cần thông tin của cả hai bên, hoặc áp dụng mô hình giao tiếp bất đồng bộ hướng sự kiện (event-driven) để các service không cần gọi đồng bộ trực tiếp lẫn nhau.

Ở tầng quy chuẩn mã nguồn, cần ban hành và thực thi quy tắc quản lý phụ thuộc, ví dụ: cấm service gọi trực tiếp interface nội bộ của service khác, mọi lời gọi xuyên service phải đi qua API Gateway hoặc message bus;

trong code review cần kiểm tra kỹ liệu các phụ thuộc ngoài mới thêm vào có tạo ra vòng lặp hay không.

Về mặt kỹ thuật, có thể dùng công cụ phân tích phụ thuộc để tự động phát hiện Circular Dependency và cấu hình trong CI/CD pipeline sao cho nếu phát hiện vòng phụ thuộc thì build sẽ thất bại. Chỉ khi kết hợp nhiều tầng biện pháp như vậy mới có thể ngăn chặn hiệu quả việc hình thành và tích tụ phụ thuộc vòng.

## 5. Quá mức giao tiếp đồng bộ (Excessive Synchronous Communication)

### 5.1 Mô tả vấn đề

Anti-pattern quá mức giao tiếp đồng bộ chỉ việc lạm dụng các lời gọi đồng bộ HTTP/gRPC để giao tiếp giữa các service trong kiến trúc Microservices, khiến hệ thống hình thành các chuỗi lời gọi lồng sâu, độ trễ phản hồi tích lũy và khuếch đại, độ khả dụng tổng thể của hệ thống bị giới hạn bởi service yếu nhất trong chuỗi lời gọi.

Trong mô hình này, một request nghiệp vụ có thể kích hoạt hàng chục lời gọi đồng bộ xuyên service; độ trễ hoặc sự cố ở bất kỳ khâu nào cũng sẽ ảnh hưởng trực tiếp đến phản hồi cuối cùng, tạo thành một đồ thị phụ thuộc đồng bộ kết dính chặt.

Bản thân giao tiếp đồng bộ không phải là thứ xấu; trong một số tình huống (như đặt hàng cần phản hồi tức thì), nó là lựa chọn hợp lý. Nhưng vấn đề sẽ xuất hiện khi mọi tương tác giữa các service đều dùng chế độ đồng bộ.

Chuỗi lời gọi đồng bộ làm xấu trải nghiệm người dùng khi thời gian phản hồi cộng dồn của từng service có thể lên tới hàng trăm mili-giây thậm chí hàng giây; khả năng mở rộng của hệ thống bị hạn chế khi nút thắt hiệu năng ở một hot service sẽ chặn đứng cả chuỗi lời gọi; quan trọng hơn, hệ thống đồng bộ thiếu khả năng đệm (buffer) và phục hồi khi gặp sự cố cục bộ, khiến lỗi lan nhanh dọc theo chuỗi lời gọi.

### 5.2 Nguyên nhân phát sinh

Quá mức giao tiếp đồng bộ xuất phát từ nhiều nguyên nhân.

Trước hết là ảnh hưởng của quán tính tư duy. Nhiều lập trình viên đã quen với mô hình gọi phương thức trong lập trình hướng đối tượng, nên đơn giản ví von giao tiếp giữa các microservice như lời gọi hàm giữa các object, coi mô hình "anh trả dữ liệu này cho tôi rồi tôi xử lý tiếp" là đương nhiên. Quán tính tư duy này khiến đội ngũ theo bản năng chọn mô hình request-response đồng bộ khi thiết kế tương tác service.

Thứ hai là cân nhắc về chi phí và độ phức tạp triển khai. So với gọi đồng bộ, giao tiếp messaging bất đồng bộ đòi hỏi nhiều hạ tầng hỗ trợ hơn (như message queue, event bus), nhiều code hơn để xử lý gửi, nhận và xác nhận message, cũng như chiến lược kiểm thử phức tạp hơn. Dưới áp lực tiến độ bàn giao dự án, đội ngũ thường nghiêng về giải pháp đồng bộ "đơn giản" hơn mà bỏ qua nợ kỹ thuật dài hạn do lựa chọn đó gây ra.

Một số đội ngũ cũng chưa nhận thức đầy đủ ưu thế của kiến trúc bất đồng bộ, chưa thấy được giá trị to lớn của giao tiếp bất đồng bộ trong việc tách rời ranh giới service, nâng cao tính đàn hồi (resilience) của hệ thống và hỗ trợ Event Sourcing.

### 5.3 Chiến lược phòng tránh

Để tránh giao tiếp đồng bộ quá mức, cần xác định rõ nguyên tắc lựa chọn mô hình giao tiếp ngay từ giai đoạn thiết kế kiến trúc và thiết lập quy chuẩn kỹ thuật tương ứng.

Khi thiết kế tương tác giữa các service, cần phân biệt kỹ theo ngữ nghĩa nghiệp vụ xem tương tác nào thực sự cần chờ kết quả đồng bộ (như đặt hàng, trừ tiền tài khoản), và tương tác nào có thể thực thi bất đồng bộ (như gửi thông báo, cập nhật thống kê, kích hoạt quy trình tiếp theo).

Đối với các tình huống không cần kết quả tức thì, nên ưu tiên sử dụng mô hình giao tiếp messaging bất đồng bộ hoặc hướng sự kiện (event-driven).

Các chiến lược triển khai kỹ thuật cụ thể bao gồm:

- Đưa vào message queue (như Kafka, RabbitMQ) làm trung gian giao tiếp giữa các service; các service không gọi trực tiếp nhau mà phối hợp thông qua publish và subscribe sự kiện;

- Áp dụng kiến trúc hướng sự kiện (Event-Driven Architecture), publish kết quả của thao tác nghiệp vụ thành event để các service quan tâm tự động consume bất đồng bộ và xử lý logic tiếp theo;

- Đối với các tình huống thực sự cần lấy dữ liệu đồng bộ, cân nhắc sử dụng API aggregation service hoặc GraphQL Federation để lấy toàn bộ dữ liệu cần thiết trong một lần, thay vì để client gọi nhiều lần;

- Đưa vào tầng cache giữa các microservice; đối với dữ liệu ít thay đổi, cho phép sao chép dữ liệu tạm thời và lưu cache cục bộ để giảm tần suất gọi đồng bộ.

## 6. Thiết kế độ mịn service không hợp lý (Improper Service Granularity)

### 6.1 Mô tả vấn đề

Mục này tương tự với mục 3 (Quá mức Microservice hóa).

Thiết kế độ mịn service không hợp lý bao gồm cả hai thái cực: phân chia service quá thô hoặc quá mịn; cả hai trường hợp đều ảnh hưởng nghiêm trọng đến hiệu quả của kiến trúc Microservices.

Phân chia service quá thô nghĩa là nhồi quá nhiều chức năng nghiệp vụ vào một service; bên trong service vẫn giữ nguyên cấu trúc kiểu Monolith, đội ngũ không thể tận hưởng lợi ích của việc triển khai độc lập và mở rộng độc lập.

Phân chia service quá mịn (đã thảo luận ở mục 3) lại khiến số lượng service quá nhiều, kéo theo độ phức tạp vận hành và chi phí hệ thống quá lớn. Hai vấn đề này về bản chất là hai mặt của cùng một vấn đề — đều chưa tìm được điểm cân bằng tối ưu giữa ranh giới nghiệp vụ và năng lực kỹ thuật.

Các biểu hiện cụ thể của độ mịn không hợp lý gồm:

- Một service chứa quá nhiều lĩnh vực nghiệp vụ không liên quan, khiến codebase phình to và khó bảo trì;

- Tồn tại lượng lớn lời gọi đồng bộ vượt ranh giới giữa các service, cho thấy ranh giới phân chia không khớp với mô hình tương tác nghiệp vụ thực tế;

- Một số service có tải rất thấp trong khi một số khác lại trở thành nút thắt cổ chai, cho thấy đơn vị mở rộng (scaling unit) không khớp với phân bố tải thực tế;

- Khi sửa một chức năng nghiệp vụ, đội ngũ phải sửa đồng thời nhiều service, cho thấy ranh giới service không khớp với tần suất thay đổi nghiệp vụ.

### 6.2 Nguyên nhân phát sinh

Độ mịn service không hợp lý chủ yếu bắt nguồn từ năng lực domain modeling còn hạn chế và hiểu sai về nguyên tắc thiết kế Microservices.

Microservices nên được phân chia xoay quanh năng lực nghiệp vụ (Business Capability) chứ không phải theo tầng kỹ thuật. Tuy nhiên trong thực tế, nhiều đội ngũ vẫn quen phân chia service theo tầng kỹ thuật (frontend service, backend service, data service) hoặc theo cơ cấu tổ chức, thay vì phân tích hệ thống từ góc nhìn nghiệp vụ thực thụ.

Cách phân chia định hướng kỹ thuật này thường không phản ánh chính xác ranh giới nghiệp vụ, dẫn đến mô hình phối hợp giữa các service trở nên hỗn loạn.

Một nguyên nhân quan trọng khác là thiếu cân nhắc đến tính tiến hóa của hệ thống.

Hệ thống nghiệp vụ luôn thay đổi; ranh giới service hợp lý hôm nay có thể trở nên bất hợp lý khi nghiệp vụ phát triển. Nhưng nhiều đội ngũ khi thiết kế ranh giới service lại thiếu tầm nhìn xa, không tính đến hướng tiến hóa có thể xảy ra của nghiệp vụ, khiến ranh giới service phải sớm điều chỉnh lại chỉ trong thời gian ngắn.

Ngoài ra, sự phù hợp giữa quy mô đội ngũ và năng lực kỹ thuật cũng là yếu tố ảnh hưởng — đối với đội ngũ quy mô nhỏ, việc tách service quá mịn sẽ trở thành gánh nặng vì vượt quá năng lực vận hành thực tế của đội ngũ.

### 6.3 Giải pháp

Thiết kế độ mịn service phù hợp đòi hỏi tạo thành vòng lặp khép kín giữa domain modeling, kiểm chứng thực tế và điều chỉnh liên tục.

- Thứ nhất, nên áp dụng phương pháp luận Domain-Driven Design (DDD) để phân chia ranh giới service.

Sử dụng Event Storming để nhận diện các khái niệm domain cốt lõi, Aggregate Root, Bounded Context; một Bounded Context thường tương ứng với một microservice. Trong quá trình phân chia, cần tuân thủ nguyên tắc "high cohesion, low coupling" (gắn kết cao, kết dính lỏng), để mỗi service bao trọn một năng lực nghiệp vụ hoàn chỉnh và gắn kết, đồng thời các service tương tác tối thiểu thông qua các interface được định nghĩa tốt.

- Thứ hai, cần xây dựng tiêu chuẩn đánh giá độ mịn service.

Có thể đánh giá xem độ mịn service đã hợp lý chưa qua các khía cạnh sau: quy mô mã nguồn của service có vừa phải không (thường không quá vài chục nghìn dòng code); quyền sở hữu của đội ngũ (team ownership) có rõ ràng không (tốt nhất một service do một đội ngũ phụ trách); service có thể được triển khai và mở rộng độc lập không; mô hình tương tác giữa các service có khớp với ngữ nghĩa nghiệp vụ không; tần suất thay đổi của ranh giới service có khớp với tần suất thay đổi nghiệp vụ không.

- Cuối cùng, cần nhận thức rằng ranh giới service không phải là bất biến; cần cho phép liên tục điều chỉnh và tối ưu trong thực tiễn.

## Tổng kết

Các Anti-pattern trong kiến trúc Microservices rất đa dạng, nhưng chúng thường có chung những nguyên nhân gốc rễ:

hiểu hời hợt các nguyên tắc Microservices, đánh giá thấp độ phức tạp của hệ thống phân tán, và quy hoạch ngắn hạn đối với sự tiến hóa của kiến trúc.

Để tránh những Anti-pattern này, đội ngũ cần xây dựng năng lực quản trị kiến trúc có hệ thống, bao gồm quy trình domain modeling hoàn chỉnh, quy chuẩn quản lý API rõ ràng, cơ chế cô lập lỗi vững chắc, thiết kế độ mịn service hợp lý và quản lý nợ kỹ thuật liên tục.

Chỉ khi nội hóa những thực tiễn tốt nhất này thành văn hóa và năng lực của đội ngũ, chúng ta mới thực sự phát huy được ưu thế của kiến trúc Microservices, xây dựng được các hệ thống phần mềm hiện đại dễ bảo trì, dễ mở rộng và có thể tiến hóa bền vững.

Ở cấp độ thực hành, khuyến nghị đội ngũ thiết lập các cơ chế sau:

Định kỳ thực hiện architecture review để rà soát tính hợp lý của ranh giới service và sức khỏe của quan hệ phụ thuộc;

Triển khai Contract Testing giữa các service để đảm bảo tính tương thích interface;

Xây dựng thực hành Chaos Engineering để chủ động phát hiện điểm yếu của hệ thống trong các kịch bản lỗi;

Ban hành và thực thi quy chuẩn quản trị service nhằm ngăn chặn sự tích tụ nợ kỹ thuật.

Kiến trúc Microservices là một hành trình tiến hóa đòi hỏi đầu tư và tối ưu liên tục; chỉ khi duy trì sự quan tâm bền bỉ đến sức khỏe kiến trúc, hệ thống mới giữ được sự linh hoạt và ổn định ngay cả khi độ phức tạp ngày càng tăng.
