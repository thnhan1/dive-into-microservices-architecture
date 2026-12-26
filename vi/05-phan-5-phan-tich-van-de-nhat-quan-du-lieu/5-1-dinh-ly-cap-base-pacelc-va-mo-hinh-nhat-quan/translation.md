## 一、Giới thiệu khái niệm về tính nhất quán phân tán (Distributed Consistency)

Trong cơ sở dữ liệu đơn máy (single-node database), tính nhất quán thường được đảm bảo thông qua giao dịch ACID: hoặc thực hiện toàn bộ, hoặc không thực hiện gì cả, và các trạng thái trung gian không hiển thị với người khác.

Trong hệ thống phân tán — một hệ thống gồm nhiều máy tính (node) — để đảm bảo độ tin cậy và hiệu năng, dữ liệu thường có nhiều bản sao (replica) được lưu trữ trên các node khác nhau. Khi dữ liệu được cập nhật, nếu tất cả các bản sao không thể cập nhật đồng thời và ngay lập tức, vấn đề dữ liệu không nhất quán sẽ phát sinh.

Trong hệ thống phân tán, khi dữ liệu được sao chép sang nhiều máy, các vấn đề dẫn đến dữ liệu không nhất quán bao gồm:
- Mạng không ổn định, có thể xảy ra phân vùng (một số node không thể giao tiếp với nhau)
- Thông điệp bị trễ hoặc bị mất
- Node máy tính đột ngột ngừng hoạt động (crash/down)

Tính nhất quán phân tán mô tả việc sau khi thao tác cập nhật hoàn tất, hệ thống cam kết rằng mọi người dùng khi đọc dữ liệu trên các node khác nhau cuối cùng đều có thể đọc được giá trị mới nhất hoặc cùng một giá trị xác định.

Ví dụ minh họa đơn giản:

Giả sử có một cơ sở dữ liệu phân tán, dữ liệu X có một bản sao trên mỗi node A, B, C.

- 1. Ở trạng thái ban đầu, tất cả các node đều có X = 1.

- 2. Client gửi yêu cầu ghi đến node A để đặt X thành 2.

- 3. Node A cập nhật thành công X thành 2.

Lúc này, nếu một client khác lập tức đến node B để đọc X, nó sẽ đọc được gì?

- Nếu đọc được 2, điều đó cho thấy hệ thống có tính nhất quán mạnh (Strong Consistency).

- Nếu đọc được 1, điều đó cho thấy hệ thống có tính nhất quán yếu (Weak Consistency), vì bản sao trên node B vẫn chưa được đồng bộ lên giá trị mới nhất.

Tính nhất quán phân tán chính là các giao thức và lý thuyết dùng để giải quyết những vấn đề loại này.

> Tính nhất quán phân tán là cách làm cho góc nhìn của các node khác nhau về "cùng một dữ liệu" giữ được sự thống nhất ở một khía cạnh nào đó trong môi trường nhiều node, nhiều bản sao, có độ trễ mạng và lỗi.

- Tính nhất quán càng mạnh thường đồng nghĩa với tính khả dụng (availability) thấp hơn hoặc độ trễ (latency) cao hơn.
- Tính khả dụng cao hơn / độ trễ thấp hơn thường đồng nghĩa với tính nhất quán yếu hơn (ví dụ: tính nhất quán cuối cùng — Eventual Consistency).

## 二、Định lý CAP (CAP Theorem)

Định lý CAP (CAP Theorem) là một định lý cốt lõi trong thiết kế hệ thống phân tán, được Eric Brewer của Đại học California, Berkeley đề xuất năm 2000, và được Seth Gilbert cùng Nancy Lynch chứng minh chính thức vào năm 2002.

Định lý CAP chỉ ra rằng trong hệ thống phân tán, ba thuộc tính Consistency (tính nhất quán), Availability (tính khả dụng) và Partition Tolerance (khả năng chịu phân vùng) không thể đồng thời được thỏa mãn. Đặc biệt trong môi trường mạng không đáng tin cậy, khi xảy ra phân vùng mạng (Partition), hệ thống bắt buộc phải đánh đổi giữa tính nhất quán (Consistency) và tính khả dụng (Availability) — nghĩa là tối đa chỉ có thể đạt được 2 trong 3 thuộc tính cùng lúc.

### Giải thích các khái niệm cốt lõi của định lý CAP

Định lý CAP chỉ ra sự đánh đổi trong thiết kế hệ thống phân tán trước thực tế lỗi mạng là không thể tránh khỏi. Cốt lõi của định lý là: khi phân vùng mạng xảy ra, hệ thống chỉ có thể đảm bảo hai trong số ba thuộc tính.

