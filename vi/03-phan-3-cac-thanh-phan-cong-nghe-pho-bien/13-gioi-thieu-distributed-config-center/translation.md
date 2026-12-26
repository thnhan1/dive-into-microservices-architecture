
## Một. Sự ra đời của trung tâm cấu hình (Config Center)

Khi lập trình xây dựng dự án ứng dụng, thường sẽ luôn có các file cấu hình (configuration file). Ví dụ viết dự án bằng Java sẽ có file cấu hình `.properties` để ghi các thông tin như cấu hình kết nối cơ sở dữ liệu.

Điều này cũng thể hiện một nguyên tắc thiết kế phần mềm: **Tách biệt mối quan tâm (Separation of Concerns)** — tách code và thông tin cấu hình ra riêng biệt.

![image-20230528174718494](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439475-1677386610.png)

​                                    (File cấu hình trong ứng dụng nguyên khối)

Trong các ứng dụng nguyên khối (Monolithic), file cấu hình này thường là file văn bản tĩnh (static text file). Khi dự án còn nhỏ, thông tin cấu hình ít và hiếm thay đổi thì dùng file cấu hình tĩnh là đủ: sửa cấu hình xong chỉ cần khởi động lại ứng dụng.

Khi dự án lớn dần, nghiệp vụ, người dùng và tính năng tăng lên, ứng dụng nguyên khối lớn ban đầu sẽ dần được tách thành nhiều ứng dụng độc lập và tiến hóa dần sang kiến trúc Microservices.

![image-20230528182956226](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439622-1427553510.png)

​                (Ứng dụng nguyên khối lớn được tách thành các ứng dụng độc lập)

Như vậy, khi dự án nguyên khối được tách thành từng ứng dụng độc lập, các file cấu hình cũng đi theo từng dự án: mỗi dự án có file cấu hình riêng, khiến cấu hình bị phân tán khắp nơi.

Giả sử nghiệp vụ cần thêm một tính năng mới đòi hỏi phối hợp nhiều dự án và sửa cấu hình ở từng nơi — lúc đó phải lần lượt mở từng dự án để sửa file rồi khởi động lại từng ứng dụng để cấu hình có hiệu lực.

Làm vậy vẫn chạy được, nhưng có cách nào cải tiến tốt hơn không? Giúp việc thay đổi cấu hình hiệu quả hơn thay vì sửa thủ công từng file một vốn rất tốn công?

Xét từ góc độ kiến trúc hệ thống, làm thế nào để xây dựng một hệ thống linh hoạt, dễ mở rộng và thích ứng nhanh với sự thay đổi cấu hình?

Có thể tách riêng một hệ thống chuyên lưu trữ cấu hình không? Tập trung toàn bộ thông tin cấu hình ở một nơi, khi cần sửa chỉ sửa tại một chỗ rồi phân phối động (dynamic distribution) xuống các ứng dụng tương ứng? Hoàn toàn được — đó chính là **Trung tâm cấu hình (Config Center)**.

![image-20230528193642156](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439514-498683893.png)

Khi các dự án tiếp tục tiến hóa lên kiến trúc Microservices với càng nhiều dịch vụ nhỏ hơn, lượng cấu hình cũng tăng theo; trung tâm cấu hình cũng cần thêm nhiều tính năng nâng cao để đáp ứng và phát triển thành **Trung tâm quản lý cấu hình phân tán (Distributed Config Center)**.

## Hai. Vấn đề của file cấu hình tĩnh

Ở ứng dụng nguyên khối quy mô nhỏ, dùng file cấu hình văn bản tĩnh không gây vấn đề lớn. Nhưng khi nghiệp vụ phát triển và tách thành nhiều ứng dụng, các vấn đề sau sẽ nảy sinh:

