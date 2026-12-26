
## Một. Câu chuyện nhỏ về sự cố APP

Vào một ngày thứ Bảy nghỉ ngơi, bạn đang đi dạo phố gần công ty cùng bạn bè thì bất ngờ sếp gọi điện tới:

- Sếp: Tiểu Vương, trang chi tiết sản phẩm trên APP của chúng ta tự nhiên không vào được, cứ quay vòng tải mãi, bị bug gì thế? Mau kiểm tra xem!

- Tiểu Vương: Dạ vâng sếp, đợi em chút, em chạy về xem ngay đây ạ.

Bỏ lại bạn bè, bạn chạy như bay về văn phòng, bật máy lên tìm bug.

Sau khi sửa xong bug, bạn nên suy ngẫm một chút: làm sao sếp lại phát hiện ra chuyện đó? Tại sao sếp phát hiện sớm hơn cả mình? Có cách nào hay để chính mình là người đầu tiên phát hiện website bị lỗi truy cập rồi xử lý ngay lập tức không?

Lúc này, có thể bạn nghĩ đến việc **giám sát (Monitoring)** website — biến bị động thành chủ động, chủ động nắm bắt thông tin bất thường của APP. Quả thực đó là một phương pháp rất tốt.

## Hai. Tại sao cần giám sát (Monitoring)

Từ câu chuyện nhỏ trên có thể rút ra bài học: khi APP xảy ra sự cố không thể truy cập, đội ngũ liên quan phải nhận biết được bất thường thật nhanh — biết trước cả người dùng — để kịp thời ứng cứu và giảm thiểu thiệt hại, thay vì đợi nhiều người dùng phản ánh mới bắt tay xử lý thì tổn thất đã lớn hơn nhiều.

Hệ thống giám sát không chỉ theo dõi lỗi truy cập trang như ví dụ trên, mà còn giám sát lưu lượng truy cập trang, tình trạng gọi API, thời gian phản hồi, tần suất yêu cầu, tỷ lệ lỗi, v.v. — tất cả đều ảnh hưởng trực tiếp tới hoạt động tổng thể của nghiệp vụ.

Ngoài ra cũng có thể giám sát chính bản thân ứng dụng, ví dụ giám sát APM (Application Performance Monitoring), để khi ứng dụng gặp sự cố có thể định vị và xử lý nhanh chóng.

Hơn nữa, khi CPU, bộ nhớ của máy chủ chạy ứng dụng tăng cao liên tục hoặc dung lượng ổ đĩa sắp đầy, đều cần hệ thống giám sát phát hiện kịp thời và cảnh báo cho đội ngũ vận hành (Ops) xử lý.

> Dù là bất thường khi truy cập nghiệp vụ, bất thường tài nguyên máy chủ, lỗi gọi API hay bug trong chương trình, tất cả đều cần được phát hiện và xử lý kịp thời nhằm giảm thiểu tổn thất nghiệp vụ.
>
> Hệ thống giám sát giúp phát hiện sớm các bất thường và ghi lại toàn bộ thông tin liên quan, tái hiện hiện trường lúc xảy ra lỗi để hỗ trợ đội Ops và Dev định vị, khắc phục sự cố nhanh chóng.

## Ba. Tổng kết vai trò của giám sát

Ngoài những điểm vừa nêu, dưới đây là tổng kết các vai trò của giám sát (theo tôi vai trò lớn nhất là: **biến bị động thành chủ động**):

- Nắm bắt tình trạng sức khỏe hoạt động của nghiệp vụ gần như theo thời gian thực (near real-time)
- Phát hiện sớm bất thường nghiệp vụ và gửi cảnh báo kịp thời
- Hỗ trợ định vị các loại ngoại lệ, bug và sự cố
- Cung cấp thông tin chi tiết phục vụ điều tra khắc phục sự cố (troubleshooting)
- Thống kê và theo dõi các chỉ số vận hành nghiệp vụ
- Giám sát mức sử dụng tài nguyên hệ thống để đảm bảo vận hành ổn định
- Gửi thông báo cảnh báo khi có bất thường để xử lý kịp thời

## Bốn. Quy trình của hệ thống giám sát

