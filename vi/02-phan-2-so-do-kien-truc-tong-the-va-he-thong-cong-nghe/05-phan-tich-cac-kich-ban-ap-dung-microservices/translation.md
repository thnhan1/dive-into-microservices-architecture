## 1. Giới thiệu ngắn gọn
Trong phát triển phần mềm thực tế, bạn cần cân nhắc nhiều yếu tố khác nhau để quyết định mô hình kiến trúc nào phù hợp với giai đoạn phát triển hiện tại của nghiệp vụ.

Xét cho cùng, Microservices cũng không phải là "thuốc chữa bách bệnh"; đừng coi nó như liều thuốc vạn năng. Không phải cứ thấy đội ngũ phát triển gặp vấn đề ở đâu là chỉ cần áp dụng Microservices vào sẽ khỏi ngay. Mọi chuyện không đơn giản như vậy.
Microservices có những đặc điểm, ưu điểm, nhược điểm và phạm vi áp dụng riêng — nó không thể giải quyết mọi bài toán.

Bạn cần cân nhắc tổng hợp các yếu tố sau:

Ví dụ, giai đoạn phát triển của nghiệp vụ:
1. Giai đoạn mới bắt đầu khám phá
2. Giai đoạn tăng trưởng nhanh
3. Giai đoạn trưởng thành/ổn định

Độ phức tạp của nghiệp vụ:
1. Lưu lượng truy cập nhiều hay ít
2. Số lượng người dùng nhiều hay ít

Đội ngũ phát triển:
1. Trình độ lập trình viên (junior hay senior)
2. Số lượng lập trình viên

Hình thái sản phẩm:
1. APP (ứng dụng di động)
2. Web
3. Mini program
Có đầy đủ cả 3 hình thái trên hay không

Và còn nhiều yếu tố khác cần được cân nhắc tổng thể.

## 2. Phân tích so sánh ưu và nhược điểm giữa Microservices và Monolith
Bảng dưới đây so sánh ưu và nhược điểm giữa kiến trúc Microservices và kiến trúc nguyên khối (Monolith):

> Ghi chú: `√` - Ưu thế, `×` - Bất lợi

