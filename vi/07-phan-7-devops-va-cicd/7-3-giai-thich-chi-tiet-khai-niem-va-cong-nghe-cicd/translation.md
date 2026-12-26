## Định nghĩa CI/CD

CI/CD là tên gọi chung của Continuous Integration (tích hợp liên tục) và Continuous Delivery / Continuous Deployment (bàn giao liên tục / triển khai liên tục), đại diện cho hệ thống thực hành cốt lõi trong bàn giao phần mềm hiện đại.

Continuous Integration (CI) là một phương pháp thực hành phát triển khuyến khích các thành viên đội ngũ tích hợp code vào repository dùng chung thường xuyên hơn. Mỗi lần tích hợp đều được kiểm chứng thông qua quá trình build tự động (gồm biên dịch, đóng gói và kiểm thử tự động), nhằm phát hiện sớm lỗi tích hợp và giữ cho phần mềm đang phát triển luôn ở trạng thái hoạt động được.

Continuous Delivery (CD) là bước mở rộng của Continuous Integration: nó tự động triển khai mã nguồn đã được tích hợp lên môi trường gần giống production, đảm bảo có thể bàn giao các tính năng và cải tiến mới cho khách hàng một cách liên tục và nhanh chóng.

Dù có liên hệ chặt chẽ, Continuous Integration và Continuous Delivery giải quyết các vấn đề ở những tầng khác nhau.

Continuous Integration tập trung chủ yếu vào chất lượng mã nguồn và hiệu suất phát triển, thông qua build và kiểm thử tự động để đảm bảo mỗi thay đổi code không phá vỡ chức năng hiện có;

![CICD](../../../images/devops-CICD-img.png)

(Hình ảnh từ: bytebytego.com)

Continuous Delivery lại tập trung vào hiệu suất bàn giao, thông qua quy trình triển khai tự động để đảm bảo thay đổi code có thể đi đến các môi trường một cách nhanh chóng và đáng tin cậy. Từ góc độ triển khai kỹ thuật, Continuous Delivery có nghĩa là sau khi code vượt qua tất cả bài kiểm thử, hệ thống luôn ở trạng thái sẵn sàng triển khai lên production bất kỳ lúc nào;

còn Continuous Deployment tiến thêm một bước nữa: thay đổi code sau khi vượt qua toàn bộ kiểm thử sẽ được tự động triển khai thẳng lên production mà không cần sự can thiệp thủ công.

## Những vấn đề CI/CD giải quyết

Việc triển khai CI/CD nhằm giải quyết nhiều điểm đau cốt lõi trong quá trình bàn giao phần mềm.

Trong mô hình bàn giao thủ công truyền thống, công việc tích hợp code thường bị đẩy lùi đến cuối dự án, khiến các lỗi tích hợp bị che giấu trong thời gian dài; đến khi phát hiện thì chi phí sửa chữa đã cực kỳ cao.

Ngoài ra, quá trình triển khai thủ công rất dễ sai sót; sự khác biệt cấu hình giữa các môi trường có thể khiến ứng dụng hoạt động không nhất quán; còn thao tác rollback thường tốn thời gian và tiềm ẩn rủi ro cao. Những vấn đề này không chỉ kéo dài chu kỳ bàn giao mà còn ảnh hưởng nghiêm trọng đến chất lượng phần mềm và hiệu suất đội ngũ.

CI/CD giải quyết tận gốc những vấn đề trên bằng tự động hóa.

- Nhờ Continuous Integration, code sẽ được tự động build và kiểm thử ngay mỗi khi commit, giúp lỗi tích hợp được phát hiện và sửa chữa ngay từ đầu, làm giảm mạnh chi phí sửa lỗi.

- Nhờ pipeline tự động hóa được chuẩn hóa, việc triển khai trên các môi trường khác nhau sử dụng cùng một quy trình và cấu hình, loại bỏ hiệu quả các vấn đề do khác biệt môi trường.

- Hơn nữa, triển khai tự động nâng cao rõ rệt tần suất và độ tin cậy của deployment, giúp khả thi mô hình phát hành tăng dần theo từng bước nhỏ, giảm rủi ro cho mỗi lần phát hành.

- Cuối cùng, CI/CD pipeline cung cấp dấu vết kiểm toán (audit trail) đầy đủ: nội dung, thời gian và người thực hiện mỗi thay đổi đều được ghi lại chi tiết, rất có giá trị cho việc kiểm toán tuân thủ và truy vết sự cố.

## Thành phần cốt lõi của CI/CD Pipeline

### Sơ đồ tổng thể CI/CD Pipeline

