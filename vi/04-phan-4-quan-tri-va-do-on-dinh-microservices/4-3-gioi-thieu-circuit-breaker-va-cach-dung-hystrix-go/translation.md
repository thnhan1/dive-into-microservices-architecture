# Service Governance: Giới thiệu Circuit Breaker và cách sử dụng hystrix-go

## 1. Circuit Breaker là gì?

Để hiểu về Circuit Breaker (bộ ngắt mạch / cầu dao), trước tiên ta có thể liên tưởng đến chiếc cầu chì (fuse) dùng trong mạch điện.

Cầu chì (fuse), còn gọi là cầu chì dòng điện, được tiêu chuẩn IEC127 định nghĩa là “phần tử nóng chảy” (`fuse-link`). Đây là linh kiện điện tử đảm bảo mạch điện vận hành an toàn: khi dòng điện tăng cao bất thường đến một mức độ và nhiệt độ nhất định, nó sẽ tự nóng chảy để cắt dòng điện, qua đó bảo vệ an toàn cho toàn bộ mạch điện.

Cầu chì là thiết bị tự bảo vệ cho cả đường dây: nếu một hộ gia đình dùng điện quá tải hoặc xảy ra sự cố, cầu chì bị đứt chỉ ảnh hưởng đến nguồn điện của hộ đó, không làm ảnh hưởng đến các hộ gia đình khác trên cùng tuyến dây.