Quy trình chung của một hệ thống giám sát như hình dưới:

![image-20230620180631261](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154452-1803627665.png)

- **Thu thập dữ liệu (Data Collection)**:

  Thu thập dữ liệu của các chỉ số giám sát liên quan bằng công cụ thu thập, ví dụ chỉ số hệ điều hành: mức sử dụng CPU, mức sử dụng bộ nhớ, số kết nối TCP, v.v. Có 2 cách thu thập phổ biến là qua Agent và qua Instrumentation (gắn mã đo đạc).

  - Các công cụ thu thập dữ liệu: Filebeat, Fluentd, Fluent Bit, Logstash, Promtail, Vector, Mtail, Flume, v.v.



- **Xử lý dữ liệu (Data Processing)**:

  Còn gọi là tính toán xử lý dữ liệu: xử lý và tính toán dữ liệu thô thu thập được theo nhiều chiều để ra các chỉ số giám sát mong muốn. Ví dụ với chỉ số nghiệp vụ: số người dùng mới đăng ký hôm nay, trong 7 ngày, lượng UV của một trang trong 7 ngày, v.v.

  - Dùng công cụ gì? Thông thường cần tự viết chương trình xử lý; các chỉ số đơn giản có thể thống kê bằng SQL. Với dữ liệu lớn và yêu cầu thời gian thực cao, có thể dùng các framework tính toán dữ liệu lớn như Storm, Flink.



- **Lưu trữ dữ liệu (Data Storage)**:

  Lưu trữ ở đây gồm 3 tầng ý nghĩa: thứ nhất là lưu dữ liệu thô thu thập được, thứ hai là lưu dữ liệu sau khi tính toán, thứ ba là đôi khi ta lưu tạm (buffer) dữ liệu thô, chẳng hạn trong Kafka.

  - Phần mềm lưu trữ: Kafka (lưu tạm), cơ sở dữ liệu quan hệ MySQL/PostgreSQL, cơ sở dữ liệu chuỗi thời gian (TSDB) InfluxDB/OpenTSDB/TimescaleDB, cũng như Elasticsearch, MongoDB, ClickHouse, HBase, Hadoop, v.v.



- **Truy vấn phân tích và trực quan hóa dữ liệu (Query, Analysis & Visualization)**:

  Truy vấn phân tích để xem và đánh giá các chỉ số giám sát; trực quan hóa dữ liệu giúp hiển thị chỉ số dưới dạng biểu đồ.

  - Thường cần lập trình viên phát triển giao diện hoặc dùng công cụ chuyên dụng như Kibana cho dữ liệu dạng log.



- **Xử lý cảnh báo (Alerting)**:

  Gửi thông báo kịp thời các lỗi và bất thường xảy ra trong hệ thống đến đội Dev, Ops liên quan để xử lý. Kênh cảnh báo rất đa dạng: SMS, IM, email, Slack, v.v.

  - Có thể thiết lập cảnh báo đơn giản như trong Prometheus; các logic cảnh báo phức tạp hơn cần đội ngũ kỹ thuật tự phát triển.

## Năm. Phân tầng danh mục giám sát và chỉ số

### Phân loại theo tầng kiến trúc

Theo thiết kế kiến trúc hệ thống nghiệp vụ, danh mục giám sát thường được chia làm 4 tầng như sơ đồ đơn giản dưới đây:

![image-20230618192155418](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154534-88501085.png)

Trên đây là các nhóm lớn; mỗi nhóm lại có thể chia nhỏ hơn kèm các chỉ số giám sát cụ thể:

**Giám sát nghiệp vụ (Business Monitoring)**:

Tầng này chủ yếu theo dõi các chỉ số vận hành và quy trình nghiệp vụ để kịp thời phát hiện bất thường và bug nghiệp vụ.

1. Vận hành nghiệp vụ: lượng người dùng đăng ký mới (hàng ngày, 7 ngày, 30 ngày...), lượng rời bỏ, lượng người dùng hoạt động (active users), PV/UV từng trang, số đơn hàng, số giao dịch thanh toán, tỷ lệ chốt đơn, v.v.
2. Dữ liệu bất thường nghiệp vụ: thống kê lỗi truy cập trang, mã lỗi 404, 500, v.v.
3. Chuỗi nghiệp vụ: tình trạng sức khỏe và luồng dữ liệu tại các nút then chốt trong luồng nghiệp vụ.
4. Dữ liệu trải nghiệm người dùng: thời gian tải trang, thời gian phản hồi tương tác (một phần của giám sát frontend).