| STT | Tiêu chí so sánh | Kiến trúc Microservices | Kiến trúc Monolith | Đánh giá ưu/nhược |
| --- | --- | --- | --- | --- |
| 1 | Độ khó khi gọi hàm/dịch vụ | Gọi qua giao diện API | Dùng chung cơ sở dữ liệu hoặc gọi hàm cục bộ (local call) | API đều là lời gọi từ xa (remote call) nên dễ phát sinh lỗi hơn. Microservices: `×`, Monolith: `√` |
| 2 | Thiết kế hệ thống - Khả năng mở rộng (Scalability) | Mỗi nghiệp vụ có thể tách thành một microservice độc lập, giao tiếp qua API, khả năng mở rộng cao | Do là ứng dụng nguyên khối, toàn bộ ứng dụng nằm chung, mức độ kết nối chặt (high coupling) khiến khả năng mở rộng giảm | Microservices: `√`, Monolith: `×` |
| 3 | Thiết kế hệ thống - Khả năng bảo trì (Maintainability) | Mỗi team phụ trách độc lập một hoặc vài microservice, độ phức tạp nghiệp vụ giảm, dễ bảo trì | Toàn bộ lập trình viên cùng làm trên một monolith, nghiệp vụ đan xen vào nhau, khó bảo trì | Microservices: `√`, Monolith: `×` |
| 4 | Thiết kế hệ thống - Hiệu năng cao | Một microservice có thể phải gọi nhiều microservice khác, giao tiếp mạng tăng lên làm giảm hiệu năng | Giao tiếp ngay trong tiến trình monolith nên hiệu năng cao | Microservices: `×`, Monolith: `√` |
| 5 | Độ phức tạp khi phát triển nghiệp vụ | Do tách monolith thành nhiều microservice nên độ phức tạp nghiệp vụ cũng được phân rã theo từng service | Trong một monolith, mọi nghiệp vụ trộn lẫn vào nhau, sửa một chỗ dễ ảnh hưởng toàn bộ | Microservices: `√`, Monolith: `×` |
| 6 | Hiệu suất phát triển | Giai đoạn đầu tốn nhiều công sức thiết kế và trao đổi, nhưng khi quy mô dự án tăng theo thời gian thì hiệu suất ít thay đổi | Giai đoạn đầu tốn ít công sức, nhưng khi quy mô dự án tăng theo thời gian thì hiệu suất giảm mạnh | Khi độ phức tạp tăng theo thời gian: Microservices `√`. Dự án đơn giản: Monolith `√`. Dự án phức tạp: Microservices `√` |
| 7 | Tốc độ phản hồi khi thay đổi yêu cầu | Mỗi microservice chỉ chịu trách nhiệm cho phần nghiệp vụ của mình, thay đổi độc lập, hỗ trợ Agile tốt hơn | Thay đổi trong monolith có thể kéo theo ảnh hưởng dây chuyền, gây sự cố ở các module khác | Microservices: `√`, Monolith: `×` |
| 8 | Độ khó vận hành (Ops) | Tách hệ thống lớn thành nhiều hệ thống nhỏ dẫn đến số lượng service tăng mạnh, việc triển khai và vận hành khó hơn nên cần DevOps | Do chỉ có một khối duy nhất nên vận hành tương đối đơn giản | Microservices: `×`, Monolith: `√` |
| 9 | Hiệu suất bàn giao (Delivery) | Các service nhỏ đóng gói và biên dịch nhanh hơn, bàn giao nhanh hơn; kết hợp DevOps còn nhanh hơn nữa | Monolith lớn tốn thời gian biên dịch và đóng gói, dẫn đến bàn giao chậm | Microservices: `√`, Monolith: `×` |
| 10 | Quản trị dịch vụ (Service Governance) | Số lượng service tăng lên khiến việc quản trị phức tạp hơn | Quản trị ứng dụng nguyên khối đơn giản | Microservices: `×`, Monolith: `√` |
| 11 | Khả năng tái sử dụng nghiệp vụ | Microservices làm tốt hơn | Monolith tái sử dụng kém | Microservices: `√`, Monolith: `×` |
| 12 | Khả năng tái sử dụng mã nguồn | Có thể tái sử dụng dưới dạng component hoặc dưới dạng microservice | Thường tái sử dụng qua thư viện dùng chung (shared library) | Microservices: `√`, Monolith: `×` |
| 13 | Chi phí phát triển | Chi phí giai đoạn đầu và sau tương đối đồng đều | Giai đoạn đầu chi phí thấp, về sau khi nghiệp vụ phức tạp lên thì chi phí tăng cao | Thay đổi theo thời gian: giai đoạn đầu Monolith `√`, giai đoạn sau Microservices `√` |
| 14 | Phân chia trách nhiệm | Mỗi microservice do một team độc lập phụ trách nên trách nhiệm rõ ràng | Lập trình viên cùng làm trên một monolith, chức năng chồng chéo, trách nhiệm mơ hồ, dễ đùn đẩy | Microservices: `√`, Monolith: `×` |
| 15 | Nhân sự phát triển | Chia thành nhiều microservice với các team độc lập nên số lượng nhân sự sẽ tăng lên | Nhu cầu tăng nhân sự không rõ rệt như Microservices | Microservices: `×`, Monolith: `√` |
| 16 | Rủi ro | Rủi ro được phân tán ra các microservice độc lập, cô lập trong từng hệ thống nhỏ | Hệ thống nguyên khối là một thể thống nhất, một lỗi nhỏ có thể làm sập toàn bộ hệ thống | Microservices: `√`, Monolith: `×` |
| 17 | Phát triển hệ thống phân tán | Độ khó tăng lên, ví dụ như giao dịch phân tán (distributed transactions), tính nhất quán phân tán (distributed consistency), truy vấn kết hợp (join) sau khi tách database | Chủ yếu chỉ gặp vấn đề join sau khi tách database | Microservices: `×`, Monolith: `√` |
| 18 | Độ phức tạp tổng thể của hệ thống | Độ phức tạp tổng thể cao hơn do số lượng microservice tách ra nhiều | Độ phức tạp tổng thể thấp hơn một chút | Microservices: `×`, Monolith: `√` |

