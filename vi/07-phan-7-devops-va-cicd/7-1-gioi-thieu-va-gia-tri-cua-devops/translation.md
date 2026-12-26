## DevOps là gì và triết lý của nó

DevOps (Development Operations) là một phương pháp luận thực hành phát triển phần mềm. Tư tưởng cốt lõi của nó là phá vỡ bức tường ngăn cách phòng ban giữa đội ngũ phát triển (Development) và đội ngũ vận hành (Operations) trong quy trình phát triển phần mềm truyền thống, thúc đẩy sự cộng tác và giao tiếp giữa hai đội ngũ nhằm liên tục tối ưu hóa quy trình bàn giao phần mềm và tăng tốc đổi mới.

![Bức tường phòng ban](../../../images/devops-dep-wall-img.png)

Triết lý cốt lõi của DevOps là phá vỡ các rào cản chức năng truyền thống, xây dựng niềm tin và sự thấu hiểu giữa các đội ngũ đa chức năng (cross-functional team).

Trong thực hành DevOps, việc bàn giao phần mềm được xem như một quy trình end-to-end hoàn chỉnh, thay vì các khâu độc lập bị chia cắt.

Mục tiêu của mô hình cộng tác này là thông qua các quy trình tự động hóa để giúp việc build, kiểm thử và phát hành phần mềm trở nên nhanh hơn, thường xuyên hơn và đáng tin cậy hơn.

DevOps không chỉ là một bộ công cụ kỹ thuật mà còn là sự thay đổi về văn hóa và tư duy. Nó nhấn mạnh rằng tất cả các bên tham gia trên toàn bộ chuỗi bàn giao phần mềm — bao gồm lập trình viên, kiểm thử viên (QA/Tester), kỹ sư vận hành và thậm chí cả nhân sự nghiệp vụ — đều phải hợp tác chặt chẽ xoay quanh mục tiêu kinh doanh chung.

![](../../../images/devops-lifetime-circle-img.png)

(Hình ảnh từ: bytebytego.com)

DevOps ra đời từ nỗ lực theo đuổi không ngừng hiệu suất bàn giao trong ngành công nghiệp phần mềm.

Trong mô hình phát triển thác nước (Waterfall) truyền thống, phần mềm từ khi phân tích yêu cầu đến lúc chính thức go-live thường mất vài tháng thậm chí lâu hơn; hơn nữa, do sự tách rời giữa phát triển và vận hành, thường xuyên xảy ra tình trạng code viết xong khó triển khai, triển khai xong lại phát sinh lỗi liên tục.

DevOps ra đời chính là để giải quyết những điểm đau này. Nó kết hợp tư tưởng phát triển Agile với công cụ tự động hóa và tối ưu quy trình để đạt được khả năng bàn giao phần mềm liên tục và có thể dự đoán được.

## Những vấn đề khi chưa có DevOps

- **Môi trường không nhất quán**

Cấu hình giữa các môi trường dev, test, production khác nhau lớn, dẫn đến vấn đề kinh điển "chạy ngon trên máy local nhưng lỗi trên production". Ngoài ra, việc tạo và cấu hình môi trường phụ thuộc vào thao tác thủ công, rất dễ sai sót và khó tái hiện.

- **Vấn đề trong phát triển phần mềm**

Code viết xong là "đẩy trách nhiệm", không quan tâm đến việc vận hành phía sau; dev chỉ lo viết code, ops chỉ lo triển khai, hai bên tách biệt quá xa.

- **Vấn đề trong vận hành**

Quy trình triển khai thủ công rườm rà, một lần deploy có thể mất vài ngày. Go-live dựa vào thao tác tay nên rất dễ sai sót.

Chu kỳ phát hành kéo dài (mỗi tuần / mỗi tháng một lần). Rollback thay đổi khó khăn, thời gian khôi phục sau sự cố kéo dài hàng giờ thậm chí hàng ngày.

Khâu kiểm thử bị trễ, phát hiện lỗi muộn khiến chi phí sửa cao và tốc độ sửa bug chậm. Thiếu cơ chế Continuous Integration / Continuous Delivery (CI/CD), tần suất phát hành thấp nên rủi ro mỗi lần phát hành càng cao.

- **Vấn đề phối hợp tổ chức**

Mục tiêu của dev và ops mâu thuẫn nhau: dev theo đuổi tốc độ lặp nhanh, ops theo đuổi sự ổn định hệ thống. Chi phí giao tiếp xuyên team cao, thông tin truyền đạt bị méo mó, khó xác định nguyên nhân sự cố.