**Giám sát ứng dụng (Application Monitoring)**:

Tầng này chủ yếu theo dõi tình trạng chạy của chính ứng dụng:

1. Giám sát API: lượng request, thời gian phản hồi, tổng thời lượng, tỷ lệ timeout, số lượng và tỷ lệ lỗi (404, 500, v.v.).
2. Giám sát chuỗi gọi (Tracing): thông tin chuỗi gọi giữa các API như thời gian phản hồi và độ trễ từng chặng.
3. Giám sát tiến trình ứng dụng: theo dõi liên tục ứng dụng (continuous profiling), chẳng hạn bộ nhớ, số CPU mà ứng dụng dùng và đoạn mã nào tiêu tốn tài nguyên cao nhất.



**Giám sát Middleware**:

Các phần mềm sử dụng như cơ sở dữ liệu, Nginx, Redis, Kafka, Kubernetes, v.v. thường tự cung cấp giao diện thống kê thông tin nội tại; ta có thể thu thập các thông tin này hoặc trích xuất từ log của chúng để thống kê.

Ví dụ lệnh `redis info` của Redis hiển thị rất nhiều thông tin, ta có thể chọn lọc các chỉ số cần thiết để ghi nhận.

Mỗi phần mềm được theo dõi riêng biệt, ví dụ với cơ sở dữ liệu:

- Cơ sở dữ liệu: số kết nối (connections), QPS, độ trễ replication (master-slave lag), truy vấn chậm (slow queries), thông tin khóa (lock), v.v.



**Giám sát hạ tầng (Infrastructure Monitoring)**:

Bao gồm phần cứng (switch, ổ đĩa vật lý, trạng thái card mạng) cùng hệ điều hành, mạng và máy ảo (VM):

- Hệ điều hành: mức sử dụng CPU, bộ nhớ, ổ đĩa
- Mạng: số kết nối TCP, trạng thái kết nối, lưu lượng mạng vào/ra (inbound/outbound traffic), v.v.

### Phân loại theo nội dung giám sát

![image-20230620185903399](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154340-287732942.png)

- **Nhóm Log (Logs)**

Là thông tin nhật ký do hệ thống sinh ra, bao gồm thông tin chạy chương trình ghi trong code và log nghiệp vụ kèm dấu thời gian.

Ví dụ log truy cập của Nginx, log đăng nhập, log tìm kiếm, log đặt hàng của người dùng — tất cả gắn với hành động cụ thể của người dùng.

Giúp ích cho việc thống kê chỉ số, tìm kiếm và phân tích bất thường, gửi cảnh báo.



- **Chuỗi gọi (Tracing)**

Là thông tin các lần gọi lẫn nhau giữa các API và đường đi truy cập đầu-cuối (end-to-end), còn gọi là Distributed Tracing (thuộc APM).

Trước đây tôi có viết bài về hệ thống truy vết Dapper của Google tại: https://www.cnblogs.com/jiujuan/p/16097314.html.

![image-20230620191308731](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154418-381307134.png)

- **Nhóm Đo lường (Metrics)**

Ghi lại chuỗi dữ liệu theo chiều thời gian, sau đó tổng hợp thống kê để tính các chỉ số giám sát nhằm mô tả giá trị và xu hướng biến động dưới dạng biểu đồ.

Trong Observability, nhóm này được gọi là **metrics**.

Ba phân loại trên tương đồng với 3 trụ cột của Observability — phần dưới sẽ trình bày chi tiết về Observability.

## Sáu. Tính khả quan sát (Observability)

### Observability là gì

Trên Wikipedia:

> Trong lý thuyết điều khiển, tính khả quan sát (Observability) là mức độ mà trạng thái bên trong của một hệ thống có thể được suy ra từ các đầu ra bên ngoài của nó. Observability và Controllability (tính điều khiển được) là hai khái niệm đối ngẫu về mặt toán học, do nhà toán học người Hungary Rudolf E. Kálmán đề xuất.

