Học và suy ngẫm về kiến trúc Microservices (10): Microservice Gateway và API Gateway mã nguồn mở 01 - Giới thiệu chi tiết các API Gateway dựa trên Nginx

- Bài tiếp theo: [微服务架构学习与思考(11)：开源 API 网关02-以 Java 为基础的 API 网关详细介绍](https://www.cnblogs.com/jiujuan/p/16814545.html)

## Một. Tại sao lại có API Gateway

Cùng với sự phổ biến của kiến trúc Microservices, nhiều công ty đã chuyển đổi kiến trúc nguyên khối (Monolithic) cũ sang Microservices.

Bước 1: Chia tách

Kiến trúc Microservices là việc chia một khối nguyên khối lớn thành từng ứng dụng nhỏ. Ví dụ chuyển đổi một website thương mại điện tử từ nguyên khối sang Microservices như hình dưới:

![image-20221019171232149](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161420986-90348104.png)

Sau khi chuyển sang Microservices, người dùng truy cập ứng dụng thương mại điện tử qua PC và điện thoại đều gọi thẳng vào các API Microservice phía sau, và mỗi client phải gọi nhiều API backend mới lấy đủ dữ liệu cần thiết. Khi lượng nghiệp vụ còn nhỏ, cách truy cập này chưa gây vấn đề lớn. Nhưng khi người dùng tăng lên và lưu lượng lớn thì sao? Cách này không thể duy trì lâu dài.

Bước 2: Chức năng API dần tăng lên

Nếu nghiệp vụ phát triển nhanh, người dùng cần ngày càng nhiều tính năng, số lượng API Microservice phía sau cũng tăng theo. Với cách truy cập như trên, số lần gọi API tăng lên và khi lưu lượng lớn, áp lực lên máy chủ sẽ rất nặng. Vậy có thể giảm số lượng lời gọi API để giảm tải cho máy chủ không? Có thể dùng dịch vụ tổng hợp (aggregation service): gom nhiều endpoint API bên trong thành một dịch vụ tổng hợp, PC hoặc mobile chỉ cần gọi dịch vụ tổng hợp này — như vậy giảm được số lần gọi, tăng hiệu năng và cải thiện trải nghiệm người dùng.

Để nâng cao tính sẵn sàng của API, người ta còn bổ sung các cơ chế như giới hạn lưu lượng (Rate Limiting), kiểm soát thời gian chờ (Timeout Control), ngắt mạch giáng cấp (Circuit Breaking & Degradation), cô lập API (API Isolation), v.v.

Để nâng cao tính bảo mật khi truy cập API, người ta bổ sung kiểm soát truy cập như xác thực JWT, cơ chế danh sách đen/trắng (blacklist/whitelist), như hình dưới:

![image-20221019175845608](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161421115-1714105297.png)

Bước 3: API Gateway

Hãy nghĩ xem: mỗi dịch vụ API đều cần những chức năng này, vậy có thể gom chúng lại một chỗ không? Về sau sẽ không phải thêm lặp đi lặp lại cùng một tính năng vào từng API nữa, giúp tiết kiệm thời gian phát triển.

Tất cả các tính năng đó có thể tích hợp vào **API Gateway**, như hình dưới:

![image-20221019184923022](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161421313-539543177.png)

Ngoài ra, khi cần triển khai dịch vụ mới hoặc tái cấu trúc API, nếu người dùng truy cập trực tiếp vào backend thì rất dễ gặp lỗi, gây tổn hại lớn cho trải nghiệm người dùng. API Gateway che chắn không cho người dùng truy cập trực tiếp vào backend, nhờ đó hỗ trợ quá trình chuyển tiếp mượt mà khi phát hành hoặc refactor API.

Nó còn hỗ trợ cân bằng tải (Load Balancing) để các dịch vụ backend dễ dàng mở rộng.

## Hai. Chức năng của API Gateway

Từ giới thiệu trên có thể thấy, API Gateway thống nhất lối vào cho toàn bộ backend — tức là mọi yêu cầu từ người dùng đều phải đi qua API Gateway mới truy cập được vào dịch vụ phía sau. API Gateway quản lý tập trung toàn bộ kết nối đầu vào của hệ thống.

Nó giống như một vị thần gác cổng, bảo vệ toàn bộ các dịch vụ backend.

Các chức năng của API Gateway:

- Quản lý API: Phát hành (online), gỡ bỏ (offline) API, định tuyến và chuyển tiếp (routing & forwarding)
- Quản trị dịch vụ: Giới hạn lưu lượng (Rate Limiting), kiểm soát timeout, ngắt mạch giáng cấp (Circuit Breaking & Degradation)

- Chính sách bảo mật: Xác thực danh tính tập trung (Unified Authentication), danh sách đen/trắng
- Chuyển đổi giao thức: Chuyển đổi giữa REST, gRPC, Dubbo, v.v.
- Chiến lược phát hành API: Phát hành canary (grayscale release), đánh dấu lưu lượng (traffic coloring/tagging)
- Cân bằng tải: Mở rộng và co giãn dịch vụ (scaling)

Một số chức năng khác: giám sát cảnh báo, truy vết chuỗi gọi (tracing), thu thập và kiểm tra log, v.v.

## Ba. Giới thiệu các API Gateway mã nguồn mở phổ biến

Trong bài viết trước về Microservices [微服务架构学习与思考(04)：微服务技术体系](https://www.cnblogs.com/jiujuan/p/13301055.html), tôi có nhắc đến một số phần mềm gateway mã nguồn mở. Lần này sẽ đi sâu giới thiệu chi tiết các API Gateway mã nguồn mở.

### 3.1 Các Gateway dựa trên Nginx

Là các gateway lấy [Nginx](https://www.nginx.com/) làm nền tảng, kết hợp với ngôn ngữ [Lua](https://www.lua.org/) để lập trình mở rộng.

### 3.1.1 OpenResty

Giới thiệu: OpenResty® là một nền tảng web hiệu năng cao dựa trên [Nginx](https://openresty.org/cn/nginx.html) và Lua, tích hợp sẵn nhiều thư viện Lua chất lượng cao, các mô-đun bên thứ ba và phần lớn dependency cần thiết. Nó giúp dễ dàng xây dựng các ứng dụng web động, dịch vụ web và gateway động có khả năng chịu tải đồng thời cực cao và mở rộng tốt.

> Trang chủ OpenResty: [Trang chủ](https://openresty.org/cn/)
>
> GitHub: [OpenResty github](https://github.com/openresty)
>



Nhìn vào giới thiệu này, khả năng của OpenResty không chỉ dừng ở gateway mà còn là nền tảng xây dựng ứng dụng và dịch vụ web động hiệu năng cao.

Nó tích hợp rất nhiều thư viện Lua tinh gọn, [địa chỉ thư viện](https://github.com/openresty/lua-nginx-module).

Có rất nhiều [Nginx API for Lua](https://github.com/openresty/lua-nginx-module#nginx-api-for-lua) cho phép bạn tự viết các chức năng bằng Lua.

Tất nhiên, OpenResty cũng cung cấp một [sản phẩm doanh nghiệp (có phí)](https://openresty.com.cn/cn/edge/) với nhiều tính năng API Gateway và giao diện quản trị Web.

Không tìm thấy bảng so sánh trực tiếp với bản mã nguồn mở, chỉ có phần giới thiệu tính năng của bản doanh nghiệp.

### 3.1.2 Kong

#### Giới thiệu Kong Gateway

Kong là một phần mềm API Gateway và quản lý dịch vụ API hiệu năng cao, sẵn sàng cao và dễ mở rộng, được xây dựng dựa trên OpenResty (Nginx + Lua).

Nó có thể chạy trên máy chủ vật lý hoặc trên Kubernetes.

> Trang chủ Kong: [Trang chủ](https://konghq.com/)
>
> GitHub: [kong github](https://github.com/kong/kong)



Kong cũng cung cấp một hình ảnh so sánh trước và sau khi sử dụng gateway, cho thấy rõ sự thay đổi: các chức năng riêng lẻ của từng API giảm đi đáng kể vì được tập trung hết vào trong Kong:

![image-20221019231455819](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161420890-22997509.png)

​          (Nguồn: https://github.com/Kong/kong)

Một số chức năng dùng chung được đưa hết vào Kong, còn API/RPC phía sau chỉ cần tập trung viết logic nghiệp vụ, giúp đơn giản hóa việc phát triển API.

#### Kiến trúc Kong

Sơ đồ kiến trúc Kong:

![image-20221020142810176](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161421105-39319603.png)

- Admin API: Quản lý các chức năng của Kong thông qua Admin API
- Plugins: Các plugin mặc định và plugin do người dùng tự viết
- Clustering & Database: Lưu trữ thông tin node cụm Kong, thông tin API, plugin, v.v. Hiện hỗ trợ 2 cơ sở dữ liệu là PostgreSQL và Cassandra; nếu cần tính sẵn sàng cao khuyến nghị dùng Cassandra.
- OpenResty: Xử lý và chạy các chương trình plugin
- Nginx: Xử lý các thao tác tầng dưới

#### Giới thiệu chức năng

- So sánh bản mã nguồn mở và bản doanh nghiệp

Kong cũng cung cấp sản phẩm doanh nghiệp và có bảng so sánh tính năng chi tiết giữa bản mã nguồn mở và bản doanh nghiệp tại https://docs.konghq.com/gateway/latest/#features.

Có thể thấy bản doanh nghiệp cung cấp nhiều tính năng hơn hẳn để tạo giá trị cho khách hàng doanh nghiệp.

Xét tổng thể, bản mã nguồn mở ít tính năng hơn bản doanh nghiệp (nhưng thực tế vẫn rất phong phú) và hoàn toàn đủ dùng cho công ty nhỏ, lại còn tự viết được plugin. Nếu có ngân sách, dùng bản doanh nghiệp sẽ triển khai nhanh hơn và có hỗ trợ chính hãng; nếu không có ngân sách, bản mã nguồn mở vẫn đủ dùng và dễ mở rộng.

- Tính năng bản mã nguồn mở

Bản mã nguồn mở cung cấp nhiều tính năng cơ bản:

> Bao gồm xác thực HTTP Basic, xác thực API Key, CORS, giám sát, ghi log file, giới hạn lưu lượng API, chuyển tiếp yêu cầu, cache, cấu hình SSL, v.v. — tất cả đều được triển khai thông qua cơ chế plugin.
>
> Trong [tài liệu Kong 3.0.x](https://docs.konghq.com/gateway/3.0.x/), còn có các tính năng như [triển khai Blue-Green](https://docs.konghq.com/gateway/3.0.x/production/blue-green/), [clustering](https://docs.konghq.com/gateway/3.0.x/production/clustering/), v.v.

Một số **tính năng quan trọng khác**:

1. **Cluster (Cụm)**

> Kong hỗ trợ cụm đơn nút (single-node) và đa nút (multi-node).
>
> Cụm đơn nút: Một nút Kong duy nhất kết nối với cơ sở dữ liệu (Cassandra hoặc PostgreSQL) tạo thành cụm Kong 1 nút. Mọi thay đổi áp dụng qua Admin API của nút này sẽ có hiệu lực ngay lập tức.
>
> Cụm đa nút: Đồng bộ dữ liệu với các nút khác thông qua tác vụ nền định kỳ. Có thể đổi tần suất bằng tham số cấu hình `db_update_frequency` (mặc định 5 giây), tốc độ cập nhật này hơi chậm. Vì vậy tính nhất quán dữ liệu của cụm Kong là nhất quán cuối cùng (Eventual Consistency).

Kong cũng hỗ trợ người dùng tự viết plugin để mở rộng tính năng theo nhu cầu.



2. **Mở rộng tính năng - Viết plugin**

Người dùng có thể viết plugin để mở rộng chức năng của Kong; các plugin được thực thi trong vòng đời yêu cầu - phản hồi của API.

[Tài liệu plugin](https://docs.konghq.com/gateway/3.0.x/plugin-development/) của Kong mặc định dùng ngôn ngữ **Lua**, nhưng cũng hỗ trợ các ngôn ngữ khác.



a. Các ngôn ngữ có thể viết plugin: Lua, Go, Python, JS

Từ bản 2.6.x, Kong hỗ trợ viết plugin bằng các ngôn ngữ khác gồm **Go, Python, JS**, tài liệu tại: https://docs.konghq.com/gateway/2.6.x/reference/external-plugins/. Các phiên bản cũ hơn có thể cũng hỗ trợ, cần xem thêm tài liệu.

Kong cũng có sẵn [mẫu (template) viết plugin](https://github.com/Kong/kong-plugin).



b. Kho plugin (Plugin Hub)

Kong có [Plugin Hub](https://docs.konghq.com/hub/) riêng; nghĩa là bạn có thể đóng góp plugin bên thứ ba cho Kong, nếu chất lượng tốt có thể được đưa vào kho chính thức.



3. **Quản lý Kong thông qua Admin API**

Chi tiết xem tài liệu tại: https://docs.konghq.com/gateway/3.0.x/admin-api/

#### Giao diện quản trị Web UI

Bản Kong Enterprise cung cấp giao diện quản trị UI, còn bản mã nguồn mở thì không. Tuy nhiên cộng đồng mã nguồn mở rất tích cực đóng góp nhiều giao diện UI quản trị, một trong những công cụ dễ dùng nhất là [Konga](https://github.com/pantsel/konga).

Theo thời gian cập nhật trên GitHub, Konga đã không cập nhật khoảng 3 năm rồi nên cũng khá cũ.

### 3.1.3 APISIX Gateway

#### Giới thiệu APISIX

Apache APISIX là API Gateway chuẩn Cloud-native thuộc Apache Software Foundation. Nó kết hợp các đặc tính động, thời gian thực và hiệu năng cao, cung cấp phong phú các tính năng quản lý lưu lượng như cân bằng tải, dynamic upstream, phát hành canary (grayscale), ngắt mạch dịch vụ (circuit breaking), xác thực danh tính, Observability, v.v. Ta có thể dùng Apache APISIX cho cả lưu lượng bắc - nam (north-south) truyền thống lẫn lưu lượng đông - tây (east-west) giữa các dịch vụ. Đồng thời nó cũng hỗ trợ làm [K8s Ingress Controller](https://github.com/apache/apisix-ingress-controller).

APISIX cũng dựa trên Nginx và OpenResty.

> Tài liệu APISIX: [apisix doc](https://apisix.apache.org/zh/docs/apisix/getting-started/)
>
> GitHub APISIX: [apisix github](https://github.com/apache/apisix)

#### Kiến trúc APISIX

Sơ đồ kiến trúc tổng thể:

![image-20221020151110979](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161421357-645646678.png)

​    (from:https://apisix.apache.org/zh/docs/apisix/getting-started/)

Nhìn sơ đồ có thể thấy nền tảng tầng dưới của APISIX cũng là Nginx và OpenResty. Chạy phía trên nền tảng đó là phần mềm APISIX.

- Nền tảng kỹ thuật tầng dưới: Nginx và OpenResty

- Phần mềm APISIX: theo sơ đồ kiến trúc trên,

  Phần thứ nhất: APISIX Core — nhân APISIX, gồm plugin Lua, runtime plugin đa ngôn ngữ (Plugin Runner), runtime plugin Wasm, v.v.

  Phần thứ hai: Các plugin tích hợp sẵn, gồm plugin Observability, bảo mật, kiểm soát lưu lượng, v.v.

Plugin Runner đa ngôn ngữ của APISIX hỗ trợ nhiều ngôn ngữ phát triển như Golang, Java, Python, JS, v.v.



Sơ đồ kiến trúc kỹ thuật:

Nhìn kiến trúc APISIX từ một góc độ khác, được chia thành Data Plane (mặt phẳng dữ liệu) và Control Plane (mặt phẳng điều khiển):

![image-20221020151402067](https://img2022.cnblogs.com/blog/650581/202210/650581-20221020161421325-351963205.png)

​        (from:https://github.com/apache/apisix)

- APISIX sử dụng **etcd** làm trung tâm cấu hình để lưu trữ dữ liệu và đồng bộ cấu hình.

#### Tính năng và đặc điểm

Bạn có thể xem danh sách [Features](https://github.com/apache/apisix#features) trên GitHub để biết nhiều tính năng hơn.

- Khả năng mở rộng - Plugin

a) APISIX tích hợp sẵn rất nhiều plugin, xem tại tài liệu [Plugins](https://apisix.apache.org/zh/docs/apisix/plugins/batch-requests/).

b) Nó cũng có kho plugin riêng: [Plugin Hub](https://apisix.apache.org/zh/plugins/).

c) Tất nhiên bạn cũng có thể tự phát triển plugin tùy chỉnh. Về mặt này nó tương đương với bản mã nguồn mở của Kong.

- Cụm sẵn sàng cao (High Availability Cluster)

1. Data Plane của Apache APISIX không lưu trạng thái (stateless), có thể co giãn linh hoạt tùy ý, chỉ cần đặt một lớp load balancer phía trước.
2. Control Plane của Apache APISIX dựa vào khả năng sẵn sàng cao của cụm etcd, không phụ thuộc vào bất kỳ cơ sở dữ liệu quan hệ (RDBMS) nào.

> Khác biệt với Kong:
>
> Điểm thứ hai này khác với cụm của Kong — Kong phụ thuộc vào PostgreSQL hoặc Cassandra.

#### Web UI

APISIX được quản lý qua RESTful API: dùng [Admin API](https://apisix.apache.org/zh/docs/apisix/admin-api/) để quản lý các node APISIX và dùng [Control API](https://apisix.apache.org/zh/docs/apisix/control-api/) để điều khiển hành vi của từng Data Plane riêng lẻ.

Ngoài ra bản chính thức còn cung cấp sẵn [Dashboard](https://apisix.apache.org/zh/docs/dashboard/USER_GUIDE/) để quản trị APISIX qua giao diện UI.

> Khác biệt với Kong:
>
> Bản mã nguồn mở của Kong không có sẵn Dashboard này, chỉ bản doanh nghiệp mới có.

### 3.1.4 Orange Gateway

Orange cũng là một gateway được phát triển dựa trên OpenResty.

> Trang chủ Orange: [orange](http://orange.sumory.com/docs/)
>
> GitHub: [orange github](https://github.com/orlabs/orange)

So với Kong và APISIX, Orange có ít tính năng hơn nên kiến trúc đơn giản hơn, rất thích hợp dùng để học tập nghiên cứu.

Nếu không cần quá nhiều tính năng phức tạp, bạn có thể dùng thử API Gateway này.

## Bốn. Nhược điểm của API Gateway

1. Làm tăng độ phức tạp của hệ thống

Thêm một API Gateway vào kiến trúc tổng thể nghĩa là thêm một thành phần cần bảo trì và thêm một điểm tiềm ẩn rủi ro ("single point of danger").

2. API Gateway có thể trở thành điểm nghẽn hiệu năng (Bottleneck)

Vì toàn bộ lưu lượng đều đi qua API Gateway, cần giải quyết bằng cách mở rộng cụm (scaling) và đặt thêm lớp cân bằng tải phía trước.

3. Phải phối hợp giữa chức năng Microservices sẵn có và API Gateway

Sau khi áp dụng API Gateway, một số tính năng cũ trên Microservices cần phối hợp lại với API Gateway, đồng thời đội ngũ cũng phải tốn công học cách sử dụng và vận hành API Gateway.

## Năm. Tài liệu tham khảo

- https://openresty.org/ Trang chủ OpenResty
- https://github.com/openresty OpenResty github
- https://github.com/openresty/lua-nginx-module Mô-đun Lua
- https://openresty.com.cn/cn/edge/ Sản phẩm doanh nghiệp OpenResty Edge
- https://github.com/openresty/lua-nginx-module#nginx-api-for-lua Nginx API for Lua
- https://konghq.com/ Trang chủ Kong
- https://github.com/kong/kong Kong github
- https://docs.konghq.com/gateway/3.0.x/ Tài liệu Kong 3.0.x
- https://docs.konghq.com/gateway/3.0.x/plugin-development/ Tài liệu plugin Kong
- https://docs.konghq.com/gateway/3.0.x/production/clustering/ Tài liệu clustering Kong 3.0.x
- https://docs.konghq.com/hub/ Kong Plugin Hub
- https://github.com/Kong/kong-plugin Template plugin
- https://github.com/pantsel/konga Kong Web UI
- https://apisix.apache.org/zh/docs/apisix/getting-started/ Tài liệu APISIX
- https://apisix.apache.org/zh/docs/apisix/plugins/batch-requests Plugin tích hợp sẵn
- https://apisix.apache.org/zh/plugins/ Kho plugin APISIX
- https://apisix.apache.org/zh/docs/apisix/control-api/
- http://orange.sumory.com/docs/ Trang chủ Orange
