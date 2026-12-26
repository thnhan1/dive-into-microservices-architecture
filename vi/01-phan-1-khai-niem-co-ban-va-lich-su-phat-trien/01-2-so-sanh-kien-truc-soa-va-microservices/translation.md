01.1 Phân tích so sánh kiến trúc SOA và kiến trúc Microservices? Sự khác biệt giữa chúng là gì

## Kiến trúc SOA là gì

Kiến trúc SOA (Service-Oriented Architecture - Kiến trúc hướng dịch vụ) là mô hình kiến trúc chia ứng dụng Monolith (đơn khối) thành các dịch vụ có độ mịn thô (coarse-grained). Cốt lõi của nó là trừu tượng hóa các chức năng nghiệp vụ thành những dịch vụ độc lập, có thể tái sử dụng và gắn kết lỏng lẻo (loosely coupled); tức là đóng gói chức năng nghiệp vụ thành dịch vụ thông qua công nghệ CNTT, rồi công bố, tìm kiếm và gọi thông qua các giao diện chuẩn hóa (standardized interfaces) nhằm xây dựng hệ thống ứng dụng CNTT doanh nghiệp linh hoạt.

Từ góc độ phát triển kỹ thuật ứng dụng, đây là cách tổ chức các mô-đun chức năng của ứng dụng dưới dạng các dịch vụ độc lập, phân tán và có thể tái sử dụng; sau đó thông qua giao diện và hợp đồng (contract) tiêu chuẩn, các dịch vụ khác nhau có thể tích hợp xuyên nền tảng, xuyên ngôn ngữ và xuyên hệ thống để tạo thành các hệ thống ứng dụng của doanh nghiệp.

Việc tích hợp thường phụ thuộc vào Enterprise Service Bus (ESB - trục dịch vụ doanh nghiệp) để thực hiện giao tiếp và tích hợp giữa các dịch vụ.

> "Dịch vụ" ở đây: về mặt nghiệp vụ là đơn vị có khả năng thực hiện một chức năng nghiệp vụ hoàn chỉnh và độc lập; về mặt chương trình là một đơn vị chức năng độc lập chứa đầy đủ mã nguồn và dữ liệu.

Mục tiêu của SOA là nâng cao khả năng tái sử dụng các tài sản CNTT của doanh nghiệp, giảm chi phí tích hợp hệ thống CNTT, đồng thời cải thiện tính linh hoạt nghiệp vụ và tốc độ phản hồi của CNTT.
Trong kiến trúc SOA, mọi thành phần đều độc lập tự chủ và có thể cung cấp dịch vụ cho các thành phần khác.


Sơ đồ minh họa kiến trúc SOA đơn giản:

