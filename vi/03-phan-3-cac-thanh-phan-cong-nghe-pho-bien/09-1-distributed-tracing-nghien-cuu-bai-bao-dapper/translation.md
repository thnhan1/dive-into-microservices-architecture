09: Hệ thống truy vết phân tán (Distributed Tracing) - Tìm hiểu bài báo Dapper


## Một. Bối cảnh ra đời của công nghệ

### 1.1 Bối cảnh

Trước tiên hãy tìm hiểu bối cảnh ra đời của công nghệ truy vết phân tán (Distributed Tracing).



Trong thế giới Internet phát triển mạnh mẽ ngày nay, quy mô của các hệ thống ngày càng lớn, ví dụ như tìm kiếm của Google, phát trực tuyến video của Netflix, mua sắm trên Taobao, v.v.

Đối với những ứng dụng quy mô lớn như vậy, mỗi lần chúng ta nhấp chuột hay tìm kiếm một từ khóa, phía sau có thể có hàng trăm máy chủ với N dịch vụ cùng phối hợp để phục vụ chúng ta.

Giả sử ta dùng Google tìm kiếm từ khóa `distributed` (phân tán) để đọc một số bài viết. Nếu kết quả truy vấn trả về mất tới 5 giây.

Là người dùng, phải chờ lâu như vậy mới thấy kết quả chắc chắn bạn sẽ không hài lòng.

Về phía đơn vị cung cấp dịch vụ, để phục vụ người dùng tốt hơn và làm họ hài lòng, bắt buộc phải rút ngắn thời gian chờ đợi kết quả tìm kiếm, trả về kết quả nhanh nhất có thể.

Chỉ có như vậy người dùng mới cảm thấy hài lòng khi sử dụng.



Tất nhiên, nhiệm vụ tối ưu này lại rơi vào tay đội ngũ kỹ sư sản phẩm và phát triển. - -!

Là kỹ sư phát triển dịch vụ, phải làm thế nào để kết quả tìm kiếm của người dùng trả về thật nhanh?


Lúc này, đội ngũ kỹ thuật bắt đầu suy nghĩ:

Phía sau một lượt tìm kiếm của người dùng có thể có hàng trăm dịch vụ backend cùng phục vụ, điển hình như kiến trúc Microservices phổ biến hiện nay.

Nếu có một dịch vụ backend chạy chậm, nó có thể kéo chậm toàn bộ kết quả tìm kiếm.

Giữa rất nhiều dịch vụ như vậy, làm thế nào để tìm ra dịch vụ nào bị chậm? Làm thế nào để xác định chính xác dịch vụ backend nào đang gây chậm?

Để giải quyết vấn đề này, các nhà nghiên cứu và kỹ sư đã từng bước hình thành nên công nghệ Distributed Tracing (truy vết phân tán), từ ý tưởng đến thực tiễn kỹ thuật — đó là một quá trình dài.

