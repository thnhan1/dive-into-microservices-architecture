## **Công tác chuẩn bị trước khi triển khai**

### Chuẩn bị trước khi triển khai

Trước khi chính thức triển khai DevOps, tổ chức cần thực hiện đầy đủ công tác chuẩn bị, bao gồm ba khâu chính: đánh giá hiện trạng, thiết lập mục tiêu và quy hoạch lộ trình.

Mục đích của đánh giá hiện trạng là nắm rõ toàn diện tình hình thực tế của tổ chức về phát triển phần mềm, kiểm thử, triển khai và vận hành; xác định vị trí hiện tại của tổ chức trên thang trưởng thành DevOps, đồng thời phát hiện các điểm đau và nút thắt cổ chai trong quy trình hiện hành.

Thiết lập mục tiêu là bước then chốt khi triển khai DevOps. Dựa trên chiến lược kinh doanh, hiện trạng kỹ thuật và năng lực tổ chức, cần xây dựng các mục tiêu triển khai DevOps rõ ràng, có thể đo lường được. Các mục tiêu này nên bao quát nhiều khía cạnh như hiệu suất bàn giao, chỉ số chất lượng, độ ổn định vận hành và sự cộng tác đội nhóm.

Quy hoạch lộ trình là quá trình chuyển hóa mục tiêu thành hành động cụ thể, chia nhỏ việc triển khai DevOps thành nhiều mục tiêu theo giai đoạn, mỗi giai đoạn tập trung vào một lĩnh vực cải tiến nhất định. Cách làm phổ biến là chia quá trình triển khai DevOps thành ba giai đoạn chính: xây dựng năng lực nền tảng, tối ưu quy trình cốt lõi và tiến hóa năng lực nâng cao.

### **Các nguyên tắc triển khai**

Nguyên tắc cải tiến liên tục (Continuous Improvement) là linh hồn của DevOps, đòi hỏi tổ chức thiết lập cơ chế phản hồi và tối ưu liên tục, không ngừng rà soát và cải tiến mọi khía cạnh từ quy trình, công nghệ đến văn hóa.

Nguyên tắc bắt đầu từ mục tiêu cuối (Begin with the end in mind) đòi hỏi đội ngũ luôn hướng đến việc bàn giao giá trị nghiệp vụ thay vì chỉ chạy theo kỹ thuật thuần túy; mọi quyết định kỹ thuật đều phải lấy khả năng tạo ra giá trị cho khách hàng và doanh nghiệp làm thước đo.

Nguyên tắc phá vỡ ốc đảo (Break down silos) nhấn mạnh tầm quan trọng của cộng tác đa chức năng, yêu cầu xây dựng các đội ngũ đa chức năng lấy sản phẩm hoặc dịch vụ làm trung tâm.

Ưu tiên tự động hóa (Automation First) là chiến lược cơ bản của triển khai DevOps. Bất kỳ thao tác thủ công lặp đi lặp lại nào cũng nên được xem là ứng viên để tự động hóa; tự động hóa không chỉ nâng cao hiệu suất mà còn giảm sai sót do con người, nâng cao tính nhất quán và khả năng lặp lại.

### Giải pháp tổng thể quản lý quy trình DevOps của Red Hat

![](../../../images/DevOps-process-readhat-img.jpeg)

(Giải pháp tổng thể quản lý quy trình DevOps của Red Hat)

## Những khó khăn có thể gặp khi triển khai

### Sự phản kháng của nhân sự trước thay đổi

Đội ngũ vận hành lo ngại công cụ tự động hóa sẽ thay thế thao tác thủ công, làm suy giảm giá trị nghề nghiệp. Các kỹ năng vận hành sở trường trước đây cũng có nguy cơ giảm tầm quan trọng, đồng thời họ phải học kiến thức mới; một số nhân sự thiếu động lực học tập.

Áp lực lên đội ngũ phát triển: phải gánh thêm trách nhiệm vận hành, đường cong học tập dốc.
Lực cản từ cấp quản lý trung gian: lo ngại ranh giới quyền hạn bị mờ đi, độ khó quản lý tăng lên.

## Các bước triển khai chi tiết

### Giai đoạn 1: Xây dựng hạ tầng và toolchain

