## 一、Kịch bản người dùng chuyển tiền

Tài khoản người dùng A có 2200 tệ, tài khoản người dùng B có 1600 tệ. Bây giờ người dùng A chuyển cho người dùng B 200 tệ, các bước thực thi đúng là:

1. Người dùng A: số dư của A = 2200 - 200

2. Người dùng B: số dư của B = 1600 + 200

- Nếu các bước chuyển tiền trên thực thi hoàn tất chính xác, thì số dư hiện tại của A là 2000 tệ, số dư hiện tại của B là 1800 tệ.

- Nếu các bước chuyển tiền trên không thực thi hoàn tất chính xác thì sao? Ví dụ khi gặp tình huống bất thường, số dư của A đã bị trừ 200 tệ, nhưng số dư của B lại chưa được cộng 200 tệ. Lúc này số dư của A là 2000 tệ, số dư của B vẫn là 1600 tệ. Cả số dư của A và B đều bị sai.

Người dùng A đã chuyển tiền và bị trừ số dư, nhưng B lại không nhận được tiền. Tình huống này chắc chắn gây phiền toái cho người dùng, buộc họ phải gọi điện cho ngân hàng để hỏi chuyện gì đã xảy ra.

Tại sao lại xuất hiện tình huống này?

Trong các bước thao tác chuyển tiền có 2 bước:

> 1. Người dùng A chuyển tiền  2. Người dùng B nhận tiền

Theo cách hiểu thông thường thì 2 bước này không có vấn đề gì lớn, nhưng xét dưới góc độ thực thi phần mềm máy tính, việc trừ tiền của A và cộng tiền của B là 2 hành động khác nhau, vì vậy hành động trừ tiền của A có thể thành công hoặc thất bại, và B cũng tương tự. Bởi vì chương trình và mạng luôn có thể xảy ra nhiều loại sự cố bất thường khác nhau.

> Loại thao tác gồm nhiều bước trong đời sống như thế này, trong phần mềm chúng ta cần coi chúng như một thể thống nhất để thực thi: kết quả hoặc là tất cả đều thành công, hoặc là tất cả đều thất bại.

Với ví dụ chuyển tiền ở trên, "tất cả đều thành công" nghĩa là `trừ tiền A và cộng tiền B` đều thành công. "Tất cả đều thất bại" nghĩa là `trừ tiền A và cộng tiền B` đều thất bại, A hoàn tác (rollback) về số dư ban đầu, số dư của B không tăng không giảm. (Số dư A + Số dư B) = tổng số tiền, và tổng số tiền trước và sau khi chuyển không thay đổi.

> Thao tác trừ tiền A và cộng tiền B được coi là một thao tác thống nhất, một thao tác nguyên tử (atomic) không thể chia cắt. Trong phần mềm máy tính, chúng ta gọi loại thao tác này là giao dịch (Transaction).

## 二、Giao dịch (Transaction) là gì?

Kịch bản thảo luận ở trên đã dẫn ra câu hỏi: giao dịch là gì?

> Giao dịch là việc "gộp" nhiều thao tác trong chương trình (ví dụ nhiều thao tác đọc, ghi, v.v.) lại thành một đơn vị thao tác logic thống nhất. Tất cả các thao tác đọc và ghi trong toàn bộ đơn vị logic đó được thực thi như một khối duy nhất, không thể chia cắt — gọi là giao dịch (Transaction). Giao dịch hoặc là thành công toàn bộ, hoặc là thất bại toàn bộ (hủy bỏ hoặc hoàn tác/rollback).

Nếu thao tác giao dịch thất bại, không cần lo lắng về tình huống một phần thao tác bên trong bị lỗi; khi lỗi cục bộ xảy ra, giao dịch có thể rollback để khôi phục về trạng thái dữ liệu ban đầu.

## 三、Đặc tính ACID của giao dịch

Khi nhắc đến giao dịch cơ sở dữ liệu, người ta thường đề cập đến 4 đặc tính ACID. Bốn đặc tính này được Theo Härder và Andreas Reuter định nghĩa năm 1983 nhằm mô tả chính xác cơ chế chịu lỗi của cơ sở dữ liệu.

Tuy nhiên, mỗi hệ quản trị cơ sở dữ liệu lại triển khai ACID theo những cách không hoàn toàn giống nhau. Khi một hệ thống tuyên bố hỗ trợ giao dịch hoặc "tương thích ACID", trên thực tế chúng ta không thể chắc chắn tuyệt đối nó cung cấp những đảm bảo nào nếu không xem kỹ tài liệu hoặc mã nguồn.

Mức cô lập giao dịch mặc định của InnoDB là Repeatable Read (đọc lặp lại), không thỏa mãn hoàn toàn tính cô lập (Isolation); mức cô lập mặc định của Oracle là Read Committed (đọc đã cam kết), cũng không thỏa mãn hoàn toàn tính cô lập. Vì đôi khi việc thỏa mãn tuyệt đối có thể gây vấn đề hiệu năng, nên luôn có sự đánh đổi.

Dưới đây là ý nghĩa cụ thể của ACID:

- C (Consistency) — Tính nhất quán: Khi giao dịch bắt đầu và kết thúc, dữ liệu ở trạng thái nhất quán. Ví dụ như kịch bản chuyển tiền ở trên, tổng số tiền (dữ liệu) trước và sau khi chuyển không thay đổi, giữ được sự nhất quán trước sau.

  Có người cho rằng tính nhất quán chính là mục tiêu của ACID: chỉ cần đảm bảo được tính nguyên tử (Atomicity), tính cô lập (Isolation) và tính bền vững (Durability) thì sẽ đảm bảo được tính nhất quán của dữ liệu.

  Cơ sở dữ liệu cung cấp một số ràng buộc nhất quán như khóa chính (Primary Key), chỉ mục duy nhất (Unique Index), v.v. Tuy nhiên đối với tính nhất quán dữ liệu nghiệp vụ, cơ sở dữ liệu không hỗ trợ tốt mà cần do tầng ứng dụng tự đảm bảo.

- A (Atomicity) — Tính nguyên tử: Nguyên tử thường chỉ phần tử nhỏ nhất không thể chia cắt. Tất cả các thao tác ghi dữ liệu trong một giao dịch được thực thi như một thao tác đơn lẻ, không thể chia cắt: hoặc tất cả thành công, hoặc tất cả thất bại (hủy bỏ hoặc rollback).

  Tính nguyên tử trong ACID không nói về tính đồng thời (concurrency) của nhiều thao tác; nó không mô tả điều gì xảy ra khi nhiều luồng (thread) cùng truy cập một dữ liệu — điều đó thuộc phạm vi của tính cô lập (Isolation). Tính nguyên tử mô tả tình huống khi client gửi yêu cầu gồm nhiều thao tác ghi và gặp sự cố hệ thống sau khi mới ghi được một phần (như tiến trình bị crash, mạng bị ngắt, đầy đĩa, v.v.). Ở đây, tính nguyên tử gom nhiều thao tác ghi thành một khối thống nhất: nếu gặp lỗi khiến giao dịch không thể commit, giao dịch sẽ bị hủy và cơ sở dữ liệu phải loại bỏ hoặc hoàn tác các thay đổi đã thực hiện cục bộ.

- I (Isolation) — Tính cô lập: Khi xử lý, giao dịch đảm bảo các thao tác dữ liệu độc lập với nhau; trạng thái trung gian của giao dịch không hiển thị với các giao dịch khác.

  Tính cô lập ở đây có nghĩa là nhiều giao dịch chạy đồng thời phải độc lập và cô lập lẫn nhau. Giáo trình cơ sở dữ liệu kinh điển định nghĩa tính cô lập là tính khả tuần tự (Serializability — thực thi lần lượt từng cái một). Nhưng trong thực tế, Serializability có vấn đề về hiệu năng. Ví dụ, Oracle 11g tuyên bố có tính năng "Serializable", nhưng bản chất lại là Snapshot Isolation — một đảm bảo yếu hơn Serializability.

- D (Durability) — Tính bền vững: Giao dịch phải đảm bảo mọi dữ liệu đã commit thành công đều được lưu trữ bền vững; ngay cả khi xảy ra sự cố cũng không bị mất dữ liệu.

  Cơ sở dữ liệu đảm bảo rằng một khi giao dịch đã commit thành công, dù gặp lỗi phần cứng hay crash cơ sở dữ liệu, dữ liệu do giao dịch ghi vào vẫn không bị mất.

## 四、Giao dịch trong MySQL

### Giới thiệu giao dịch trong MySQL

Khái niệm giao dịch thực tế bắt nguồn sớm nhất từ các hệ thống cơ sở dữ liệu.

Hệ thống xử lý giao dịch giúp lập trình viên ứng dụng tập trung viết mã nghiệp vụ mà không phải bận tâm đến các chi tiết phức tạp của quản lý giao dịch.

Trong các cơ sở dữ liệu quan hệ như MySQL, giao dịch là phương tiện quan trọng để đảm bảo tính nhất quán trạng thái dữ liệu.