- **C (Consistency) — Tính nhất quán**: Tất cả các node tại cùng một thời điểm đều nhìn thấy dữ liệu mới nhất và giống nhau. Mọi thao tác đọc đều có thể ngay lập tức nhận được kết quả của thao tác ghi mới nhất. Đây chính là tính nhất quán tuyến tính (Linearizability), đảm bảo dữ liệu nhất quán toàn cục.

- **A (Availability) — Tính khả dụng**: Mọi yêu cầu gửi đến bất kỳ node không bị lỗi nào trong hệ thống đều phải nhận được phản hồi trong khoảng thời gian hợp lý, bất kể phản hồi đó là thành công hay thất bại. Ngay cả khi một số node gặp sự cố, toàn bộ hệ thống vẫn có thể cung cấp dịch vụ. Tính khả dụng nhấn mạnh vào tính liên tục và khả năng phản hồi của dịch vụ đối ngoại; người dùng không nên phải chờ đợi lâu hoặc không thể sử dụng dịch vụ vì lỗi bên trong hệ thống. Cần lưu ý rằng tính khả dụng không đảm bảo dữ liệu trả về là mới nhất, nó chỉ đảm bảo yêu cầu được xử lý và phản hồi.

- **P (Partition Tolerance) — Khả năng chịu phân vùng**: Khi xảy ra phân vùng mạng — tức là giao tiếp mạng giữa các node bị gián đoạn, hai node đều hoạt động bình thường nhưng không thể giao tiếp với nhau — hệ thống vẫn có thể tiếp tục cung cấp dịch vụ ra bên ngoài. Trong môi trường mạng thực tế, lỗi mạng là không thể tránh khỏi (như lỗi router, độ trễ mạng, mất gói tin dẫn đến gián đoạn giao tiếp giữa các node), vì vậy hệ thống phân tán bắt buộc phải có khả năng chịu phân vùng.

> Lưu ý: **Tính nhất quán tuyến tính (Linearizability)** là định nghĩa gốc của chữ C trong CAP. Nhiều người khi nói về CAP thường xem chữ C này là **tính nhất quán mạnh (Strong Consistency)**. Điều này thực ra cũng không sai, vì một tên gọi khác của tính nhất quán tuyến tính chính là tính nhất quán mạnh.

### Chọn 2 trong 3 trong định lý CAP

Trong lựa chọn thực tế, vì phân vùng (P) là không thể tránh khỏi nên P bắt buộc phải được đáp ứng:
- Chọn C (tính nhất quán) thì phải hy sinh A (tính khả dụng) (hệ thống có thể từ chối yêu cầu để đảm bảo nhất quán);
- Chọn A (tính khả dụng) thì phải hy sinh C (tính nhất quán) (cho phép node trả về dữ liệu cũ).

Do đó, khi thiết kế hệ thống, trên thực tế chúng ta đang lựa chọn giữa **C (tính nhất quán)** và **A (tính khả dụng)**.

<img width="387" height="377" alt="CAP_theorem" src="https://github.com/user-attachments/assets/ec236353-c900-4559-aea0-cb889ebfb244" />

![[CAP_theorem-img.png]]

- **CA (từ bỏ P, Nhất quán + Khả dụng)**: Đảm bảo tính nhất quán mạnh và tính khả dụng, nhưng không thể chịu được phân vùng mạng. Điều này có nghĩa là tất cả các node của hệ thống phải luôn kết nối thông suốt với nhau — **điều gần như không thể thực hiện trong hệ thống phân tán**. Vì vậy, hệ thống CA thường chỉ tồn tại ở hệ thống đơn máy, nơi toàn bộ dữ liệu được lưu trên một node duy nhất và không có vấn đề phân vùng mạng. Loại hệ thống này tuy có thể cung cấp tính nhất quán và khả dụng hoàn hảo, nhưng thiếu khả năng mở rộng và chịu lỗi của hệ thống phân tán.

- **CP (từ bỏ A, Nhất quán + Chịu phân vùng)**: Ưu tiên đảm bảo tính nhất quán và khả năng chịu phân vùng mạng, hy sinh tính khả dụng. Khi xảy ra phân vùng, để đảm bảo dữ liệu nhất quán trên tất cả các node, hệ thống có thể từ chối một phần yêu cầu ghi hoặc đọc của người dùng cho đến khi dữ liệu đồng bộ xong.

   Một số hệ thống tiêu biểu: ZooKeeper, Etcd, HBase, MongoDB (khi cấu hình tính nhất quán mạnh).
   
   Kịch bản sử dụng: Các kịch bản đòi hỏi độ chính xác dữ liệu cực cao. Ví dụ: số dư hệ thống tài chính, hệ thống thanh toán, trừ số lượng tồn kho thương mại điện tử, v.v.