**Xây dựng hệ thống quản lý phiên bản (Version Control System)**

Hệ thống quản lý phiên bản là thành phần nền tảng của toolchain DevOps; mọi thay đổi về mã nguồn, cấu hình và tài liệu đều nên được quản lý qua hệ thống này. Git hiện là hệ thống quản lý phiên bản phân tán phổ biến nhất. Gitea/GitLab/GitHub là các giải pháp dịch vụ Git (trong đó Gitea và GitLab hỗ trợ mã nguồn mở/tự host), cung cấp trải nghiệm tính năng tương tự GitHub, hỗ trợ triển khai private (self-hosted), phù hợp với các tổ chức có yêu cầu cao về bảo mật dữ liệu. Thiết lập chiến lược quản lý phiên bản là khâu then chốt của việc xây dựng hạ tầng; đội ngũ cần xác định các yếu tố cốt lõi như mô hình branching, quy ước commit và quy trình code review.

Các mô hình branching phổ biến gồm GitFlow (phù hợp với dự án có chu kỳ phát hành rõ ràng và nhiều công việc bảo trì) và Trunk-Based Development (phù hợp hơn với đội ngũ theo đuổi lặp nhanh).

Code review là khâu quan trọng trong quy trình quản lý phiên bản. Thông qua peer review, đội ngũ có thể phát hiện sớm lỗi và vấn đề thiết kế trong code, nâng cao chất lượng mã nguồn đồng thời thúc đẩy chia sẻ kiến thức giữa các thành viên.

> Trong triển khai này không chọn GitLab mà chọn một phần mềm mã nguồn mở gọn nhẹ là Gitea.

**Thiết lập môi trường Continuous Integration và phát hành**

Thiết lập môi trường Continuous Integration (CI) là nền tảng để đạt được bàn giao phần mềm hiệu quả.

Một môi trường CI hoàn chỉnh cần có khả năng tự động nhận thay đổi mã nguồn để kích hoạt build, thực thi các hoạt động kiểm chứng như biên dịch, kiểm thử và phản hồi kết quả build kịp thời cho đội ngũ.

Gitea Actions cung cấp tính năng CI/CD tương tự GitHub Actions, hỗ trợ định nghĩa quy trình build bằng file cấu hình YAML.

Một quy trình build điển hình bao gồm các bước: checkout code, cài đặt dependency, biên dịch code, phân tích tĩnh (static analysis), unit test, tạo build artifact và phát hành... Sự thất bại ở bất kỳ bước nào cũng phải dừng quy trình ngay lập tức và thông báo cho người liên quan.

Tính nhất quán của môi trường build là bảo đảm quan trọng cho CI. Bằng cách sử dụng công nghệ container hóa để chuẩn hóa môi trường build, có thể đảm bảo quá trình build diễn ra nhất quán trên mọi môi trường khác nhau.

**Xây dựng hệ thống tự động hóa kiểm thử**

Tự động hóa kiểm thử là một trong những trụ cột cốt lõi khi triển khai DevOps, đảm bảo chất lượng phần mềm không bị suy giảm khi tốc độ bàn giao tăng lên.

Hệ thống tự động hóa kiểm thử thường gồm nhiều tầng như unit test, integration test, end-to-end test và performance test.

Unit test kiểm chứng đơn vị nhỏ nhất có thể kiểm thử của phần mềm, thường do lập trình viên viết, có ưu điểm chạy nhanh và định vị lỗi chính xác.

Integration test kiểm chứng sự phối hợp giữa nhiều component có hoạt động bình thường không; end-to-end test kiểm chứng toàn bộ luồng chức năng của hệ thống từ góc độ người dùng; performance test đánh giá khả năng phản hồi và độ ổn định của hệ thống dưới các mức tải khác nhau.

Việc xây dựng chiến lược kiểm thử cần được tùy chỉnh theo đặc thù dự án. Không phải dự án nào cũng cần đầy đủ cấu trúc test pyramid; điều quan trọng là chọn chiến lược kiểm thử phù hợp dựa trên mức độ rủi ro, tần suất thay đổi và yêu cầu chất lượng của dự án.