IBM:

> Nói chung, Observability là mức độ bạn hiểu rõ trạng thái hoặc điều kiện bên trong của một hệ thống phức tạp chỉ dựa trên các đầu ra bên ngoài mà nó cung cấp. Hệ thống có Observability càng cao, bạn càng tìm ra nguyên nhân gốc rễ (root cause) của vấn đề hiệu năng nhanh và chính xác hơn mà không cần phải viết thêm code hay kiểm thử bổ sung.
>
> - From: https://www.ibm.com/cn-zh/topics/observability Observability của IBM

CNCF:

> Observability là một thuộc tính của hệ thống, mô tả mức độ hệ thống có thể được thấu hiểu thông qua các đầu ra bên ngoài của nó.
>
> Ví dụ thông qua thời gian sử dụng CPU, bộ nhớ, dung lượng đĩa, độ trễ, thông tin lỗi khi hệ thống chạy..., hệ thống máy tính ở mức độ nhất định có thể được quan sát. Tổng hợp và phân tích những dữ liệu này giúp bạn nắm được tình trạng hoạt động của hệ thống.

Định nghĩa của IBM khá tương đồng với Wikipedia.

Observability là năng lực đo lường đối với phần mềm. Phần mềm là một hệ thống phức tạp: làm sao biết nó có đang khỏe mạnh không? Làm sao nhìn từ bên ngoài mà hiểu được trạng thái bên trong và sự cố xảy ra? Nhờ các dữ liệu nội tại do phần mềm xuất ra bên ngoài (log, trace, profiling, v.v.), ta tổng hợp, tính toán và trình bày thành bảng biểu/đồ thị để quan sát trực quan mọi chiều kích và trạng thái hiện tại của hệ thống.

Observability giống như một chiếc kính hiển vi giúp soi kỹ các chỉ số và trạng thái của hệ thống phần mềm để phát hiện bất thường.

### Ba trụ cột của Observability

Làm thế nào để triển khai Observability và gồm những chỉ số nào?

Observability thường có 3 trụ cột chính: **Logging (nhật ký sự kiện)**, **Tracing (truy vết chuỗi gọi)** và **Metrics (đo lường tổng hợp)**. Mỗi hướng có trọng tâm riêng nhưng không tách rời hoàn toàn mà có sự giao thoa với nhau.