Lập trình viên chỉ quan tâm đến phần việc phát triển của mình, hiểu rõ về code nhưng không hiểu và cũng không quan tâm đến công việc vận hành.

Vấn đề bản chất: **Chuỗi bàn giao sản phẩm quá dài, thao tác thủ công quá nhiều.**

## Giá trị của DevOps

Thực hành DevOps mang lại giá trị đa chiều cho tổ chức.

Trong mô hình Waterfall truyền thống, đội ngũ phát triển và đội ngũ vận hành thường thuộc các phòng ban khác nhau, có mục tiêu, chỉ số đánh giá và cơ chế khuyến khích khác nhau.

Đội ngũ phát triển thường tập trung vào phát triển tính năng mới, phát hành nhanh và tốc độ bàn giao; trong khi đội ngũ vận hành đặt sự ổn định của hệ thống lên hàng đầu và có thái độ thận trọng với mọi thay đổi. Sự xung đột mục tiêu này khiến hai đội ngũ thiếu cộng tác hiệu quả, hình thành cái gọi là "Bức tường bối rối" (Wall of Confusion), ảnh hưởng nghiêm trọng đến hiệu suất và chất lượng bàn giao phần mềm.

![Bức tường bối rối](../../../images/devops-devteam-opsteam-crash-img.png)

Các thách thức chính trong mô hình truyền thống gồm:

- Chu kỳ phát hành quá dài khiến tổ chức không thể đáp ứng nhanh nhu cầu thị trường thay đổi;

- Quá trình triển khai phụ thuộc nặng vào thao tác thủ công, hiệu suất thấp và dễ sai sót;

- Việc định vị và khắc phục sự cố trên môi trường production tốn nhiều thời gian;

- Các vấn đề chất lượng phần mềm thường chỉ được phát hiện khi đã lên production, khiến chi phí sửa chữa cực kỳ cao.

DevOps giải quyết có hệ thống những vấn đề này bằng cách đưa vào tự động hóa build, kiểm thử và triển khai, kết hợp với cơ chế phản hồi liên tục.

- Xét về tốc độ bàn giao:

DevOps rút ngắn đáng kể thời gian chu kỳ từ lúc commit code đến khi triển khai lên production. Chu kỳ phát hành vốn mất vài tuần thậm chí vài tháng trong mô hình truyền thống có thể được rút xuống còn vài giờ hoặc vài phút trong thực hành DevOps trưởng thành, giúp doanh nghiệp phản hồi nhanh hơn với nhu cầu thị trường và góp ý của khách hàng.

- Xét về chất lượng:

Bằng cách nhúng kiểm thử và giám sát vào từng khâu của pipeline bàn giao, DevOps giúp phát hiện sớm và giải quyết sớm vấn đề, giảm hiệu quả tỷ lệ lỗi phát sinh trên production.

- Xét về hiệu suất tổ chức:

DevOps phá vỡ các ốc đảo thông tin (information silos) giữa các phòng ban, giảm thời gian chờ đợi và làm lại (rework) do giao tiếp kém.

Lập trình viên không còn phải chờ đội ngũ vận hành deploy thủ công, mà có thể tự chủ hoàn tất toàn bộ quy trình từ commit code đến go-live thông qua pipeline tự động.

Đội ngũ vận hành cũng được giải phóng khỏi các thao tác thủ công nhàm chán, để có thể dồn nhiều tâm sức hơn cho việc tối ưu kiến trúc và đảm bảo độ ổn định hệ thống.

Ngoài ra, DevOps còn nâng cao sự hài lòng và mức độ gắn kết của đội ngũ, vì các thành viên có thể thấy rõ hơn thành quả công việc của mình, tạo ra vòng lặp phản hồi tích cực.

## Triển khai DevOps cần làm những gì

Triển khai DevOps đòi hỏi quy hoạch và thúc đẩy có hệ thống nhiều hạng mục công việc, có thể gói gọn trong các lĩnh vực cốt lõi sau:

**Thay đổi văn hóa và tổ chức:**

Yếu tố hàng đầu để DevOps thành công là sự chuyển đổi ở tầng văn hóa.