### Giai đoạn 2: Tối ưu quy trình cốt lõi

**Thiết kế quy trình Continuous Delivery**

Thiết kế quy trình Continuous Delivery (CD) cần bao phủ toàn bộ chuỗi từ commit code đến triển khai production.

Quy trình này thường bao gồm các khâu chính: build, kiểm thử, triển khai lên môi trường staging (tiền sản xuất), phê duyệt và triển khai lên môi trường production. Mỗi khâu đều phải định nghĩa rõ điều kiện đầu vào và tiêu chuẩn thực thi để đảm bảo chỉ mã nguồn đạt yêu cầu chất lượng mới được đi tiếp sang khâu sau.

Quản lý môi trường là cân nhắc quan trọng trong quy trình CD. Cấu hình môi trường điển hình gồm: development, testing, staging và production; cấu hình giữa các môi trường khác nhau cần được giữ nhất quán nhất có thể.

Việc lựa chọn chiến lược phát hành ảnh hưởng trực tiếp đến độ ổn định hệ thống và trải nghiệm người dùng. Các chiến lược phát hành phổ biến gồm Blue-Green Deployment, Canary Release và Rolling Update:

- Blue-Green Deployment duy trì hai môi trường production hoàn toàn giống nhau; sau khi phiên bản mới được kiểm chứng đạt yêu cầu thì chuyển traffic qua load balancer;

- Canary Release chuyển dần từng phần traffic từ phiên bản cũ sang phiên bản mới;

- Rolling Update thay thế từng đợt các instance phiên bản cũ bằng các instance phiên bản mới.

**Infrastructure as Code (IaC)**

Infrastructure as Code (viết tắt là IaC) là thực hành đưa việc cấu hình và quản lý hạ tầng vào hệ thống quản lý phiên bản. Nhờ IaC, cấu hình máy chủ, mạng, lưu trữ... có thể được mô tả bằng code và được quản lý phiên bản, review, triển khai giống hệt mã nguồn ứng dụng.

Cách làm này mang lại nhiều lợi ích:

lịch sử thay đổi cấu hình có thể truy vết và quá trình thay đổi có thể rollback; tính nhất quán của cấu hình được đảm bảo; việc khởi tạo và hủy môi trường trở nên nhanh chóng và có thể lặp lại. Terraform hiện là công cụ IaC đa nền tảng phổ biến nhất, hỗ trợ nhiều nhà cung cấp cloud và thành phần hạ tầng;

Ansible là một công cụ quản lý cấu hình được sử dụng rộng rãi khác, áp dụng mô hình thực thi task lũy đẳng (idempotent) và hỗ trợ các kịch bản điều phối triển khai phức tạp.

Mọi thay đổi hạ tầng đều phải đi qua quy trình code review, được người liên quan phê duyệt rồi mới áp dụng; quá trình thực thi thay đổi cần được ghi nhận trong hệ thống quản lý thay đổi để phục vụ kiểm toán và truy vết.

**Giám sát và khả năng quan sát (Monitoring & Observability)**

Giám sát và khả năng quan sát là nền tảng để đảm bảo độ ổn định hệ thống và định vị sự cố nhanh chóng.

Observability gồm ba khía cạnh chính: Logs, Metrics và Traces, thường gọi là "ba trụ cột giám sát". Logs ghi lại các sự kiện rời rạc của hệ thống, là cơ sở quan trọng để phân tích nguyên nhân gốc rễ (root cause analysis) sau khi sự cố xảy ra.

Metrics là các phép đo định lượng về hành vi hệ thống, thường là dữ liệu chuỗi thời gian (time-series), dùng để phân tích xu hướng dài hạn và kích hoạt cảnh báo. Traces ghi lại đường dẫn gọi đầy đủ của request trong hệ thống phân tán, giúp hiểu rõ mối quan hệ tương tác giữa các component.

Việc xây dựng hệ thống giám sát cần quy hoạch ở cả hai tầng nghiệp vụ và kỹ thuật: giám sát tầng nghiệp vụ quan tâm đến mức độ hỗ trợ của hệ thống đối với mục tiêu kinh doanh, còn giám sát tầng kỹ thuật tập trung vào các chỉ số kỹ thuật của hạ tầng và ứng dụng.