![Sơ đồ minh họa kiến trúc SOA đơn giản](https://github.com/user-attachments/assets/5faf305f-aa1b-441e-aac9-0930b49f3a33)


## Ba giai đoạn phát triển của kiến trúc SOA

Khái niệm SOA (Service-Oriented Architecture - Kiến trúc hướng dịch vụ) được công ty Gartner đề xuất lần đầu vào năm 1996.

Thời điểm đó, công nghệ phần mềm và môi trường thị trường chưa chín muồi nên SOA chưa được chú ý và triển khai rộng rãi.

Khi Internet bùng nổ và thương mại điện tử phát triển nhanh chóng, nghiệp vụ doanh nghiệp dần dịch chuyển lên Internet, thúc đẩy nhu cầu về các dịch vụ linh hoạt và có thể tái sử dụng.
Sự xuất hiện của Web Services đã tạo nền tảng kỹ thuật cho việc hiện thực hóa SOA; đặc biệt là các công nghệ Web Service dựa trên chuẩn XML, SOAP, WSDL đã giúp việc gọi dịch vụ xuyên nền tảng và xuyên ngôn ngữ trở nên khả thi.

**Giai đoạn 1: Giai đoạn ươm mầm**

Khái niệm SOA (Service-Oriented Architecture - Kiến trúc hướng dịch vụ) được Gartner đề xuất lần đầu năm 1996, nhưng lúc bấy giờ công nghệ còn chưa trưởng thành nên chưa được triển khai rộng rãi.

**Giai đoạn 2: Giai đoạn chuẩn hóa**

Khi các tiêu chuẩn Web Service được xác lập (như SOAP, WSDL, UDDI), SOA bắt đầu được các doanh nghiệp quan tâm và áp dụng, hình thành nên hệ thống quy chuẩn kỹ thuật tương đối hoàn chỉnh.

**Giai đoạn 3: Giai đoạn ứng dụng trưởng thành**

Từ sau năm 2005, việc quảng bá SOA tăng tốc; các nhà cung cấp liên kết xây dựng các tiêu chuẩn trung lập (như WS-Policy) và mở rộng trọng tâm sang các lĩnh vực bảo mật, quy trình nghiệp vụ và xử lý giao dịch (transaction processing).

## Những vấn đề phát sinh của kiến trúc Monolith

Đối với các dự án nhỏ hoặc dự án khởi nghiệp (startup), kiến trúc Monolith có ưu điểm là phát triển nhanh, chỉnh sửa đơn giản và triển khai tiện lợi.

Tuy nhiên, khi nghiệp vụ phát triển nhanh chóng, **độ phức tạp nghiệp vụ** cũng tăng lên, và các nhược điểm của kiến trúc Monolith dần bộc lộ:

**Codebase phình to**

Khi các tính năng nghiệp vụ liên tục tăng, khối lượng mã nguồn của codebase Monolith cũng phình to theo. Điều này khiến cấu trúc mã trở nên phức tạp và mức độ phụ thuộc giữa các phần ngày càng chặt chẽ.

**Tính khả dụng bị hạn chế**

Bất kỳ thay đổi nhỏ nào cũng có thể ảnh hưởng đến tính khả dụng của toàn bộ hệ thống; một sửa đổi nhỏ trong code có thể gây lỗi diện rộng — "chạm một sợi dây, động cả hệ thống".

**Khó bảo trì mã nguồn**

Thứ nhất, lập trình viên mới gia nhập phải tốn rất nhiều thời gian để hiểu toàn bộ hệ thống; lượng code lớn khiến việc đọc hiểu trở nên khó khăn.

Thứ hai, khi sửa bug, một sai sót nhỏ có thể làm sập toàn bộ hệ thống, ảnh hưởng đến tính khả dụng.

**Nút thắt khả năng mở rộng**

Kiến trúc Monolith thường chỉ có thể mở rộng toàn cục (scale toàn bộ ứng dụng), không thể mở rộng độc lập một mô-đun chức năng nghiệp vụ đang chịu tải cao vì mã nguồn của toàn bộ chức năng bị gắn chặt với nhau.

**Hiệu suất phát triển và triển khai thấp**

- Nhiều nhóm cùng phát triển, chỉnh sửa và thêm code trên một codebase lớn dễ phát sinh xung đột mã nguồn (code conflict).
  
- Mỗi lần cập nhật tính năng đều phải build lại, test lại và triển khai lại toàn bộ ứng dụng, dẫn đến chu kỳ phát hành dài và hiệu suất thấp.

Để giải quyết các vấn đề ngày càng nghiêm trọng của kiến trúc Monolith trong các ứng dụng doanh nghiệp lớn, kiến trúc hướng dịch vụ (SOA) đã ra đời.

## SOA giải quyết các vấn đề của kiến trúc Monolith như thế nào

SOA giải quyết các vấn đề nêu trên bằng cách tách ứng dụng Monolith thành các đơn vị dịch vụ gắn kết lỏng lẻo và tự chủ:

- Đóng gói dịch vụ và gắn kết lỏng lẻo: SOA đóng gói các chức năng nghiệp vụ thành dịch vụ độc lập; các dịch vụ giao tiếp qua giao diện và giao thức tiêu chuẩn, giúp giảm mức độ phụ thuộc giữa các mô-đun, dễ bảo trì và nâng cấp hơn.
  
- Khả năng tái sử dụng: Các chức năng nghiệp vụ dùng chung được đóng gói thành dịch vụ độc lập để nhiều mô-đun và ứng dụng cùng tái sử dụng; ứng dụng nghiệp vụ có thể kết hợp linh hoạt thông qua điều phối dịch vụ (service orchestration), hỗ trợ nghiệp vụ phát triển nhanh chóng.

- Tính linh hoạt nghiệp vụ: Khi chức năng nghiệp vụ thay đổi, chỉ cần chỉnh sửa dịch vụ liên quan mà không ảnh hưởng đến các phần khác của hệ thống.

- Triển khai và mở rộng độc lập: Dù độ mịn của dịch vụ SOA tương đối thô, dịch vụ vẫn có thể triển khai độc lập và hỗ trợ mở rộng cho các dịch vụ nóng (hotspot), giúp nâng cao khả năng co giãn của hệ thống.

- Đa dạng công nghệ: Giao tiếp giữa các dịch vụ tuân theo các chuẩn giao thức như SOAP, WSDL, v.v., nhờ đó kết nối được các hệ thống có công nghệ khác nhau.

- Quản trị tập trung và chuẩn hóa: Thường thông qua Enterprise Service Bus (ESB) để quản trị tập trung về bảo mật, định tuyến, v.v., thúc đẩy việc xây dựng các tiêu chuẩn dịch vụ.


![Sơ đồ kiến trúc SOA](https://github.com/user-attachments/assets/c3d98595-a866-47a1-aa13-652fd5c01ddb)

  
## Những vấn đề phát sinh của kiến trúc SOA

Độ phức tạp của ESB cao: Bản thân ESB có thể trở thành điểm lỗi đơn (Single Point of Failure - SPOF) và nút thắt hiệu năng (performance bottleneck); chi phí phát triển, triển khai và bảo trì đều lớn.

Khó triển khai và mở rộng: Dịch vụ trong kiến trúc SOA được chia khá thô, dẫn đến sự phụ thuộc chặt giữa các dịch vụ; việc triển khai và mở rộng độc lập tương đối khó, không linh hoạt bằng Microservices.

Quản trị dịch vụ phức tạp: Trong các hệ thống SOA lớn, công tác quản trị như quản lý phiên bản dịch vụ, quản lý phụ thuộc và giám sát gặp nhiều thách thức.

Các đặc tả tiêu chuẩn trong SOA tạo ra độ phức tạp quá mức khiến chi phí triển khai thực tế rất cao. Web Service xây dựng bằng SOAP cũng chưa thật sự hoàn hảo về mặt hiệu năng lẫn tính dễ sử dụng.
Mặc dù hệ sinh thái giao thức Web Service đồ sộ giúp giao tiếp giữa các hệ thống khác nhau thông qua các tiêu chuẩn chung, nhưng chi phí học tập và sử dụng đều rất lớn.

## Kiến trúc Microservices

Kiến trúc Microservices có thể được xem là một cách chia tách và hiện thực hóa dịch vụ với độ mịn cao hơn (fine-grained) trên nền tảng của SOA. Nó cũng tách ứng dụng Monolith thành nhiều dịch vụ nhỏ hơn, tự chủ hơn; mỗi dịch vụ xoay quanh một chức năng nghiệp vụ độc lập, triển khai và vận hành độc lập, và giao tiếp với nhau qua các giao thức gọn nhẹ (như HTTP, gRPC).

Nó loại bỏ ESB nặng nề, rườm rà và không dùng các chuẩn hay giao thức phức tạp như SOAP, WSDL.

Cùng với sự phát triển của công nghệ, các công nghệ đồng hành với kiến trúc Microservices cũng tiến bộ vượt bậc: Distributed Tracing (truy vết phân tán), API Gateway, Service Registry & Discovery (đăng ký và khám phá dịch vụ), Config Center (trung tâm cấu hình), CI/CD, Docker Container, v.v. đã đặt nền tảng vững chắc cho sự phát triển nhanh chóng của kiến trúc Microservices.

![Sơ đồ minh họa kiến trúc Microservices](https://github.com/user-attachments/assets/9c3cd27b-894b-4277-a03f-35d091b47400)

## Sự khác biệt giữa kiến trúc SOA và kiến trúc Microservices

### So sánh tổng quan kiến trúc

**Kiến trúc hướng dịch vụ SOA**: SOA chia ứng dụng thành các dịch vụ có độ mịn thô, có thể tái sử dụng và triển khai độc lập, sau đó dùng các quy chuẩn giao diện và giao thức để tích hợp xuyên nền tảng, đa ngôn ngữ, đa hệ thống; thường dựa vào Enterprise Service Bus (ESB) để giao tiếp và tích hợp giữa các dịch vụ.

**Kiến trúc Microservices (Microservices Architecture)**: Kiến trúc Microservices là cách chia tách và hiện thực hóa dịch vụ với độ mịn nhỏ hơn trên nền tảng của SOA. Nó chia ứng dụng thành nhiều dịch vụ nhỏ hơn, tự chủ; mỗi dịch vụ được xây dựng quanh một năng lực nghiệp vụ độc lập, triển khai độc lập, chạy độc lập và do một nhóm nhỏ độc lập phụ trách.
Các dịch vụ giao tiếp với nhau qua các giao thức gọn nhẹ (như HTTP, gRPC, v.v.).

### Độ mịn chia tách dịch vụ (Service Granularity)

- **Dịch vụ SOA có độ mịn thô hơn**: Dịch vụ trong SOA thường là một mô-đun nghiệp vụ hoặc đơn vị chức năng lớn. Ví dụ: "Hệ thống quản lý sản phẩm" trong thương mại điện tử có thể là một dịch vụ SOA duy nhất.

- **Dịch vụ Microservices có độ mịn nhỏ hơn**: Microservices nhấn mạnh việc chia nghiệp vụ thành các dịch vụ chức năng nhỏ hơn và cụ thể hơn. Ví dụ: "Hệ thống quản lý sản phẩm" có thể được tách thành nhiều Microservices như "Quản lý thông tin cơ bản sản phẩm", "Quản lý nhà cung cấp", "Quản lý tồn kho", v.v.

### Cơ chế giao tiếp và triển khai kỹ thuật

- **SOA phụ thuộc vào ESB để giao tiếp**: Kiến trúc SOA thường dùng Enterprise Service Bus (ESB) làm trung tâm giao tiếp giữa các dịch vụ. ESB đảm nhiệm định tuyến, chuyển đổi thông điệp, thích ứng giao thức, v.v., là một giải pháp khá nặng nề. Khi đi kèm các chuẩn nặng như SOAP (định dạng XML, kích thước payload lớn), ESB rất dễ trở thành nút thắt của hệ thống.

- **Microservices dùng giao tiếp gọn nhẹ**: Kiến trúc Microservices loại bỏ ESB, sử dụng các giao thức gọn nhẹ như HTTP, RPC để giao tiếp giữa các dịch vụ, nhấn mạnh tính phi tập trung và tránh điểm nghẽn đơn lẻ.

### Tính tự chủ và triển khai độc lập

- **Dịch vụ SOA phụ thuộc tài nguyên dùng chung**: Các dịch vụ SOA thường chia sẻ chung cơ sở dữ liệu hoặc tài nguyên khác, giữa các dịch vụ vẫn còn sự phụ thuộc nhất định nên việc triển khai và mở rộng tương đối tập trung.

- **Microservices hoàn toàn tự chủ**: Mỗi Microservice sở hữu cơ sở dữ liệu và môi trường chạy độc lập, hỗ trợ triển khai và mở rộng độc lập, có thể co giãn tài nguyên linh hoạt theo nhu cầu nghiệp vụ.

### Tech Stack và thực tiễn vận hành

- **SOA thiên về công nghệ truyền thống**: SOA thường dùng các middleware và công nghệ doanh nghiệp truyền thống, chú trọng tích hợp hệ thống và tương thích với hệ thống cũ; việc vận hành tương đối phức tạp.

- **Microservices tận dụng công nghệ hiện đại**: Kiến trúc Microservices ứng dụng rộng rãi các công nghệ hiện đại như container hóa (ví dụ Docker), triển khai tự động, DevOps, truy vết phân tán (distributed tracing), hỗ trợ lặp nhanh (fast iteration) và bàn giao liên tục (continuous delivery).

### Tổ chức đội ngũ

- **Kiến trúc SOA**: Thường chia nhóm theo tầng kỹ thuật (như nhóm UI, nhóm logic nghiệp vụ, nhóm cơ sở dữ liệu).
  
- **Kiến trúc Microservices**: Thường là nhóm liên chức năng (Cross-functional teams), được tổ chức xoay quanh năng lực nghiệp vụ.

## Tổng kết so sánh SOA và kiến trúc Microservices

### Những khác biệt quan trọng

| Đặc tính | SOA | Microservices |
| :-- | :-- | :-- |
| Độ mịn (Granularity) | **Dịch vụ thô (coarse-grained)**, thường đại diện cho một quy trình hoặc miền nghiệp vụ hoàn chỉnh | **Dịch vụ mịn (fine-grained)**, mỗi dịch vụ chỉ tập trung vào một năng lực nghiệp vụ duy nhất |
| Mức độ phụ thuộc (Coupling) | **Gắn kết tương đối lỏng lẻo**, các dịch vụ điều phối qua ESB nhưng ESB có thể dẫn tới phụ thuộc tập trung và điểm lỗi đơn | **Gắn kết cực kỳ lỏng lẻo**, các dịch vụ chạy độc lập, giao tiếp bằng cơ chế gọn nhẹ, tích hợp phi tập trung |
| Phương thức tích hợp | Phụ thuộc vào ESB để định tuyến, chuyển đổi và điều phối dịch vụ theo hướng tích hợp tập trung | Sử dụng API Gateway, Service Registry & Discovery, giao tiếp gọn nhẹ (HTTP REST/Message Queue) theo hướng tích hợp phi tập trung |
| Tech Stack | Có xu hướng **thống nhất tech stack và giao thức** (như XML, SOAP, WSDL), thường do một nhóm tập trung quản lý | **Cho phép đa dạng công nghệ**, mỗi dịch vụ tự do chọn tech stack phù hợp nhất |
| Lưu trữ dữ liệu | Thường **dùng chung cơ sở dữ liệu tập trung**, hoặc điều phối nhiều cơ sở dữ liệu thông qua ESB | Mỗi Microservice sở hữu **kho lưu trữ dữ liệu độc lập**, nhấn mạnh tính tự chủ dữ liệu |
| Cách triển khai | Có xu hướng triển khai đơn khối hoặc một vài dịch vụ lớn, khả năng triển khai độc lập còn hạn chế | Nhấn mạnh triển khai độc lập; mỗi dịch vụ có thể đưa lên production hoặc rollback riêng lẻ |
| Tổ chức đội ngũ | Thường là các nhóm chia theo **tầng kỹ thuật** (như nhóm UI, nhóm logic nghiệp vụ, nhóm DBA) | Thường là các **nhóm liên chức năng** (Cross-functional teams), xây dựng xoay quanh năng lực nghiệp vụ |
| Mục tiêu tiến hóa | Nâng cao khả năng tái sử dụng dịch vụ cấp doanh nghiệp, giảm chi phí tích hợp | Nâng cao khả năng co giãn, tính linh hoạt, tính khả dụng cao và tăng tốc vòng lặp sản phẩm |

### Một số điểm liên hệ

Mặc dù SOA và Microservices có những khác biệt đáng kể, chúng không phải hai khái niệm hoàn toàn tách rời mà có mối liên hệ mật thiết; thậm chí có thể nói Microservices là một bước tiến hóa và phát triển của SOA trong bối cảnh mới.

- **1. Chung tư tưởng hướng dịch vụ**: Cả hai đều dựa trên tư tưởng cốt lõi là "dịch vụ hóa" (service-orientation), tức trừu tượng hóa chức năng nghiệp vụ thành các dịch vụ độc lập và công bố ra ngoài qua giao diện. Đây là nền móng chung của chúng.

- **2. Chung mục tiêu gắn kết lỏng lẻo**: Cả hai đều theo đuổi sự gắn kết lỏng lẻo (loose coupling) giữa các dịch vụ để nâng cao tính linh hoạt, khả năng bảo trì và khả năng co giãn của hệ thống.

- **3. Cùng thuộc phạm trù hệ thống phân tán**: Cả hai đều nằm trong phạm trù kiến trúc hệ thống phân tán, cần xử lý các bài toán như giao tiếp mạng, transaction và tính nhất quán dữ liệu trong môi trường phân tán.

- **4. Quan hệ tiến hóa**: Microservices có thể được xem là sự "tiến hóa" của SOA trong thời đại Internet và điện toán đám mây. SOA trước đây đã giải quyết được nỗi đau tích hợp ứng dụng doanh nghiệp, nhưng khi nghiệp vụ thay đổi nhanh và phức tạp hơn, ESB tập trung và dịch vụ thô dần bộc lộ nút thắt trong triển khai, mở rộng và vận hành. Microservices giải quyết những điểm nghẽn đó bằng độ mịn dịch vụ nhỏ hơn, quản trị phi tập trung và khả năng triển khai độc lập, thích ứng tốt hơn với thực tiễn Agile và DevOps.

- **5. Không thay thế hoàn toàn lẫn nhau**: Microservices không thay thế hoàn toàn SOA. Trong một số doanh nghiệp truyền thống có quy trình nghiệp vụ tương đối ổn định và độ phức tạp tích hợp cao, SOA vẫn có giá trị riêng. Ví dụ, khi tích hợp các hệ thống cũ (legacy systems), năng lực quản trị tập trung của ESB vẫn là một lựa chọn hiệu quả. Microservices phù hợp hơn với các ứng dụng Internet và hệ thống nghiệp vụ mới cần lặp nhanh, co giãn tốt và chịu lỗi cao. Microservices cũng không phải viên đạn bạc vạn năng, cần cân nhắc tổng thể trước khi áp dụng.
