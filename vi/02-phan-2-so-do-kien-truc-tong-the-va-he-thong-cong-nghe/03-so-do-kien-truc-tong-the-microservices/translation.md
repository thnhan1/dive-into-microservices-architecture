Minh họa kiến trúc tổng thể Microservices

## 1. Phân tầng dịch vụ

Phân tầng là một phương pháp thiết kế kiến trúc rất phổ biến. Ví dụ như mô hình phân tầng của giao thức mạng TCP/IP mà chúng ta thường gặp. Sau khi phân tầng, mỗi tầng đảm nhận một trách nhiệm riêng biệt và được tách biệt lẫn nhau.

**Mô hình phân tầng dịch vụ đơn giản nhất:**


![服务分层](https://github.com/user-attachments/assets/8d2bcbbb-b2c8-4f8b-a210-5b80fd90d872)


**Tầng thứ nhất: Tầng truy cập (Access Layer)**

Tầng truy cập thống nhất dành cho các thiết bị bên ngoài kết nối vào hệ thống.

**Tầng thứ hai: Tầng dịch vụ tổng hợp (Aggregation Service Layer)**

Thực hiện việc tổng hợp, cắt gọt (chọn lọc) dữ liệu từ các dịch vụ cơ bản ở tầng dưới nhằm điều chỉnh đầu ra dữ liệu phù hợp với từng loại thiết bị khác nhau ở tầng trên.

**Tầng thứ ba: Tầng dịch vụ cơ bản (Base Service Layer)**

Tầng Microservices có độ mịn (granularity) khá cao, cung cấp các dịch vụ cốt lõi cơ bản và các dịch vụ dùng chung.

Đã có tầng dịch vụ cơ bản ở bên dưới rồi, vậy tầng tổng hợp ở bên trên dùng để làm gì?

Ví dụ: Đôi khi dữ liệu hiển thị trên PC và trên ứng dụng di động (APP) không giống nhau. Màn hình điện thoại nhỏ hơn nên có thể hiển thị ít dữ liệu hơn, trong khi trên PC hiển thị nhiều dữ liệu hơn. Vì vậy, cần cắt gọt dữ liệu cho phù hợp với từng thiết bị ở tầng truy cập.

Ví dụ khác: Các dịch vụ ở tầng cơ bản bên dưới được chia khá mịn. Khi APP ở tầng truy cập cần một tính năng, đôi lúc nó phải gọi nhiều dịch vụ cơ bản rồi tự tổng hợp dữ liệu ngay trên client. Cách này cho hiệu suất rất kém. Thay vào đó, chúng ta nên tổng hợp trực tiếp ở phía server, sau đó trả thẳng dữ liệu đã tổng hợp cho APP. Nhờ đó hiệu suất truy cập được cải thiện và trải nghiệm người dùng cũng tốt hơn.

> Trên đây chỉ là mô hình phân tầng dịch vụ cơ bản nhất; bạn hoàn toàn có thể mở rộng thêm dựa trên cấu trúc nền tảng này.

## 2. Sơ đồ kiến trúc tổng thể Microservices (kiến trúc phân tầng và các thành phần trong Microservices)

Tham khảo một sơ đồ trong tài liệu *Kiến trúc Microservices* (《微服务架构》) của giảng viên Dương Ba (杨波). Phiên bản gốc của sơ đồ này xuất phát từ tài liệu *Thiết kế và hệ sinh thái Microservices* (《微服务的设计与生态系统》) của chuyên gia kỹ thuật Huawei Vương Lỗi (王磊) [xem mục Tài liệu tham khảo].

Tôi đã chỉnh sửa lại một chút:


![微服务总体架构图](https://github.com/user-attachments/assets/5a6874e7-8426-4b86-b68c-6a2b87e45a68)


Sơ đồ kiến trúc kỹ thuật tổng thể ở trên được chia làm 6 tầng:

- **1. Tầng truy cập (Access Layer)**

Còn có thể gọi là tầng cân bằng tải (Load Balancing Layer), có nhiệm vụ đưa lưu lượng truy cập (traffic) từ bên ngoài vào hệ thống. Các phần mềm cân bằng tải phổ biến gồm Nginx, LVS, cùng với các dịch vụ cân bằng tải riêng của các nhà cung cấp đám mây lớn.

- **2. Tầng Gateway (API Gateway Layer)**

Các tác vụ như xác thực (authentication), bảo mật, phân quyền (authorization), lọc (filtering), giới hạn lưu lượng (rate limiting) cho các API nội bộ thường nằm ở tầng này. Tầng này tạo ra một lớp cách ly bảo mật để bảo vệ các dịch vụ nội bộ, đồng thời đáp ứng nhiều yêu cầu khác như phân quyền, lọc danh sách đen (blacklist), v.v. Vì vậy, đây là một tầng rất quan trọng trong kiến trúc Microservices.


- **3. Tầng dịch vụ nghiệp vụ (Business Service Layer)**

Bao gồm dịch vụ cơ bản và dịch vụ tổng hợp:
  - Dịch vụ cơ bản (Base Services): Tùy theo đặc điểm nghiệp vụ, có thể chia tiếp thành dịch vụ cơ bản cốt lõi, dịch vụ dùng chung, dịch vụ tầng trung gian, v.v.
  - Dịch vụ tổng hợp (Aggregation Services): Đóng gói, liên kết và kết hợp các dịch vụ cơ bản có độ mịn cao ở tầng dưới thành các dịch vụ mới để tầng trên gọi đến. Tầng này giúp đáp ứng linh hoạt các yêu cầu nghiệp vụ thường xuyên thay đổi.
  Cách phân chia trên dựa trên mặt logic; mỗi công ty có thể tự điều chỉnh theo nhu cầu nghiệp vụ thực tế của mình.

- **4. Tầng dịch vụ hỗ trợ (Supporting Service Layer)**

Để triển khai thành công Microservices vào thực tế, tầng này cùng với hệ thống CI/CD ở tầng tiếp theo đóng vai trò cực kỳ quan trọng. Làm Microservices không phải chỉ viết xong các dịch vụ nghiệp vụ ở trên là hết; trong quá trình quản trị dịch vụ (service governance), cần rất nhiều công cụ và hạ tầng đi kèm.
Tầng này bao gồm các thành phần chính như: Service Registry (trung tâm đăng ký dịch vụ), Config Center (trung tâm cấu hình), dịch vụ giám sát và cảnh báo (monitoring & alerting), dịch vụ tổng hợp log (log aggregation), giám sát chuỗi gọi (distributed tracing). Các dịch vụ nền tảng (background services) liên quan gồm: Message Queue, Scheduled Tasks (tác vụ định kỳ), Data Access (truy cập dữ liệu), v.v.

- **5. Tầng dịch vụ nền tảng (Platform Service Layer)**

Đây là tầng then chốt để thực hiện khả năng co giãn linh hoạt (elasticity) cho nghiệp vụ — tức điều phối tài nguyên của cụm (cluster): mở rộng (scale out) và thu hẹp (scale in). Khi lưu lượng nghiệp vụ tăng lên, hệ thống có thể tự động cấp phát thêm tài nguyên.
Trong quá trình vận hành Microservices, bạn có thể gặp các sự kiện đột biến. Ví dụ như tin nóng về người nổi tiếng trên Weibo khiến lượng truy cập tăng vọt; lúc đó hệ thống cần bổ sung tài nguyên theo thời gian thực để chống chịu tải đột biến, và khi cơn sốt qua đi thì giải phóng bớt tài nguyên.
Việc kết hợp hệ thống quản lý container image và hệ thống triển khai (release/deployment) sẽ giúp giải quyết bài toán này. Vì vậy, nhiều đội ngũ sau đó đưa vào Docker + Kubernetes (K8s), container, quản lý image và điều phối container (container orchestration). Ngoài ra, DevOps dựa trên CI/CD cũng được xây dựng trên năng lực của tầng này.

- **6. Tầng hạ tầng (Infrastructure Layer)**

Đây là tầng hạ tầng thấp nhất, gồm mạng (network), lưu trữ (storage), ổ cứng, trung tâm dữ liệu (IDC).
Khái niệm IaaS chính là hướng tới tầng này.

Sơ đồ kiến trúc trên cũng có thể được biểu diễn theo các cách khác, ví dụ vẽ các dịch vụ hỗ trợ ở hai bên sườn, miễn sao truyền tải đúng tư tưởng kiến trúc.

> Mỗi công ty có mô hình nghiệp vụ và đội ngũ lập trình viên khác nhau nên thiết kế kiến trúc cũng sẽ khác nhau. Sơ đồ trên chỉ mang tính chất tham khảo. Hãy luôn thiết kế kiến trúc dựa trên tình hình thực tế của tổ chức mình — kiến trúc phù hợp nhất mới là kiến trúc tốt nhất.

## 3. Sơ đồ rút gọn kiến trúc kỹ thuật ứng dụng Microservices


![微服务应用技术架构简图](https://github.com/user-attachments/assets/a2ba0c22-a426-4d45-b009-198e29472ea7)


Sơ đồ kiến trúc trên liệt kê các thành phần kỹ thuật thường dùng trong kiến trúc Microservices cũng như kiến trúc ứng dụng Microservices.

> Cập nhật: 05/2024

---
Bạn cũng có thể thảo luận về bài viết này tại tài khoản WeChat Official của tôi: 九卷技术录, [微服务总体架构图解](https://mp.weixin.qq.com/s/6MMrR94_9NTBpMGc6MKU1g)

## 4. Tài liệu tham khảo

- [微服务2.0技术栈选型手册](https://mp.weixin.qq.com/s/OloZhn2pwfIrOQit_8jefA) — Dương Ba (杨波)
- [唯品会微服务架构演进](https://www.infoq.cn/article/mFQxr9JM01ua7_mEdZJM) — Dương Khâm Dân (杨钦民)
- [《微服务的设计与生态系统》](http://servicecomb.incubator.apache.org/assets/slides/20170619/MSAPrinciple&EcoSystem.pdf) — Chuyên gia kỹ thuật Huawei Vương Lỗi (王磊)