- **AP (từ bỏ C, Khả dụng + Chịu phân vùng)**: Đảm bảo tính khả dụng và khả năng chịu phân vùng mạng, nhưng hy sinh tính nhất quán mạnh, cho phép hệ thống trả về dữ liệu có thể không nhất quán khi xảy ra phân vùng mạng. Khi có phân vùng mạng, hệ thống vẫn cung cấp dịch vụ, nhưng dữ liệu trả về từ các node khác nhau có thể chưa phải mới nhất (tức là tồn tại một khoảng thời gian không nhất quán), sau đó sẽ được khắc phục bằng cơ chế sửa chữa sau để đạt được tính nhất quán cuối cùng (Eventual Consistency).

   Một số hệ thống tiêu biểu: Nhiều cơ sở dữ liệu NoSQL và kho lưu trữ KV phân tán, như Cassandra, DynamoDB (khi cấu hình tính nhất quán cuối cùng / nhất quán yếu), v.v.
   
   Kịch bản sử dụng: Các kịch bản đòi hỏi tính khả dụng cao và có thể chấp nhận sự không nhất quán dữ liệu trong thời gian ngắn, như số lượt thích trên mạng xã hội, phân tích log, bình luận, dữ liệu theo dõi hành vi người dùng (tracking), v.v.

> Lưu ý: DynamoDB của AWS hỗ trợ nhiều mô hình nhất quán, chủ yếu bao gồm **tính nhất quán cuối cùng (Eventual Consistency)** và **tính nhất quán mạnh (Strong Consistency)**, cũng như **tính nhất quán giao dịch (Transactional Consistency)** dùng cho thao tác trên nhiều item hoặc tác vụ. Global Tables còn có thể đạt được **tính nhất quán mạnh đa vùng (multi-region strong consistency)**, đảm bảo đọc được dữ liệu mới nhất trên toàn cầu.
> Việc sử dụng mô hình nhất quán nào chỉ cần cấu hình trên DynamoDB.


### Hạn chế của định lý CAP

Mặc dù định lý CAP cung cấp hướng dẫn lý thuyết quan trọng cho thiết kế hệ thống phân tán, nó cũng có một số hạn chế.

Thứ nhất, định nghĩa về "tính nhất quán" và "tính khả dụng" trong định lý CAP tương đối tuyệt đối hóa, trong khi ở hệ thống thực tế thường tồn tại vùng xám (sự đánh đổi linh hoạt).

Ví dụ: hệ thống có thể đảm bảo tính nhất quán mạnh trong phần lớn thời gian, chỉ hạ cấp xuống tính nhất quán yếu khi xảy ra phân vùng mạng; hoặc hệ thống có thể đảm bảo tính khả dụng cao trong hầu hết thời gian, chỉ giảm tốc độ phản hồi trong các tình huống cực đoan.

Thứ hai, định lý CAP chủ yếu xét đến một dạng lỗi duy nhất là phân vùng mạng, trong khi hệ thống phân tán thực tế còn đối mặt với nhiều tình huống phức tạp khác như node bị sập (crash), lệch đồng hồ (clock skew), độ trễ thông điệp, v.v.
Chính những điều này đã thúc đẩy sự ra đời và phát triển của các lý thuyết sau này như PACELC.

## 三、Lý thuyết BASE

### Giới thiệu lý thuyết BASE

Lý thuyết BASE là sự bổ sung và mở rộng cho hướng AP của định lý CAP. Nó cho chúng ta biết rằng sau khi từ bỏ tính nhất quán mạnh (C), hệ thống nên được thiết kế như thế nào để cung cấp dịch vụ "đủ tốt".

Lý thuyết này được đề xuất cho các hệ thống phân tán quy mô lớn, xuất phát từ thực tiễn kiến trúc của eBay. Nó nhấn mạnh vào tính khả dụng và khả năng chịu phân vùng, hy sinh tính nhất quán mạnh để đổi lấy hiệu năng, tính khả dụng và khả năng mở rộng.
Nhiều ứng dụng Internet như thương mại điện tử, mạng xã hội, game trực tuyến có yêu cầu về tính khả dụng và hiệu năng cao hơn nhiều so với tính nhất quán mạnh. Những ứng dụng này có thể chấp nhận sự không nhất quán dữ liệu trong thời gian ngắn, miễn là cuối cùng dữ liệu được đồng bộ chính xác. Lý thuyết BASE cung cấp nền tảng lý thuyết và hướng dẫn thiết kế cho nhóm ứng dụng này, giúp hệ thống đảm bảo khả dụng cơ bản đồng thời đạt được sự đồng bộ dữ liệu cuối cùng thông qua cơ chế nhất quán cuối cùng.

Ý nghĩa của BASE:

