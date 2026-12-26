Công ty nhỏ có cần kiến trúc Microservices không?

## 1. Bốn "trường phái" sử dụng Microservices

### 2.1 Trường phái chạy theo trào lưu

Phân tích bối cảnh kỹ thuật hiện nay (tính đến tháng 02/2023):

- Các công ty lớn đều đang truyền thông về Microservices và kinh nghiệm thực tiễn của họ.
- Các kênh truyền thông kỹ thuật cũng đăng tải rất nhiều bài viết về Microservices.
- Khi thảo luận với người khác về kiến trúc kỹ thuật, hầu như chắc chắn sẽ nhắc đến kiến trúc Microservices.

Trong bầu không khí đó, cụm từ "Microservices" liên tục xuất hiện trước mắt, khắc sâu vào tâm trí bạn. Đôi khi nó tạo ra một loại "ảo giác" rằng nếu công ty mình không nâng cấp lên Microservices thì kỹ thuật sẽ bị tụt hậu, gây ra nỗi lo âu về công nghệ.

Đây chính là **"trường phái chạy theo trào lưu"**: hoàn toàn không xét đến tình hình phát triển nghiệp vụ của công ty mình, chỉ thấy công ty khác làm thì mình cũng phải làm theo.

### 2.2 Trường phái thích công nghệ mới

Một số kỹ sư hễ thấy có công nghệ mới xuất hiện là muốn áp dụng ngay vào nghiệp vụ của công ty để trải nghiệm "cảm giác sung sướng kỹ thuật" mà công nghệ mới mang lại.

"Tôi đã dùng một công nghệ xịn sò." Làm kỹ thuật chỉ vì kỹ thuật.

Ý tôi không phải là phản đối việc theo đuổi công nghệ mới.

Đối với cá nhân, đây là thái độ học tập tích cực "học đến già", rất đáng khuyến khích.

Nhưng đối với công ty, các yếu tố cần cân nhắc phức tạp hơn nhiều, ít nhất gồm 3 điểm sau:

- Bối cảnh ra đời của công nghệ mới.
- Công nghệ mới có những đặc điểm gì?
- Nghiệp vụ của công ty ở giai đoạn hiện tại đang gặp những vấn đề gì? Công nghệ mới có thực sự giải quyết được các vấn đề đó không?

Những người yêu thích công nghệ mới hoàn toàn có thể thực hiện nghiên cứu thử nghiệm (PoC / pre-research) cho công ty, tạo nền tảng tốt cho tương lai khi gặp đúng bài toán phù hợp.

### 2.3 Trường phái "làm đẹp CV"

Rất nhiều tin tuyển dụng lập trình viên Java đều ghi yêu cầu: thành thạo và từng sử dụng SpringCloud.

SpringCloud là một framework tích hợp lớn của hệ sinh thái phát triển Microservices trong Java.

Chính nhu cầu tuyển dụng này khiến một số người cố gắng đưa kiến trúc Microservices vào dự án để chuẩn bị cho lần nhảy việc tiếp theo.

Với cá nhân đây là một động lực, nhưng với công ty thì cần suy xét rất kỹ.

Điều này rất dễ để lại một mớ hỗn độn — đống code "nát" kế thừa về sau.

### 2.4 Trường phái cải cách

Trường phái này chủ yếu gặp phải đủ loại vấn đề trong quá trình phát triển ứng dụng Monolith "quả cầu bùn lớn" (Big Ball of Mud), nên muốn dùng kiến trúc mới — Microservices — để giải quyết.

**Các vấn đề của Monolith "quả cầu bùn lớn"**:

