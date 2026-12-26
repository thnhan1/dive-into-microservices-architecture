Hành trình tiến hóa từ kiến trúc Monolith đến kiến trúc Microservices

## 1. Kiến trúc Monolith

### 1.1 Khi nào nên dùng kiến trúc Monolith

Ở giai đoạn đầu khởi nghiệp hoặc khi mới bắt đầu dự án, tổng thể tính năng còn ít, số lượng lập trình viên cũng ít, và dự án cần được hoàn thành trong thời gian ngắn nhất để dùng mô hình MVP kiểm chứng nhanh tính khả thi trên thị trường. Lúc này, ta có thể sử dụng kiến trúc Monolith để phát triển nhanh chóng.

### 1.2 Ví dụ thiết kế kiến trúc Monolith - Ứng dụng thương mại điện tử

#### Phân tích tính năng:

Lấy Taobao làm ví dụ, một trang thương mại điện tử hiện đại có rất nhiều tính năng phức tạp. Cụ thể có bao nhiêu tính năng? Bạn có thể xem hai mục [Hệ thống quản trị thương mại điện tử](https://www.cnblogs.com/jiujuan/p/14452748.html#1574269892) và [Cấu trúc sản phẩm nền tảng thương mại điện tử](https://www.cnblogs.com/jiujuan/p/14452748.html#1574269892) trong bài viết trước của tôi [Ghi chép đọc sách "Toàn tập thiết kế sản phẩm thương mại điện tử"](https://www.cnblogs.com/jiujuan/p/14452748.html#1574269892)(https://www.cnblogs.com/jiujuan/p/14452748.html#1574269892).

Nếu lấy Taobao làm ví dụ, tất nhiên là Taobao thời kỳ đầu tiên - -!, nó có 3 tính năng đơn giản nhất: hiển thị sản phẩm, người dùng đặt hàng và trung tâm đơn hàng. Ba tính năng này tạo thành quy trình nghiệp vụ thương mại điện tử đơn giản nhất.

Cần có trang sản phẩm hiển thị cho người dùng xem và chức năng thao tác mua hàng. Vậy khi cần quản lý người dùng và đơn hàng thì làm thế nào?

Ta cần một trang quản trị (admin backend) để quản lý người dùng và đơn hàng. Sau khi phân tích đơn giản như vậy, ta đã nắm được các tính năng của ứng dụng thương mại điện tử.

#### Sơ đồ kiến trúc tính năng ứng dụng:

![image-20230124022153045](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138264-1922362190.png)

#### Thiết kế kiến trúc chương trình:

Lúc này, ứng dụng Monolith do chúng ta phát triển được triển khai trên máy chủ ứng dụng (application server). Kiến trúc chương trình có thể áp dụng mô hình MVC.

> Tất nhiên cũng có trường hợp không dùng bất kỳ kiến trúc nào mà cứ viết code thẳng tay, mọi đoạn code đều trộn lẫn vào nhau. Đây chính là cái gọi là Monolith "quả cầu bùn lớn" (Big Ball of Mud), một cách phát triển rất tệ.

Framework MVC phổ biến nhất trong Java là SpringMVC.

1. Phân chia module

Ví dụ, dựa trên sơ đồ kiến trúc tính năng thương mại điện tử ở trên, trong chương trình có thể chia các tính năng thành những module tương ứng như: module người dùng, module đơn hàng, module sản phẩm.

Lúc này trong chương trình, cả tính năng phía người dùng (frontend) lẫn trang quản trị (backend) đều có các module này.

![image-20230124110006299](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138206-1754121769.png)

​                                  (Các module của ứng dụng)

Lúc này các module ứng dụng đều nằm chung trong một dự án Monolith lớn; tính năng phía người dùng và trang quản trị dùng chung một bộ mã nguồn.

2. Tính năng bên trong module

Ví dụ module sản phẩm phía người dùng sẽ có các tính năng trang như danh sách sản phẩm, trang chi tiết sản phẩm, v.v.

3. Phát triển chương trình

Khi viết code, có thể áp dụng mô hình thiết kế chương trình MVC để phát triển mã nguồn.

#### Sơ đồ kiến trúc triển khai chương trình:

![image-20230124122806802](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138232-951146321.png)

Mã nguồn chương trình được triển khai lên máy chủ ứng dụng, toàn bộ dữ liệu người dùng được lưu vào cơ sở dữ liệu MySQL.

Cả chương trình và MySQL đều được triển khai trên cùng một máy chủ.

## 2. Sự tiến hóa của chương trình kiến trúc Monolith

### 2.1 Điểm nghẽn hiệu năng MySQL - Cache

Khi dự án đi vào hoạt động, công ty đẩy mạnh quảng bá và vận hành, lượng người dùng ngày càng tăng.

Một ngày nọ, người dùng phàn nàn rằng trang chi tiết sản phẩm tải rất chậm. Sau một hồi kiểm tra kỹ lưỡng, bạn phát hiện trang chi tiết hiển thị chậm là do điểm nghẽn hiệu năng nằm ở cơ sở dữ liệu MySQL.

Vào giờ cao điểm truy cập, MySQL không chịu nổi lượng truy cập lớn như vậy. Giải pháp bạn nghĩ ra lúc này là dùng bộ nhớ đệm (cache) để lưu tạm một phần dữ liệu, không cần lần nào cũng phải truy vấn từ MySQL.

Ta có thể dùng Redis để cache một phần dữ liệu thông tin sản phẩm. Thế là bổ sung thêm Redis cache, sơ đồ kiến trúc như sau:

![image-20230124122020910](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138194-1969961667.png)

### 2.2 Tách đọc/ghi MySQL (Read/Write Splitting)

Lúc này, bạn cũng có thể nghĩ đến một cách khác: tách đọc và ghi dữ liệu để giảm áp lực truy cập lên MySQL.

![image-20230124122113934](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138221-235316130.png)

Sau khi cải tiến bằng 2 biện pháp trên, tốc độ truy cập trang chi tiết sản phẩm bắt đầu nhanh trở lại và hoạt động bình thường.

Nhưng những ngày tháng êm đềm đó chỉ kéo dài được vài tháng, lại có người dùng phản hồi rằng trang web tải chậm.

Bạn lại vất vả phân tích và phát hiện ra rằng tải của máy chủ đơn lẻ quá cao, hiệu năng của một máy chủ đã chạm ngưỡng giới hạn, không thể gánh nổi lượng truy cập lớn như vậy.

Thế là bạn nghĩ đến việc tách phần lưu trữ dữ liệu và ứng dụng ra triển khai trên 2 máy chủ riêng biệt để giảm tải cho máy chủ.

### 2.3 Tách máy chủ lưu trữ dữ liệu và máy chủ ứng dụng

Bạn đề xuất mua thêm một máy chủ mới, rồi triển khai cả MySQL và Redis lên máy chủ mới này, giúp giảm tải cho máy chủ ban đầu.

![image-20230124122240609](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138243-938554941.png)

Sau khi triển khai kiến trúc mới thành công, tốc độ truy cập trang của người dùng lại trở về bình thường.

Nhưng khi nghiệp vụ phát triển ngày càng tốt, lượng người dùng mới tăng nhanh, tải trên máy chủ ứng dụng lại tiếp tục ở mức cao.

Lúc này cần bổ sung thêm máy chủ ứng dụng mới — đây là cách đơn giản nhất. Nhiều máy chủ ứng dụng tạo thành một cụm (cluster). Vậy làm sao để truy cập vào các máy chủ ứng dụng này sao cho tải của mỗi máy chủ được cân bằng, hoặc máy có cấu hình tốt hơn nhận nhiều truy cập hơn? Lúc này cần dùng đến cân bằng tải (load balancing).

### 2.4 Cụm (Cluster) - Phân tán (Distributed)

#### Cụm - Cân bằng tải (nhiều máy chủ ứng dụng)

Triển khai nhiều máy chủ ứng dụng tạo thành một cụm máy chủ ứng dụng; người dùng phía trước truy cập dịch vụ thông qua bộ cân bằng tải (load balancer).

![image-20230124124859989](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138745-541706211.png)

Các phần mềm cân bằng tải phổ biến gồm Nginx, LVS, KeepAlived, v.v.

Ngoài ra còn có cân bằng tải phần cứng như F5.

Sau khi triển khai, tốc độ truy cập trang lại trở về bình thường.

Vài tháng sau, máy chủ dữ liệu cũng xuất hiện tình trạng quá tải. Lúc này có thể tách Redis cache và MySQL ra triển khai trên các máy chủ khác nhau.

Khi lượng dữ liệu tăng lên, triển khai Redis dưới dạng cache phân tán (distributed cache).

#### Tách cơ sở dữ liệu và cache phân tán Redis

![image-20230124130955865](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138692-209459449.png)

Triển khai MySQL và Redis cache trên các máy chủ khác nhau.

Khi dữ liệu cache tăng lên, Redis cũng được triển khai theo mô hình master-slave (chủ-tớ), rồi tiến lên mô hình Redis Cluster, tức là cache phân tán của Redis.

Lúc này tải trên máy chủ lưu trữ dữ liệu được giải tỏa và việc truy cập trở lại bình thường.

Do nghiệp vụ phát triển quá nhanh, người dùng ngày càng đông, cơ sở dữ liệu lại gặp điểm nghẽn hiệu năng. Lúc này có thể thực hiện phân tách cơ sở dữ liệu và bảng (sharding).

#### Phân tách cơ sở dữ liệu và bảng (Sharding)

Để tiếp tục giảm bớt điểm nghẽn do dữ liệu quá lớn và lượng truy cập quá cao gây ra cho cơ sở dữ liệu, có thể tiến hành phân tách cơ sở dữ liệu và bảng nhằm giảm áp lực truy cập lên database.

#### Tách riêng tìm kiếm

Tách phần tìm kiếm ra độc lập, sử dụng Elasticsearch để xử lý tìm kiếm toàn cục.

#### Lưu trữ tệp phân tán

Sử dụng HDFS để lưu trữ tệp phân tán.
Lưu trữ đối tượng (object storage), lưu trữ khối (block storage), lưu trữ tệp (file storage) với Ceph.

## 3. Sự phát triển và tiến hóa của ứng dụng

### 3.1 Thay đổi tính năng ứng dụng - Sự phát triển của phần cứng

Các sơ đồ kiến trúc vẽ ở trên đều là phần kỹ thuật phía backend — sự tiến hóa của kiến trúc phía máy chủ từ Monolith đến Cluster rồi đến phân tán.

Còn ứng dụng phía trước cho người dùng sử dụng thì sao? Nó cũng không ngừng thay đổi.

Ví dụ trong cuốn *Mười năm kỹ thuật Taobao* (*《淘宝技术这十年》*), sự phát triển của Taobao bắt đầu từ một trang web PC rất đơn giản; sau đó khi điện thoại di động phổ biến và Internet di động phát triển, ứng dụng di động ra đời và Taobao APP cũng xuất hiện. Khi WeChat trở thành ứng dụng quốc dân ngày càng lớn mạnh, mini-program cũng trở thành hình thái ứng dụng Internet thứ ba. Tất nhiên còn có các thiết bị đầu cuối khác như máy tính bảng iPad, máy bán hàng tự động, v.v.

Trên đây là sự xuất hiện của các thiết bị phần cứng khác nhau dẫn đến các hình thái ứng dụng khác nhau.

![image-20230124185223955](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138711-21976372.png)

​           (Sơ đồ kiến trúc sau khi xuất hiện người dùng đa nền tảng)

Còn các tính năng của Taobao thì sao? Tất nhiên là tăng lên rất nhiều.

Thậm chí còn ươm mầm ra nhiều ứng dụng nghiệp vụ khác nhau như Tmall, 1688, Alipay, Juhuasuan, Taobao Wangwang, v.v.

Thử mở Taobao APP xem lại, các tính năng bên trong nhiều đến hoa cả mắt.

Hiện nay hệ thống thương mại điện tử gồm những hệ thống con nào và trong đó có những tính năng gì, bạn có thể xem [bài viết này](https://www.cnblogs.com/jiujuan/p/14452748.html) mà tôi đã đăng trước đó.

### 3.2 Kiến trúc Monolith cho ứng dụng đa đầu cuối

Sự xuất hiện của nhiều loại thiết bị đầu cuối tất nhiên không diễn ra cùng một lúc mà có cả một quá trình phát triển. Tính đến thời điểm viết bài này, đã có PC, ứng dụng di động (APP), mini-program, máy tính bảng và nhiều thiết bị khác, trong đó phổ biến nhất vẫn là 3 loại đầu tiên.

Ở giai đoạn đầu khi phát triển, để ứng dụng thích ứng với nhiều thiết bị đầu cuối, cách đơn giản nhất là sao chép mã nguồn của phía PC sang mã nguồn của các thiết bị khác. Theo mô hình các module nghiệp vụ thương mại điện tử đơn giản nhất ở mục 1.2, kiến trúc tính năng ứng dụng đa đầu cuối sẽ như sau:

![image-20230124193811484](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138647-122201280.png)

​                              (Sơ đồ kiến trúc module tính năng backend)

Ba ứng dụng trên vẫn sử dụng chung một cơ sở dữ liệu MySQL, tức là dữ liệu đơn hàng, dữ liệu người dùng, v.v. đều được lưu trữ trong cùng một database.

Có thể bạn sẽ hỏi: làm sao để phân biệt đơn hàng đến từ thiết bị đầu cuối nào?

Có thể thêm một cờ định danh loại (type flag) cho dữ liệu đơn hàng để phân biệt đơn hàng xuất phát từ thiết bị nào.

Vậy còn trang quản trị (admin backend) thì sao?

Các ứng dụng đa đầu cuối có thể dùng chung một trang quản trị.

> Các module tính năng backend cho đa đầu cuối đều đã dựng xong, nhưng kiến trúc module như vậy có những nhược điểm gì?
>
> 1. Trùng lặp mã nguồn.
> 2. Thêm/sửa tính năng phức tạp: ví dụ muốn sửa một tính năng trong module đơn hàng thì phải sửa mã nguồn backend của cả 3 đầu cuối.
> 3. Bảo trì mã nguồn phức tạp: mỗi lần bảo trì đều phải đụng đến code của cả 3 backend.
>
> Vậy có cách nào cải thiện tình trạng trên không?
>
> Có thể gộp mã nguồn của 3 module backend trùng lặp thành một, cung cấp dịch vụ thống nhất cho frontend được không? Tất nhiên là được. Làm như thế nào?
>
> 1. Tách biệt Frontend và Backend — tách mã nguồn giao diện hiển thị frontend khỏi các module nghiệp vụ backend.
> 2. Trừu tượng hóa module dùng chung — trừu tượng hóa các module backend dùng chung thành một module duy nhất, cung cấp dịch vụ thống nhất cho frontend.

### 3.3 Tách biệt Frontend/Backend, trừu tượng hóa module dùng chung

Việc tách biệt frontend và backend thực ra cũng có thể áp dụng ngay trong kiến trúc Monolith ở mục 1.1.

Với nhiều thiết bị đầu cuối cũng hoàn toàn có thể tách biệt frontend và backend; nhờ vậy không cần phát triển nhiều giao diện lặp lại cho từng thiết bị mà chỉ cần xử lý thích ứng (adaptation) ở phía mã nguồn. Hiện nay phía frontend có rất nhiều công nghệ hỗ trợ thích ứng đa nền tảng.

Các module có cùng chức năng ở phía backend được trừu tượng hóa thành một module dùng chung để cung cấp dịch vụ ra bên ngoài.

Tôi nghĩ ra có 3 cách để cung cấp dịch vụ tính năng theo hướng này:

#### Cách 1: Cấu trúc Monolith - Cung cấp interface bằng hàm

Backend vẫn nằm trong cùng một dự án Monolith, nhưng các chức năng dùng chung được trừu tượng hóa thành hàm hoặc interface đối tượng để cung cấp dịch vụ.

Các module backend khác import module này rồi gọi hàm hoặc đối tượng để hoàn thành tính năng.

Sơ đồ cấu trúc ứng dụng như sau:

![image-20230124225610407](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138627-1080305814.png)

#### Cách 2: Dùng Maven để import như một package từ xa

Trong Java, có thể dùng Maven để import một package từ xa vào sử dụng. Chúng ta có thể dùng cách này để tích hợp các package tính năng dùng chung.

Trong Go, dùng cơ chế module để import package từ xa.

#### Cách 3: Gọi thông qua RPC

Cách này biến chức năng của module dùng chung trong ứng dụng thành một dịch vụ độc lập, cung cấp dịch vụ ra bên ngoài. Chữ "bên ngoài" ở đây nghĩa là các nghiệp vụ nội bộ công ty có thể gọi dịch vụ này, còn các ứng dụng bên ngoài công ty thì không được gọi.

Ở đây cũng có 2 cách:

Cách thứ nhất: chỉ tách riêng module dùng chung thành dịch vụ độc lập, cơ sở dữ liệu vẫn dùng chung.

Cách thứ hai: tách cơ sở dữ liệu đi cùng với module dùng chung, cung cấp dịch vụ độc lập ra bên ngoài.

Chúng ta sẽ bàn về cách thứ hai: đã tồn tại như một dịch vụ độc lập thì nó phải tự thích ứng và tự bảo trì, lúc này cơ sở dữ liệu trở thành database độc lập, tách riêng đi cùng module dịch vụ của nó.

Lúc này không chỉ module ứng dụng được tách biệt mà máy chủ ứng dụng cũng được tách riêng.

Đến đây thì hệ thống đã có "hương vị" của Microservices rồi.

![image-20230124233108779](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138651-689472753.png)

## 4. Tiến hóa của kiến trúc Microservices

### 4.1 Tiến hóa kiến trúc ở góc nhìn vĩ mô: Monolith -> SOA -> Microservices

Quá trình tiến hóa kiến trúc vĩ mô được thể hiện như hình dưới: Monolith -> SOA -> Microservices -> Serverless.

![image](https://img2024.cnblogs.com/blog/650581/202405/650581-20240524225538628-3988166.png)
(Nguồn: blog.bytebytego.com)

Có người cho rằng sơ đồ tiến hóa kiến trúc ở trên còn thiếu một phần, đó là bước phân chia nghiệp vụ theo chiều dọc theo chức năng — tức là tách ứng dụng Monolith lớn thành nhiều ứng dụng nhỏ hơn. Vì vậy ta có sơ đồ tiến hóa kiến trúc dưới đây:

![image](https://img2024.cnblogs.com/blog/650581/202506/650581-20250611014549593-831657714.png)

> Hiện nay kiến trúc SOA đã rất ít được sử dụng. Sau khi ứng dụng được tách ra, nếu số lượng dịch vụ ngày càng nhiều thì dần dần sẽ tiến hóa sang kiến trúc Microservices.

Để hiểu thêm về Microservices, bạn có thể xem các bài viết trước đó của tôi trong chuỗi bài về Microservices, chẳng hạn:

- [Học tập và suy ngẫm về kiến trúc Microservices (03): Giải thích bằng sơ đồ kiến trúc tổng thể Microservices](https://www.cnblogs.com/jiujuan/p/13295147.html)
- [Học tập và suy ngẫm về kiến trúc Microservices (04): Hệ sinh thái công nghệ Microservices](https://www.cnblogs.com/jiujuan/p/13301055.html)

Kiến trúc kỹ thuật của Microservices thực chất là một hệ thống hoàn chỉnh được tạo nên bởi rất nhiều công nghệ.

### 4.2 Hệ sinh thái công nghệ Microservices dựa trên SpringCloud và Golang

Dưới đây tập trung nói về SpringCloud.

Ban đầu, công ty Netflix đã mã nguồn mở hệ sinh thái công nghệ Microservices dựa trên SpringCloud. Tuy nhiên sau này Netflix đã ngừng bảo trì các framework Microservices mã nguồn mở đó của họ.

Tuy nhiên, công ty đứng sau Spring Framework và Alibaba đều đã mã nguồn mở hệ sinh thái Microservices dựa trên SpringCloud của riêng mình; phiên bản của Alibaba có tên là Spring Cloud Alibaba.

Alibaba cũng mã nguồn mở một framework Microservices khác là Dubbo.

Các framework này đều cung cấp một số chức năng chính: đăng ký và khám phá dịch vụ (service discovery & registration), giới hạn lưu lượng và ngắt mạch (rate limiting & circuit breaking), truy vết phân tán (distributed tracing), giao tiếp RPC, API Gateway, v.v.

Hệ sinh thái Microservices của SpringCloud có những nhược điểm gì?

1. Tính xâm lấn mã nguồn cao — tầng nghiệp vụ phải chèn thêm code của tầng quản trị (governance), khiến nghiệp vụ và quản trị bị trộn lẫn với nhau.
2. Nhiều thành phần — nhiều thành phần đồng nghĩa với chi phí học tập cao.
3. Chức năng quản trị chưa đầy đủ — ví dụ như chuyển đổi giao thức, định tuyến request động, triển khai canary (gray release), v.v.
4. Không thể đạt được tính độc lập ngôn ngữ — chỉ có thể triển khai bằng một hoặc một vài ngôn ngữ nhất định, không thể tách biệt khỏi ngôn ngữ lập trình.

Để giải quyết những vấn đề trên, kiến trúc Service Mesh đã xuất hiện. Nó đóng vai trò là một tầng hạ tầng (infrastructure layer), thực sự tách biệt khỏi nghiệp vụ, không phụ thuộc ngôn ngữ lập trình, giải quyết các vấn đề liên quan đến mạng giữa các dịch vụ Microservice trong kiến trúc phức tạp.

Thực chất là tách các chức năng liên quan đến mạng ra khỏi hệ thống nghiệp vụ để giải phóng sự phụ thuộc.

![image](https://img2023.cnblogs.com/blog/650581/202306/650581-20230602113009682-1481687931.png)

### 4.3 Service Mesh

Service Mesh giải quyết các vấn đề về mạng giữa các ứng dụng Microservice trong kiến trúc hệ thống phức tạp. Hình thái triển khai của nó thường là các proxy mạng gọn nhẹ, đi kèm với ứng dụng theo mô hình Sidecar.

#### Service Mesh thế hệ thứ nhất

![image-20230125001047147](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138685-2139822263.png)

​          (from: https://philcalcado.com/2017/08/03/pattern_service_mesh.html , Phil Calçado)

Hãy xem một sơ đồ tổng thể:

​          ![image-20230125001700722](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138613-1576292024.png)

​          (from: https://philcalcado.com/2017/08/03/pattern_service_mesh.html , Phil Calçado)

Màu xanh lá: dịch vụ ứng dụng

Màu xanh dương: Sidecar

#### Service Mesh thế hệ thứ hai: Istio

Service Mesh thế hệ thứ nhất bao gồm các proxy dịch vụ chạy độc lập trên từng máy. Để cung cấp một điểm điều khiển thống nhất, nó đã tiến hóa ra một bảng điều khiển thống nhất gọi là Control Plane.

Control Plane và Data Plane (tức các Sidecar proxy) tương tác với nhau để thực hiện các tác vụ như phân phát chính sách, thu thập dữ liệu, v.v. Đây chính là Service Mesh thế hệ thứ hai với đại diện tiêu biểu là Istio.

![image-20230125002338290](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004138696-2108022632.png)

​             (from: https://philcalcado.com/2017/08/03/pattern_service_mesh.html , Phil Calçado)

![image-20230125002415442](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004140155-1034342437.png)

​                  (from: https://philcalcado.com/2017/08/03/pattern_service_mesh.html , Phil Calçado)

Kiến trúc Istio: về mặt logic, service mesh của Istio được chia thành Data Plane và Control Plane:

![image](https://img2024.cnblogs.com/blog/650581/202406/650581-20240601185403645-731111602.png)
(from: https://istio.io/)

Sự khác biệt giữa SpringCloud và Service Mesh:

![image-20230125002930584](https://img2023.cnblogs.com/blog/650581/202301/650581-20230125004450863-360256445.png)

​    (from: https://medium.com/codex/a-spring-cloud-compatible-service-mesh-6ce58c571012)

### 4.4 Kubernetes (k8s)

Một hình ảnh giải thích ngàn lời:

![image-20230529194906925](https://img2023.cnblogs.com/blog/650581/202305/650581-20230531210315282-60602313.png)

   (Nguồn: [redhat blog: spring-cloud-for-microservices-compared-to-kubernetes](https://developers.redhat.com/blog/2016/12/09/spring-cloud-for-microservices-compared-to-kubernetes), Bilgin Ibryam)

----

Ngày cập nhật lần 1: 2023.05.31
Ngày cập nhật lần 2: 2024.05.25 (Bổ sung sơ đồ tiến hóa từ kiến trúc Monolith sang Microservices)

----

> Mọi người có thể tiếp tục thảo luận trên tài khoản WeChat chính thức của tôi: [九卷技术录-从单体架构到微服务架构的演进历程](https://mp.weixin.qq.com/s/ec_uqKjzWeUJhJABEUPdUg)

---

## 5. Tài liệu tham khảo

- https://philcalcado.com/2017/08/03/pattern_service_mesh.html Pattern: Service Mesh, giới thiệu chi tiết sự tiến hóa từ Microservices đến Service Mesh
- https://medium.com/codex/a-spring-cloud-compatible-service-mesh-6ce58c571012
- https://www.cnblogs.com/jiujuan/p/14452748.html Ghi chép đọc sách *Toàn tập thiết kế sản phẩm thương mại điện tử*
- https://www.cnblogs.com/jiujuan/p/13301055.html Học tập và suy ngẫm về kiến trúc Microservices (04): Hệ sinh thái công nghệ Microservices
- https://developers.redhat.com/blog/2016/12/09/spring-cloud-for-microservices-compared-to-kubernetes Spring Cloud for Microservices Compared to Kubernetes (redhat blog, Bilgin Ibryam)
- https://istio.io/
