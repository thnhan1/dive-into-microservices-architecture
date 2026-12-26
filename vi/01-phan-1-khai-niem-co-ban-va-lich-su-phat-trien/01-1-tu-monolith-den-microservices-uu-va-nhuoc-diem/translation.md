## I. Ứng dụng Monolith (Đơn khối)
Ở giai đoạn đầu phát triển phần mềm, mọi người đều cùng phát triển trên một hệ thống ứng dụng duy nhất. Các mô-đun nghiệp vụ gắn kết (coupled) khá chặt chẽ với nhau. Việc phát hành phần mềm cũng được thực hiện theo dạng phát hành toàn bộ, hoặc đóng gói toàn bộ để phát hành và triển khai — chẳng hạn Java có thể đóng gói thành file `war` để deploy. Việc kiểm thử cũng rất dễ dàng vì mã nguồn đều nằm cùng một chỗ, về cơ bản không cần tham chiếu tới các dịch vụ liên kết bên ngoài.

Trong giai đoạn đầu, mô hình phát triển phần mềm này đáp ứng tốt sự phát triển của nghiệp vụ và ứng dụng cũng vận hành bình thường.

Nếu công việc kinh doanh phát triển tốt, yêu cầu của khách hàng sẽ ngày càng nhiều, và số lượng tính năng phần mềm cũng tăng theo. Để hiện thực hóa các tính năng đó, bạn buộc phải thêm rất nhiều mã nguồn. Khi nghiệp vụ tiếp tục mở rộng, khối lượng mã nguồn tất yếu cũng tăng lên không ngừng.
Có khả năng chỉ sau 2 đến 3 năm, lượng mã nguồn phần mềm sẽ trở nên khổng lồ. Lúc đó, phần mềm sẽ biến thành một ứng dụng Monolith cực kỳ cồng kềnh và phức tạp. Bên trong có rất nhiều chức năng, mã nguồn đan xen chằng chịt, tương tự như sơ đồ đấu dây dưới đây:

![Sơ đồ đấu dây rối rắm](https://github.com/user-attachments/assets/e0c04d24-1c63-4dc6-b942-da666caa1f2e)


Những vấn đề có thể phát sinh lúc này gồm:

- Thời gian đóng gói và biên dịch rất lâu, kéo theo việc phát hành (release) cũng tốn nhiều thời gian.
- Khả năng bảo trì mã nguồn giảm sút do lượng code lớn, logic phức tạp, chỉ một số ít nhân viên lâu năm mới hiểu toàn bộ. Mã nguồn bị suy thoái (code rot) nghiêm trọng.
- Việc sửa bug và thêm tính năng mới trở nên khó khăn, có thể "chạm một sợi dây, động cả hệ thống".
- Vì những lý do trên, việc mở rộng phần mềm trở nên khó khăn.
- Rủi ro về tính khả dụng (availability) tăng cao. Chỉ một lỗi nhỏ cũng có thể làm sập toàn bộ phần mềm.

Để giải quyết những vấn đề này thì phải làm sao? Tục ngữ có câu: "Việc lớn hóa nhỏ", gói gọn trong một chữ: **Tách**! Với hy vọng hệ thống dần trở nên ngăn nắp hơn, giống như hình dưới đây:

![Hệ thống ngăn nắp hơn](https://github.com/user-attachments/assets/24d840ee-be49-4d83-8dba-2a32bd3d1c40)

Ngoài việc "ngăn nắp" như trên, chúng ta còn mong muốn chương trình phải "có ranh giới" (bounded), tức có biên giới rõ ràng cho từng phần. Như hình minh họa dưới đây, dùng hộp phân loại gạch LEGO để ví von:

![Hộp phân loại gạch LEGO](https://github.com/user-attachments/assets/55c65ae0-31d1-4e98-b6a4-76629d349df1)

> Rất giống với hành trình từ đại đơn khối đến Monolith mô-đun hóa, rồi đến việc sử dụng Docker. Docker đóng gói ứng dụng và phần mềm thành từng "container" (thùng hàng) riêng biệt. Ngay từ logo của Docker cũng có thể thấy rõ điều này:

![docker-image](https://github.com/user-attachments/assets/695a3d7a-8a31-4a36-b765-146ad75e43f1)



## II. Chia tách ứng dụng

Bước đầu tiên mà người ta thường nghĩ đến chính là chia tách ứng dụng.

Một ứng dụng Monolith giống như "quả cầu bùn lớn" (Big Ball of Mud) có thể được chia tách theo chức năng nghiệp vụ. Ví dụ, ứng dụng thương mại điện tử có thể được tách thành ứng dụng sản phẩm, ứng dụng đơn hàng, ứng dụng người dùng, ứng dụng cửa hàng, v.v. — những chức năng ứng dụng tương đối nhỏ hơn.

Khi quy mô nghiệp vụ tiếp tục lớn mạnh, bạn có thể chia nhỏ hơn nữa các ứng dụng nêu trên thành những ứng dụng nhỏ hơn, cung cấp khả năng dưới dạng dịch vụ ra bên ngoài. Ứng dụng dần được tách thành các dịch vụ tương đối nhỏ — tức Microservices.

Sau khi điều chỉnh kiến trúc phần mềm, liệu tất cả những vấn đề gặp phải ở trên đều được giải quyết hết không? Phần lớn là có thể giải quyết được.
Các dịch vụ chạy ổn định một thời gian và bạn có một quãng thời gian khá dễ chịu. Tuy nhiên, trong quá trình sử dụng Microservices, các vấn đề mới cũng dần lộ diện. Microservices mang lại những vấn đề gì? Dưới đây là một số suy ngẫm về Microservices.

Việc chia tách ứng dụng cũng diễn ra theo từng bước: từ đại đơn khối tách thành nhiều ứng dụng (tách theo chiều dọc), sau đó đến SOA (hiện nay bước này thường được bỏ qua), rồi dần dần tách thành kiến trúc Microservices.

![Quá trình chia tách ứng dụng](https://github.com/user-attachments/assets/3cd8c085-2508-4887-8214-e611c4760e3c)


## III. Microservices là gì? Ưu điểm và nhược điểm?

### Microservices là gì

Định nghĩa từ Wikipedia:

> Microservices (vi dịch vụ) là một phong cách kiến trúc phần mềm dựa trên các khối chức năng nhỏ (Small Building Blocks) tập trung vào một trách nhiệm và chức năng duy nhất, sử dụng phương thức mô-đun hóa để kết hợp thành các ứng dụng lớn phức tạp. Mỗi khối chức năng giao tiếp với nhau thông qua tập API độc lập với ngôn ngữ lập trình (Language-Independent/Language agnostic).

Định nghĩa của AWS:

> Microservices là một phương pháp kiến trúc và tổ chức phát triển phần mềm, trong đó phần mềm bao gồm các dịch vụ nhỏ, độc lập giao tiếp với nhau thông qua các API được định nghĩa rõ ràng. Các dịch vụ này do những nhóm nhỏ, độc lập phụ trách. Kiến trúc Microservices giúp ứng dụng dễ mở rộng và phát triển nhanh hơn, từ đó thúc đẩy đổi mới và rút ngắn thời gian đưa tính năng mới ra thị trường.

Định nghĩa của Martin Fowler, Nhà khoa học trưởng tại ThoughtWorks:

> Kiến trúc Microservices là một mẫu kiến trúc (architectural pattern) đề xuất chia một ứng dụng đơn lẻ thành một nhóm các dịch vụ nhỏ; các dịch vụ phối hợp và tương tác lẫn nhau để mang lại giá trị cuối cùng cho người dùng. Mỗi dịch vụ chạy trong một tiến trình (process) độc lập, và thường giao tiếp với nhau bằng các cơ chế truyền thông gọn nhẹ. Mỗi dịch vụ được xây dựng xoay quanh một nghiệp vụ cụ thể và có thể được triển khai độc lập lên môi trường production.

### Ưu điểm và nhược điểm (vấn đề) của Microservices

#### Ưu điểm:

- Biên dịch nhanh: Một Microservice có lượng code nhỏ hơn, dễ biên dịch và triển khai.
- Khả năng bảo trì cao: Mỗi Microservice có ít chức năng, lượng code giảm, có thể nhanh chóng sửa đổi và phát hành vì mỗi nhóm độc lập phụ trách một mảng chức năng. Tốc độ bàn giao tính năng mới nhanh hơn, có thể phát triển, bàn giao và triển khai độc lập.
- Khả năng mở rộng cao: Có thể tăng/giảm số lượng server linh hoạt tùy theo quy mô nghiệp vụ vì mỗi mô-đun Microservice đều độc lập.
- Độ tin cậy cao hơn: Có thể triển khai nhiều dịch vụ độc lập.
- Ranh giới nghiệp vụ rõ ràng: Được tách thành nhiều dịch vụ độc lập theo từng chức năng nghiệp vụ khác nhau.
- Nâng cao hiệu suất R&D: Sau khi tách nghiệp vụ, các mô-đun dịch vụ nhỏ hơn; một nhóm có thể tự viết code, kiểm thử và phát hành độc lập, giúp tăng tốc quá trình nghiên cứu và phát triển.
- Đa dạng công nghệ (Technology Heterogeneity): Đáp ứng tốt các nhu cầu nghiệp vụ khác nhau.

Sau khi chia tách, từng Microservice tương đối nhỏ và chỉ tập trung làm tốt một việc duy nhất.

> Nguyên tắc chỉ đạo khi chia tách: **High Cohesion, Low Coupling** (tính gắn kết cao, mức độ phụ thuộc thấp).

Một Microservice đơn lẻ khá giống với nguyên tắc đơn trách nhiệm (Single Responsibility Principle) trong thiết kế phần mềm:

> Robert C. Martin có một nhận định về nguyên tắc đơn trách nhiệm:
>
> Hãy gom những thứ thay đổi vì cùng một lý do lại với nhau, và tách riêng những thứ thay đổi vì các lý do khác nhau.

Nhận định này cũng nhấn mạnh đến tính gắn kết (cohesion).

Microservices có nhiều ưu điểm như vậy, nhưng liệu nó có phải là "viên đạn bạc" (silver bullet) không? Microservices không phải là viên đạn bạc; nó mang lại rất nhiều ưu điểm nhưng đồng thời cũng kéo theo rất nhiều nhược điểm (vấn đề).

#### Nhược điểm (vấn đề):

- Độ phức tạp tổng thể tăng cao: Cần quản lý độ phức tạp này từ những khía cạnh nào?
- Vận hành trở nên phức tạp: Khi số lượng Microservices tăng lên, làm sao để giám sát tất cả nhằm đảm bảo tính ổn định? Khi có sự cố, làm sao định vị được nguyên nhân?
- Quản lý dịch vụ: Càng nhiều Microservices thì độ phức tạp trong quản lý và quản trị (governance) càng cao.
- Thách thức trong kiểm thử: Bạn cần kết hợp nhiều Microservices khác để thực hiện integration test (kiểm thử tích hợp).
- Vấn đề hệ thống phân tán: Tính nhất quán dữ liệu phân tán (distributed data consistency), distributed transaction.
- Đảm bảo tính khả dụng của dịch vụ: Nếu một dịch vụ gặp sự cố, làm sao để không ảnh hưởng đến các dịch vụ khác?

Theo định nghĩa Microservices ở trên, mỗi dịch vụ đều do các nhóm nhỏ, độc lập phụ trách. Vậy phải phân chia nhóm như thế nào? Cơ cấu tổ chức công ty cần điều chỉnh ra sao để thích ứng với sự phát triển của kiến trúc Microservices? Điều này cũng đặt ra thách thức về thay đổi trong quản trị tổ chức.

Ngoài ra, chữ "vi" (micro) trong Microservices nhỏ đến mức nào mới là "nhỏ" hợp lý? Tức là chia tách Microservices ra sao và xác định ranh giới như thế nào?
Tất cả những điều này đều là các vấn đề và thách thức mà Microservices phải đối mặt.

> Nói ngoài lề: Vấn đề nào cũng có hai mặt giống như một đồng xu, vì vậy khi tư duy cần nhìn nhận đa chiều chứ không chỉ nhìn vào một điểm.

## IV. Tổng kết

Từ những phân tích sơ lược ở trên, có thể thấy việc triển khai Microservices không phải chuyện một sớm một chiều; nó phát triển cùng với sự trưởng thành của nghiệp vụ và là một mẫu kiến trúc tiến hóa dần theo thời gian.

Kiến trúc Microservices được đề xuất nhằm đáp ứng sự thay đổi nhanh chóng của nghiệp vụ, vòng lặp nhanh trong phát triển, bàn giao, phản hồi và chỉnh sửa sản phẩm, cũng như sự mở rộng quy mô của đội ngũ kỹ thuật.

Nhìn vào ưu và nhược điểm của Microservices, rõ ràng nó không phải là "viên đạn bạc". Song song với những lợi ích mang lại cho đội ngũ phát triển và sản phẩm, bản thân nó cũng phát sinh một loạt vấn đề. Cách vượt qua những vấn đề này mới là chìa khóa để triển khai Microservices thành công.

Những nhược điểm (vấn đề) nêu trên đòi hỏi phải xây dựng hạ tầng phát triển và vận hành để bảo đảm Microservices chạy trơn tru — chẳng hạn CI/CD, hệ thống giám sát (monitoring), trung tâm cấu hình (config center), v.v. Vậy liệu DevOps có cần được xây dựng đồng bộ không?

Vì thế, triển khai Microservices thành công không phải là một việc làm đơn lẻ, mà liên quan đến rất nhiều yếu tố khác từ kiến trúc, công cụ cho đến phối hợp đội ngũ; tất cả cần được xây dựng đồng bộ như một công trình mang tính hệ thống.

Bạn cũng có thể thảo luận trên tài khoản WeChat Official: 九卷沉思录 [什么是微服务？微服务的优势和劣势](https://mp.weixin.qq.com/s/UTZwpVr6uXcjOXmVQUNIrA)