- **BA - Basically Available (Khả dụng cơ bản)**: Tổng thể hệ thống vẫn khả dụng; ngay cả khi một số node gặp sự cố, hệ thống phân tán vẫn có thể phản hồi yêu cầu trong phần lớn thời gian. Cho phép hạ cấp dịch vụ (degradation), giới hạn lưu lượng (rate limiting), hoặc một số tính năng tạm thời không khả dụng; không theo đuổi mức khả dụng tuyệt đối 100%.

- **S – Soft state (Trạng thái mềm)**: Trạng thái dữ liệu trong hệ thống có thể tồn tại "dữ liệu trạng thái trung gian" hoặc "dữ liệu trạng thái tạm thời", và trạng thái trung gian này không ảnh hưởng đến tính khả dụng tổng thể của hệ thống. Cho phép dữ liệu ở các bản sao khác nhau không nhất quán trong một khoảng thời gian và hội tụ dần về nhất quán theo thời gian.

- **E – Eventually consistent (Nhất quán cuối cùng)**: Đảm bảo rằng nếu không có thao tác ghi mới nào nữa, sau một khoảng thời gian đồng bộ dữ liệu, tất cả các bản sao cuối cùng sẽ đạt đến trạng thái nhất quán, dù trong quá trình đó có thể xảy ra không nhất quán. Khoảng thời gian này được gọi là "cửa sổ không nhất quán" (inconsistency window).

Các hệ thống tiêu biểu đã nêu ở trên bao gồm Cassandra, DynamoDB (cấu hình nhất quán cuối cùng / nhất quán yếu), v.v., và các kịch bản sử dụng yêu cầu tính khả dụng cao, hiệu năng cao nhưng chấp nhận dữ liệu không nhất quán tạm thời như số lượt thích trên mạng xã hội, phân tích log, bình luận, dữ liệu theo dõi hành vi người dùng, v.v.


### Kịch bản sử dụng

Lý thuyết BASE phù hợp với nhiều kịch bản nghiệp vụ thực tế.

Ví dụ:

Trong hệ thống phân phối nội dung (CDN), nội dung người dùng tải lên cần được đồng bộ tới các node biên (edge node) trên toàn thế giới; quá trình này vốn có độ trễ tự nhiên, nên áp dụng tính nhất quán cuối cùng là lựa chọn hợp lý.

Trong hệ thống mạng xã hội, các thao tác như đăng bài viết, thích, bình luận, cập nhật bảng tin có thể trả về thành công ngay lập tức, trong khi những người dùng khác có thể cần chờ vài giây mới nhìn thấy các cập nhật này.

Lý thuyết BASE không nhằm mục đích từ bỏ hoàn toàn tính nhất quán, mà cung cấp một chiến lược đánh đổi thực dụng hơn.
Trong ứng dụng thực tế, lập trình viên có thể căn cứ vào nhu cầu nghiệp vụ để kết hợp lý thuyết BASE với giao dịch ACID truyền thống: sử dụng đảm bảo nhất quán mạnh ở các khâu nghiệp vụ trọng yếu, và dùng nhất quán cuối cùng ở các khâu không trọng yếu để đổi lấy hiệu năng và tính khả dụng cao hơn.

## 四、Định lý PACELC

### Giới thiệu định lý PACELC

PACELC (được Daniel Abadi đề xuất năm 2010) là phần mở rộng và bổ sung cho CAP. Định lý này chỉ ra một vấn đề: CAP chỉ thảo luận về lựa chọn giữa C và A khi xảy ra phân vùng mạng (P), nhưng hệ thống phần lớn thời gian hoạt động trong trạng thái không có phân vùng mạng (tức là mạng bình thường) — vậy khi đó chúng ta đánh đổi như thế nào?

> PACELC là từ viết tắt của bốn khái niệm: "Partition (Phân vùng), Else (Nếu không), Latency (Độ trễ), Consistency (Tính nhất quán)".

Định lý PACELC bao gồm hai điểm quyết định, mô tả đầy đủ mối quan hệ đánh đổi của hệ thống phân tán trong hai tình huống. Định lý được phát biểu như sau:

- Phần PAC: Khi xảy ra phân vùng mạng (P), hệ thống phải lựa chọn giữa tính khả dụng (A) và tính nhất quán (C) — điểm này giống với CAP.

- Phần ELC: Ngược lại (Else, E), tức là trong điều kiện thông thường "không xảy ra phân vùng mạng", hệ thống phải lựa chọn giữa độ trễ (L, Latency) và tính nhất quán (C).

Nói cách khác, ngoài sự đánh đổi Tính khả dụng (A) vs Tính nhất quán (C) trong kịch bản lỗi, chúng ta còn phải cân nhắc Độ trễ (L) vs Tính nhất quán (C) trong điều kiện bình thường.