Trong MySQL, một giao dịch có thể bao gồm nhiều câu lệnh SQL; các câu lệnh này được xem như một thể thống nhất, hoặc đều thực thi thành công hoặc đều thất bại.

Các storage engine hỗ trợ giao dịch trong MySQL gồm InnoDB, NDB Cluster, v.v., trong đó InnoDB được sử dụng rộng rãi nhất; storage engine MyISAM không hỗ trợ giao dịch. Tầng server của MySQL không tự triển khai giao dịch.

Xử lý giao dịch trong MySQL sử dụng các câu lệnh sau:

> START TRANSACTION/BEGIN : bắt đầu một giao dịch
>
> ROLLBACK : hoàn tác một giao dịch
>
> COMMIT : xác nhận (commit) giao dịch

Tất nhiên chúng ta cũng có thể thiết lập chế độ tự động commit (autocommit) của giao dịch MySQL:

- **SET AUTOCOMMIT=0** tắt tự động commit
- **SET AUTOCOMMIT=1** bật tự động commit

### Cách MySQL triển khai ACID cho giao dịch

Trong MySQL, hãy phân tích cách storage engine InnoDB triển khai ACID.

1. **Tính cô lập (Isolation)**

Tính cô lập được triển khai thông qua các cơ chế khóa (lock) khác nhau và MVCC (Multi-Version Concurrency Control — kiểm soát đồng thời đa phiên bản) để cô lập giữa các giao dịch và đảm bảo đồng thời an toàn. MVCC giải quyết hiện tượng đọc không lặp lại (Non-repeatable Read) hoặc hiện thực hóa đọc lặp lại (Repeatable Read). Ngoài ra một số cơ chế còn dùng snapshot hoặc kết hợp với snapshot.

MySQL có 4 mức cô lập: **READ UNCOMMITTED (đọc chưa cam kết)**, **READ COMMITTED (đọc đã cam kết)**, **REPEATABLE READ (đọc lặp lại)**, **SERIALIZABLE (tuần tự hóa)**.



Các mức cô lập giao dịch nhằm giải quyết những vấn đề gì?

1. **Đọc bẩn (Dirty Read)**

   Đọc bẩn là việc đọc phải dữ liệu chưa được commit của giao dịch khác. Dữ liệu chưa commit có thể bị rollback, nghĩa là cuối cùng có thể không hề tồn tại trong cơ sở dữ liệu — đó chính là đọc bẩn.

2. **Đọc lặp lại (Repeatable Read)**

   Trong phạm vi một giao dịch, dữ liệu đọc được ở lần đầu tiên và dữ liệu cùng lô đọc được ở bất kỳ thời điểm nào trước khi giao dịch kết thúc đều giống nhau. Điều này thường áp dụng với thao tác cập nhật dữ liệu.

3. **Đọc không lặp lại (Non-repeatable Read)**

   Trái ngược với **Repeatable Read** ở trên, trong cùng một giao dịch, dữ liệu cùng lô đọc được ở các thời điểm khác nhau có thể khác nhau do bị ảnh hưởng bởi giao dịch khác (ví dụ giao dịch khác đã sửa đổi và commit dữ liệu đó). Điều này thường xảy ra với thao tác cập nhật.

4. **Đọc bóng ma (Phantom Read)**

   Đọc bóng ma liên quan đến thao tác chèn (insert) dữ liệu.

   Ví dụ có 2 giao dịch A và B: giao dịch A sửa đổi một nhóm dữ liệu nhưng chưa commit; lúc này giao dịch B chèn thêm bản ghi giống với dữ liệu trước khi A sửa và B commit trước A. Sau đó trong giao dịch A truy vấn lại, sẽ thấy dữ liệu vừa sửa dường như không có tác dụng, như thể chưa từng sửa, nhưng thực tế đó là dữ liệu do giao dịch B vừa chèn vào. Hiện tượng này khiến người dùng có cảm giác như gặp ảo giác — đó là đọc bóng ma (Phantom Read).

Cô lập giao dịch là nhằm giải quyết 3 vấn đề nêu trên: Dirty Read, Non-repeatable Read và Phantom Read. Bảng dưới đây thể hiện 4 mức cô lập có giải quyết được 3 vấn đề này hay không:

| Mức cô lập | Dirty Read | Non-repeatable Read | Phantom Read |
| -------- | ------ | ---------- | ------ |
| Read Uncommitted | Có thể | Có thể | Có thể |
| Read Committed | Không thể | Có thể | Có thể |
| Repeatable Read | Không thể | Không thể | Có thể |
| Serializable | Không thể | Không thể | Không thể |

Giải thích bảng:

> **Có thể** - Có khả năng xảy ra vấn đề. Ví dụ mức cô lập Read Uncommitted có thể xảy ra vấn đề Dirty Read.
>
> **Không thể** - Không xảy ra vấn đề. Ví dụ mức cô lập Read Committed không xảy ra vấn đề Dirty Read.

Serializable có mức cô lập cao nhất và giải quyết được cả 3 vấn đề: Dirty Read, Non-repeatable Read, Phantom Read. Các mức cô lập khác chỉ giải quyết được một phần hoặc không giải quyết được vấn đề nào.



> Chuẩn bị cho phần tiếp theo: Storage engine InnoDB cung cấp hai loại log giao dịch: `redo log` (log làm lại) và `undo log` (log hoàn tác). MySQL Server cung cấp `binlog`.

2. **Tính nguyên tử (Atomicity)**

`undo log` đảm bảo tính nguyên tử của giao dịch. Nó ghi lại thông tin cần thiết để rollback về trạng thái trước khi giao dịch bắt đầu. Khi giao dịch thất bại và cần rollback, có thể dùng `undo log` để hoàn tác các câu lệnh SQL đã thực thi: commit là thao tác xuôi (`->`), còn rollback là thao tác ngược (`<-`).



3. **Tính bền vững (Durability)**

Tính bền vững nghĩa là các thao tác giao dịch cuối cùng phải được lưu bền vững vào cơ sở dữ liệu. Tính bền vững được đảm bảo bởi `bộ nhớ + redo log`: storage engine InnoDB của MySQL khi sửa đổi dữ liệu sẽ đồng thời ghi lại thao tác này vào bộ nhớ và `redo log`; khi xảy ra crash có thể khôi phục dữ liệu từ `redo log`.

`redo log` ghi lại dữ liệu sau khi giao dịch commit, dùng để khôi phục các bản cập nhật của giao dịch đã thành công nhưng chưa kịp ghi xuống data file.

> Nếu cả tính nguyên tử, tính cô lập và tính bền vững đều được hiện thực hóa, thì tính nhất quán cũng được đảm bảo.



Một câu hỏi: sự khác nhau giữa `redo log` và `undo log` là gì?

- `undo log` ghi lại trạng thái dữ liệu trước khi giao dịch bắt đầu (giá trị trước khi cập nhật)
- `redo log` ghi lại trạng thái dữ liệu sau khi giao dịch hoàn tất (giá trị sau khi cập nhật)

Nếu hệ thống bị crash trước khi giao dịch commit, sau khi khởi động lại sẽ rollback giao dịch qua `undo log`; nếu crash xảy ra sau khi giao dịch commit, sau khi khởi động lại sẽ khôi phục giao dịch qua `redo log`.

Hãy xem hình minh họa sau:

![image-20230705173540921](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018258-1200035021.png)

Trên đây là giới thiệu và phân tích sơ lược nguyên lý triển khai AID trong MySQL.