![image-20230415234256720](https://img2023.cnblogs.com/blog/650581/202304/650581-20230417202601275-1953419294.png)

- **Vậy Circuit Breaker trong Service Governance là gì?**

Nó cũng là một cơ chế bảo vệ, dùng để bảo vệ dịch vụ và giúp các dịch vụ khác tiếp tục vận hành an toàn khi xảy ra quá tải hoặc sự cố.

Trong kiến trúc microservices, hệ thống được cấu thành từ nhiều dịch vụ; một chức năng của dịch vụ này có thể phụ thuộc vào nhiều dịch vụ khác. Như sơ đồ đơn giản dưới đây, dịch vụ C phụ thuộc vào dịch vụ E và F, dịch vụ B cũng phụ thuộc vào dịch vụ E. Đây mới chỉ là một ví dụ nhỏ — nếu nhìn vào sơ đồ phụ thuộc toàn cảnh của Uber, mối quan hệ phụ thuộc chằng chịt và phức tạp hơn rất nhiều.

![image-20230416005724668](https://img2023.cnblogs.com/blog/650581/202304/650581-20230417202601211-5864830.png)

Khi một dịch vụ gặp lưu lượng truy cập bất thường, nó không chỉ ảnh hưởng đến chính mình mà còn kéo theo các dịch vụ phụ thuộc vào nó, rồi cứ thế lan truyền theo chuỗi vô tận và có thể làm sập cả hệ thống — đó chính là **hiệu ứng tuyết lở (cascading failure)**.

Giải pháp là gì?

Ta có thể sử dụng **Circuit Breaker** để tạo cơ chế bảo vệ cho các lời gọi giữa các microservices. Giống như một “cầu chì”, nó hoạt động như một công tắc: khi phát hiện lưu lượng hoặc lỗi bất thường, nó ngắt mạch để tách rời dịch vụ gặp lỗi; khi dịch vụ hồi phục, nó lại đóng mạch để tiếp tục gọi bình thường.

- **Circuit Breaker trong Service Governance:**

> Ngắt mạch dịch vụ (circuit breaking) là cơ chế trong đó bên gọi (caller) truy cập dịch vụ thông qua một proxy là Circuit Breaker. Circuit Breaker liên tục theo dõi trạng thái thành công/thất bại của dịch vụ; khi số lần thất bại vượt quá ngưỡng thiết lập, mạch sẽ ngắt và request không thể đi tới dịch vụ downstream nữa.

![image-20230416022203606](https://img2023.cnblogs.com/blog/650581/202304/650581-20230417202601181-454959869.png)

Hai tác dụng chính của nó là:
1. Khi dịch vụ phụ thuộc không ổn định, giúp **thất bại nhanh (fail fast)**.
2. Sau khi thất bại nhanh, sử dụng thuật toán để tự động thăm dò xem dịch vụ phụ thuộc đã phục hồi hay chưa.

## 2. Ba trạng thái của Circuit Breaker

Cơ chế cài đặt Circuit Breaker chủ yếu xoay quanh việc thiết lập một ngưỡng — có thể là số request đồng thời tối đa, tỷ lệ phần trăm lỗi, v.v. — khi vượt ngưỡng sẽ ngắt mạch, cùng với một khoảng thời gian chờ trước khi thử khôi phục.

Circuit Breaker có 3 trạng thái:

- **CLOSED (Đóng)**: Trạng thái mặc định. Khi các chỉ số thống kê của Circuit Breaker (số request tối đa, tỷ lệ lỗi...) chưa vượt ngưỡng, Circuit Breaker coi dịch vụ được bảo vệ đang hoạt động bình thường.
- **OPEN (Mở)**: Khi các chỉ số thống kê đã chạm ngưỡng, Circuit Breaker coi dịch vụ downstream đang gặp sự cố, mở công tắc ngắt mạch; mọi request sẽ không đi tới dịch vụ đó nữa mà fail fast ngay lập tức.
- **HALF OPEN (Nửa mở)**: Sau khi mạch mở một khoảng thời gian, để có thể tự động khôi phục quyền truy cập dịch vụ, nó chuyển sang trạng thái nửa mở và cho phép thử gọi một số request tới dịch vụ downstream nhằm kiểm tra xem sự cố đã được khắc phục chưa. Nếu thành công sẽ chuyển về trạng thái **CLOSED**; ngược lại sẽ quay lại trạng thái **OPEN**.

![image-20230416035122513](https://img2023.cnblogs.com/blog/650581/202304/650581-20230417202601243-1755903579.png)

Một số vấn đề cần cân nhắc khi sử dụng Circuit Breaker:

- Thiết lập thời lượng ngắt mạch (sleep window): hết thời gian này mới chuyển sang `HALF OPEN` để thử lại.
- Khi thử lại (retry), cần chú ý xem nghiệp vụ có cho phép hay không.
- Với các loại ngoại lệ khác nhau, cần định nghĩa logic xử lý sau khi ngắt mạch khác nhau.
- Ghi log các request thất bại để phục vụ việc kiểm tra, xử lý thủ công về sau.

## 3. Framework ngắt mạch hystrix-go

### 3.1 Giới thiệu hystrix-go

`hystrix-go` là một framework Circuit Breaker được viết bằng ngôn ngữ Go.

> https://github.com/afex/hystrix-go

`hystrix-go` là một thư viện kiểm soát độ trễ và chịu lỗi (latency and fault tolerance), giúp cô lập các lời gọi hệ thống, dịch vụ và bên thứ ba, ngăn chặn lỗi lan truyền (cascading failure) và cung cấp khả năng phục hồi trong các hệ thống phân tán phức tạp nơi sự cố là không thể tránh khỏi. Thư viện này dựa trên dự án cùng tên của Netflix: https://github.com/Netflix/Hystrix .

Việc tìm hiểu cách Netflix Hystrix hoạt động sẽ giúp ích rất nhiều khi sử dụng `hystrix-go` (https://github.com/Netflix/Hystrix/wiki/How-it-Works):

> 1. [Construct a `HystrixCommand` or `HystrixObservableCommand` Object](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow1)
> 2. [Execute the Command](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow2)
> 3. [Is the Response Cached?](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow3)
> 4. [Is the Circuit Open?](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow4)
> 5. [Is the Thread Pool/Queue/Semaphore Full?](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow5)
> 6. [`HystrixObservableCommand.construct()` or `HystrixCommand.run()`](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow6)
> 7. [Calculate Circuit Health](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow7)
> 8. [Get the Fallback](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow8)
> 9. [Return the Successful Response](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow9)

### 3.2 Hướng dẫn sử dụng

`hystrix-go` cung cấp 2 phương thức gọi:

- `Do`: gọi đồng bộ (synchronous)

```go
func Do(name string, run runFunc, fallback fallbackFunc)
```

- `Go`: gọi bất đồng bộ (asynchronous)

```go
func Go(name string, run runFunc, fallback fallbackFunc)
```

- **Thực thi mã nguồn dưới dạng command của hystrix-go:**

```go
hystrix.Go("my_command", func() error {
	// talk to other services
	return nil
}, nil)
```

Định nghĩa logic ứng dụng phụ thuộc vào hệ thống bên ngoài rồi truyền hàm đó vào `Go`. Khi hệ thống không có vấn đề gì, logic này sẽ được thực thi.

- **Định nghĩa logic nghiệp vụ khi thất bại (fallback):**

```go
hystrix.Go("my_command", func() error {
	// talk to other services
	return nil
}, func(err error) error {
	// do this when services are down，调用服务失败后，可以在这里执行一些逻辑
	return nil
})
```

Nếu muốn chạy một đoạn logic dự phòng khi dịch vụ gián đoạn, bạn có thể truyền thêm tham số thứ ba (cũng là một hàm ẩn danh). Hàm này sẽ được thực thi khi hàm ở tham số thứ hai trả về lỗi.

```go
hystrix.Go(
    "my_command", 
    func() error {
	  // talk to other services
      _, err := http.Get("https://google.com")
      if err != nil {
          fmt.Println("Get baidu err: %v", err)
          return err
      }
	  return nil
    }, 
    func(err error) error {
	  // do this when services are down
      fmt.Println("上面匿名函数中代码调用服务错误时，运行这里的代码")
	  return nil
    },
)
```

- **Chờ kết quả đầu ra:**

Bạn có thể chủ động theo dõi kết quả trả về như sau:

```go
output := make(chan bool, 1)
errors := hystrix.Go("my_command", func() error {
	// talk to other services
	output <- true
	return nil
}, nil)

select {
case out := <-output:
	// success
case err := <-errors:
	// failure
}
```

- **Thiết lập cấu hình:**

```go
func Configure(cmds map[string]CommandConfig) 
func ConfigureCommand(name string, config CommandConfig)
```

Bên trong phương thức `Configure` cũng gọi đến `ConfigureCommand`. `hystrix-go` có sẵn cấu hình mặc định, nhưng bạn có thể tùy chỉnh như sau:

```go
hystrix.ConfigureCommand(
    "my_command",  // 熔断器的名字，一个名字对应一个熔断器
    
    hystrix.CommandConfig{
	Timeout:               1000,  //超时时间，单位毫秒 ms。默认 1000ms
	MaxConcurrentRequests: 100,   // 最大并发数，超过这个设置就返回错误。默认 10
	ErrorPercentThreshold: 25,     // 设置错误数量统计百分比阙值，超过这个阙值，就开启熔断。默认 50
    RequestVolumeThreshold: 4,     // 一个窗口10秒内请求的数量阙值，达到这个阙值就开启熔断
    SleepWindow:            1000,  // 熔断器被激活后，多久重试服务是否可用，单位毫秒。默认 5000ms
})
```

> - `RequestVolumeThreshold`: Ngưỡng số lượng request trong một cửa sổ 10 giây — một trong các điều kiện để đánh giá ngắt mạch. Khi số lượng request lớn hơn hoặc bằng ngưỡng này VÀ tỷ lệ lỗi cũng đạt ngưỡng quy định thì mạch sẽ ngắt.
> - `ErrorPercentThreshold`: Ngưỡng tỷ lệ phần trăm lỗi — điều kiện còn lại để đánh giá ngắt mạch. Khi số lượng request đạt `RequestVolumeThreshold` đồng thời tỷ lệ lỗi chạm ngưỡng này thì mạch sẽ ngắt.

- **Hiển thị thông tin do hystrix báo cáo trên dashboard:**

Trong hàm `main.go`, đăng ký một event stream trên một cổng HTTP và khởi chạy trong goroutine để xem dữ liệu báo cáo tại cổng đó. Nếu bạn cấu hình stream này trên [Hystrix Dashboard](https://github.com/Netflix/Hystrix/tree/master/hystrix-dashboard), các thông tin sự kiện sẽ tự động hiển thị trên dashboard.

```go
hystrixStreamHandler := hystrix.NewStreamHandler()
hystrixStreamHandler.Start()
go http.ListenAndServe(net.JoinHostPort("", "81"), hystrixStreamHandler)
```

Đoạn mã trên mở dashboard tại cổng HTTP 81; bạn có thể truy cập `http://localhost:81` để xem thông tin do hystrix gửi về.

- **Gửi circuit metric tới Statsd:**

```go
c, err := plugins.InitializeStatsdCollector(&plugins.StatsdCollectorConfig{
	StatsdAddr: "localhost:8125",
	Prefix:     "myapp.hystrix",
})
if err != nil {
	log.Fatalf("could not initialize statsd client: %v", err)
}

metricCollector.Registry.Register(c.NewStatsdCollector)
```

### 3.3 Ví dụ mã nguồn

Một ví dụ đơn giản sử dụng `hystrix-go`:

```go
package main

import (
	"fmt"
	"net/http"

	"github.com/afex/hystrix-go/hystrix"
)

func main() {
	hystrix.ConfigureCommand("my_command_name", hystrix.CommandConfig{
		Timeout:                1000, // 超时时间1000ms
		MaxConcurrentRequests:  40,   // 最大并发数40
		RequestVolumeThreshold: 20,   // 请求数量阙值20，达到这个阙值才可能触发熔断
		ErrorPercentThreshold:  20,   // 错误百分比例阙值 20%
	})

	client := http.Client{}

	doRequest := func() error {
		req, err := http.NewRequest("GET", "https://www.bin.com", nil)
		if err != nil {
			return err
		}

		resp, err := client.Do(req)
		if err != nil {
			return err
		}

		defer resp.Body.Close()

		fmt.Println("doRequest: ", resp.Status)

		return nil
	}

	err := hystrix.Do("my_command_name", func() error {
		return doRequest()
	}, nil)

	if err != nil {
		fmt.Println("end: ", err)
	}
}
```

Ví dụ tạo một HTTP client và đóng gói hàm `doRequest`.

Sau đó gọi hàm `hystrix.Do` và đặt `doRequest` vào tham số thứ hai để thực thi. `Do` sẽ giám sát quá trình chạy request dựa trên thời gian timeout, số request đồng thời, ngưỡng phần trăm lỗi... Khi chạm bất kỳ ngưỡng nào, Circuit Breaker sẽ kích hoạt và chạy logic xử lý lỗi ở tham số thứ ba. Trong đoạn mã trên, tham số thứ ba được truyền `nil` nên không thực thi logic fallback nào.

---
Bạn cũng có thể thảo luận thêm tại tài khoản WeChat Official: [九卷技术录：(微服务)服务治理：熔断器介绍以及hystrix-go的使用](https://mp.weixin.qq.com/s/Xk1lSDzYaqB9VNMrAUPNiQ)

## 4. Tham khảo

- https://github.com/Netflix/Hystrix/wiki/How-it-Works
- https://github.com/afex/hystrix-go