Thiết kế chiến lược cảnh báo ảnh hưởng trực tiếp đến hiệu suất vận hành và độ ổn định hệ thống. Cảnh báo hiệu quả phải mang tính khả thi (actionable), và ngưỡng cảnh báo cần cân bằng giữa độ nhạy và nhiễu (noise).

### Giai đoạn 3: Tiến hóa năng lực nâng cao

**Thực hành tích hợp bảo mật (DevSecOps)**

Security built-in (DevSecOps) là triết lý đưa bảo mật vào toàn bộ quy trình DevOps, nhấn mạnh rằng bảo mật không phải là kiểm tra hậu kỳ mà là hoạt động xuyên suốt các khâu thiết kế, phát triển, kiểm thử, triển khai và vận hành. Trong mô hình truyền thống, kiểm tra bảo mật thường diễn ra sau khi đã phát triển xong, dẫn đến lỗ hổng bị phát hiện quá muộn và chi phí khắc phục cao.

DevSecOps tự động hóa việc kiểm tra bảo mật để biến nó thành một phần hữu cơ của quy trình CI/CD.

Công cụ SAST (Static Application Security Testing) phân tích mã nguồn mà không cần chạy chương trình, giúp phát hiện các lỗ hổng bảo mật tiềm ẩn; công cụ DAST (Dynamic Application Security Testing) thực hiện kiểm thử hộp đen trên ứng dụng đang chạy, mô phỏng hành vi kẻ tấn công để tìm vấn đề; công cụ SCA (Software Composition Analysis) dùng để nhận diện các lỗ hổng đã biết trong dependency của dự án.

Quản lý tuân thủ bảo mật (security compliance) cũng là một chiều quan trọng của DevSecOps; chuyển các yêu cầu tuân thủ thành quy tắc kiểm tra có thể thực thi và tích hợp vào quy trình tự động giúp duy trì trạng thái tuân thủ liên tục.

**Quản lý tri thức và cải tiến liên tục**

Quản lý tri thức là một phần quan trọng của văn hóa DevOps, nhằm thúc đẩy việc tích lũy và chia sẻ tri thức hiệu quả trong đội ngũ.

Nội dung quản lý tri thức bao gồm tài liệu kỹ thuật, best practices, hồ sơ xử lý sự cố, tài liệu đào tạo... Những tri thức này cần được tổ chức theo cách dễ tìm kiếm và dễ cập nhật.

Phân tích sau sự cố (Post-mortem) là cơ chế quan trọng để cải tiến liên tục. Khi xảy ra sự cố trên môi trường production, ngoài việc kịp thời khắc phục, đội ngũ còn cần tiến hành post-mortem có cấu trúc để phân tích nguyên nhân gốc rễ và xây dựng biện pháp phòng ngừa. Post-mortem hiệu quả nên giữ thái độ không đổ lỗi (blameless), tập trung vào vấn đề thay vì truy cứu trách nhiệm cá nhân, với mục tiêu học hỏi và cải tiến từ sự kiện.

Cải tiến liên tục cũng đòi hỏi thiết lập vòng lặp phản hồi hiệu quả từ nhiều kênh:

các chỉ số giám sát trên production phản ánh sức khỏe kỹ thuật của hệ thống, phản hồi người dùng phản ánh mức độ đáp ứng nhu cầu của sản phẩm, và phản hồi công việc hằng ngày của thành viên đội ngũ phản ánh tính khả dụng của quy trình và công cụ.

## Quy trình chuẩn của từng giai đoạn

**Quy trình chuẩn phát triển mã nguồn**

Quy trình chuẩn phát triển mã nguồn là điểm khởi đầu của thực hành DevOps, định nghĩa đường đi đầy đủ từ yêu cầu đến commit code.

Quy trình bắt đầu từ giai đoạn phân tích yêu cầu: Product Manager và đội ngũ phát triển cùng làm rõ chi tiết yêu cầu, xác định phạm vi tính năng và tiêu chí nghiệm thu (acceptance criteria).

Khi bước vào giai đoạn phát triển, lập trình viên tạo nhánh feature từ nhánh chính; tên nhánh phải phản ánh rõ mục đích và mã yêu cầu liên quan.