- Suy thoái mã nguồn (code rot): mã nguồn nghiệp vụ qua nhiều năm lặp lại phát sinh rất nhiều code trùng lặp. Ví dụ một tính năng có tới 3–4 cách triển khai khác nhau.
- Logic nghiệp vụ đan xen: ứng dụng phát triển lâu năm, tính năng nhiều lên, logic nghiệp vụ tham chiếu lẫn nhau rối rắm.
- Mã nguồn phức tạp: nhiều tính năng, logic phức tạp, chỉ còn số ít nhân sự hiểu được. Đây cũng là một dạng suy thoái mã nguồn.
- Khả năng bảo trì kém: sửa một bug hoặc thêm tính năng mới giống như "kéo một sợi tóc động cả cơ thể". Một bug sửa không kỹ có thể làm sập cả phần mềm.
- Khả năng mở rộng kém: thêm tính năng mới dễ gây ảnh hưởng dây chuyền.
- Thời gian biên dịch và phát hành kéo dài: lượng code lớn khiến thời gian build và deploy ngày càng lâu.

Cùng nhiều vấn đề khác.

Để giải quyết những vấn đề trên, người ta nghĩ đến kiến trúc Microservices. Điểm cơ bản nhất của Microservices là: chia để trị, biến lớn thành nhỏ. Mục tiêu là chia một Monolith lớn thành nhiều Microservice nhỏ, kết nối lỏng, độc lập và tự chủ.

**Ưu điểm của Microservices**:

- Kết nối lỏng (low coupling): tách thành từng Microservice nhỏ, giảm sự đan xen logic giữa các đoạn code.
- Triển khai độc lập: mỗi Microservice là một dự án độc lập, có thể triển khai độc lập.
- Cải thiện biên dịch và phát hành: các dự án nhỏ độc lập nên thời gian biên dịch và phát hành ngắn lại.
- Cô lập sự cố (fault isolation): do được tách thành từng dịch vụ riêng, sự cố chỉ xảy ra trong phạm vi một Microservice.
- Khả năng mở rộng (scalability): mỗi dịch vụ có thể mở rộng ngang độc lập hoặc tách riêng tính năng thành dịch vụ riêng.
- Đội ngũ chuyên trách: mỗi Microservice nhỏ do một đội ngũ nhỏ tập trung cao độ phụ trách.
- Đa dạng công nghệ (technology heterogeneity): mỗi đội có thể chọn công nghệ phù hợp nhất với nghiệp vụ đó.

Nhìn những ưu điểm này, có vẻ như Microservices đã giải quyết được mọi vấn đề của Monolith lớn.

Nhưng chẳng lẽ Microservices không có nhược điểm sao? Có chứ — độ phức tạp tổng thể của kiến trúc tăng lên đáng kể.

**Các nhược điểm của Microservices**:

- Phức tạp khi gọi dịch vụ: ứng dụng Monolith gọi hàm nội bộ, còn Microservices gọi qua mạng; có tính năng phải gọi nhiều dịch vụ khác nhau — nếu một dịch vụ bị sập thì xử lý thế nào?
- Phức tạp hệ phân tán: bài toán nhất quán dữ liệu phân tán (distributed data consistency) và giao dịch phân tán (distributed transaction).
- Phức tạp triển khai: số lượng dịch vụ tăng lên khiến việc triển khai phức tạp hơn, do đó hạ tầng CI/CD trở nên cực kỳ quan trọng.
- Quản trị dịch vụ (service governance): khi xảy ra lỗi, chuỗi truy vết để tìm nguyên nhân dài hơn, nên cần giám sát truy vết (distributed tracing), cô lập dịch vụ và chịu lỗi (fault tolerance).
- Phức tạp kiểm thử: kiểm thử tích hợp (integration testing) trở nên khó khăn hơn nhiều vì có quá nhiều dịch vụ.
- Phức tạp vận hành (operations): nhiều dịch vụ thì định vị sự cố thế nào? Làm sao đảm bảo dịch vụ ổn định?
- Phức tạp phối hợp đội ngũ: sau khi chia Microservices sẽ phát sinh nhu cầu giao tiếp và phối hợp giữa nhiều đội ngũ.

Đây đều là những vấn đề kỹ thuật thực tế cần hết sức lưu ý.