![ci-cd-pipeline](../../../images/ci-cd-pipeline.jpg)

(Nguồn: bytebytego.com)

### Giới thiệu CI/CD Pipeline

Một CI/CD pipeline hoàn chỉnh thường bao gồm các giai đoạn cốt lõi sau, mỗi giai đoạn đảm nhiệm một nhiệm vụ đảm bảo chất lượng hoặc bàn giao nhất định:

![Các giai đoạn cốt lõi của CI/CD Pipeline](../../../images/devops-6-step-process-img.png)

(Hình ảnh do AI tạo)

**Giai đoạn commit code và kích hoạt (Trigger):**

Đây là điểm khởi đầu của pipeline. Khi lập trình viên push code lên hệ thống quản lý phiên bản, pipeline sẽ tự động được kích hoạt. Các hệ thống CI/CD hiện đại thường hỗ trợ nhiều điều kiện kích hoạt như push code, tạo tag, tạo Pull Request, chạy định kỳ (scheduled) và kích hoạt thủ công.

Mấu chốt của giai đoạn này là cấu hình hợp lý điều kiện trigger, vừa đảm bảo các thay đổi quan trọng kịp thời kích hoạt build, vừa tránh chạy build thừa gây lãng phí tài nguyên.

- Git repository, ví dụ Gitea, GitLab, GitHub
- Chiến lược nhánh (main/dev/feature), GitFlow
- Code review
- Điều kiện kích hoạt (Trigger)

**Giai đoạn build và biên dịch:**

Giai đoạn này chịu trách nhiệm biên dịch mã nguồn thành artifact có thể thực thi. Quá trình build có thể bao gồm tải dependency, biên dịch code, xử lý tài nguyên, sinh số phiên bản... Với các loại dự án khác nhau (Java, Maven, Gradle, npm, Go...), công cụ và quy trình build sẽ khác nhau.

Sản phẩm đầu ra của giai đoạn build (Artifact) cần được quản lý cẩn thận để thuận tiện cho việc sử dụng ở các giai đoạn tiếp theo và truy vết về sau.

- Tự động build, biên dịch mã nguồn
- Đóng gói (file jar / Docker image)

**Giai đoạn kiểm thử tự động:**

Kiểm thử là một trong những khâu then chốt nhất của CI/CD pipeline, quyết định trực tiếp mức sàn chất lượng bàn giao. Kiểm thử thường được tổ chức theo mô hình kim tự tháp (test pyramid), gồm unit test, integration test và end-to-end test.

- Unit test có độ phủ rộng, tốc độ thực thi nhanh, nên đóng vai trò chủ lực;

- Integration test kiểm chứng sự phối hợp giữa các component;

- End-to-end test mô phỏng kịch bản người dùng thực tế, bao phủ các luồng nghiệp vụ cốt lõi.

- Quét chất lượng mã nguồn (quality scan)

Kết quả kiểm thử cần được ghi nhận và hiển thị chi tiết để giúp lập trình viên nhanh chóng định vị vấn đề.

**Giai đoạn quản lý Artifact và kiểm soát phiên bản:**

Các build artifact đã vượt qua kiểm thử cần được lưu trữ và quản lý để phục vụ triển khai và truy vết sau này. Các hệ thống CI/CD hiện đại thường cung cấp kho lưu trữ artifact (artifact repository), hỗ trợ quản lý phiên bản, kiểm soát truy cập, xác minh chữ ký và các tính năng bảo mật khác.

Quy ước đặt tên phiên bản cho artifact cần rõ ràng để dễ dàng theo dõi và rollback.

**Giai đoạn triển khai (Deployment):**

CD (Continuous Deployment) — triển khai liên tục.

Giai đoạn triển khai cài đặt build artifact lên môi trường đích. Tùy theo từng môi trường, quy trình triển khai có thể bao gồm cập nhật cấu hình, khởi động lại service, health check, database migration... Quá trình triển khai phải có tính lũy đẳng (idempotent), tức thực thi cùng một lần triển khai nhiều lần vẫn tạo ra kết quả giống nhau.

Blue-Green Deployment và Canary Release là các chiến lược phổ biến giúp giảm rủi ro khi triển khai.

**Giai đoạn giám sát và phản hồi:**

Giám sát và phản hồi sau khi triển khai cũng quan trọng không kém. Bằng cách thu thập metrics runtime, logs và dữ liệu trải nghiệm người dùng của ứng dụng, có thể đánh giá hiệu quả triển khai và kịp thời phát hiện các vấn đề tiềm ẩn. Dữ liệu giám sát cũng là cơ sở quan trọng cho các quyết định tối ưu tiếp theo.