Quy chuẩn coding bao gồm format code, quy ước đặt tên, yêu cầu chú thích..., là nền tảng giữ cho code nhất quán và dễ đọc. Commit code phải tuân thủ nguyên tắc nguyên tử (atomicity), tức mỗi commit chỉ chứa một thay đổi logic duy nhất để dễ theo dõi và rollback.

Sau khi phát triển xong tính năng, tạo Pull Request để yêu cầu code review. Người review cần xem xét code từ nhiều góc độ: tính đúng đắn chức năng, tính hợp lý thiết kế, tác động hiệu năng, rủi ro bảo mật và khả năng đọc hiểu.

**Quy trình chuẩn build và kiểm chứng**

Quy trình build và kiểm chứng tự động được kích hoạt sau khi code được merge vào nhánh chính, là khâu quan trọng của Continuous Integration.

Đầu tiên, quy trình checkout mã nguồn mới nhất rồi cài đặt dependency của dự án. Danh sách dependency phải được quản lý phiên bản, và các gói dependency thực tế có thể dùng lock file để đảm bảo mỗi lần build đều sử dụng chính xác cùng phiên bản.

Giai đoạn biên dịch chuyển mã nguồn sang dạng thực thi được; mỗi tech stack sẽ có quy trình biên dịch khác nhau.

Giai đoạn kiểm thử thực thi các loại kiểm thử tự động, thường xếp theo thứ tự tốc độ phản hồi từ nhanh đến chậm: đầu tiên là unit test nhanh, tiếp theo là integration test, và cuối cùng là end-to-end test.

Giai đoạn tạo build artifact đóng gói sản phẩm biên dịch và tài nguyên cần thiết sang định dạng có thể triển khai được; artifact phải được gắn tag phiên bản để thuận tiện cho việc truy vết và rollback về sau.

**Quy trình chuẩn triển khai và phát hành**

Quy trình triển khai và phát hành là khâu then chốt của bàn giao phần mềm, cần cân bằng giữa hiệu suất và chất lượng.

Công tác chuẩn bị trước khi triển khai bao gồm xác nhận nội dung phát hành, chọn chiến lược phát hành, chuẩn bị phương án rollback... Nội dung phát hành phải được ghi nhận và phê duyệt qua hệ thống quản lý thay đổi.

- Triển khai lên môi trường staging là bước kiểm chứng cuối cùng trước khi lên production; môi trường staging cần mô phỏng cấu hình production sát nhất có thể.

Cách thức triển khai cụ thể lên production phụ thuộc vào chiến lược phát hành đã chọn; sau khi triển khai xong phải lập tức chạy health check để xác nhận ứng dụng hoạt động bình thường.

Nếu phát hiện vấn đề, phải nhanh chóng rollback về phiên bản trước theo phương án đã chuẩn bị sẵn, đợi sửa xong lỗi rồi mới phát hành lại.

**Quy trình chuẩn phản ứng vận hành**

Quy trình phản ứng vận hành bao phủ công tác vận hành hằng ngày và xử lý sự cố bất thường trên môi trường production.

Phân cấp sự cố là nền tảng của phản ứng vận hành, thường chia sự cố thành bốn mức độ: Critical (Khẩn cấp), High (Cao), Medium (Trung bình) và Low (Thấp). Quy trình phản ứng sự cố gồm năm giai đoạn: phát hiện, xác nhận, điều tra, giải quyết và post-mortem.

Giai đoạn phát hiện nhận diện vấn đề thông qua cảnh báo giám sát, phản hồi người dùng hoặc kiểm tra định kỳ chủ động; giai đoạn xác nhận kiểm tra vấn đề có tồn tại thực tế không và đánh giá phạm vi ảnh hưởng; giai đoạn điều tra phân tích nguyên nhân gốc rễ; giai đoạn giải quyết triển khai biện pháp khắc phục; giai đoạn post-mortem nhìn lại và tổng kết toàn bộ quá trình xử lý sự cố.

Quản lý thay đổi là một phần quan trọng khác của phản ứng vận hành; bất kỳ thay đổi nào lên môi trường production đều phải được đưa vào quy trình quản lý thay đổi.