Tổ chức cần xây dựng văn hóa chia sẻ trách nhiệm, để đội ngũ phát triển và vận hành cùng chịu trách nhiệm về độ ổn định hệ thống và hiệu suất bàn giao. Điều này bao gồm thành lập đội ngũ đa chức năng, thúc đẩy lãnh đạo phục vụ (servant leadership), khuyến khích học hỏi và cải tiến liên tục. Doanh nghiệp cần phá vỡ tư duy tuyến tính truyền thống "dev làm xong rồi giao cho ops", thiết lập cơ chế cộng tác xuyên suốt toàn bộ quy trình từ đề xuất yêu cầu đến vận hành production.

**Quy trình, các bước và chuẩn hóa:**

Vòng đời đầy đủ của phát triển và vận hành phần mềm

![Vòng đời đầy đủ của phát triển và vận hành phần mềm](../../../images/DevOps-software-development-lifecycle-.png)

DevOps có những bước nào?

Cần rà soát và tối ưu quy trình bàn giao phần mềm hiện có, thiết lập các quy trình chuẩn hóa cho quản lý thay đổi (change management), quản lý phát hành (release management) và phản ứng sự cố (incident response).

Các quy trình này phải đủ nhẹ để hỗ trợ lặp nhanh, đồng thời đủ chặt chẽ để đảm bảo chất lượng và yêu cầu tuân thủ (compliance). Tối ưu quy trình là công việc cải tiến liên tục, cần điều chỉnh linh hoạt dựa trên các vấn đề gặp phải trong vận hành thực tế.

![Vòng lặp quy trình DevOps](../../../images/DevOps-circle-tools-img.png)

**Xây dựng hạ tầng kỹ thuật:**

Việc hiện thực hóa DevOps không thể thiếu nền tảng hạ tầng kỹ thuật vững chắc. Điều này bao gồm xây dựng và chuẩn hóa hệ thống quản lý phiên bản (version control), xây dựng pipeline Continuous Integration / Continuous Delivery (CI/CD), hoàn thiện hệ thống kiểm thử tự động, triển khai quản lý cấu hình và Infrastructure as Code (IaC), cũng như xây dựng nền tảng giám sát (monitoring) và quản lý log. Mỗi hạng mục hạ tầng kỹ thuật đều cần đầu tư đáng kể thời gian và công sức để quy hoạch, triển khai và tối ưu.

**Xây dựng và tích hợp toolchain:**

Lựa chọn toolchain phù hợp và đảm bảo tích hợp liền mạch giữa các công cụ là khâu then chốt khi triển khai DevOps.

Toolchain cần bao phủ toàn bộ quy trình: quản lý mã nguồn, tự động hóa build, tự động hóa kiểm thử, tự động hóa triển khai, quản lý cấu hình, giám sát và cảnh báo...

Việc chọn công cụ cần cân nhắc tổng thể các yếu tố như tech stack của đội ngũ, yêu cầu dự án, ngân sách chi phí và mức độ hỗ trợ từ nhà cung cấp.

![Xây dựng toolchain DevOps](../../../images/devops-continue-deploy-build-test-deploy-run.jpg)

**Đo lường và cải tiến liên tục:**

Xây dựng hệ thống đo lường hoàn chỉnh là nền tảng cho việc cải tiến liên tục trong DevOps. Cần định nghĩa và theo dõi các chỉ số then chốt như lead time for changes (thời gian chu kỳ bàn giao), deployment frequency (tần suất triển khai), change failure rate (tỷ lệ thay đổi gây lỗi) và mean time to recovery (thời gian khôi phục trung bình). Những chỉ số này không chỉ giúp đánh giá mức độ trưởng thành DevOps hiện tại mà quan trọng hơn là định hướng ưu tiên cho các bước cải tiến tiếp theo.

## Tham khảo

- https://learn.microsoft.com/zh-cn/devops/what-is-devops DevOps là gì
- https://www.mendix.com/zh-CN/%E6%96%B0%E9%97%BB/%E4%B8%BA%E4%BB%80%E4%B9%88%E4%BD%A0%E5%BA%94%E8%AF%A5%E4%B8%BA%E4%BD%A0%E7%9A%84%E7%BB%84%E7%BB%87%E8%80%83%E8%99%91-DevOps/ 7 cách tổ chức hưởng lợi từ DevOps
- https://www.cnblogs.com/hofmann/p/9259968.html Vương Nhất Nam (Baidu): Tiền đề của DevOps là dỡ bỏ ba bức tường giữa Business - Dev - Test - Ops
- https://juejin.cn/post/6844903761391910926 Xây dựng toolchain DevOps dễ triển khai