Định lý này chỉ ra rằng trong hệ thống phân tán, ngay cả ở điều kiện lý tưởng không có lỗi mạng, Tính nhất quán (C) vs Hiệu năng (độ trễ L) vẫn là một cặp mâu thuẫn bẩm sinh.

- Để đảm bảo tính nhất quán mạnh, bắt buộc phải tăng giao tiếp và điều phối giữa các node, điều này tất yếu làm tăng thời gian phản hồi của yêu cầu (độ trễ cao). Ví dụ: bạn có thể bắt buộc thao tác ghi phải đồng bộ tới đa số bản sao mới trả về thành công để có tính nhất quán mạnh hơn, nhưng độ trễ sẽ cao hơn.

- Để theo đuổi độ trễ thấp, có thể cần giảm điều phối giữa các node và cho phép sao chép dữ liệu bất đồng bộ (asynchronous replication), điều này hy sinh tính nhất quán. Ví dụ: cho phép thao tác ghi chỉ cần thành công trên node cục bộ / một số ít bản sao rồi trả về ngay, sau đó mới sao chép bất đồng bộ ở chế độ nền — độ trễ thấp hơn, nhưng tính nhất quán yếu đi.


### Phân loại và kịch bản sử dụng

Dựa theo PACELC, có thể phân loại cơ sở dữ liệu một cách chi tiết hơn:

1. **PC/EC** (ưu tiên nhất quán cả khi có và không có phân vùng): Khi xảy ra phân vùng (P) chọn nhất quán (C), và khi không có phân vùng (E) cũng chọn nhất quán (C). Tức là **luôn ưu tiên đảm bảo tính nhất quán**.
    - **Kịch bản cơ sở dữ liệu**: Các hệ thống CP truyền thống như etcd, HBase, BigTable. Chúng theo đuổi đảm bảo tính nhất quán mạnh nhất, và thường có độ trễ cao hơn.
        
2. **PC/EL** (ưu tiên nhất quán khi có phân vùng, ưu tiên độ trễ thấp khi không có phân vùng): Khi xảy ra phân vùng (P) chọn nhất quán (C), nhưng khi không có phân vùng (E) chọn độ trễ thấp (L). Đây là một sự kết hợp thú vị: trong điều kiện bình thường, hệ thống tối ưu để giảm độ trễ (chẳng hạn đọc từ node chủ), nhưng vào thời điểm then chốt (khi có phân vùng) vẫn đảm bảo tính nhất quán.
    - **Kịch bản cơ sở dữ liệu**: MongoDB (nhất quán có thể điều chỉnh), Redis (chế độ master-slave), và Google Spanner trong điều kiện bình thường cũng hướng đến độ trễ thấp đồng thời đảm bảo tính nhất quán mạnh nhờ công nghệ như TrueTime.
        
3. **PA/EL** (ưu tiên khả dụng khi có phân vùng, ưu tiên độ trễ thấp khi không có phân vùng): Khi xảy ra phân vùng (P) chọn khả dụng (A), và khi không có phân vùng (E) chọn độ trễ thấp (L). Tức là **luôn ưu tiên đảm bảo tính khả dụng và độ trễ thấp**.
    - **Kịch bản cơ sở dữ liệu**: DynamoDB (có thể cấu hình), Cassandra, Voldemort. Đây là các hệ thống AP điển hình, đánh đổi tính nhất quán để đạt tính khả dụng và hiệu năng cực cao, nhưng có thể trả về dữ liệu hơi cũ.

4. **PA/EC** (ưu tiên khả dụng khi có phân vùng, ưu tiên nhất quán khi không có phân vùng): Tồn tại về mặt lý thuyết nhưng ít gặp trong thực tế. Vì nếu ngay cả khi không có phân vùng hệ thống đã đảm bảo tính nhất quán mạnh (EC), thì khi có phân vùng thường rất khó đạt được tính khả dụng thực sự (PA). Sự kết hợp này khá hiếm do nó đòi hỏi hệ thống áp dụng chiến lược hoàn toàn khác nhau giữa trạng thái bình thường và bất thường, làm tăng độ phức tạp triển khai.


## 五、Tổng kết và so sánh

So sánh nhanh khi đặt cùng với ACID.

