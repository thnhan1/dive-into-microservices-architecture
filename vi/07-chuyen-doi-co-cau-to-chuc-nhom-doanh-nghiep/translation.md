### Sự thay đổi đội ngũ khi chuyển từ kiến trúc Monolith sang Microservices

Trong thời kỳ kiến trúc Monolith truyền thống, đa số doanh nghiệp phân chia nhân sự đội ngũ theo chức năng. Mọi người đều cùng phát triển tính năng trên một hệ thống Monolith duy nhất.
Khi bước sang thời kỳ kiến trúc Microservices, nhờ tư duy chia để trị, nghiệp vụ được tách thành từng dịch vụ nhỏ. Mỗi đội ngũ phát triển chịu trách nhiệm độc lập cho nghiệp vụ của một vài Microservice. Lúc này, cơ cấu nhân sự của đội ngũ cũng cần được điều chỉnh tương ứng để thích ứng với việc phát triển theo kiến trúc Microservices.

Bởi vì cụ Conway đã từng nói:
> Thiết kế kiến trúc hệ thống tương đồng với hình thức tổ chức, tức là tổ chức đội ngũ phải thích ứng với kiến trúc của hệ thống nghiệp vụ.

Chúng ta cần chuyển đổi từ mô hình tổ chức tập trung trước đây sang mô hình tổ chức phi tập trung. Mỗi đội ngũ có thể hoàn thành độc lập toàn bộ quá trình phát triển và đưa một nghiệp vụ Microservice lên môi trường chạy thật, bao gồm: thiết kế, phát triển, kiểm thử, triển khai và vận hành dịch vụ.
Mỗi đội ngũ có thể chỉnh sửa độc lập và triển khai độc lập dịch vụ mà không ảnh hưởng đến hoạt động của các dịch vụ khác.
Mỗi dịch vụ được phát triển và bảo trì bởi một đội ngũ nhỏ độc lập và tự chủ.