- File cấu hình bị phân tán, chỉnh sửa phiền phức
- Cấu hình không có hiệu lực kịp thời, sửa xong phải khởi động lại ứng dụng
- Cấu hình đa môi trường: khó phân biệt và quản lý nhiều môi trường như dev, test, staging/pre-release, production
- Quá nhiều loại cấu hình khó quản lý, ví dụ cấu hình rate limiting phân tán, cấu hình giám sát, v.v.
- Không thể rollback (khôi phục lại) cấu hình nếu không có cơ chế quản lý phiên bản

Cùng nhiều vấn đề khác.

## Ba. Chức năng của Config Center

Phần trên là những vấn đề ban đầu của file cấu hình tĩnh. Về sau, khi ứng dụng chia nhỏ và nghiệp vụ phình to, yêu cầu đối với trung tâm cấu hình ngày càng cao:

- Quản lý phiên bản (Version Control): mỗi lần phát hành cấu hình có đánh số phiên bản để hỗ trợ rollback và truy vết lịch sử
- Rollback thông tin cấu hình
- Hỗ trợ phát hành từng phần / canary (Grayscale Release)
- Quản lý tập trung thống nhất cấu hình cho nhiều môi trường (dev, test, production, v.v.)
- Hiệu lực thời gian thực (real-time): sửa xong đẩy ngay xuống ứng dụng tương ứng để hot-reload không cần restart
- Theo dõi dấu vết đẩy cấu hình (push trail/trace)
- Hỗ trợ cụm (Cluster): mở rộng được, chịu lỗi/thảm họa (disaster recovery), sẵn sàng cao (HA)
- Theo dõi trạng thái cập nhật cấu hình ở phía client
- Phân quyền (Permission Management) và kiểm toán (Audit) lịch sử thay đổi cấu hình
- Giao diện quản trị Web UI

Và nhiều tính năng khác.

Những chức năng này của Config Center không chỉ giải quyết triệt để vấn đề của file cấu hình tĩnh mà còn bổ sung thêm rất nhiều năng lực quản trị quan trọng.

## Bốn. Các Config Center mã nguồn mở

Có rất nhiều phần mềm mã nguồn mở có thể sử dụng làm Config Center, ví dụ:

