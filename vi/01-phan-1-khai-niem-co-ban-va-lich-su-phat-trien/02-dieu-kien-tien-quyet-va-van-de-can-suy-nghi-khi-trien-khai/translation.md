Điều kiện tiên quyết để triển khai Microservices? Có những vấn đề nào cần suy nghĩ?

## I. Lời mở đầu

Chúng ta đã phân tích sơ lược những lợi ích của Microservices cũng như các vấn đề mà nó mang lại.

Gặp vấn đề không đáng sợ; điều đáng sợ là ta không dám đối mặt và không tìm cách giải quyết chúng. Né tránh vấn đề sẽ không thể mang lại bất kỳ sự tiến bộ nào. Chỉ khi chủ động đối phó và giải quyết vấn đề thì chúng ta mới không ngừng tiến lên.

Như đã nói trước đó, Microservices thường tiến hóa từ ứng dụng Monolith (đơn khối), rất ít nghiệp vụ bắt đầu phát triển bằng Microservices ngay từ con số 0. Nếu có thể dùng Microservices ngay từ đầu thì thực sự rất tốt, với điều kiện bạn đã cân nhắc kỹ lưỡng và chắc chắn rằng nó phù hợp với nghiệp vụ hiện tại cũng như định hướng phát triển sau này.

Vậy câu hỏi đặt ra là: Khi nào doanh nghiệp nên đưa Microservices vào sử dụng?

## II. Khi nào doanh nghiệp nên áp dụng Microservices

Lý do áp dụng:

> Ứng dụng Monolith không còn đáp ứng được nhu cầu tăng trưởng nghiệp vụ; các yêu cầu về bàn giao, độ tin cậy và tính ổn định theo thời gian phát sinh ngày càng nhiều vấn đề — chính là những vấn đề đã đề cập ở phần trước.

> Tuy nhiên, cũng có những người không xuất phát từ sự phát triển nghiệp vụ, chi phí hay hiệu suất phát triển của công ty mình, mà chỉ vì thấy nhiều công ty thuyết trình về Microservices tại các hội thảo công nghệ hoặc nghe nói nhiều nơi đang dùng nên chạy theo trào lưu. Cách suy nghĩ này rõ ràng không đúng đắn.
> Đừng làm Microservices chỉ vì muốn làm Microservices. Lợi ích mà Microservices mang lại phải lớn hơn ứng dụng Monolith và giải quyết được các vấn đề đang gặp phải.

Khi nâng cấp từ kiến trúc Monolith lên kiến trúc Microservices, chắc chắn chúng ta đều kỳ vọng nâng cao hiệu suất R&D, rút ngắn tiến độ và đẩy nhanh tốc độ bàn giao sản phẩm.

**Vậy sự khác biệt cụ thể về năng suất giữa hai mô hình này là gì?**