| **Lý thuyết** | **Trọng tâm cốt lõi** | **Tư tưởng chính** | **Lĩnh vực áp dụng** | **Ghi chú** |
| ---------- | --------- | ---------------------------- | ------------------- | ------------------------- |
| **ACID** | Giao dịch cơ sở dữ liệu truyền thống | Tính nhất quán mạnh, thà thất bại còn hơn để dữ liệu bẩn (dirty data). | Hệ thống lõi ngân hàng, ERP | CSDL quan hệ MySQL/PostgreSQL |
| **CAP** | Sự đánh đổi khi phân vùng mạng | Khi phân vùng xảy ra, bạn muốn dữ liệu chuẩn (CP) hay dịch vụ thông suốt (AP)? | Cơ sở lựa chọn kiến trúc hệ thống phân tán | "Chọn 1 trong 2" (thực tế là P bắt buộc chọn, C/A chọn 1 trong 2) |
| **PACELC** | Sự đánh đổi toàn chu kỳ | Khi phân vùng xét CAP; khi không phân vùng, bạn muốn nhanh (L) hay chuẩn (C)? | Cân nhắc tối ưu cho hệ thống nhạy cảm về hiệu năng | "Độ trễ (nhanh) hay Nhất quán?" |
| **BASE** | Tính khả dụng cho Internet | Từ bỏ tính nhất quán mạnh, theo đuổi tính khả dụng cao và nhất quán cuối cùng. | Một số hệ thống thương mại điện tử, mạng xã hội, dữ liệu lớn (log) | Tính nhất quán cuối cùng (Eventual Consistency) |


## 六、Phân loại các mô hình tính nhất quán phân tán

Tùy theo mức độ chặt chẽ của tính nhất quán, các mô hình tính nhất quán phân tán có thể được phân loại sơ bộ thành **mô hình tính nhất quán mạnh (Strong Consistency Models)**, **mô hình tính nhất quán yếu (Weak Consistency Models)** và **mô hình tính nhất quán cuối cùng (Eventual Consistency Models)** (mô hình cuối thường được xem là một tập con của tính nhất quán yếu).

### Mô hình tính nhất quán mạnh (Strong Consistency Models)

Mô hình tính nhất quán mạnh yêu cầu hệ thống hoạt động giống như một node duy nhất: mọi thao tác đều hiển thị ngay lập tức và tuân theo thứ tự nghiêm ngặt. Mô hình này cung cấp độ chính xác dữ liệu cao, nhưng thường cần cơ chế đồng bộ dữ liệu khiến độ trễ cao và tính khả dụng thấp hơn.

Có thể chia tiếp thành mô hình tính nhất quán tuyến tính (Linearizability) và mô hình tính nhất quán tuần tự (Sequential Consistency).

1. **Mô hình tính nhất quán tuyến tính (Linearizability)**

Tính nhất quán tuyến tính là mô hình nhất quán mạnh nhất: mọi thao tác đều có một thứ tự thời gian thực duy nhất toàn cục (real-time order), mỗi thao tác dường như được thực thi hoàn tất một cách nguyên tử tại một thời điểm đơn lẻ, và thứ tự thao tác phải phù hợp với thứ tự trước–sau trong thời gian thực. Giống như chỉ có một cỗ máy thời gian toàn cục, tất cả các thao tác được sắp xếp theo "thời gian tuyệt đối". Thao tác đọc luôn trả về kết quả của thao tác ghi mới nhất. Ví dụ: khóa phân tán (distributed lock), Google Spanner.

Đặc điểm: thứ tự thời gian toàn cục nhất quán, độ trễ cao, chi phí triển khai cao.


2. **Mô hình tính nhất quán tuần tự (Sequential Consistency)**

Mô hình này yếu hơn một chút so với tính nhất quán tuyến tính.

Trong tính nhất quán tuần tự, tất cả các thao tác được thực thi theo thứ tự chương trình (program order) — nghĩa là mọi bộ xử lý đều nhìn thấy cùng một thứ tự ghi, và thứ tự thao tác của từng bộ xử lý phù hợp với thứ tự chương trình của nó, nhưng không bắt buộc phải trùng khớp với thứ tự thời gian thực tuyệt đối.

Ví dụ: A ghi X=1 trước, sau đó ghi Y=2; các node khác có thể mất một lúc mới thấy, nhưng thứ tự mà chúng nhìn thấy chắc chắn là X=1 trước rồi mới đến Y=2, tuyệt đối không bị đảo ngược. Ví dụ: mô hình bộ nhớ Java (`volatile`).

Điểm khác biệt so với mô hình tính nhất quán tuyến tính: không yêu cầu khớp với thứ tự thời gian thực, có thể thực thi theo một thứ tự toàn cục nào đó.


### Mô hình tính nhất quán yếu (Weak Consistency Models)

Mô hình tính nhất quán yếu nới lỏng yêu cầu của tính nhất quán mạnh, cho phép không nhất quán tạm thời để đổi lấy hiệu năng và tính khả dụng tốt hơn. Mô hình này không đảm bảo tính hiển thị ngay lập tức, nhưng cung cấp một số đảm bảo cụ thể.

Phân loại như sau:

1. **Tính nhất quán nhân quả (Causal Consistency)**

Tính nhất quán nhân quả yêu cầu các thao tác có quan hệ nhân quả phải giữ nguyên thứ tự, còn các thao tác không có quan hệ nhân quả có thể bị đảo thứ tự.