- [Apollo](https://github.com/apolloconfig/apollo/)
- [Nacos](https://github.com/alibaba/nacos)
- [etcd](https://github.com/etcd-io/etcd)
- [Consul](https://github.com/hashicorp/consul)
- [k8s ConfigMap](https://kubernetes.io/zh-cn/docs/tasks/configure-pod-container/configure-pod-configmap/)

Tất nhiên còn nhiều lựa chọn khác như Spring Cloud Config, Disconf, ZooKeeper, v.v.

Dưới đây giới thiệu chi tiết về trung tâm cấu hình phân tán [Apollo](https://github.com/apolloconfig/apollo/).

## Năm. Trung tâm cấu hình phân tán Apollo

### Giới thiệu Apollo

![image-20230528204632789](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439570-551953598.png)

​                              (Nguồn: https://github.com/apolloconfig/apollo/ apollo github)

> Apollo là một **trung tâm quản lý cấu hình phân tán đáng tin cậy**, ra đời tại bộ phận nghiên cứu phát triển framework của Ctrip. Nó cho phép quản lý tập trung cấu hình của ứng dụng trên nhiều môi trường và cụm khác nhau; sau khi sửa đổi, cấu hình được đẩy theo thời gian thực xuống ứng dụng, đồng thời tích hợp cơ chế phân quyền và quản trị quy trình chuẩn mực, phù hợp cho kịch bản quản lý cấu hình Microservices.
>
> Phía server được phát triển trên Spring Boot và Spring Cloud, sau khi đóng gói có thể chạy trực tiếp mà không cần cài thêm container ứng dụng như Tomcat.

Bối cảnh:

Khi tính năng chương trình ngày càng phức tạp, số lượng cấu hình ngày càng nhiều: các công tắc tính năng (feature flags), tham số hệ thống, địa chỉ máy chủ...

Kỳ vọng đối với việc quản lý cấu hình cũng ngày càng cao: cập nhật thời gian thực, phát hành canary (grayscale), phân tách theo môi trường và cụm, cơ chế phân quyền và phê duyệt chặt chẽ...

Trong bối cảnh đó, cách lưu cấu hình truyền thống qua file hay cơ sở dữ liệu dần không còn đáp ứng được nhu cầu. Trung tâm cấu hình Apollo ra đời để giải quyết bài toán này!

 --- Nguồn: Trang chủ Apollo

### Chức năng và đặc tính của Apollo

- Quản lý thống nhất cấu hình cho các môi trường và cụm khác nhau
- Thay đổi cấu hình có hiệu lực thời gian thực (hot release)
- Quản lý phiên bản phát hành
- Phát hành canary (grayscale release)
- Phân quyền, phê duyệt phát hành, kiểm toán thao tác (audit)
- Giám sát thông tin cấu hình phía client
- Hỗ trợ đa dạng client, có sẵn client gốc cho Java và .NET
- Cung cấp API nền tảng mở (Open Platform API)
- Giao diện quản trị UI

Xem thêm thông tin tại tài liệu: https://www.apolloconfig.com/#/zh/design/apollo-introduction

### Thiết kế kiến trúc

#### Mô hình cơ bản của Apollo

1. Người dùng chỉnh sửa và phát hành cấu hình trên trung tâm cấu hình
2. Trung tâm cấu hình thông báo cho Apollo client biết có bản cập nhật cấu hình
3. Apollo client kéo (pull) cấu hình mới nhất từ trung tâm cấu hình, cập nhật cấu hình cục bộ và thông báo cho ứng dụng

![image-20230528210004468](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439537-1288259507.png)



#### Các mô-đun kiến trúc

Năm mô-đun cốt lõi chính:

- **Config Service**

  - Cung cấp chức năng đọc và đẩy (push) cấu hình
  - Đối tượng phục vụ: Apollo client
- **Admin Service**

  - Cung cấp chức năng chỉnh sửa và phát hành cấu hình
  - Đối tượng phục vụ: Apollo Portal (giao diện quản trị)
- **Meta Server**
  - Đóng gói giao diện Service Discovery của Eureka
- **Client**
  - Lấy thông tin cấu hình theo thời gian thực
  - Truy cập Meta Server để lấy danh sách `Config Service`
  - Thực hiện cân bằng tải (load balance) và thử lại khi lỗi (error retry) ngay phía Client
- **Portal**
  - Giao diện Web UI quản trị cấu hình
  - Truy cập Meta Server để lấy danh sách `Admin Service`
  - Thực hiện load balance và error retry phía Portal

![image-20230528210114024](https://img2023.cnblogs.com/blog/650581/202305/650581-20230528211439623-119245961.png)

Thông tin và hình ảnh trên từ: https://www.apolloconfig.com/#/zh/design/apollo-design

### Triển khai Apollo

Phần này xem tại tài liệu triển khai: https://www.apolloconfig.com/#/zh/deployment/quick-start

### Tài liệu Apollo

Địa chỉ mã nguồn mở và tài liệu:

- https://www.apolloconfig.com/#/zh/README Tài liệu tiếng Trung
- https://github.com/apolloconfig/apollo/ Kho mã nguồn mở

> Hoan nghênh mọi người bình luận thảo luận và ủng hộ.

-----

Cũng có thể theo dõi trên tài khoản công khai: [九卷技术录：微服务架构学习与思考(13)：分布式配置中心](https://mp.weixin.qq.com/s/QfCGQljKVMCscETP6i0y-Q) để tiếp tục thảo luận.

## Sáu. Tài liệu tham khảo

- https://github.com/apolloconfig/apollo/
- https://www.apolloconfig.com/#/zh/
- https://github.com/alibaba/nacos
- https://github.com/etcd-io/etcd
- https://github.com/hashicorp/consul
- https://kubernetes.io/zh-cn/docs/tasks/configure-pod-container/configure-pod-configmap/