Để hiểu sâu hơn về nguyên lý, bạn có thể tham khảo [《Kiến trúc Phượng Hoàng》- Giao dịch cục bộ](http://icyfenix.cn/architect-perspective/general-architecture/transaction/local.html).

## 五、Giao dịch cục bộ (Local Transaction)

Giao dịch trong MySQL còn được gọi là **giao dịch cục bộ (Local Transaction)**, một số tài liệu cũng dịch là giao dịch nội bộ.

Về sau khi nghiệp vụ phát triển mở rộng và xây dựng hệ thống phân tán, nhiều vấn đề mới xuất hiện. Để xây dựng hệ thống phân tán có khả năng chịu lỗi (fault-tolerant), một trong những kỹ thuật đảm bảo là **giao dịch phân tán (Distributed Transaction)**, sẽ được thảo luận ở phần tiếp theo.

Thực tế còn có khái niệm khác: đối ứng với giao dịch cục bộ là **giao dịch toàn cục (Global Transaction)**. Giao dịch cục bộ là giao dịch chỉ thao tác trên một tài nguyên dữ liệu duy nhất và không cần trình quản lý giao dịch toàn cục điều phối.

Giao dịch cục bộ là giải pháp giao dịch cơ bản nhất, phù hợp với kịch bản một dịch vụ sử dụng một nguồn dữ liệu duy nhất.

![image-20230704140901046](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018264-1453064893.png)

​                            (Giao dịch cục bộ)

Trong khi đó, giao dịch phân tán phải giải quyết kịch bản nhiều dịch vụ và nhiều nguồn dữ liệu. Ví dụ trong kiến trúc microservices thương mại điện tử phổ biến, dịch vụ mua sắm (`shopping-service`) bao gồm dịch vụ đơn hàng (`order-service`) và dịch vụ tồn kho (`inventory-service`), khi đó có thể phát sinh giao dịch phân tán:

![image-20230704143020383](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018390-866359220.png)



Đối với giao dịch cục bộ, các ngôn ngữ lập trình đều đóng gói giao diện giao dịch do cơ sở dữ liệu cung cấp để ứng dụng sử dụng.

Trong ngôn ngữ Go, thao tác giao dịch MySQL cung cấp 3 hàm:

```go
// 开始事务
func (db *DB) Begin() (*Tx, error)
// 回滚事务
func (tx *Tx) Rollback() error
// 提交事务
func (tx *Tx) Commit() error
```
Ví dụ mã đơn giản:
```go
// sqlx 对事务的操作，github.com/jmoiron/sqlx
database, err := sqlx.Open()
conn, err := database.Begin()
res, err := conn.Exec()
if err != nil {
   conn.Rollback()
   return
}
res, err = conn.Exec()
conn.Commit()
```

Trong ngôn ngữ JAVA, JDBC đóng gói thao tác giao dịch cơ sở dữ liệu; ví dụ mã giao dịch JDBC:

```java
Connection conn = openConnection();
try {
    // 关闭自动提交:
    conn.setAutoCommit(false);
    // 执行多条SQL语句:
    insert(); update(); delete();
    // 提交事务:
    conn.commit();
} catch (SQLException e) {
    // 回滚事务:
    conn.rollback();
} finally {
    conn.setAutoCommit(true);
    conn.close();
}
```

## 六、Giới thiệu giao dịch phân tán và lý thuyết phân tán

### Giới thiệu giao dịch phân tán

Trong hệ thống phân tán có quá nhiều nơi có thể xảy ra lỗi: lỗi máy chủ, vấn đề hệ điều hành, mất gói tin mạng, đảo thứ tự gói tin, trễ gói tin, bug ứng dụng, lệch thời gian, v.v. Giải quyết những vấn đề này như thế nào? Cách thứ nhất là dừng dịch vụ ngay lập tức, điều này rõ ràng ảnh hưởng nghiêm trọng đến trải nghiệm người dùng. Cách thứ hai là ngay cả khi một số dịch vụ ứng dụng gặp sự cố, toàn bộ hệ thống vẫn có thể tiếp tục cung cấp dịch vụ. Vì vậy, chúng ta cần xây dựng một hệ thống có khả năng chịu lỗi (fault-tolerant).

Ví dụ trong kiến trúc microservices, để xây dựng hệ thống microservices chịu lỗi (còn gọi là quản trị dịch vụ — service governance), có những biện pháp, giải pháp và kỹ thuật nào? Một số biện pháp phổ biến bao gồm:

- Kiểm soát lưu lượng (Rate Limiting)
- Hạ cấp dịch vụ (Service Degradation)
- Ngắt mạch (Circuit Breaking)
- Thử lại khi quá thời gian (Timeout & Retry)
- Thất bại nhanh (Fail Fast)
- Cô lập API theo mô hình khoang tàu (Bulkhead Isolation)
- Cân bằng tải (Load Balancing)

Tất nhiên các biện pháp trên không chỉ dùng trong microservices mà còn có thể áp dụng cho các dịch vụ ứng dụng khác, chỉ là chúng được sử dụng phổ biến hơn trong kiến trúc microservices.

Giao dịch nêu ở trên thực chất cũng có thể xem là một giải pháp xây dựng hệ thống chịu lỗi, chỉ khác là giao dịch đảm bảo tính nhất quán dữ liệu giữa ứng dụng và cơ sở dữ liệu. Thông qua giao dịch có thể có các đảm bảo sau:

- Khi giao dịch gặp lỗi có thể rollback — đây là đảm bảo tính nguyên tử (Atomicity)
- Truy cập đồng thời vào cơ sở dữ liệu không gây lỗi — đây là đảm bảo tính cô lập (Isolation)
- Khi thiết bị gặp sự cố vẫn khôi phục được dữ liệu gốc — đây là đảm bảo tính bền vững (Durability)

Giao dịch cục bộ giải quyết vấn đề tính nhất quán dữ liệu cho một nguồn dữ liệu đơn lẻ; tính nhất quán ở đây là một khái niệm khái quát cần có sự phối hợp của tính nguyên tử, tính cô lập và tính bền vững cùng đảm bảo.

Giao dịch phân tán giải quyết vấn đề tính nhất quán dữ liệu cho nhiều nguồn dữ liệu. Giải quyết vấn đề này như thế nào?

Tính nhất quán là một trong những vấn đề cốt lõi của hệ thống phân tán. Thông qua định lý CAP (Consistency — tính nhất quán, Availability — tính khả dụng, Partition Tolerance — khả năng chịu phân vùng), ta có thể thấy 3 đặc tính lớn của hệ thống phân tán. Định lý CAP chỉ ra rằng không thể đồng thời thỏa mãn cả 3 đặc tính mà chỉ tối đa 2 trong 3.

### Lý thuyết nền tảng phân tán

#### Định lý CAP

Định lý CAP (Consistency, Availability, Partition Tolerance) được giáo sư Eric Brewer của Đại học California, Berkeley đề xuất vào tháng 7 năm 2000. Hai năm sau, Seth Gilbert và Nancy Lynch của MIT đã chứng minh chặt chẽ giả thuyết CAP bằng suy luận toán học, đưa CAP chính thức trở thành định lý nổi tiếng được công nhận trong lĩnh vực tính toán phân tán.

Định lý này mô tả rằng trong một hệ thống phân tán có liên quan đến dữ liệu dùng chung, 3 đặc tính trong CAP tối đa chỉ có thể đồng thời thỏa mãn 2:

![image-20230704151953404](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018296-1801243815.png)

​                           (Nguồn: https://en.wikipedia.org/wiki/CAP_theorem)

- **Tính nhất quán (Consistency)**: Mọi người dùng (client) tại cùng một thời điểm đều nhìn thấy dữ liệu giống hệt nhau, bất kể đọc từ node nào của hệ thống phân tán.

  Trong hệ thống phân tán, dữ liệu thường được lưu trên nhiều node khác nhau. Khi ghi dữ liệu vào một node, dữ liệu cần được sao chép tới toàn bộ các node trong hệ thống và đều ghi thành công (hoặc thành công trên đa số node tùy theo thuật toán liên quan). Nếu sau khi cập nhật dữ liệu, hệ thống yêu cầu mọi người dùng phải đọc được dữ liệu mới nhất giống nhau, loại nhất quán này gọi là tính nhất quán mạnh (Strong Consistency / Strict Consistency).

- **Tính khả dụng (Availability)**: Mọi yêu cầu từ người dùng tới các node phân tán đều nhận được phản hồi, ngay cả khi một hoặc nhiều node gặp sự cố.

- **Khả năng chịu phân vùng (Partition Tolerance)**: Phân vùng xảy ra khi một số node trong hệ thống phân tán bị gián đoạn hoặc trễ giao tiếp do lỗi mạng. Khả năng chịu phân vùng có nghĩa là ngay cả khi điều đó xảy ra, hệ thống phân tán vẫn có thể tiếp tục cung cấp dịch vụ bình thường.

  Khi xảy ra phân vùng mạng, hệ thống không thể đạt được tính nhất quán dữ liệu trong một giới hạn thời gian nhất định vì giao tiếp mạng bị gián đoạn hoặc chậm trễ dẫn đến sao chép dữ liệu bị trễ và dữ liệu trên các node khác nhau tạm thời không nhất quán. Trong tình huống này không thể đạt tính nhất quán mạnh, nhưng có thể đạt tính nhất quán cuối cùng (Eventual Consistency). Phần dưới sẽ trình bày lý thuyết BASE, vốn đặc biệt đề cập đến tính nhất quán cuối cùng.

Định lý CAP đã có chứng minh toán học chặt chẽ rằng chỉ có thể chọn 2 trong 3. Trong trường hợp thông thường, người ta sẽ chọn P và từ bỏ A hoặc C, vì mạng máy tính không bao giờ đáng tin cậy tuyệt đối. Ví dụ đa số hệ thống NoSQL và framework cache phân tán là hệ thống AP; tất nhiên cũng có các cơ sở dữ liệu theo hướng CP.

Trong hệ thống phân tán, người ta thường hy sinh chữ C (tính nhất quán), nhưng dữ liệu lại cần tính nhất quán — nghe có vẻ mâu thuẫn? Cách giải quyết là người ta định nghĩa lại tính nhất quán thành tính nhất quán mạnh và tính nhất quán yếu. ~~Gọi chung tính nhất quán trong CAP và ACID là **tính nhất quán mạnh**~~ — thực chất chữ C trong ACID là khái niệm nhất quán của cơ sở dữ liệu quan hệ truyền thống, còn chữ C trong CAP hướng đến tính nhất quán trong sao chép bản sao (replication consistency); xét chặt chẽ thì chúng không hoàn toàn giống nhau. (Đã hiệu chỉnh theo góp ý của độc giả 后场村思维).

> Trong lĩnh vực phân tán có rất nhiều thuật toán đồng thuận (consensus algorithms) như Paxos, Raft, Quorum, Gossip, ZAB, v.v.; có thuật toán được xem là đảm bảo nhất quán mạnh, có thuật toán đảm bảo nhất quán cuối cùng.
> Ngoài ra, trong blockchain cũng sử dụng nhiều thuật toán đồng thuận phân tán.

Nhiều hệ thống gọi hành vi cố gắng đạt được dữ liệu nhất quán hết mức có thể ở các hệ thống AP (đã hy sinh C) là **tính nhất quán yếu (Weak Consistency)**. Trong tính nhất quán yếu có một trường hợp đặc biệt gọi là **tính nhất quán cuối cùng (Eventual Consistency)**, được trình bày trong lý thuyết BASE bên dưới.

#### Lý thuyết BASE

Lý thuyết BASE được kiến trúc sư hệ thống Dan Pritchett của eBay đề xuất năm 2008 trong bài báo đăng trên ACM có tựa đề《[Base: An Acid Alternative](https://queue.acm.org/detail.cfm?id=1394128)》. Bài báo tổng kết rằng ngoài tính nhất quán mạnh của ACID, còn có thể áp dụng lý thuyết BASE để đạt mục tiêu nhất quán — đó là tính nhất quán cuối cùng (Eventual Consistency).

Lý thuyết BASE gồm:

- Khả dụng cơ bản (**B**asically **A**vailable): Khi hệ thống phân tán gặp sự cố không lường trước, cho phép một số node bị lỗi mà hệ thống vẫn hoạt động.

- Trạng thái mềm (**S**oft State): Một số tài liệu cũng dịch là giao dịch mềm (flexible transaction). Chỉ việc cho phép dữ liệu trong hệ thống xuất hiện trạng thái trung gian mà không ảnh hưởng đến tính khả dụng tổng thể của hệ thống.

- Nhất quán cuối cùng (**E**ventually Consistent): Dữ liệu trên tất cả các node trong hệ thống (bao gồm cả dữ liệu trạng thái trung gian), sau một khoảng thời gian, cuối cùng sẽ đạt đến một trạng thái nhất quán. Tính nhất quán cuối cùng đảm bảo dữ liệu cuối cùng sẽ thống nhất mà không cần đảm bảo nhất quán mạnh theo thời gian thực.

Lý thuyết BASE cho phép dữ liệu không nhất quán trong một khoảng thời gian, nhưng cuối cùng sẽ hội tụ về trạng thái nhất quán.


> Bài viết trước ở mục 5.1 có phần trình bày chi tiết hơn về các lý thuyết và định lý tính nhất quán phân tán.


## 七、Các giải pháp triển khai giao dịch phân tán

### Mô hình giao dịch X/Open XA

Đặc tả XA là bộ tiêu chuẩn xử lý giao dịch phân tán (DTP — Distributed Transaction Processing) do tổ chức [X/Open](https://en.wikipedia.org/wiki/X/Open) (sau này sáp nhập vào [The Open Group](https://www.opengroup.org/)) định nghĩa. Đặc tả XA mô tả giao diện giao tiếp giữa trình quản lý giao dịch toàn cục (Global Transaction Manager) và các trình quản lý tài nguyên cục bộ (Local Resource Manager). Nó định nghĩa một tập hợp các hàm giao diện chuẩn bao gồm bắt đầu giao dịch toàn cục, kết thúc giao dịch toàn cục, commit giao dịch toàn cục, rollback giao dịch toàn cục, v.v. Thông qua các hàm giao diện này, ứng dụng có thể thực hiện commit và rollback giao dịch phân tán, đảm bảo tính nhất quán và độ tin cậy của giao dịch. Đặc tả XA cũng định nghĩa nhiều giao diện khác nhau để giao tiếp giữa các thành phần trong mô hình chức năng DTP.

Trong đặc tả XA, các thành phần chức năng giao tiếp bằng API tiêu chuẩn. Ví dụ: ứng dụng dùng API để tương tác với trình quản lý giao dịch, và trình quản lý giao dịch dùng API để tương tác với từng trình quản lý tài nguyên. Chi tiết được trình bày dưới đây.



Đặc tả XA cũng quy định một mô hình xử lý giao dịch phân tán (X/Open Distributed Transaction Processing Model, gọi tắt là X/Open DTP Model) gồm 4 thành phần chức năng chính (phiên bản v2 có 4 thành phần, phiên bản v1 có 3):

- AP (Application Program — Chương trình ứng dụng): Ứng dụng thực hiện các chức năng nghiệp vụ. AP định nghĩa điểm bắt đầu và kết thúc của giao dịch toàn cục, thường quyết định việc commit hay rollback từng nhánh giao dịch.
- RM (Resource Manager — Trình quản lý tài nguyên): Quản lý một phần tài nguyên dùng chung; muốn truy cập tài nguyên này phải sử dụng giao diện dịch vụ do RM cung cấp. Ví dụ phổ biến nhất là cơ sở dữ liệu. Một giao dịch toàn cục liên kết với nhiều RM, và trên mỗi RM sẽ tạo ra một nhánh giao dịch toàn cục (Branch).
- TM (Transaction Manager — Trình quản lý giao dịch): Quản lý giao dịch toàn cục, cấp định danh (ID) cho giao dịch, giám sát tiến trình giao dịch, điều phối tất cả RM hoàn tất giao dịch cũng như khôi phục khi lỗi. Ứng dụng định nghĩa bắt đầu và kết thúc giao dịch toàn cục thông qua TM.
- CRM (Communication Resource Manager — Trình quản lý tài nguyên giao tiếp): Kiểm soát giao tiếp giữa các ứng dụng trong một giao dịch hoặc xuyên suốt nhiều giao dịch. X/Open cung cấp một số mô hình giao tiếp phổ biến: TxRPC, XATMI, Peer-to-Peer (mạng ngang hàng P2P).

Nếu tính thêm xử lý giao dịch kết nối mở OSI TP (Open System Interconnection Transaction Processing),

thì có tất cả 5 thành phần.

![image-20230705114051559](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018396-277529933.png)

​                (Các thành phần và giao diện XA, XA+ — XA and XA+ Interfaces được định nghĩa trong XA+ Spec v2)

![image-20230705024432006](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018440-1161374467.png)

​                    (Mô hình xử lý giao dịch phân tán DTP v2: các thành phần, giao diện và hướng truy cập giao diện)



Từ hình trên có thể thấy có tổng cộng 6 giao diện truy cập, gồm cả giao diện một chiều và hai chiều.

Ví dụ giao diện (1) AP-RM dùng để ứng dụng (AP) truy cập trình quản lý tài nguyên (RMs), là giao diện một chiều. Giao diện hai chiều như (3) XA dùng để giao tiếp hai chiều giữa trình quản lý tài nguyên (RMs) và trình quản lý giao dịch (TM).

Khi nghiệp vụ còn đơn giản, ứng dụng nguyên khối (monolith) là đủ đáp ứng: lúc này giao dịch chỉ là một AP truy cập một cơ sở dữ liệu (RM), không có lời gọi dịch vụ từ xa nào, chỉ cần 1 AP, 1 RM và TM là đủ, không cần CRM và OSI TP.

Khi nghiệp vụ phát triển lớn dần và độ phức tạp kỹ thuật tăng lên, kiến trúc nguyên khối dần chuyển sang kiến trúc microservices: ứng dụng nguyên khối lớn được tách thành nhiều ứng dụng nhỏ hơn, cơ sở dữ liệu lớn cũng được tách tương ứng thành nhiều cơ sở dữ liệu. Lúc này có nhiều AP và nhiều RM; một lời gọi dịch vụ có thể kéo theo một hoặc nhiều AP truy cập một hoặc nhiều RM, làm phát sinh giao dịch phân tán. Trong giao dịch phân tán, ta có thể nhờ đến thành phần CRM và OSI TP để TM có thể điều phối giao dịch toàn cục xuyên suốt nhiều AP và RM.

### 2PC — Cam kết hai pha (Two-phase Commit)

#### Giới thiệu cam kết hai pha (2PC)

2PC (Two-phase Commit — cam kết hai pha) là một thuật toán được thiết kế trong lĩnh vực mạng máy tính và cơ sở dữ liệu nhằm duy trì tính nhất quán dữ liệu khi tất cả các node trong hệ thống phân tán thực hiện commit giao dịch. 2PC còn được gọi là một giao thức.

Trong hệ thống phân tán, mỗi node tuy biết được thao tác của chính mình thành công hay thất bại, nhưng không thể biết thao tác của các node khác ra sao. Do đó, khi một giao dịch trải rộng trên nhiều node, để duy trì đặc tính ACID, cần đưa vào một thành phần đóng vai trò **bộ điều phối (Coordinator)** để quản lý tập trung kết quả thao tác của tất cả các node (**người tham gia / Participant**) và ra chỉ thị cuối cùng xem các node có commit kết quả hay không.

Ý tưởng cơ bản của thuật toán 2PC:

> Các node tham gia thông báo kết quả thành công hay thất bại cho bộ điều phối; sau đó bộ điều phối dựa vào phản hồi của tất cả các node tham gia để quyết định commit hay hủy bỏ (abort) giao dịch.

Toàn bộ quy trình thuật toán cơ bản được chia làm hai pha:

- Pha thứ nhất - Pha chuẩn bị commit (Prepare Phase).

- Pha thứ hai - Pha thực thi commit (Commit Phase).

  

**Pha thứ nhất**, quy trình pha chuẩn bị commit (Prepare Phase):

> 1. **Hỏi (Query)**: Bộ điều phối gửi thông điệp đến tất cả các node tham gia, hỏi xem đã sẵn sàng commit chưa, sau đó chờ phản hồi.
> 2. **Thực thi giao dịch cục bộ**: Sau khi nhận thông điệp hỏi, node tham gia thực thi thao tác giao dịch cục bộ và ghi thông tin Undo log, Redo log xuống cục bộ. Lúc này giao dịch chưa chính thức commit mà ở trạng thái tiền commit (prepared).
> 3. **Phản hồi (Response)**: Mỗi node tham gia trả lời bộ điều phối: nếu thực thi thành công thì trả lời "Đồng ý" (Yes), báo hiệu đã sẵn sàng; nếu thất bại thì trả lời "Hủy bỏ" (No/Abort). Đây chính là bước gửi thông điệp xác nhận cho bộ điều phối.

Pha này còn gọi là **pha bỏ phiếu (Voting Phase)** — bỏ phiếu ở đây nghĩa là dùng thông điệp để biểu quyết.

Câu "lúc này giao dịch chưa commit" ở trên có nghĩa là gì? Hãy xem sơ đồ quy trình đầy đủ của một giao dịch đơn lẻ ở mục 4:

![](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018258-1200035021.png)

Trong hình trên, bước **Commit** tại đây thực chất là trạng thái tiền commit (chưa commit thực sự). Việc commit thực sự diễn ra ở pha thứ hai.



**Pha thứ hai**, quy trình pha thực thi commit (Commit Phase):

   Chia làm 2 trường hợp: thành công hoặc thất bại.

Thành công: Khi bộ điều phối nhận được phản hồi "Đồng ý" từ tất cả các node tham gia ở pha 1:

> 1. **Gửi thông điệp**: Bộ điều phối gửi thông điệp "Chính thức commit giao dịch" tới tất cả các node tham gia.
> 2. **Chính thức commit giao dịch**: Node tham gia sau khi nhận thông điệp sẽ hoàn tất giao dịch và giải phóng toàn bộ tài nguyên đang bị khóa.
> 3. **Phản hồi thông điệp**: Sau khi hoàn tất, node tham gia gửi lại thông điệp xác nhận "Hoàn thành" (ACK) cho bộ điều phối.
> 4. **Hoàn tất**: Bộ điều phối nhận được xác nhận "Hoàn thành" từ tất cả các node tham gia, đánh dấu giao dịch hoàn tất.

Thất bại: Khi bộ điều phối nhận được phản hồi "Hủy bỏ" từ ít nhất một node tham gia ở pha 1:

> 1. **Gửi thông điệp**: Bộ điều phối gửi yêu cầu "Rollback giao dịch" tới tất cả các node tham gia.
> 2. **Rollback giao dịch**: Node tham gia sử dụng Undo log đã ghi trước đó để thực hiện rollback và giải phóng toàn bộ tài nguyên đang chiếm giữ.
> 3. **Phản hồi thông điệp**: Node tham gia gửi lại thông điệp xác nhận rollback "Hoàn thành" cho bộ điều phối.
> 4. **Hoàn tất**: Bộ điều phối nhận được xác nhận rollback từ tất cả các node tham gia, xác nhận hủy bỏ giao dịch hoàn tất.



Ví dụ minh họa:

- X định tổ chức một buổi xem phim bom tấn, dùng WeChat mời hai người bạn A và B: "Hôm nay đi xem phim nhé, tôi mời vé, ai đi thì tôi gửi vé ngay".

  1. Trường hợp 1: A trả lời ngay "OK", lát sau B cũng trả lời "OK".

  2. Trường hợp 2: A trả lời ngay "OK", nhưng nửa tiếng sau B mới trả lời. Trong nửa tiếng đó, cả X và A đều phải chờ B — đây chính là tình huống bị chặn (blocking) hoặc độ trễ. Giả sử chúng ta ở trường hợp 1, cả hai đều trả lời ngay.

  3. Trường hợp 3: A trả lời ngay "OK", còn B trả lời "Tôi không có thời gian đi".

     (Trên đây chính là pha thứ nhất của 2PC)

- Nếu là trường hợp 1, X nhận được phản hồi đồng ý từ cả A và B nên gửi mã QR vé xem phim cho mỗi người để đi xem. Nếu là trường hợp 3, X nhắn lại cho A: "B không đi được, hủy nhé", A trả lời: "Ừ".

  Nếu là trường hợp 2, phải tiếp tục chờ B trả lời rồi mới thực hiện một trong hai nhánh trên.

  

Sơ đồ quy trình 2PC (trường hợp thành công):

(Trong mô hình giao dịch XA, bộ điều phối gọi là TM — Transaction Manager, người tham gia gọi là RM — Resource Manager.)

![image-20230706215000083](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018696-1079496621.png)

#### Nhược điểm của 2PC

- Chặn đồng bộ (Synchronous Blocking): Trong suốt quá trình thực thi, giao dịch trên các node tham gia đều bị khóa chờ. Tất cả các node phải đợi phản hồi từ các node khác và không thể thực hiện thao tác nào khác.
- Vấn đề hiệu năng: Dù ở pha 1 hay pha 2, tài nguyên dùng chung của tất cả node tham gia và bộ điều phối đều bị khóa. Chỉ khi mọi node chuẩn bị xong, bộ điều phối mới phát lệnh commit toàn cục và sau khi từng node commit cục bộ xong thì tài nguyên mới được giải phóng. Đây là một quá trình khá dài.

- Điểm lỗi đơn (Single Point of Failure): Bộ điều phối đóng vai trò cực kỳ quan trọng trong 2PC. Nếu bộ điều phối bị sập và không khôi phục kịp, tất cả node tham gia đều bị ảnh hưởng và phải chờ vô thời hạn. Ngoài ra còn có nguy cơ bất nhất dữ liệu: trong pha 2, khi bộ điều phối đang gửi lệnh "Chính thức commit", nếu xảy ra lỗi mạng cục bộ hoặc bộ điều phối sập giữa chừng khiến chỉ một số node nhận được lệnh, sự nhất quán dữ liệu sẽ bị phá vỡ.

- Khả năng chịu lỗi kém: Chỉ cần bất kỳ một node nào thất bại thì toàn bộ giao dịch sẽ thất bại, không có khả năng chịu lỗi.

Để giải quyết một phần các vấn đề trên — cụ thể là điểm lỗi đơn của bộ điều phối và vấn đề hiệu năng/chặn ở pha chuẩn bị — người ta đã phát triển giao thức 3PC (Three-phase Commit — cam kết ba pha).

### 3PC — Cam kết ba pha (Three-phase Commit)

#### Giới thiệu cam kết ba pha (3PC)

So với 2PC, 3PC (Three-phase Commit) có hai điểm cải tiến chính:

1. Tách pha thứ nhất "Prepare" của 2PC thành hai pha nhỏ hơn là CanCommit và PreCommit; pha thứ hai được đổi tên thành DoCommit. Do pha đầu của 2PC làm quá nhiều việc nên việc rollback phức tạp; tách ra sẽ đơn giản hơn.

   CanCommit, PreCommit và DoCommit chính là ba pha của giao thức 3PC.

2. Đưa cơ chế timeout vào cho cả bộ điều phối (Coordinator) và người tham gia (Participant).

![image-20230707135118489](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018783-1574879567.png)



**Pha thứ nhất**: CanCommit (pha hỏi)

Pha này chỉ là tương tác thông điệp đơn giản giữa bộ điều phối và người tham gia, không thực hiện thao tác phức tạp nào như ghi Undo/Redo log của pha 1 trong 2PC.

> - **Hỏi**: Bộ điều phối gửi thông điệp tới tất cả người tham gia: "Các bạn có thể thực hiện giao dịch này một cách thuận lợi không?"
> - **Phản hồi**: Nếu node tham gia thấy có thể thực thi thuận lợi thì trả lời "Có/Yes"; ngược lại trả lời "Không/No".



**Pha thứ hai**: PreCommit (pha tiền commit)

Sau khi nhận phản hồi từ pha CanCommit, bộ điều phối sẽ thực hiện 1 trong 2 nhánh: tiền commit giao dịch hoặc hủy bỏ giao dịch.

Nhánh 1: Tiền commit giao dịch

> 1. **Gửi thông điệp tiền commit**: Khi nhận được xác nhận "Yes" từ các node tham gia ở pha CanCommit, bộ điều phối gửi thông điệp PreCommit tới tất cả các node và chuyển sang trạng thái `prepared`.
>
> 2. **Thực hiện tiền commit**: Node tham gia nhận thông điệp PreCommit thì bắt đầu thực thi giao dịch, ghi Undo và Redo log, chuyển sang trạng thái tiền commit.
>
> 3. **Phản hồi thông điệp**: Nếu thực thi thành công thì trả lời "Yes", thất bại thì trả lời "No" cho bộ điều phối.

Nhánh 2: Hủy bỏ giao dịch

> 1. **Gửi thông điệp hủy bỏ**: Nếu có node tham gia trả lời "No" ở pha CanCommit, bộ điều phối gửi thông điệp Abort tới tất cả các node.
> 2. **Hủy bỏ giao dịch**: Các node tham gia nhận thông điệp Abort sẽ ngừng thao tác giao dịch.



**Pha thứ ba**: DoCommit (pha commit chính thức)

Pha này cũng có 2 nhánh tương ứng với kết quả phản hồi ở pha PreCommit.

Nhánh 1: Chính thức commit giao dịch (khi PreCommit trả lời "Yes")

> 1. **Gửi thông điệp commit chính thức**: Bộ điều phối gửi thông điệp "DoCommit" tới các node tham gia.
> 2. **Chính thức commit**: Node tham gia chuyển từ trạng thái tiền commit sang commit chính thức và giải phóng tài nguyên đã khóa.
> 3. **Phản hồi**: Sau khi commit xong, node tham gia gửi thông điệp xác nhận "Hoàn thành" cho bộ điều phối.
> 4. **Hoàn tất**: Bộ điều phối nhận được xác nhận từ tất cả các node và kết thúc giao dịch.

Quá trình này gần như giống hệt pha thứ hai của 2PC.

Nhánh 2: Hủy bỏ giao dịch (khi PreCommit trả lời "No")

> 1. **Gửi thông điệp hủy bỏ**: Bộ điều phối gửi thông điệp "Abort" tới các node tham gia.
> 2. **Rollback giao dịch**: Node tham gia rollback giao dịch và giải phóng tài nguyên đang chiếm giữ.
> 3. **Phản hồi**: Sau khi rollback xong, node tham gia gửi xác nhận cho bộ điều phối.
> 4. **Hoàn tất**: Bộ điều phối nhận được xác nhận từ tất cả các node và kết thúc việc hủy giao dịch.

#### Ưu và nhược điểm của 3PC

Xét so sánh với 2PC.

Ưu điểm:

- 1. Cả bộ điều phối và người tham gia đều có cơ chế timeout, khắc phục tình trạng chờ vô thời hạn gây chặn lâu trong 2PC khi không nhận được phản hồi.
- 2. Giảm phạm vi chặn (blocking scope): tách pha 1 của 2PC thành 2 pha giúp pha CanCommit chỉ là tương tác nhẹ, không gây chặn.
- 3. Thao tác rollback khi hủy giao dịch ở pha PreCommit nhẹ nhàng hơn nhờ việc tách pha.
- 4. Nhờ thêm pha CanCommit, khả năng commit thành công tăng lên; nếu thất bại thì rủi ro rollback cũng nhỏ hơn.
- 5. Giảm rủi ro điểm lỗi đơn của bộ điều phối: nếu bộ điều phối sập sau pha PreCommit khiến DoCommit không thể thực thi, 3PC mặc định sẽ tự động commit giao dịch thay vì rollback hay chờ mãi, nhờ đó tránh được tình trạng treo hệ thống. Lý do làm được điều này là nhờ có pha PreCommit trước đó.

3PC cải thiện được phần nào vấn đề điểm lỗi đơn, chặn đồng bộ và hiệu năng khi rollback.

Nhược điểm:

- Vấn đề bất nhất dữ liệu vẫn chưa được giải quyết triệt để: ví dụ khi đã sang PreCommit, bộ điều phối gửi thông điệp hủy ("No") vì có lỗi, nhưng đúng lúc đó mạng gặp sự cố khiến một số node không nhận được thông điệp này cho đến khi hết timeout — chúng sẽ tự động commit sai, dẫn đến dữ liệu giữa các node không nhất quán.

### Mô hình giao dịch SAGA

#### Giới thiệu giao dịch Saga

Giao dịch Saga được Hector Garcia-Molina và Kenneth Salem đề xuất năm 1987 trong bài báo [SAGAS](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf), nhằm giải quyết bài toán long-lived transactions (giao dịch dài hạn). Tư tưởng cốt lõi là:

> Chia nhỏ một giao dịch lớn/dài thành nhiều giao dịch ngắn, được điều phối bởi Saga coordinator. Nếu tất cả các giao dịch ngắn đều commit thành công thì giao dịch toàn cục hoàn tất; nếu một bước nào đó thất bại, hệ thống sẽ gọi các thao tác bù trừ (compensating action) theo thứ tự ngược lại hoặc thực hiện thử lại (retry).

Mỗi giao dịch Saga gồm một chuỗi các giao dịch con (sub-transaction) $T_i$ ($i$ là chỉ số), mỗi $T_i$ tương ứng với một thao tác bù trừ $C_i$ dùng để hoàn tác hiệu ứng của $T_i$.

![image-20230707174959406](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018755-1232884062.png)

Saga có 2 chiến lược khôi phục:

Thử lại (Retry) và bù trừ hoàn tác (Rollback/Compensation)

1. Forward recovery (khôi phục tiến)

   Thử lại các giao dịch thất bại, giả định mỗi giao dịch ngắn cuối cùng đều sẽ thành công.

   Ví dụ thứ tự thực thi là T1, T2, T3 thì thứ tự khôi phục cũng đi theo chiều đó: nếu T1 lỗi thì retry T1, nếu T2 lỗi thì retry T2, v.v.

2. Backward recovery (khôi phục lùi)

   Nếu bất kỳ giao dịch con nào thất bại, thực hiện bù trừ cho tất cả các giao dịch đã hoàn tất trước đó.

   Ví dụ thứ tự thực thi là T1, T2, T3; nếu T2 thất bại thì chạy bù trừ C2 rồi đến C1 để hoàn tác toàn bộ kết quả Saga.

Saga có 2 mô hình điều phối: Biên đạo (Choreography) và Điều khiển tập trung (Orchestration)

1. Choreography (Biên đạo / phi tập trung)

   Lời gọi, quyết định và thứ tự giữa các node tham gia (giao dịch con) được thực hiện thông qua việc trao đổi sự kiện (event) — mô hình phi tập trung. Các dịch vụ giao tiếp qua message/event, lắng nghe sự kiện từ dịch vụ khác để thực thi logic nghiệp vụ tiếp theo.

2. Orchestration (Điều phối tập trung)

   Cung cấp một lớp điều khiển trung tâm (Orchestrator) để điều phối công việc giữa các dịch vụ tham gia. Lệnh thực thi giao dịch xuất phát từ Orchestrator, gọi các dịch vụ theo đúng thứ tự logic và căn cứ vào phản hồi để quyết định bước tiếp theo. Mô hình này khá giống 2PC và 3PC.



Kịch bản phù hợp:

- Quy trình nghiệp vụ dài, nhiều bước.

#### Ưu và nhược điểm của Saga

Saga là một giao thức nhất quán yếu: trong suốt quá trình thực thi, các giao dịch cục bộ có thể tạm thời ở trạng thái không nhất quán, nhưng cuối cùng dữ liệu sẽ hội tụ về nhất quán.

Ưu điểm:

- Pha 1 commit bằng giao dịch cục bộ, không giữ khóa lâu, hiệu năng cao
- Kiến trúc hướng sự kiện, thực thi bất đồng bộ, thông lượng (throughput) cao
- Đơn giản, dịch vụ bù trừ dễ triển khai

Nhược điểm:

- Tính cô lập (Isolation) kém, không đảm bảo cô lập
- Việc thiết kế thao tác bù trừ có thể phức tạp (chú thích: câu gốc trong bài viết bị bỏ lửng ở "补偿事务有")

### Giao dịch TCC

#### Giới thiệu giao dịch TCC

TCC là viết tắt của ba từ Try, Confirm, Cancel — được Pat Helland đề xuất sớm nhất năm 2007 trong bài báo [《Life beyond Distributed Transactions: an Apostate’s Opinion》](https://database.cs.wisc.edu/cidr/cidr2007/papers/cidr07p15.pdf).

Đây là một giải pháp giao dịch phân tán giải quyết vấn đề tính nhất quán dữ liệu xuyên cơ sở dữ liệu và xuyên nghiệp vụ.



Trong giao thức XA 2PC nêu trên, trình quản lý tài nguyên (RM) cung cấp 3 thao tác: Prepare, Commit, Rollback. Trình quản lý giao dịch (TM) điều phối theo 2 pha: pha 1 hỏi RM đã sẵn sàng chưa; nếu tất cả sẵn sàng thì pha 2 thực hiện Commit và giải phóng tài nguyên, ngược lại thì Rollback và giải phóng tài nguyên.

RM có thể được triển khai theo nhiều cách, và TCC chính là một dạng RM triển khai ở tầng logic nghiệp vụ: 3 phương thức Try, Confirm, Cancel đều do lập trình viên tự viết mã nghiệp vụ. TCC có tính xâm lấn nghiệp vụ khá cao, chia quá trình xử lý thành 2 pha con: "thử thực thi nghiệp vụ" và "xác nhận/hủy bỏ nghiệp vụ":

- Try: Thử thực thi nghiệp vụ, hoàn tất mọi kiểm tra tính khả thi (đảm bảo nhất quán) và giữ chỗ (reserve) toàn bộ tài nguyên cần dùng (đảm bảo cô lập).

- Confirm: Xác nhận thực thi nghiệp vụ, không kiểm tra nghiệp vụ nữa mà dùng trực tiếp tài nguyên đã giữ ở bước Try để hoàn tất xử lý. Confirm có thể bị gọi lặp lại nên cần đảm bảo tính lũy đẳng (idempotency).

- Cancel: Hủy bỏ thực thi nghiệp vụ, giải phóng tài nguyên đã giữ chỗ ở bước Try. Cancel cũng có thể bị gọi lặp lại nên cần đảm bảo tính lũy đẳng (idempotency).

  

Nếu gom theo pha, có thể coi TCC là 2PC triển khai ở tầng ứng dụng:

- Pha 1: Thao tác Try — kiểm tra tài nguyên và khóa/giữ chỗ tài nguyên cần dùng.

- Pha 2: Thao tác Confirm hoặc Cancel. Nếu pha 1 Try thành công thì thực thi chính thức và giải phóng tài nguyên giữ chỗ; nếu pha 1 Try thất bại thì hủy bỏ, giải phóng tài nguyên đã giữ chỗ về trạng thái ban đầu.

  

Các vai trò trong giao dịch phân tán TCC gồm 3 vai trò, khá giống XA:

- AP (Application Program): Khởi tạo giao dịch toàn cục và định nghĩa các nhánh tham gia.

- RM (Resource Manager): Quản lý tài nguyên của từng nhánh giao dịch.

- TM (Transaction Manager): Điều phối thực thi giao dịch toàn cục gồm Confirm, Cancel và xử lý lỗi mạng.

  

Biểu đồ tuần tự của một giao dịch TCC thành công:

![image-20230708030513160](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018779-1131104644.png)

​                 (Nguồn: https://www.dtm.pub/practice/tcc.html#tcc%E7%BB%84%E6%88%90 Framework giao dịch DTM)

![image-20230708031335071](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018704-1501860728.png)

​            (Mô hình TCC trong framework giao dịch Seata)

#### Ưu và nhược điểm của TCC

Ưu điểm:

- Tính cô lập tốt, phù hợp với các giao dịch phân tán cần cô lập mạnh
- Đảm bảo tính nhất quán cuối cùng (Eventual Consistency), không phải nhất quán mạnh
- Triển khai ở tầng ứng dụng nên tính linh hoạt cao (vừa là ưu điểm vừa là nhược điểm)
- Hiệu năng khá cao

Nhược điểm:

- Tính xâm lấn vào nghiệp vụ khá cao
- Chi phí phát triển lớn, phải tự viết mã cho Try/Confirm/Cancel
- Không phù hợp với kịch bản yêu cầu nhất quán mạnh tức thời

### Giải pháp Bảng thông điệp cục bộ (Local Message Table)

#### Giới thiệu bảng thông điệp cục bộ

Giải pháp bảng thông điệp cục bộ là một dạng của mô hình "thông điệp đáng tin cậy — nhất quán cuối cùng" (Reliable Message Eventual Consistency).

Khái niệm tính nhất quán cuối cùng được kiến trúc sư Dan Pritchett của eBay giới thiệu năm 2008 trong bài báo ACM [Base: An Acid Alternative](https://queue.acm.org/detail.cfm?id=1394128) — đã trình bày ở phần trên.

Thông điệp đáng tin cậy (Reliable Message) là gì?

> Thông điệp đáng tin cậy nghĩa là sau khi bên khởi tạo giao dịch (bên gửi thông điệp) hoàn tất giao dịch cục bộ và gửi thông điệp, bên tham gia giao dịch (bên nhận thông điệp) chắc chắn sẽ nhận được thông điệp đó và xử lý giao dịch thành công.

Nếu không thêm middleware lưu trữ "thông điệp", cơ chế trên sẽ rất giống 2PC (đồng bộ, gửi thẳng cho bên nhận). Khi bổ sung nơi lưu trữ thông điệp, nó trở thành giải pháp bất đồng bộ, tách rời bên gửi và bên nhận, và tự nhiên không phải là giải pháp nhất quán mạnh.

Nơi lưu trữ thông điệp này có thể là bảng thông điệp cục bộ (MySQL, Redis, v.v.), hàng đợi thông điệp (message queue), v.v. Dưới đây là giải pháp bảng thông điệp cục bộ.



Phân tích sơ lược quy trình thực thi:

![image-20230710005321541](https://img2023.cnblogs.com/blog/650581/202307/650581-20230710195018746-354411628.png)

- 1. Ở bên khởi tạo giao dịch, tạo một bảng lưu thông điệp giao dịch (chính là bảng thông điệp cục bộ).
- 2. Bên khởi tạo trong cùng một giao dịch cục bộ sẽ vừa xử lý nghiệp vụ vừa ghi trạng thái thông điệp vào bảng thông điệp, sau đó gửi thông điệp tới message middleware. Nếu gửi thất bại sẽ thử lại (retry).
- 3. Bên tham gia đọc thông điệp từ middleware rồi thực thi logic nghiệp vụ trong một giao dịch cục bộ của riêng mình. Nếu thành công thì gửi lại thông điệp kết quả thành công; nếu thất bại thì gửi thông điệp bù trừ để bên khởi tạo thực hiện rollback.
- 4. Bên khởi tạo đọc kết quả từ middleware: nếu thành công thì cập nhật trạng thái bảng thông điệp; nếu thất bại thì rollback giao dịch.
- 5. Có một tác vụ định kỳ (scheduled job) quét các thông điệp chưa xử lý hoặc bị lỗi để gửi lại và xử lý tiếp.

Trên đây là luồng cơ bản nhất; nhiều nhánh xử lý lỗi chi tiết chưa được vẽ ra hết.

#### Ưu và nhược điểm của bảng thông điệp cục bộ

Ưu điểm:

- Độ tin cậy thông điệp do tầng ứng dụng tự đảm bảo, linh hoạt khi triển khai
- Hiệu suất vận hành được cải thiện

Nhược điểm:

- Gắn chặt với logic nghiệp vụ
- Cần thiết kế thêm bảng thông điệp, tác vụ nền định kỳ và tự viết logic nghiệp vụ phức tạp


### Thông điệp giao dịch (Transaction Message)

Ngoài ra còn có giải pháp dựa trên thông điệp giao dịch của MQ — cũng là một giải pháp nhất quán cuối cùng.

Ví dụ: thông điệp giao dịch phân tán của Apache RocketMQ (hỗ trợ từ phiên bản 4.3.0).

Thông điệp giao dịch là gì?

Thông điệp giao dịch là một loại thông điệp nâng cao do Apache RocketMQ cung cấp, hỗ trợ đảm bảo tính nhất quán cuối cùng giữa việc sản xuất thông điệp (message producing) và giao dịch cục bộ trong môi trường phân tán.


#### Giới thiệu giao dịch thông điệp RocketMQ

Tài liệu chính thức: [RocketMQ Transaction Message](https://rocketmq.apache.org/zh/docs/featureBehavior/04transactionmessage/).

Nội dung dưới đây được trích từ [tài liệu RocketMQ Transaction Message](https://rocketmq.apache.org/zh/docs/featureBehavior/04transactionmessage/):

Lấy kịch bản giao dịch thương mại điện tử làm ví dụ: thao tác cốt lõi người dùng thanh toán đơn hàng sẽ kéo theo thay đổi ở nhiều hệ thống hạ nguồn như giao vận, cập nhật điểm thưởng, xóa giỏ hàng.

<img width="999" height="472" alt="以电商交易场景为例" src="https://github.com/user-attachments/assets/0b8584b6-2473-4be7-98ee-3761077f39d6" />

(from: rocketmq.apache.org)

Các nhánh xử lý hiện tại gồm:
- Nhánh chính — cập nhật trạng thái đơn hàng: từ chưa thanh toán chuyển sang thanh toán thành công.
- Hệ thống giao vận: thêm bản ghi chờ giao hàng, tạo vận đơn.
- Hệ thống điểm thưởng: cập nhật điểm tích lũy người dùng.
- Hệ thống giỏ hàng: làm trống giỏ hàng của người dùng.


**Giải pháp giao dịch XA truyền thống: hiệu năng kém**:

Để đảm bảo tính nhất quán của 4 nhánh trên, giải pháp điển hình là dùng hệ thống giao dịch phân tán dựa trên giao thức XA.

Gói 4 lời gọi thành một giao dịch lớn gồm 4 nhánh độc lập. Giải pháp XA đảm bảo tính đúng đắn kết quả nhưng nhược điểm lớn nhất là phạm vi khóa tài nguyên lớn, độ đồng thời thấp; khi số nhánh hạ nguồn tăng lên, hiệu năng hệ thống giảm mạnh.


**Giải pháp dựa trên thông điệp thường: khó đảm bảo tính nhất quán**:

Đơn giản hóa giải pháp XA bằng cách giữ thay đổi đơn hàng là giao dịch cục bộ, còn các thay đổi còn lại đẩy sang xử lý ở hạ nguồn qua thông điệp thường (ordinary message) nhằm tận dụng bất đồng bộ để rút ngắn chuỗi gọi và tăng độ đồng thời.

<img width="921" height="603" alt="电商支付事务-基于普通消息方案" src="https://github.com/user-attachments/assets/d35629c1-f301-44ff-9443-bee9522a072d" />


Giải pháp này rất dễ gây bất nhất giữa nhánh hạ nguồn và nhánh chính (đơn hàng), ví dụ:

- Gửi thông điệp thành công nhưng đơn hàng cập nhật thất bại → cần rollback toàn bộ giao dịch.
- Đơn hàng thực thi thành công nhưng gửi thông điệp thất bại → cần bù trừ bổ sung để phát hiện bất nhất.
- Gửi thông điệp bị timeout không rõ trạng thái → không thể phán đoán nên rollback hay commit đơn hàng.


**Giải pháp thông điệp giao dịch phân tán của Apache RocketMQ: hỗ trợ nhất quán cuối cùng**:

Nguyên nhân gốc rễ khiến thông điệp thường và giao dịch đơn hàng không thể đồng bộ nhất quán là do thông điệp thường không có khả năng commit, rollback và điều phối thống nhất như giao dịch cơ sở dữ liệu đơn máy.

Tính năng thông điệp giao dịch phân tán của Apache RocketMQ bổ sung khả năng commit hai pha lên trên thông điệp thường, gắn kết 2PC với giao dịch cục bộ để đảm bảo kết quả nhất quán toàn cục.


<img width="916" height="611" alt="电商支付-基于Apache RocketMQ分布式事务消息" src="https://github.com/user-attachments/assets/2d8ae431-66d3-4230-ba22-34df03ca0d89" />


**Quy trình xử lý giao dịch Apache RocketMQ**:


<img width="943" height="296" alt="Apache RocketMQ 事务处理流程" src="https://github.com/user-attachments/assets/2c942cc1-679f-4d76-b581-1c44fa916ad3" />

- 1. Producer gửi thông điệp tới máy chủ Apache RocketMQ.

- 2. Sau khi máy chủ Apache RocketMQ lưu trữ bền vững thông điệp thành công, nó trả về xác nhận ACK cho Producer. Lúc này thông điệp được đánh dấu "tạm thời không thể phân phối" — gọi là thông điệp nửa giao dịch (half transaction message).

- 3. Producer bắt đầu thực thi logic giao dịch cục bộ.

- 4. Dựa vào kết quả giao dịch cục bộ, Producer gửi xác nhận lần hai (Commit hoặc Rollback) tới máy chủ:
     - Nếu là Commit: máy chủ đánh dấu thông điệp nửa giao dịch là có thể phân phối và chuyển tới Consumer.
     - Nếu là Rollback: máy chủ hủy giao dịch và không phân phối thông điệp tới Consumer.

- 5. Trong tình huống đặc biệt như mất mạng hoặc ứng dụng Producer khởi động lại khiến máy chủ không nhận được xác nhận lần hai (hoặc nhận được trạng thái Unknown), sau một khoảng thời gian cố định, máy chủ sẽ gửi yêu cầu kiểm tra lại (message check/transaction check) tới bất kỳ instance nào trong cụm Producer. (Ghi chú: xem tài liệu giới hạn tham số để biết chu kỳ kiểm tra và số lần tối đa.)

- 6. Khi nhận yêu cầu kiểm tra lại, Producer cần kiểm tra kết quả cuối cùng của giao dịch cục bộ tương ứng với thông điệp đó.

- 7. Producer gửi lại xác nhận lần hai dựa trên trạng thái cuối cùng vừa kiểm tra, và máy chủ xử lý tương tự bước 4.


> Xem thêm thông tin tại tài liệu: [RocketMQ Transaction Message](https://rocketmq.apache.org/zh/docs/featureBehavior/04transactionmessage/).


### Giao dịch bù trừ (Compensating Transaction)

Mẫu giao dịch bù trừ (Compensating Transaction Pattern) là một chiến lược khắc phục sau sự cố: nó không cố gắng đảm bảo tính nguyên tử ngay từ lúc bắt đầu giao dịch, mà khi giao dịch thất bại sẽ chạy các thao tác bù trừ để hoàn tác các hiệu ứng đã thực thi. Tư tưởng cốt lõi là chấp nhận thực tế rằng một phần thao tác có thể đã thành công, rồi dùng bù trừ để sửa chữa trạng thái không nhất quán. Khá giống bù trừ trong Saga, nhưng mẫu giao dịch bù trừ mang tính tổng quát hơn và có thể áp dụng cho cả kịch bản không phải Saga.

Thiết kế giao dịch bù trừ cần chú ý đến tính đúng đắn và đầy đủ của thao tác bù trừ.

Thao tác bù trừ phải hoàn tác được hoàn toàn hiệu ứng của thao tác gốc, đòi hỏi ngay khi thiết kế thao tác gốc đã phải tính đến tính khả nghịch (reversibility). Với các thao tác không thể đảo ngược (như gửi SMS, gửi email), cần thiết kế logic bù trừ ở tầng nghiệp vụ (như gửi lại, đánh dấu trạng thái). Bản thân thao tác bù trừ cũng có thể thất bại nên cần cơ chế thử lại (retry) và đảm bảo tính nhất quán cuối cùng. Ngoài ra, thao tác bù trừ có thể tạo ra các phụ thuộc mới nên cần đảm bảo các phụ thuộc đó cũng được xử lý đúng cách.

> Nếu nội dung bài viết có chỗ nào chưa hợp lý hoặc sai sót, rất mong nhận được bình luận và góp ý từ mọi người.
> Mọi người cũng có thể tiếp tục thảo luận tại [Tìm hiểu toàn diện về giao dịch cục bộ, lý thuyết giao dịch phân tán và các giải pháp triển khai](https://mp.weixin.qq.com/s/UjnFTCL5T_JxPzb3Wi6zVw)

## 八、Tham khảo

- https://en.wikipedia.org/wiki/X/Open_XA
- https://publications.opengroup.org/s243  Distributed Transaction Processing:XA+ Specification V2
- https://www.opengroup.org/
- http://icyfenix.cn/architect-perspective/general-architecture/transaction/ Xử lý giao dịch,《Kiến trúc Phượng Hoàng》
- https://en.wikipedia.org/wiki/CAP_theorem CAP theorem
- https://zh.wikipedia.org/wiki/%E4%BA%8C%E9%98%B6%E6%AE%B5%E6%8F%90%E4%BA%A4 Cam kết hai pha (2PC)
- https://zh.wikipedia.org/wiki/%E4%B8%89%E9%98%B6%E6%AE%B5%E6%8F%90%E4%BA%A4 Cam kết ba pha (3PC)
- https://en.wikipedia.org/wiki/PACELC_theorem PACELC
- https://people.eecs.berkeley.edu/~brewer/cs262b-2004/PODC-keynote.pdf  Bản gốc giả thuyết lý thuyết CAP
- https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf Bài báo Saga
- https://www.jianshu.com/p/e4b662407c66 Giao dịch phân tán: Mô hình Saga
- https://database.cs.wisc.edu/cidr/cidr2007/papers/cidr07p15.pdf Bài báo TCC
- https://www.dtm.pub/practice/tcc.html#tcc%E7%BB%84%E6%88%90 TCC trong framework giao dịch dtm
- https://seata.io/zh-cn/blog/tcc-mode-design-principle.html Hướng dẫn lý thuyết và thiết kế triển khai TCC
- https://queue.acm.org/detail.cfm?id=1394128 Base: An Acid Alternative
- https://rocketmq.apache.org/zh/docs/featureBehavior/04transactionmessage/  Thông điệp giao dịch Apache RocketMQ