Ví dụ: nếu thao tác A và B có quan hệ nhân quả (chẳng hạn B là bình luận trả lời A), thì mọi node bắt buộc phải thấy A trước rồi mới thấy B.
Nếu không có quan hệ nhân quả (đồng thời), các node có thể thấy thứ tự khác nhau; các thao tác không liên quan có thể bị xáo trộn. Ví dụ: hệ thống bình luận trên mạng xã hội.


2. **Tính nhất quán phiên (Session Consistency)**

Duy trì tính nhất quán trong phạm vi một phiên duy nhất (chẳng hạn kết nối của một client). Ví dụ: một client cụ thể sẽ nhìn thấy kết quả của mọi thao tác ghi của chính mình trong phiên đó, trong khi giữa các phiên khác nhau vẫn có thể có sự không nhất quán.


3. **Tính nhất quán đơn điệu (Monotonic Consistency)**

Nói chặt chẽ thì tính nhất quán đơn điệu là một nhóm **các đảm bảo nhất quán (Guarantees)**.

- **Tính nhất quán đọc đơn điệu (Monotonic Reads Consistency — không bao giờ đọc lùi về dữ liệu cũ hơn)**: Nếu một người dùng đã đọc phiên bản mới của một dữ liệu, các lần đọc sau đó của người đó tuyệt đối không bao giờ nhìn thấy phiên bản cũ hơn. Ví dụ: qua nhiều lần đọc, phiên bản dữ liệu chỉ có thể giữ nguyên hoặc mới hơn, không lùi về phiên bản trước đó.

- **Tính nhất quán ghi đơn điệu (Monotonic Writes Consistency — ghi có thứ tự)**: Nhiều thao tác ghi của cùng một người dùng được thực thi theo đúng thứ tự chúng được khởi tạo, không xảy ra tình trạng đảo thứ tự. Đảm bảo này giúp tuần tự hóa các thao tác ghi, ngăn ngừa dữ liệu bất thường do ghi đồng thời.


### Mô hình tính nhất quán cuối cùng (Eventual Consistency Models)

Mô hình tính nhất quán cuối cùng là một dạng đặc biệt của tính nhất quán yếu: nó không đảm bảo tính nhất quán ở bất kỳ trạng thái trung gian nào, nhưng cam kết rằng nếu hệ thống không còn cập nhật mới nữa, dữ liệu cuối cùng sẽ hội tụ về trạng thái nhất quán. Đây là mô hình phổ biến nhất trong các hệ thống phân tán (như cơ sở dữ liệu NoSQL), nhấn mạnh vào tính khả dụng và khả năng chịu phân vùng (tham khảo định lý CAP).

1. **Tính nhất quán cuối cùng cơ bản**

Trong trường hợp không có cập nhật mới, cuối cùng mọi thao tác đọc đều trả về cùng một giá trị.

Khoảng thời gian của cửa sổ không nhất quán trung gian có thể kéo dài từ vài giây đến vài phút.

Các kịch bản tiêu biểu: hệ thống DNS, phân phối nội dung CDN, cơ sở dữ liệu Cassandra.


2. **Tính nhất quán đọc lại dữ liệu mình vừa ghi (Read-Your-Writes Consistency)**

Read-Your-Writes là một mô hình nhất quán cấp độ phiên (session-level), đảm bảo rằng sau khi người dùng gửi một thao tác ghi, họ luôn có thể đọc lại chính dữ liệu mình vừa ghi.

Mô hình này rất quan trọng đối với trải nghiệm người dùng, vì người dùng thường kỳ vọng nhìn thấy ngay kết quả thao tác vừa thực hiện, ngay cả khi hệ thống ở các phần khác có thể chưa hoàn toàn nhất quán. Ví dụ: khi người dùng cập nhật ảnh đại diện rồi tải lại trang ngay lập tức, họ phải thấy ảnh mới; khi đăng một bài viết rồi tải lại timeline, họ phải thấy ngay bài viết đó.


## 七、Tổng kết

Lý thuyết tính nhất quán phân tán là nền tảng lý thuyết để thiết kế và triển khai các hệ thống phân tán đáng tin cậy.

Định lý CAP chỉ ra mâu thuẫn không thể dung hòa giữa tính nhất quán và tính khả dụng, cung cấp nguyên tắc hướng dẫn quan trọng cho thiết kế kiến trúc hệ thống.

Lý thuyết BASE đưa ra giải pháp thay thế thực dụng: thông qua khả dụng cơ bản, trạng thái mềm và tính nhất quán cuối cùng, cho phép hệ thống đảm bảo các chức năng cốt lõi luôn khả dụng đồng thời đạt được sự nhất quán dữ liệu cuối cùng qua cơ chế đồng bộ bất đồng bộ.