Nếu triển khai Microservices, hạ tầng kỹ thuật cũng bắt buộc phải theo kịp.

### 2.5 Điểm chưa hợp lý của cả 4 trường phái trên là gì?

> Hãy khảo sát thực tế nghiệp vụ hiện tại của công ty: đang gặp những vấn đề gì? Liệt kê từng cái một.
>
> Kiến trúc Microservices giải quyết được những vấn đề nào?
>
> Hai bên có khớp nhau không? Nếu khớp thì khớp được bao nhiêu?

Các bài viết về kiến trúc Microservices từ các công ty lớn hay báo chí kỹ thuật, tất nhiên chúng ta nên học hỏi và tiếp thu.

Nhưng có một vấn đề cốt lõi là:

> Người viết bài không hề hiểu tình hình cụ thể của công ty bạn. Công ty bạn hiện có bao nhiêu nghiệp vụ? Tình trạng kỹ thuật mỗi mảng ra sao? Đang gặp vấn đề gì? Có bao nhiêu lập trình viên? Lượng người dùng truy cập mỗi ngày là bao nhiêu? Không ai biết cả. Chúng ta cũng đâu phải Taobao, Tencent hay JD — liệu giải pháp kỹ thuật của họ có phù hợp với hiện trạng công ty mình không?

Cuối cùng, chúng ta vẫn phải quay về với tình hình của công ty mình, **phân tích cụ thể từng vấn đề cụ thể**.

Dựa trên điều kiện và vấn đề ở giai đoạn hiện tại để đưa ra lựa chọn phù hợp nhất.

## 2. Công ty nhỏ có cần dùng kiến trúc Microservices không?

"Công ty nhỏ" được đề cập ở đây là những công ty có ít nhân sự phát triển backend, khoảng 30 người với tầm 6 dự án — trung bình mỗi dự án có khoảng 5 lập trình viên.

Cơ cấu nhân sự như vậy có phù hợp với việc phát triển theo kiến trúc Microservices không? Phù hợp hay không cần đánh giá từ nhiều khía cạnh.

Trước đây tôi cũng đã viết bài phân tích kịch bản áp dụng Microservices:

> - Học tập và suy ngẫm về kiến trúc Microservices (05): Phân tích kịch bản áp dụng kiến trúc Microservices
> - https://www.cnblogs.com/jiujuan/p/13762969.html

**Thứ nhất: Giai đoạn phát triển của nghiệp vụ**

- Giai đoạn bắt đầu khám phá nghiệp vụ:
  Mục tiêu quan trọng nhất của giai đoạn này là nhanh chóng đưa sản phẩm ra thị trường để kiểm chứng sự phù hợp với thị trường (product-market fit). Đây là sản phẩm MVP ít tính năng, thích hợp dùng Monolith để phát triển nhanh.
- Giai đoạn phát triển nhanh:
  Kiểm chứng sản phẩm đã thành công bước đầu, bước vào giai đoạn lặp nhanh nghiệp vụ. Giai đoạn này thường vẫn dùng kiến trúc Monolith để phát triển tính năng thật nhanh.
- Giai đoạn sản phẩm ổn định:
  Tốc độ thay đổi tính năng không còn quá gấp gáp; lúc này có thể suy nghĩ về vấn đề kiến trúc và tìm hướng giải quyết. Microservices lúc này mới là một lựa chọn tốt.

**Thứ hai: Độ phức tạp của nghiệp vụ**

- Nếu nghiệp vụ nhiều tính năng, luồng phức tạp đan xen, chỉ số ít người hiểu được và thời gian bàn giao tính năng kéo dài: lúc này có thể tận dụng cơ hội chuyển đổi sang Microservices để rà soát lại quy trình nghiệp vụ và làm rõ mối quan hệ giữa các phần.
- Nếu nghiệp vụ tương đối đơn giản thì không cần thiết phải dùng Microservices.

**Thứ ba: Đội ngũ lập trình viên**