Từ các phân tích trên, có thể thấy cả Microservices và Monolith đều có ưu và nhược điểm riêng.
Với dự án nghiệp vụ đơn giản: Monolith chiếm ưu thế về hiệu suất phát triển, độ khó khi gọi dịch vụ, quản trị dịch vụ, độ khó vận hành và chi phí phát triển. Ví dụ khi mới bắt đầu triển khai nghiệp vụ, chưa chắc mô hình có khả thi hay không và cần nhanh chóng kiểm chứng mô hình kinh doanh, dùng Monolith sẽ giúp phát triển nhanh và đơn giản hơn.

Với dự án nghiệp vụ phức tạp: Ưu thế của Microservices bắt đầu nổi bật rõ rệt. Tuy nhiên, độ phức tạp trong việc quản trị cũng tăng theo.

Vì vậy, Microservices không phải là viên đạn bạc (silver bullet); nó có rất nhiều nhược điểm và có những kịch bản không phù hợp để áp dụng.

## 3. Các kịch bản phù hợp với Microservices
Từ bảng so sánh ưu/nhược điểm giữa Monolith và Microservices ở trên, rõ ràng kiến trúc Microservices không phải là "thuốc chữa bách bệnh" mà chỉ phù hợp với những bối cảnh nhất định. Làm sao để đánh giá dự án hiện tại có phù hợp hay không? Bạn có thể đối chiếu trực tiếp với các tiêu chí ở trên. Đây cũng chính là điều cần cân nhắc khi lựa chọn kiến trúc.

### Có thể rút gọn các dấu hiệu phù hợp với Microservices như sau:

- Tốc độ phản hồi yêu cầu mới chậm dần, thời gian phát triển tính năng kéo dài.
- Hiệu suất bàn giao (delivery) giảm sút, số lượng bug ngày càng nhiều.
- Độ phức tạp nghiệp vụ tăng cao: có từ 3 ứng dụng trở lên hoặc từ 5 module trở lên.
- Quy mô đội ngũ tăng lên: tối thiểu trên 5 lập trình viên và tối thiểu 2 nhân sự vận hành (Ops).
- Dự án cần bảo trì và phát triển lặp (iterate) lâu dài, tối thiểu từ 1 năm trở lên.


Danh sách trên chỉ là mô hình rút gọn để bạn đánh giá nhanh; hãy luôn đối chiếu kỹ với bảng phân tích chi tiết ở mục 2 để suy xét cẩn trọng.

### Các yếu tố cần cân nhắc khi quyết định thời điểm đưa vào Microservices:

- Góc độ nghiệp vụ
  - Việc phát triển yêu cầu nghiệp vụ có thường xuyên bị trễ tiến độ không
  - Việc bàn giao sản phẩm có theo kịp tốc độ phát triển nghiệp vụ không
  - Chu kỳ bảo trì nghiệp vụ có dài không
  - Độ phức tạp của nghiệp vụ
  - Quy mô lưu lượng nghiệp vụ lớn đến đâu
- Chất lượng R&D
  - Code có thường xuyên phát sinh bug sau mỗi lần sửa đổi không
  - Codebase có ngày càng phình to và cồng kềnh không
  - Thời gian phản hồi trước các thay đổi yêu cầu có kéo dài ra không
  - Thời gian bàn giao (delivery) có lâu hơn không
- Nhân sự kỹ thuật
  - Có đủ năng lực kỹ thuật và sẵn sàng chuyển đổi không
  - Số lượng nhân sự có đủ lớn không
- Giai đoạn phát triển của nghiệp vụ
  - Giai đoạn mới thành lập công ty
  - Giai đoạn tăng trưởng nhanh
  - Giai đoạn trưởng thành/ổn định

Đường cong thay đổi năng suất giữa kiến trúc Monolith và Microservices theo độ phức tạp nghiệp vụ:

![业务复杂度与单体与微服务架构的生产力变化曲线图](https://github.com/user-attachments/assets/c5a436b8-1ff0-469e-a863-d0c0195ed9e3)


(Trích từ: chương "Hiểu về độ phức tạp của hệ thống" trong sách *Kiến trúc Phượng Hoàng* — 《凤凰架构》, tác giả: Chu Chí Minh / 周志明)

> **Lời kết: Kiến trúc Microservices không phải là viên đạn bạc (silver bullet).**

[Hết]