Bạn có thể xem bài viết tổng kết kinh điển của Peter Bourgon: 《[Metrics, Tracing, and Logging](https://peter.bourgon.org/blog/2017/02/21/metrics-tracing-and-logging.html)》, trong đó có bức ảnh rất nổi tiếng mô tả mối quan hệ giữa 3 thành phần này:

![image-20230620224134026](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154550-2035215195.png)

​           (Nguồn: 《[Metrics, Tracing, and Logging](https://peter.bourgon.org/blog/2017/02/21/metrics-tracing-and-logging.html)》)

Metrics (chỉ số đo lường), Tracing (truy vết), Logging (nhật ký) là 3 trụ cột cơ bản của Observability:

- **Logging (Nhật ký)**

  Biểu diễn dưới dạng sự kiện (events) — là bản ghi rời rạc của các sự kiện xảy ra tại một thời điểm cụ thể. Ví dụ log truy cập của Nginx thường ghi dấu thời gian, mã phản hồi, URL trang, IP client, v.v.; ứng dụng cũng ghi lại hành vi người dùng như đặt hàng.

- **Tracing (Truy vết chuỗi gọi)**

  Thông tin chuỗi gọi trong phạm vi một yêu cầu đầu-cuối (end-to-end), ví dụ thời điểm bắt đầu và thời lượng của từng giai đoạn xử lý. Xem lại bài viết về Dapper của Google tại: https://www.cnblogs.com/jiujuan/p/16097314.html.

  Tracing chủ yếu phục vụ khắc phục sự cố, giúp phân tích đoạn nào trong chuỗi gọi tốn thời gian nhất hay method nào phát sinh lỗi.

- **Metrics (Đo lường)**
  Là phép tính tổng hợp đối với một nhóm thông tin cụ thể trong hệ thống, ví dụ tỷ lệ sử dụng CPU, bộ nhớ còn trống, dung lượng hệ thống, v.v.

## Bảy. Sự khác biệt giữa Monitoring và Observability

**Monitoring** (giám sát) là công cụ thu thập một tập hợp các chỉ số (metrics) và log **được định nghĩa trước** để giúp Dev và Ops quan sát, nắm bắt trạng thái vận hành hệ thống và đưa ra hướng xử lý.

**Observability** (tính khả quan sát) giúp khám phá các vấn đề của hệ thống thông qua các thuộc tính và mô thức **chưa được định nghĩa trước**, hỗ trợ hiệu quả cho Dev và Ops gỡ lỗi hệ thống.

Định nghĩa trên từ [Google Cloud](https://cloud.google.com/architecture/devops/devops-measurement-monitoring-and-observability?hl=zh-cn).



**Monitoring cho bạn biết có chuyện gì đó không ổn, còn Observability cho bạn biết không ổn ở đâu và tại sao lại xảy ra.**

Monitoring thu thập và phân tích dữ liệu định nghĩa sẵn trích xuất từ các hệ thống để giải quyết vấn đề đã biết. Observability tổng hợp toàn bộ dữ liệu do hệ thống IT sinh ra để quan sát, suy diễn trạng thái bên trong và phân tích nguyên nhân sự cố.



Phạm vi của Observability rộng hơn; Monitoring là một tập con (subset) của Observability.

Sơ đồ mối quan hệ giữa Monitoring và Observability:

![image-20230621021902033](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621030154684-928470500.png)

(Nguồn: [万字破解云原生可观测性](https://zhuanlan.zhihu.com/p/137672436))

## Tám. Công cụ Monitoring và Observability trong CNCF

### Công cụ Monitoring

![image-20230621024257636](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621031001006-156973679.png)

 (Nguồn: https://landscape.cncf.io/guide#observability-and-analysis--monitoring)

Phổ biến nhất ở trên là bộ đôi **Prometheus + Grafana**.

> Trước đây tôi có viết bài [Prometheus监控+Grafana+Alertmanager告警安装使用 (图文详解)](https://www.cnblogs.com/jiujuan/p/13262380.html).

Ngoài các công cụ liệt kê ở trên còn có hệ thống giám sát **Nightingale** (Dạ Oanh) — một hệ thống giám sát thiết kế All-In-One.

> Nightingale là hệ thống phân tích giám sát Cloud-native mã nguồn mở hiện đại, thiết kế All-In-One tích hợp thu thập dữ liệu, trực quan hóa, cảnh báo giám sát và phân tích dữ liệu, gắn kết chặt với hệ sinh thái Cloud-native và cung cấp khả năng phân tích cảnh báo cấp doanh nghiệp dùng được ngay.

GitHub: https://github.com/ccfos/nightingale.

### Công cụ Logging

![image-20230621024549150](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621031000924-1146006824.png)

(Nguồn: https://landscape.cncf.io/guide#observability-and-analysis--logging)

Phổ biến nhất ở trên là bộ **ELK** (Elasticsearch, Logstash, Kibana).
Hiện nay ELK đang dần có xu hướng chuyển dịch/nâng cấp sang ClickHouse.

### Công cụ Tracing

![image-20230621024632879](https://img2023.cnblogs.com/blog/650581/202306/650581-20230621031000975-1841698136.png)

(Nguồn: https://landscape.cncf.io/guide#observability-and-analysis--tracing)

Các công cụ Tracing phổ biến gồm: Jaeger, Pinpoint, SkyWalking, Zipkin, OpenTelemetry, v.v.


## Chín. Tài liệu tham khảo

- https://db-engines.com/en/system
- https://peter.bourgon.org/blog/2017/02/21/metrics-tracing-and-logging.html Bài viết Metrics, Tracing, and Logging của Peter Bourgon
- https://cloud.google.com/architecture/devops/devops-measurement-monitoring-and-observability?hl=zh-cn Monitoring và Observability
- https://zhuanlan.zhihu.com/p/137672436 万字破解云原生可观测性
- https://landscape.cncf.io/guide#observability-and-analysis
- https://n9e.github.io/ Nightingale