- Mức độ thành thạo công nghệ:
  Đã nghiên cứu thử nghiệm (pre-research) công nghệ Microservices và có thực hành thực tế nhất định. Bản thân hệ sinh thái Microservices gồm rất nhiều hệ thống và có độ phức tạp nhất định.
- Chất lượng và số lượng nhân sự:
  Sau khi tách Microservices, số lượng nhân sự có đủ đáp ứng các dịch vụ hay không? Hay sau khi tách ai cũng bị quá tải tiến độ?
  Kiến trúc Microservices liên quan đến rất nhiều hệ thống kỹ thuật nên đòi hỏi trình độ nhân sự cao hơn.

**Thứ tư: Hình thái nghiệp vụ**

- Nếu nghiệp vụ yêu cầu hiệu năng cực hạn, như hệ thống giao dịch chứng khoán tài chính hay hệ thống chiến đấu trong game, thì không phù hợp — vì chi phí gọi mạng giữa các Microservice chắc chắn lớn hơn gọi hàm nội bộ trong Monolith.

Để xem thêm các điểm cần cân nhắc, vui lòng đọc bài: https://www.cnblogs.com/jiujuan/p/13762969.html

Tại sao lại phải cân nhắc giai đoạn phát triển nghiệp vụ?

> Nếu dự án mới bắt đầu trong giai đoạn khám phá:
> **Điểm 1:** Mục tiêu quan trọng nhất lúc này là kiểm chứng ý tưởng sản phẩm (PoC) — nhanh chóng xây dựng dự án để chạy được cho người dùng sử dụng, kiểm chứng xem nó có tạo ra giá trị hay không, nên tiếp tục đi theo hướng hiện tại hay đổi hướng.
> **Điểm 2:** Ở giai đoạn khám phá, cấu trúc và tính năng sản phẩm đều chưa ổn định, yêu cầu thay đổi nhanh, sửa đổi thường xuyên, logic nghiệp vụ có thể đổi liên tục.
> **Điểm 3:** Lúc này tính năng ít, chưa cần kiến trúc phức tạp. Phải tránh thiết kế quá mức (over-engineering) làm chậm tiến độ.
> **Điểm 4:** Bạn không thể biết trước tương lai — liệu dự án có thực sự phát triển lớn mạnh hay không.
>
> > Vì vậy lời khuyên chung là: ngay từ đầu đã dùng kiến trúc Microservices phức tạp cho một dự án mới khởi động không phải là quyết định sáng suốt.
>
> Nếu bạn chắc chắn trong 1–2 năm tới dự án sẽ tăng trưởng mạnh, thì thiết kế kiến trúc đi trước một bước ở mức độ hợp lý là điều có thể làm, nhằm hạn chế việc phải tái cấu trúc quy mô lớn sau này. Tất nhiên, thiết kế như vậy đòi hỏi năng lực kiến trúc rất vững.
>
> Đáng tiếc là đa số các dự án khởi nghiệp không trụ nổi quá 2 năm.

> Với dự án mới bắt đầu, kiến trúc Monolith là một gợi ý tốt — chỉ cần phân chia module rõ ràng ngay từ đầu. Sau đó khi nghiệp vụ phát triển, kiến trúc cũng tiến hóa theo.
> Bài viết trước của tôi về "Tiến hóa từ kiến trúc Monolith đến Microservices": https://www.cnblogs.com/jiujuan/p/17066590.html

> **Kiến trúc tiến hóa (Evolutionary Architecture)** là một phương pháp rất hay, rất đáng để suy ngẫm nhiều hơn.

> Hãy xuất phát từ vấn đề thực tế và kịch bản cần giải quyết, thay vì xuất phát từ bản thân công nghệ.

---

Ghi chú:

Bài viết này hy vọng mở ra thảo luận về việc trong các công ty vừa và nhỏ, những hoàn cảnh nào phù hợp để áp dụng kiến trúc Microservices. Không phải nói rằng nhất định không được dùng Microservices — lựa chọn giải pháp phù hợp với hiện tại của mình mới là tốt nhất.