Theo [bài viết này](https://martinfowler.com/bliki/MicroservicePremium.html) của Martin Fowler, ông đã chỉ ra mối quan hệ giữa năng suất và độ phức tạp.
Khi độ phức tạp còn nhỏ, ứng dụng Monolith có năng suất cao hơn, còn kiến trúc Microservices ngược lại còn làm giảm năng suất. Tuy nhiên, khi độ phức tạp đạt tới một quy mô nhất định, dù dùng Monolith hay Microservices thì năng suất hệ thống đều sẽ giảm xuống.
Điểm khác biệt là: năng suất của ứng dụng Monolith bắt đầu lao dốc rất nhanh, trong khi kiến trúc Microservices giúp làm chậm lại mức độ sụt giảm năng suất. Như hình dưới đây:

![Biểu đồ năng suất và độ phức tạp](https://github.com/user-attachments/assets/e9b46c01-c2df-4459-a515-53a87e504b13)

Trục x là độ phức tạp của hệ thống (system complexity), trục y là năng suất phát triển (developer productivity)

- Đường màu xanh lá biểu thị ứng dụng Monolith
- Đường màu xanh dương biểu thị kiến trúc Microservices

Có một điểm giao nhau giữa Monolith và Microservices: đó là giao điểm nơi năng suất của Monolith giảm mạnh còn Microservices giảm thoai thoải; từ đây hiệu suất phát triển của hai mô hình bắt đầu khác biệt rõ rệt.

Chính điểm này là thời điểm thích hợp để chuyển đổi từ ứng dụng Monolith sang Microservices.

Nhưng vấn đề là bài viết không nêu rõ cụ thể khi nào thời điểm này sẽ xuất hiện hay làm thế nào để đo lường nó.
Vì vậy mỗi công ty chỉ có thể tự phân tích dựa trên tình hình thực tế của mình, và các lãnh đạo kỹ thuật cần đánh giá thời điểm này. Đây cũng là lúc năng lực lãnh đạo kỹ thuật (tech leadership) được thử thách. Tuy nhiên, có một số yếu tố để tham khảo:

**Góc độ nghiệp vụ**

- Việc phát triển các yêu cầu nghiệp vụ có thường xuyên bị trễ tiến độ không?
- Tốc độ bàn giao sản phẩm có theo kịp đà phát triển của nghiệp vụ không?

**Chất lượng R&D**

- Code có thường xuyên phát sinh bug mỗi khi chỉnh sửa không?
- Codebase đã quá phình to và cồng kềnh chưa?

**Đội ngũ kỹ thuật**

- Có năng lực kỹ thuật và có tinh thần sẵn sàng không?
- Quy mô nhân sự của đội ngũ là bao nhiêu?

Cùng với một số yếu tố cân nhắc khác và những vấn đề của ứng dụng Monolith đã đề cập ở bài trước.

Sau khi đã suy nghĩ kỹ lưỡng và quyết định đưa Microservices vào áp dụng, chúng ta sẽ tiếp tục gặp phải những vấn đề gì?

## III. Cơ cấu tổ chức cần thay đổi như thế nào?

### Định luật Conway (Conway's Law)

> Định luật Conway (Conway's Law) do Melvin Conway đề xuất năm 1967: Kiến trúc của một hệ thống được thiết kế sẽ phản ánh cấu trúc giao tiếp của tổ chức tạo ra thiết kế đó.

Định luật Conway cho chúng ta biết rằng: nếu triển khai Microservices thì cơ cấu tổ chức cũng phải điều chỉnh tương ứng theo kiến trúc Microservices. Có như vậy mới có thể thích ứng với sự phát triển của Microservices.

### Kiến trúc Monolith và kiến trúc Microservices

Trước tiên hãy nhìn vào kiến trúc Monolith truyền thống và kiến trúc Microservices như hình dưới đây:

![So sánh Monolith và Microservices](https://github.com/user-attachments/assets/14442924-1f58-43e5-a828-36903b22cd84)
(Nguồn ảnh: https://martinfowler.com/articles/microservices.html)

Nửa bên trái là sơ đồ kiến trúc Monolith: Ứng dụng Monolith đặt toàn bộ chức năng trong một tiến trình duy nhất. Cách mở rộng: nhân bản toàn bộ ứng dụng lên nhiều server.

Nửa bên phải là sơ đồ kiến trúc Microservices: Kiến trúc Microservices tách các chức năng ra và đặt vào nhiều tiến trình khác nhau. Cách mở rộng: phân bổ các dịch vụ khác nhau trên nhiều server và nhân bản theo nhu cầu.

### Cơ cấu tổ chức

**Cơ cấu tổ chức của ứng dụng Monolith:**

![Cơ cấu tổ chức ứng dụng Monolith](https://github.com/user-attachments/assets/1a22c60b-96df-4a92-95e1-e47398688b94)
(Nguồn ảnh: https://martinfowler.com/articles/microservices.html)

Đây là một đội ngũ ứng dụng tổng thể, trong đó mỗi nhóm được phân chia theo chức năng chuyên môn (nửa bên trái hình ảnh), ví dụ: nhóm UI, nhóm middleware, nhóm DBA.

Những người có chuyên môn khác nhau thuộc về các nhóm khác nhau. Khi có dự án, người ta sẽ rút nhân sự từ từng phòng ban chuyên môn để phụ trách dự án đó. Cơ cấu tổ chức kiểu này nảy sinh một vấn đề: khó khăn trong giao tiếp và điều phối xuyên phòng ban chuyên môn. Mô hình tổ chức này không thích hợp với đặc điểm của kiến trúc Microservices.

**Cơ cấu tổ chức của ứng dụng Microservices**

![Cơ cấu tổ chức ứng dụng Microservices](https://github.com/user-attachments/assets/307711ad-5883-4220-9661-6f1674753d58)
(Nguồn ảnh: https://martinfowler.com/articles/microservices.html)

Đặc điểm của kiến trúc Microservices: mỗi Microservice đều độc lập; nhóm có thể phát triển độc lập, kiểm thử độc lập, triển khai độc lập và dịch vụ có tính tự chủ. Nhân sự tương ứng trong nhóm cũng gồm đủ Product, Kỹ thuật, Kiểm thử; các thành viên ngay trong nhóm đã có thể hoàn thành trọn vẹn mọi tính năng của Microservice đó.

Điều này đòi hỏi phải phá bỏ mô hình phân chia tổ chức theo chuyên môn truyền thống, đưa những người có vai trò khác nhau vào chung một nhóm để tạo thành cơ cấu tổ chức sản phẩm liên chức năng (cross-functional). Chỉ có như vậy mới có thể hoàn tất toàn bộ vòng đời kiến trúc, thiết kế, phát triển, kiểm thử, triển khai và vận hành một Microservice trong nội bộ một nhóm, hình thành một vòng khép kín hoàn chỉnh từ nghiệp vụ, phát triển đến bàn giao.

### Sự thay đổi trong tổ chức đội ngũ

Một bức ảnh hơn ngàn lời nói:
![Sự thay đổi trong tổ chức đội ngũ](https://github.com/user-attachments/assets/02e39365-fa91-4a1b-a932-d2cbfb7f00de)
(Nguồn ảnh: https://insights.thoughtworks.cn/management-of-microservices-team/)

Những nhóm chia theo chuyên môn trước đây chuyển thành các nhóm nhỏ liên chức năng, đồng bộ với kiến trúc Microservices.

Quy mô mỗi nhóm bao nhiêu người là hợp lý? Theo quy tắc "Two-Pizza Team" (nhóm ăn vừa hai chiếc pizza) của Amazon là khoảng 6–10 người. Tuy nhiên đây chỉ là con số tham khảo, vì mỗi công ty có quy mô, nghiệp vụ, ngành nghề và nhân sự khác nhau; tìm được cấu trúc nhóm phù hợp với chính mình mới là tốt nhất.

> Lưu ý: Nếu có bất kỳ hình ảnh nào ở trên vi phạm bản quyền, vui lòng liên hệ email trên trang chủ để gỡ bỏ!

## IV. Xây dựng hạ tầng

Xây dựng hạ tầng ở đây chỉ việc thiết lập đường ống bàn giao tự động (automated delivery pipeline) lấy CI/CD làm nền tảng, hướng tới mục tiêu cuối cùng là tự động hóa toàn bộ quy trình R&D từ phát triển, kiểm thử, staging (pre-production), lên production đến vận hành — tức DevOps.

Bởi vì khi Microservices dần được xây dựng, số lượng dịch vụ tăng lên, số lần phát hành dịch vụ chắc chắn cũng tăng theo; việc bàn giao thường xuyên sẽ kéo theo nguy cơ phát sinh sự cố nhiều hơn. Do đó, chúng ta bắt buộc phải xây dựng chuỗi công cụ tự động hóa (automated toolchain) để giúp bàn giao dịch vụ nhanh chóng, chính xác và triển khai tốt dự án Microservices.

## V. Cách xây dựng dự án Microservices đầu tiên

Cách thứ nhất: Có dự án mới, có thể thiết kế kiến trúc Microservices ngay từ con số 0.

Cách thứ hai: Cải tạo các dự án cũ đang có. Cách này cũng có thể chia làm 2 loại:

- Bắt đầu thử nghiệm cải tạo từ một phạm vi nhỏ của dự án.
- Tái cấu trúc hoàn toàn dự án (full rewrite) — thường không khuyến khích cách này. Bởi vì không chỉ dự án cũ vẫn cần bảo trì, mà khi có yêu cầu nghiệp vụ mới thì phải làm sao? Dừng phát triển tính năng trên dự án cũ, hay làm song song cả cũ lẫn mới? Làm song song thì tốn nhân lực, mà không làm thì công nghệ không theo kịp nghiệp vụ. Tất cả những rủi ro này đều cần cân nhắc kỹ.

Cách thứ ba: Bắt đầu từ một dự án nhỏ ở vùng rìa, ít quan trọng.

Những dự án như vậy thường có tiến độ yêu cầu không gấp gáp, quy mô nhỏ, tương đối độc lập và ít phụ thuộc vào hệ thống hiện có nên có thể tái cấu trúc hoàn toàn. Bắt đầu triển khai Microservices từ dự án nhỏ này để xây dựng từng bước sẽ giúp giảm thiểu rủi ro.

Sau khi đã có nhiều kinh nghiệm hơn, ta dần dần cải tạo sang các dự án khác. Đây là giải pháp dung hòa an toàn, tránh kiểu "liệu pháp sốc".

Bạn cũng có thể thảo luận trên tài khoản WeChat Official: [微服务实施的前提条件？有哪些问题需要思考？](https://mp.weixin.qq.com/s/K_SXs5cuQw5m4Zcjh2FSiw)


## VI. Tài liệu tham khảo 
https://martinfowler.com/articles/microservices.html Microservices
https://martinfowler.com/bliki/MicroservicePremium.html
https://insights.thoughtworks.cn/management-of-microservices-team/ 微服务化小团队集群的组织和管理