### Định luật Conway (Conway's Law)
> Định luật Conway (Conway's Law) do [Melvin Conway](https://zh.wikipedia.org/wiki/%E9%A9%AC%E5%B0%94%E6%96%87%C2%B7%E5%BA%B7%E5%A8%81) đề xuất năm 1967:
> **Kiến trúc của hệ thống được thiết kế sẽ bị chi phối bởi cấu trúc giao tiếp của tổ chức tạo ra thiết kế đó.**

Định luật Conway cho chúng ta biết rằng, nếu chúng ta triển khai Microservices, thì cơ cấu tổ chức cũng phải thay đổi và điều chỉnh tương ứng theo việc áp dụng kiến trúc Microservices. Chỉ như vậy mới có thể thích ứng với sự phát triển của Microservices.

### Kiến trúc Monolith và kiến trúc Microservices
Trước tiên hãy xem kiến trúc Monolith truyền thống và kiến trúc Microservices trong hình dưới đây:
![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200711172003249-990711620.png)

> Hình ảnh từ: https://martinfowler.com/articles/microservices.html

Hình **kiến trúc Monolith** ở nửa bên trái:
Ứng dụng Monolith đặt toàn bộ chức năng vào trong một tiến trình duy nhất.
Mở rộng (scaling): Thực hiện mở rộng bằng cách nhân bản toàn bộ ứng dụng lên nhiều máy chủ.

Hình **kiến trúc Microservices** ở nửa bên phải:
Kiến trúc Microservices tách biệt các chức năng và đặt chúng vào nhiều tiến trình khác nhau.
Mở rộng (scaling): Thực hiện mở rộng bằng cách phân bổ các dịch vụ khác nhau trên các máy chủ khác nhau và nhân bản theo nhu cầu.

### Cơ cấu tổ chức

- **Cơ cấu tổ chức của ứng dụng Monolith**:
![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200711172038002-702077847.png)

> Hình ảnh từ: https://martinfowler.com/articles/microservices.html

Đây là một đội ngũ ứng dụng nguyên khối, mỗi đội ngũ được phân chia theo chức năng chuyên môn (nửa bên trái của hình), ví dụ: đội UI, đội middleware, đội DBA.

Những người có chuyên môn khác nhau thuộc về các đội ngũ khác nhau. Khi thực hiện dự án, người ta chọn một vài nhân sự từ các phòng ban chuyên môn khác nhau để phụ trách dự án. Mô hình tổ chức này tồn tại một vấn đề: khó khăn trong giao tiếp và phối hợp liên phòng ban. Hình thức tổ chức đội ngũ như vậy không thể thích ứng với đặc điểm của kiến trúc Microservices.

- **Cơ cấu tổ chức của ứng dụng Microservices**
![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200711172103341-1468967552.png)

> Hình ảnh từ: https://martinfowler.com/articles/microservices.html

Đặc điểm của kiến trúc Microservices: mỗi Microservice đều độc lập; đội ngũ có thể phát triển độc lập, kiểm thử độc lập, triển khai độc lập; dịch vụ có tính tự chủ. Cơ cấu nhân sự trong đội ngũ cũng bao gồm đầy đủ sản phẩm (product), kỹ thuật (engineering), kiểm thử (QA). Các thành viên có thể tự hoàn thành toàn bộ việc phát triển các tính năng của Microservice ngay bên trong đội ngũ của mình.

**Điều này đòi hỏi phải phá bỏ hình thức tổ chức đội ngũ truyền thống phân chia theo chức năng, và tổ chức những người có chuyên môn khác nhau vào cùng một đội ngũ để tạo thành cơ cấu tổ chức sản phẩm liên chức năng (cross-functional). Chỉ như vậy mới có thể hoàn thành kiến trúc tính năng, thiết kế, phát triển, kiểm thử, triển khai và đưa vào vận hành một Microservice trong nội bộ một tổ chức, từ đó hình thành vòng lặp khép kín hoàn chỉnh về nghiệp vụ, phát triển và bàn giao.**

### Sự thay đổi trong tổ chức đội ngũ
Một hình ảnh đáng giá hơn ngàn lời nói:

![](https://img2020.cnblogs.com/blog/650581/202007/650581-20200711172134164-626548522.png)

> Hình ảnh từ: https://insights.thoughtworks.cn/management-of-microservices-team/

Những đội ngũ theo chức năng trước đây được chuyển thành các đội ngũ nhỏ liên chức năng (cross-functional). Loại đội ngũ này tương thích với kiến trúc Microservices, giúp đội ngũ đạt được tính độc lập và tự chủ, đồng thời hiện thực hóa quy trình phát triển và đưa lên môi trường chạy thật liền mạch.

### Một đội ngũ nên có bao nhiêu thành viên là phù hợp

**Mỗi đội ngũ nên có bao nhiêu thành viên là hợp lý?**

Mô hình "hai chiếc bánh pizza" (two-pizza team) của Amazon có quy mô khoảng 6–10 người. Đây chỉ mang tính chất tham khảo, vì quy mô công ty, nghiệp vụ, ngành nghề và thành viên của mỗi tổ chức là khác nhau. Tìm được cơ cấu đội ngũ phù hợp với chính mình mới là tổ chức đội ngũ tốt nhất.

### Khó khăn khi thay đổi cơ cấu tổ chức

Việc thay đổi cơ cấu tổ chức sẽ liên quan đến việc tăng hoặc giảm nhân sự trong đội ngũ, thay đổi vị trí công việc, thay đổi cách thức phát triển nghiệp vụ..., từ đó kéo theo nhiều mối quan hệ lợi ích khác nhau.

Để giảm bớt lực cản khi thúc đẩy thay đổi tổ chức, ban lãnh đạo công ty, đội ngũ phát triển và các bên liên quan về nghiệp vụ cần đạt được sự đồng thuận rộng rãi. Ban lãnh đạo kỹ thuật cần tích cực truyền thông nội bộ, tổ chức họp thảo luận để hướng tới sự đồng thuận chung.

Để thúc đẩy thuận lợi việc thay đổi cơ cấu tổ chức nhằm thích ứng với sự phát triển của kiến trúc Microservices, ít nhất cần làm được 2 điểm sau:

- 1. Các cấp quản lý phải đạt được sự đồng thuận và ban lãnh đạo cấp cao trực tiếp thúc đẩy việc thay đổi cơ cấu tổ chức.
- 2. CTO (hoặc lãnh đạo kỹ thuật cấp cao) đứng ra thành lập hội đồng kiến trúc (architecture committee) để thực thi việc thiết kế và cải tạo theo kiến trúc Microservices.