Định lý PACELC mở rộng thêm định lý CAP bằng cách đưa sự đánh đổi giữa độ trễ và tính nhất quán trong vận hành bình thường vào cân nhắc, cung cấp hướng dẫn thiết kế hệ thống phân tán toàn diện hơn.

Các mô hình nhất quán trải dài từ nhất quán mạnh đến nhất quán cuối cùng, tạo nên phổ lựa chọn phù hợp với nhiều kịch bản khác nhau. Tính nhất quán mạnh cung cấp đảm bảo cao nhất nhưng hiệu năng và tính khả dụng tương đối thấp;

tính nhất quán cuối cùng mang lại hiệu năng và tính khả dụng tốt nhất nhưng đòi hỏi tầng nghiệp vụ tự xử lý các tình huống dữ liệu chưa nhất quán. Các mô hình như nhất quán nhân quả, đọc lại dữ liệu mình vừa ghi (Read-Your-Writes), đọc đơn điệu (Monotonic Reads), v.v. cung cấp các đảm bảo nhất quán ở những chiều khác nhau để đáp ứng nhu cầu đa dạng.

Trong thiết kế hệ thống thực tế, cần căn cứ vào nhu cầu nghiệp vụ, yêu cầu hiệu năng và độ phức tạp hệ thống để chọn chiến lược nhất quán phù hợp. Các thành phần khác nhau trong cùng một hệ thống có thể áp dụng chiến lược khác nhau: nghiệp vụ trọng yếu dùng nhất quán mạnh, nghiệp vụ không trọng yếu dùng nhất quán cuối cùng để đổi lấy hiệu năng.

Thứ nhất là nhu cầu nghiệp vụ: các kịch bản khác nhau đòi hỏi mức nhất quán khác nhau. Hệ thống giao dịch tài chính cần nhất quán mạnh, trong khi bảng tin (feed) của mạng xã hội có thể chấp nhận nhất quán cuối cùng. Thứ hai là yêu cầu hiệu năng: tính nhất quán mạnh hơn thường kéo theo độ trễ cao hơn và thông lượng (throughput) thấp hơn, do đó cần tìm điểm cân bằng giữa nhất quán và hiệu năng. Thứ ba là độ phức tạp hệ thống: mô hình nhất quán mạnh hơn thường đòi hỏi giao thức phức tạp hơn và chi phí điều phối lớn hơn.

Hệ thống cache phân tán là một kịch bản ứng dụng quan trọng của lý thuyết tính nhất quán. Mục tiêu của hệ thống cache là cung cấp phản hồi nhanh đồng thời cố gắng hết sức đảm bảo tính nhất quán dữ liệu. Redis Cluster sử dụng cơ chế sao chép bất đồng bộ: sau khi ghi dữ liệu vào node chủ (master), nó đồng bộ bất đồng bộ sang node phụ (replica/slave). Thiết kế này đảm bảo hiệu năng ghi ở node chủ, nhưng có thể gây không nhất quán tạm thời. Khi chuyển đổi dự phòng (failover) từ master sang replica, các thao tác ghi gần nhất có thể bị mất. Redis cung cấp lệnh `WAIT` như một tùy chọn sao chép đồng bộ, cho phép người dùng ép chờ số lượng replica chỉ định xác nhận hoàn tất sao chép.

Các cơ sở dữ liệu và hệ thống lưu trữ phân tán hiện đại thường cung cấp nhiều mức độ nhất quán, giúp lập trình viên linh hoạt đánh đổi giữa nhất quán và hiệu năng để xây dựng hệ thống vừa đáng tin cậy vừa hiệu quả. Ví dụ: Amazon DynamoDB cung cấp ba tùy chọn gồm nhất quán mạnh, nhất quán cuối cùng và nhất quán giao dịch; Apache Cassandra cung cấp nhiều mức nhất quán như QUORUM, ALL, LOCAL_QUORUM, v.v. Sự linh hoạt này cho phép lập trình viên lựa chọn mức nhất quán phù hợp cho từng thao tác cụ thể, đạt được sự cân bằng tối ưu giữa hiệu năng và tính đúng đắn.


## Tham khảo

- https://en.wikipedia.org/wiki/CAP_theorem Định lý CAP
- https://zh.wikipedia.org/wiki/CAP%E5%AE%9A%E7%90%86 Định lý CAP
- https://people.eecs.berkeley.edu/~brewer/cs262b-2004/PODC-keynote.pdf Bản gốc giả thuyết định lý CAP
- https://queue.acm.org/detail.cfm?id=1394128 Base: An Acid Alternative
- https://en.wikipedia.org/wiki/PACELC_theorem PACELC
- https://aws.amazon.com/cn/dynamodb/
- https://aws.amazon.com/cn/nosql/
- https://cassandra.apache.org/doc/latest/