Nếu muốn thảo luận thêm, mọi người có thể ghé tài khoản WeChat chính thức của tôi: [九卷技术录 - 小公司需要使用微服务架构吗](https://mp.weixin.qq.com/s/tCSjHNdKKoKV6Pu6CptK0w)

---

Dưới đây là phần tóm tắt do người dùng bình luận Newbe36524 tạo bằng công cụ Bing; thấy khá thú vị nên tôi biên tập lại một chút để mọi người tham khảo:

New Bing tóm tắt như sau:
Q:
Xin chào, tôi muốn nhờ bạn tóm tắt nội dung chính của bài viết này https://www.cnblogs.com/jiujuan/p/17116605.html

A:
Câu hỏi của bạn là nhờ tóm tắt nội dung chính của bài viết. Sau khi tìm kiếm thông tin liên quan, nội dung chính của bài viết là:

Bài viết thảo luận về việc công ty nhỏ có cần sử dụng kiến trúc Microservices hay không. Tác giả phân tích bốn trường phái sử dụng Microservices, bao gồm **trường phái chạy theo trào lưu**, **trường phái kỹ thuật**, **trường phái nghiệp vụ** và **trường phái kiến trúc**1.

- **Trường phái chạy theo trào lưu**: những người mù quáng chạy theo xu hướng công nghệ mà không có đánh giá và tư duy độc lập, cho rằng Microservices là giải pháp vạn năng giúp tăng hiệu suất phát triển, giảm chi phí bảo trì, nâng cao hiệu năng và độ ổn định hệ thống1.
- **Trường phái kỹ thuật**: những người thích thử nghiệm công nghệ mới, theo đuổi đổi mới và không ngại thách thức, cho rằng Microservices là xu hướng giúp họ học hỏi thêm kiến thức, nâng cao trình độ và tăng sức cạnh tranh trên thị trường1.
- **Trường phái nghiệp vụ**: những người định hướng theo nhu cầu nghiệp vụ, lựa chọn giải pháp kỹ thuật dựa trên kịch bản và quy mô, cho rằng Microservices là một kiến trúc nghiệp vụ giúp giải quyết bài toán tốt hơn, cải thiện trải nghiệm người dùng và lặp nghiệp vụ nhanh hơn1.
- **Trường phái kiến trúc**: những người có năng lực thiết kế kiến trúc, biết xem xét tổng thể và cục bộ về độ tin cậy, khả năng mở rộng, khả năng bảo trì và kiểm thử, cho rằng Microservices là một mẫu kiến trúc giúp xây dựng và quản lý các hệ thống phức tạp tốt hơn1.

Tác giả cho rằng không có câu trả lời cố định cho việc công ty nhỏ có nên dùng Microservices hay không; cần quyết định dựa trên tình hình thực tế và mục tiêu của mình, không nên mù quáng chạy theo hoặc từ chối1.

Tác giả khuyến nghị trước khi áp dụng Microservices, công ty nhỏ cần cân nhắc các khía cạnh sau1:

- Ưu điểm, nhược điểm cũng như kịch bản và điều kiện áp dụng của kiến trúc Microservices
- Chi phí triển khai, rủi ro và chiến lược ứng phó
- Cách thức tổ chức, quản lý và các công nghệ/công cụ đi kèm
- Lộ trình tiến hóa, mục tiêu và các chỉ số đánh giá, cải tiến

Cuối cùng, tác giả tổng kết rằng Microservices không phải là "viên đạn bạc" (silver bullet) cũng chẳng phải là "con quỷ dữ", mà chỉ là một công cụ cần được sử dụng hợp lý dựa trên nhu cầu và năng lực của chính mình1.

---

> Trên đây là vài quan điểm cá nhân của Cửu Quyển, nếu có chỗ nào chưa đúng hoặc chưa thỏa đáng, rất mong được mọi người góp ý chỉ bảo.

---