Họ đã đúc kết kết quả nghiên cứu trong bài báo [Dapper](https://research.google/pubs/pub36356/).

Tất nhiên, Dapper cũng kế thừa kết quả nghiên cứu của các công trình đi trước, đặc biệt là [Magpie](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.71.5342&rep=rep1&type=pdf), [X-Trace](https://www.usenix.org/legacy/event/nsdi07/tech/full_papers/fonseca/fonseca_html/index.html) và [Pinpoint](http://roc.cs.berkeley.edu/papers/roc-pinpoint-ipds.pdf).

> Ghi chú: Pinpoint ở đây không phải công cụ pinpoint-apm, mà là một bài báo nghiên cứu.



Ở phần mở đầu bài báo [Dapper](https://research.google/pubs/pub36356/) có đoạn mô tả sau:

> Modern Internet services are often implemented as complex, large-scale distributed systems. These applications are constructed from collections of software modules that may be developed by different teams, perhaps in different programming languages, and could span many thousands of machines across multiple physical facili- ties. Tools that aid in understanding system behavior and reasoning about performance issues are invaluable in such an environment.
>
> from: https://research.google/pubs/pub36356/
>
> Đại ý: Các dịch vụ Internet hiện đại thường được triển khai dưới dạng các hệ thống phân tán phức tạp, quy mô lớn. Những ứng dụng này được xây dựng từ tập hợp các mô-đun phần mềm có thể do nhiều đội ngũ khác nhau phát triển, bằng nhiều ngôn ngữ lập trình khác nhau, và triển khai trên hàng nghìn máy chủ trải khắp nhiều trung tâm dữ liệu vật lý. Do đó, các công cụ giúp hiểu rõ hành vi của hệ thống phức tạp này và phân tích các vấn đề về hiệu năng là vô cùng quý giá trong môi trường như vậy.

### 1.2 Sơ đồ chuỗi gọi (Trace) của một yêu cầu

Một hình vẽ trong bài báo Dapper minh họa các nút (node) trên đường đi mà một yêu cầu có thể đi qua:


![一个请求可能经过的路径节点](https://github.com/user-attachments/assets/94af3f08-308e-4f3a-a560-3f537cd53f08)


(Hình 1: Đường đi bắt nguồn từ `RequestX` do người dùng gửi, đi xuyên qua một hệ thống dịch vụ đơn giản. Các nút được đánh dấu bằng chữ cái đại diện cho các quá trình xử lý khác nhau trong hệ thống phân tán. Nguồn: https://research.google/pubs/pub36356/)

> Hình này gồm 5 máy chủ cung cấp một dịch vụ liên quan: A là frontend, B và C là 2 dịch vụ tầng trung gian (middle-tier), và 2 backend là D và E.
>
> Khi người dùng gửi một yêu cầu, trước tiên nó đi đến frontend A, sau đó gửi 2 yêu cầu RPC đến máy chủ B và C. B phản hồi ngay lập tức, còn C cần tương tác với backend D và E rồi mới trả về cho A, cuối cùng A phản hồi lại yêu cầu ban đầu.

Chuỗi gọi (call chain) trong hình trên đi qua nhiều hệ thống khác nhau, các hệ thống này có thể do nhiều nhóm khác nhau bảo trì và viết bằng các ngôn ngữ lập trình khác nhau. Nếu dịch vụ phát sinh lỗi như ngoại lệ (exception) hoặc quá thời gian chờ (timeout), làm thế nào để định vị chính xác lỗi xảy ra ở bước nào của hệ thống nào?

Ngoài ra, việc giám sát hệ thống phải diễn ra liên tục 7x24 giờ không gián đoạn.


## Hai. Truy vết phân tán trong Dapper

### 2.1 Cách định nghĩa thông tin chuỗi gọi ở Hình 1

Đối với đường đi yêu cầu - phản hồi như Hình 1 ở trên, làm thế nào để định nghĩa và triển khai truy vết phân tán?

> Cách triển khai đơn giản: thu thập định danh truy vết (message identifiers) và sự kiện có dấu thời gian (timestamped events) cho mỗi lần gửi và nhận yêu cầu của máy chủ.

Từ điểm vào (entry point) nơi người dùng gửi `RequestX`, mọi thông tin liên quan đến yêu cầu này đều phải được liên kết với nhau và ghi lại để phân tích mối quan hệ của chuỗi gọi. Có những giải pháp nào tốt cho việc này?



Có 2 giải pháp: giám sát hộp đen (**black-box**) và giám sát dựa trên chú thích (**annotation-based**).

**Giải pháp hộp đen (Black-box):**

> Giả định không có thông tin bổ sung nào ngoài các thông tin đã nêu ở trên, từ đó sử dụng các kỹ thuật hồi quy thống kê (statistical regression) để suy luận mối quan hệ giữa chúng.

**Giải pháp dựa trên chú thích (Annotation-based):**

> Dựa vào ứng dụng hoặc middleware chủ động gắn một ID toàn cục (global ID) rõ ràng để liên kết từng bản ghi với yêu cầu gốc ban đầu.



So sánh 2 giải pháp:

Giải pháp hộp đen nhẹ hơn giải pháp chú thích, nhưng cần lượng dữ liệu lớn hơn nhiều để đạt đủ độ chính xác vì nó dựa vào suy luận thống kê.

Nhược điểm lớn nhất của giải pháp chú thích là cần chèn/cấy code (instrumentation).



Lựa chọn của Google:

Trong môi trường production của Google, tất cả các ứng dụng đều sử dụng cùng một mô hình luồng (threading model), luồng điều khiển (control flow) và hệ thống RPC. Nhờ vậy họ có thể giới hạn việc chèn code trong một số ít thư viện thành phần dùng chung, giúp hệ thống giám sát hoạt động hiệu quả và trong suốt (transparent) đối với lập trình viên.

Kiến trúc truy vết của Dapper được nhúng trực tiếp vào cấu trúc cây của chuỗi gọi RPC. Tất nhiên, cơ chế giám sát chuỗi gọi này cũng có thể truy vết các hành vi khác như yêu cầu HTTP từ bên ngoài, phiên SMTP của Gmail, và các truy vấn đến máy chủ SQL bên ngoài.

### 2.2 Mô hình cấu trúc dữ liệu của Dapper

1. Cấu trúc dạng cây (Tree structure), cây truy vết (Trace tree)

2. Span và Annotation


![Dapper 数据结构模型](https://github.com/user-attachments/assets/96d27829-4449-47eb-990a-1d1e7a904d8a)


(Hình 2: Nguồn bài báo Dapper: https://research.google/pubs/pub36356/)

> 1. Hình 2 là một cấu trúc dạng cây, mỗi nút (node) trong cây là đơn vị cơ bản của toàn bộ kiến trúc và được gọi là **span**. Mỗi span có một ID duy nhất là `span id` và một tên gọi là `span name`.
>
> 2. Quan hệ giữa các nút được biểu diễn theo quan hệ cha - con thông qua `parent id` và `span id`. `parent id` chính là `span id` của tầng ngay trên nó; nếu một span không có `parent id`, nó là nút gốc (`root span`).
>
> 3. Tất cả các span đều có một ID truy vết yêu cầu gọi là `trace id`, dùng để định danh một yêu cầu hoàn chỉnh. `trace id` này là duy nhất trên toàn cục (globally unique).
>
> 4. Cuối cùng, mỗi span còn có danh sách **Annotations** ghi lại các thông tin liên quan khác bên trong span đó, chẳng hạn như dấu thời gian bắt đầu, dấu thời gian kết thúc, thông tin gửi/nhận, v.v. Thông tin của cả client lẫn server đều có thể được ghi lại.


![表示一个单独的 span 结构信息图](https://github.com/user-attachments/assets/f972a98f-7d24-4298-8a7c-db4ae2948f61)


(Hình 3: Sơ đồ biểu diễn cấu trúc thông tin của một span đơn lẻ, nguồn: bài báo Dapper)

```go
// 伪码表示结构
struct span {
    id        // 当前 span 的 id
    parent_id // 父 id，上一层 span id
    name      // 当前 span 的 name
    trace_id  // 标识一次完整请求的 trace_id
    Annotations []annotation // 表示 span 中的其它相关信息
}

struct annotation {
    star_time  // 此次 span 开始时间戳
    end_time   // 此次 span 结束时间戳
    client_send_info  // 客户端发送信息
    client_recv_info  // 客户端接收信息
    server_send_info  // 服务端发送信息
    .. ...
}
```

### 2.3 Cách cấy code truy vết vào chương trình liên quan

Trong Dapper, điều này được gọi là **điểm cấy (instrumentation points)**.

Làm thế nào để đưa code truy vết vào chương trình mà ít phải sửa đổi code nhất, đồng thời vẫn đạt được 3 mục tiêu thiết kế dưới đây?


Dapper đề ra 3 mục tiêu thiết kế:

1. Chi phí hiệu năng thấp (Low overhead)

> Giảm thiểu tối đa ảnh hưởng của hệ thống truy vết lên các dịch vụ trực tuyến. Bởi vì trong các dịch vụ nhạy cảm về hiệu năng, chỉ một chút hao tổn tài nguyên nhỏ cũng có thể ảnh hưởng đến trải nghiệm người dùng.

2. Trong suốt với ứng dụng (Application-level transparency)

> Đối với ứng dụng, nó hoàn toàn không nhận biết được sự tồn tại của hệ thống truy vết.
>
> Nếu một hệ thống truy vết yêu cầu lập trình viên ứng dụng phải chủ động phối hợp chèn code truy vết, điều đó không chỉ làm phát sinh rất nhiều thay đổi code bổ sung mà quan trọng nhất là có thể gây ra bug cho hệ thống đang chạy ổn định.

3. Khả năng mở rộng (Scalability)

> Khi Google mở rộng quy mô cụm máy chủ theo đà tăng trưởng nghiệp vụ trong nhiều năm tới, hệ thống truy vết cũng phải đáp ứng được quy mô đó.


Trong 3 điểm trên, điểm quan trọng nhất là hệ thống truy vết phải **trong suốt với ứng dụng**.

Vậy làm thế nào để đạt được sự trong suốt với ứng dụng?

> Dapper có thể truy vết chuỗi gọi ứng dụng với chi phí gần như không xâm lấn (zero intrusion), nhờ vào việc hạ tầng dịch vụ của Google phụ thuộc vào một số ít thư viện thành phần dùng chung — chỉ cần cải tạo một vài thư viện này là đủ. Ví dụ: gần như mọi giao tiếp liên tiến trình (IPC) tại Google đều xây dựng trên framework RPC phát triển bằng C++ và Java, nên chỉ cần chỉnh sửa framework RPC này thì hệ thống truy vết sẽ tự động hoạt động trên mọi ứng dụng phụ thuộc vào nó.

Tất nhiên, Dapper cũng cho phép lập trình viên ứng dụng bổ sung thông tin phụ vào hệ thống truy vết để giám sát hành vi hệ thống ở cấp độ cao hơn hoặc hỗ trợ gỡ lỗi (debug). Người dùng có thể định nghĩa các Annotation có dấu thời gian thông qua một API đơn giản.

### 2.4 Tỷ lệ lấy mẫu (Sampling) và thu thập thông tin truy vết

Chi phí hiệu năng thấp là mục tiêu thiết kế của Dapper, vì vậy quá trình thu thập thông tin chuỗi gọi phải gây ra hao tổn nhỏ nhất có thể đối với các thành phần cơ bản. Đồng thời, khi lưu lượng yêu cầu lớn, hệ thống chỉ ghi lại một phần nhỏ trong số đó.


![dapper 收集管道总览 采样信息表示](https://github.com/user-attachments/assets/bf579217-e8e2-4620-890b-b0379102e290)


(Hình 4: Tổng quan pipeline thu thập dữ liệu của Dapper, nguồn: bài báo [Dapper](https://research.google/pubs/pub36356/))

Quá trình ghi và thu thập thông tin của hệ thống truy vết Dapper được chia thành 3 giai đoạn (như Hình 4 ở trên):

> 1. Dữ liệu span được ghi (1) vào file log cục bộ (local log file).
> 2. Sau đó, tiến trình daemon và thành phần thu thập (collector) của Dapper đọc và xử lý (2) dữ liệu truy vết từ môi trường production.
> 3. Cuối cùng, dữ liệu được lưu trữ (3) vào kho lưu trữ Bigtable.

Quan sát Hình 4 ở trên: thông tin của một lượt trace được lưu thành một hàng (row) trong Bigtable, và mỗi cột (column) tương ứng với một span.

## Tài liệu tham khảo

- Bài báo Dapper: https://research.google/pubs/pub36356/,

  Tác giả: Benjamin H. Sigelman, Luiz Andr´e Barroso, Mike Burrows, Pat Stephenson, Manoj Plakal, Donald Beaver, Saul Jaspan, Chandan Shanbhag

  - https://bigbully.github.io/Dapper-translation/ bản dịch tiếng Trung của bigbully

- Bài báo X-Trace: https://www.usenix.org/legacy/event/nsdi07/tech/full_papers/fonseca/fonseca_html/index.html,

  Tác giả: Rodrigo Fonseca, George Porter, Randy H. Katz, Scott Shenker, Ion Stoica

- Bài báo Magpie: https://www.usenix.org/legacy/publications/library/proceedings/hotos03/tech/full_papers/barham/barham_html/paper.html, tác giả: Paul Barham, Rebecca Isaacs, Richard Mortier, và Dushyanth Narayanan
  Microsoft Research Ltd., Cambridge, UK.

- Bài báo Pinpoint: http://roc.cs.berkeley.edu/papers/roc-pinpoint-ipds.pdf,

  Tác giả: Mike Y. Chen, Emre Kıcıman*, Eugene Fratkin*, Armando Fox*, Eric Brewer

  (Computer Science Division, University of California, Berkeley)

  (*Computer Science Department, Stanford University)
