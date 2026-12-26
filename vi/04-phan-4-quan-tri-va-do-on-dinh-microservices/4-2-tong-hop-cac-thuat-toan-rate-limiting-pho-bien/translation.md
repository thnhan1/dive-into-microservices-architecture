# Service Governance: Tổng hợp các thuật toán Rate Limiting thường dùng

## 1. Tại sao cần Rate Limiting?

Rate Limiting (giới hạn lưu lượng) hiểu theo nghĩa đen là giới hạn dòng chảy.

**Tại sao phải giới hạn dòng chảy?**

Ví dụ, khi có tai nạn trên đường cao tốc, cảnh sát giao thông sẽ điều tiết và hạn chế lượng xe đi vào đường cao tốc.

Chỉ khi xảy ra tình huống bất thường thì ta mới cần hạn chế dòng chảy; khi mọi thứ trở lại bình thường thì dỡ bỏ giới hạn. Không ai tự nhiên lại đi giới hạn lưu lượng, vì việc giới hạn sẽ ảnh hưởng đến hoạt động bình thường của hệ thống.

Một ví dụ khác:

Khi xem bóng đá ở sân vận động, diện tích sân và số lượng ghế ngồi đều cố định, tổng số khán giả có thể chứa là hữu hạn. Nếu vượt quá sức chứa tối đa của sân vận động, bên trong sẽ quá tải và gây ra 2 vấn đề: thứ nhất là mọi người đi lại khó khăn, thứ hai là có thể xảy ra những sự cố ngoài ý muốn. Vậy phải giải quyết thế nào? Bằng vé xem bóng đá. Số lượng vé bán ra cho một sân vận động luôn có hạn mức nhất định.

> Dung lượng hệ thống là hữu hạn. Nếu tải vượt quá khả năng chịu đựng của hệ thống, cần phải áp dụng các biện pháp giới hạn để tránh xảy ra tình huống bất thường trong quá trình vận hành.

**Vậy trong hệ thống máy tính, tại sao cần Rate Limiting?**

Tương tự, khi người dùng truy cập vào hệ thống hoặc bản thân hệ thống gặp một số tình huống bất thường — chẳng hạn lưu lượng tăng đột biến khiến hệ thống không kịp xử lý, hoặc khi hệ thống đang nâng cấp — dung lượng của hệ thống máy tính là hữu hạn (bộ nhớ RAM, tốc độ xử lý của CPU đều có giới hạn, không thể vô hạn). Nếu vượt quá một ngưỡng nhất định, hệ thống sẽ gặp lỗi, thậm chí sụp đổ (downtime).

Hiện nay kiến trúc microservices rất phổ biến, số lượng dịch vụ lớn và tần suất gọi giữa các dịch vụ rất cao. Nếu lượng truy cập vào một API vượt quá năng lực xử lý tối đa mà dịch vụ đó có thể đáp ứng, dịch vụ sẽ bị sập. Khi đó cần phải bảo vệ dịch vụ để tránh tình trạng không khả dụng do quá tải — không chỉ ảnh hưởng đến chính dịch vụ đó mà còn có thể kéo theo các dịch vụ liên quan khác.

Làm thế nào để bảo vệ dịch vụ? Rate Limiting là một trong những phương pháp bảo vệ quan trọng.

Trong các hệ thống chịu tải cao (high concurrency), việc áp dụng Rate Limiting là cần thiết để bảo vệ sự an toàn và ổn định của hệ thống.

## 2. Rate Limiting trong hệ thống IT

Ở trên ta đã xem xét lý do cần Rate Limiting trong hệ thống IT. Dưới đây là một số tình huống ứng dụng cụ thể.

Trong thế giới Internet, những sợi cáp mạng kết nối toàn cầu, dữ liệu truyền qua lại tạo thành các luồng mạng (network flow). Bản thân giao thức TCP đã có thuật toán điều tiết lưu lượng — thuật toán Sliding Window.

Trong hệ thống microservices, ta áp dụng giới hạn cho các API interface nhằm bảo vệ an toàn cho API và đảm bảo tính ổn định của hệ thống. Để mô tả tình trạng truy cập vào API, ta thường dùng số yêu cầu mỗi giây (RPS — Requests Per Second) hoặc số yêu cầu đồng thời (concurrent requests). Do đó, việc giới hạn cũng thường nhắm vào RPS.

Ngoài ra, kỹ thuật Connection Pool (nhóm kết nối) thường dùng cũng có thể hiểu là một dạng tư tưởng Rate Limiting: giới hạn số lượng kết nối ở một mức cố định, đặt chúng vào trong một “bể” (pool) để kiểm soát đồng thời tái sử dụng nhằm giảm chi phí khởi tạo.

## 3. Các thuật toán Rate Limiting thường dùng

Thông thường có 4 thuật toán Rate Limiting phổ biến:
1. Counter (Bộ đếm / Fixed Window)
2. Sliding Window (Cửa sổ trượt)
3. Leaky Bucket (Thùng rò)
4. Token Bucket (Thùng thẻ bài)

### 3.1 Thuật toán Counter (Bộ đếm)

Thuật toán Counter:
> Đếm số lượng request trong một khung thời gian cố định, sau đó so sánh với số lượng request tối đa đã cấu hình. Nếu vượt quá giá trị tối đa thì thực hiện giới hạn lưu lượng (chặn request). Khi kết thúc khung thời gian cố định, đặt lại bộ đếm về 0 và bắt đầu đếm lại từ đầu.
> Thuật toán Counter còn được gọi là **Fixed Window (Cửa sổ cố định)**.

Ví dụ, giả sử một API trong microservices được giới hạn: tối đa 30 lần gọi trong 1 phút. Theo mô tả này, thuật toán sẽ có:

> Số request tối đa `MaxRequest = 30`, thời gian cửa sổ `WindowTime = 60` giây,
> cùng một thời điểm bắt đầu đếm `BeginTime` và bộ đếm `Counter`.

![image-20220509213244455](https://img2022.cnblogs.com/blog/650581/202205/650581-20220512195938656-447433225.png)

Dưới đây là một bản demo viết bằng Go. Để tiện kiểm thử, ta đặt `MaxRequest = 10` và `WindowTime = 3` giây:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

const (
	MAXREQUEST = 10              // 限制最大请求数
	WINDOWTIME = 3 * time.Second // 最大窗口时间
)

type limit struct {
	beginTime time.Time
	counter   int
	mu        sync.Mutex
}

func (limit *limit) apiLimit() bool {
	limit.mu.Lock()
	defer limit.mu.Unlock()

	nowTime := time.Now()

	if nowTime.Sub(limit.beginTime) >= WINDOWTIME {
		limit.beginTime = nowTime
		limit.counter = 0
	}

	if limit.counter > MAXREQUEST {
		return false
	}

	limit.counter++
	fmt.Println("counter: ", limit.counter)
	return true
}

func main() {
	var wg sync.WaitGroup
	var limit limit

	for i := 0; i < 15; i++ {
		wg.Add(1)

		fmt.Println("req start:", i, time.Now())

		go func(i int) {
			if limit.apiLimit() {
				fmt.Println("req counter: ", i, time.Now())
			}
			wg.Done()
		}(i)
		time.Sleep(150 * time.Millisecond)
	}
	wg.Wait()
}
```

- **Ưu điểm**: Cài đặt đơn giản.
- **Nhược điểm**:

> 1. Thuật toán Counter gặp vấn đề **“thời điểm tới hạn” (boundary spike / critical point)**.
>
> Ví dụ, giới hạn tối đa 30 request trong 1 phút. Tại giây `21:30:59`, có 30 request ập đến; ngay sau đó tại giây `21:31:01` (sát ranh giới cửa sổ), lại có thêm 30 request ập đến. Dù cả hai khung thời gian đều tuân thủ quy tắc, nhưng trong khoảng 2 giây giao nhau đó hệ thống phải hứng chịu tới 60 request — gấp đôi hạn mức 30. Xét tốc độ trung bình toàn cục là `30/60s = 0.5 req/s`, nhưng tại thời điểm đó tốc độ vọt lên `60/2s = 30 req/s`, vượt xa ngưỡng cho phép và có thể làm ứng dụng bị sập.
>
> Thuật toán này không thể xử lý lưu lượng đột biến ngay tại ranh giới giữa hai khung thời gian.
>
> 2. Nếu tốc độ request quá nhanh, một số request sẽ bị loại bỏ.

![image-20220511014852669](https://img2022.cnblogs.com/blog/650581/202205/650581-20220512195938649-1633486929.png)

Để giải quyết vấn đề “thời điểm tới hạn” này, hãy xem thuật toán Sliding Window bên dưới.

### 3.2 Thuật toán Sliding Window (Cửa sổ trượt)

Thuật toán Sliding Window giải quyết được một phần vấn đề “thời điểm tới hạn” của thuật toán Fixed Window.

Một số tài liệu còn chia nhỏ thuật toán Sliding Window thành hai loại: **Sliding Window Log** và **Sliding Window Counter**.

#### Sliding Window Counter (Bộ đếm cửa sổ trượt)

Thuật toán Sliding Window:
> Từ thuật toán Counter, ta chia nhỏ khung thời gian lớn thành nhiều ô thời gian (sub-window) nhỏ hơn. Khi thời gian trôi đi, cửa sổ lớn sẽ trượt về phía trước từng ô nhỏ một thay vì nhảy cả một cửa sổ lớn. Mỗi ô nhỏ có bộ đếm riêng và ghi nhận thời điểm đến của từng request.

Phép so sánh thống kê cuối cùng:
- So sánh tổng số request trong các ô hiện tại với hạn mức: `(Số request tối đa trong cửa sổ lớn / N ô nhỏ) > tổng số request trong cửa sổ ô nhỏ`.

Ví dụ: chia khung thời gian 1 phút thành 6 ô nhỏ, mỗi ô 10 giây. Cứ mỗi 10 giây, cửa sổ thời gian lại trượt sang phải một ô. Mỗi ô nhỏ đều có bộ đếm `counter` độc lập như minh họa từ hình 1 sang hình 2 dưới đây:

![image-20220511013025069](https://img2022.cnblogs.com/blog/650581/202205/650581-20220512195937944-137159162.png)

Ví dụ Go `slidingwindow.go`:
Trong ví dụ này, để dễ minh họa, ta đặt số request tối đa là 300, cửa sổ lớn là 30 giây và mỗi ô nhỏ là 1 giây:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

const (
	MAXREQUEST = 300              // 限制最大请求数
	WINDOWTIME = 30 * time.Second // 最大窗口时间
)

type SlidingWindow struct {
	smallWindowTime int64         // 小窗口时间大小
	smallWindowNum  int64         // 小窗口总数
	smallWindowCap  int           // 小窗口请求容量
	counters        map[int64]int // 小窗口计数器
	mu              sync.Mutex    // 锁
}

func NewSlidingWindow(smallWindowTime time.Duration) (*SlidingWindow, error) {
	num := int64(WINDOWTIME / smallWindowTime) // 小窗口总数
	return &SlidingWindow{
		smallWindowTime: int64(smallWindowTime),
		smallWindowNum:  num,
		smallWindowCap:  MAXREQUEST / int(num),
		counters:        make(map[int64]int),
	}, nil
}

func (sw *SlidingWindow) ReqLimit() bool {
	sw.mu.Lock()
	sw.mu.Unlock()

	// 获取当前小格子窗口所在的时间值
	curSmallWindowTime := time.Now().Unix()
	// 计算当前小格子窗口起始时间
	beginTime := curSmallWindowTime - sw.smallWindowTime*(sw.smallWindowNum-1) 
    
	// 计算当前小格子窗口请求总数
	var count int
	for sWindowTime, counter := range sw.counters { // 遍历计数器
		if sWindowTime < beginTime { // 判断不是当前小格子
			delete(sw.counters, sWindowTime) 
		} else {
			count += counter // 当前小格子窗口计数器累加
		}
	}

	// 当前小格子请求到达请求限制，请求失败，返回 false
	if count >= sw.smallWindowCap {
		return false
	}

	// 没有到达请求上限，当前小格子窗口计数器+1，请求成功
	sw.counters[curSmallWindowTime]++
	return true
}

func main() {
	var wg sync.WaitGroup
	sw, _ := NewSlidingWindow(1 * time.Second)
	fmt.Println("num:", sw.smallWindowNum, "cap:", sw.smallWindowCap)

	for i := 0; i < 15; i++ {
		wg.Add(1)

		fmt.Println("req start:", i, time.Now())

		go func(i int) {
			if sw.ReqLimit() {
				fmt.Println("req counter: ", time.Now())
			}
			wg.Done()
		}(i)
		time.Sleep(200 * time.Millisecond)
	}
	wg.Wait()
}
```

**Thuật toán Sliding Window giải quyết vấn đề “thời điểm tới hạn” như thế nào?**

> Vẫn lấy ví dụ giới hạn 30 request trong 1 phút.
>
> Tại giây `21:30:59`, có 30 request rơi vào ô màu xám ở hình 2; đến giây `21:31:01`, lại có 30 request rơi vào ô màu cam ở hình 2. Khi đến `21:31:01`, cửa sổ trượt sang phải một ô (như mũi tên ở hình 2). Lúc này tổng số request nằm trong cửa sổ lớn là 60, vượt quá hạn mức 30, nên hệ thống lập tức phát hiện vượt ngưỡng và kích hoạt giới hạn lưu lượng.

**Tại sao nói chỉ giải quyết được một phần (nhược điểm)?**

> Điều này phụ thuộc vào độ lớn của từng ô thời gian nhỏ. Ví dụ ở trên mỗi ô là 10 giây, nhưng nếu lưu lượng đột biến xảy ra ở mức micro-giây thì vẫn có thể vượt ngưỡng. Dù có chia nhỏ đơn vị thời gian hơn nữa thì về lý thuyết lưu lượng vẫn có thể dồn ở mức mịn hơn.
>
> Vậy giải quyết thế nào?
>
> **Rate Limiting đa tầng (multi-level rate limiting)**: thiết lập nhiều quy tắc giới hạn cho cùng một API, ví dụ đồng thời áp dụng `30 req / 1 phút` và `2 req / 100ms`.

**Sự khác biệt so với thuật toán Counter (Fixed Window):**

> Thực chất Counter là một cửa sổ thời gian cố định chỉ có duy nhất 1 ô lớn và nhảy từng ô lớn về phía trước. Sliding Window trượt về phía trước theo từng ô nhỏ. Có thể xem Fixed Window là một trường hợp đặc biệt của Sliding Window.
>
> Các ô nhỏ được chia càng mịn thì sự dịch chuyển của cửa sổ trượt càng mượt mà.

### 3.3 Thuật toán Leaky Bucket (Thùng rò)

Hãy xem hình minh họa dưới đây:

![image-20220510191200907](https://img2022.cnblogs.com/blog/650581/202205/650581-20220512195938707-1965189449.png)

Hình trên minh họa rất trực quan về thuật toán Leaky Bucket:

> Hình (a): Có một vòi nước với van điều chỉnh, bên dưới là một chiếc thùng hứng nước có đục một lỗ nhỏ ở đáy để thoát nước. Ví mỗi request như nước: nước chảy vào thùng trước, sau đó thoát ra ngoài với một tốc độ không đổi. Nếu vòi mở quá mạnh khiến nước trong thùng đầy và tràn ra ngoài, phần nước tràn tương ứng với các request dư thừa bị loại bỏ.
>
> Hình (b): Thuật toán hóa hình (a).
>
> Tốc độ request đi vào là không cố định (có thể vào với bất kỳ tốc độ nào), nhưng tốc độ request đi ra được giữ cố định. Ta đếm số request đi vào thùng (mực nước hiện tại). Khi số request vượt quá dung lượng thùng (mực nước tối đa), thùng tràn và các request vượt mức bị loại bỏ.
>
> Thuật toán này thường được gọi là **điều tiết lưu lượng (traffic shaping)**, vì dù tốc độ đi vào nhanh đến đâu thì tốc độ đi ra vẫn luôn đều đặn.

Một bản demo bằng Go:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

const (
	MAXREQUEST = 5
)

type LeakyBucket struct {
	capacity      int        // 桶的容量 - 最高水位
	currentReqNum int        // 桶中当前请求数量 - 当前水位
	lastTime      time.Time  // 桶中上次请求时间 - 上次放水时间
	rate          int        // 桶中流出请求的速率，每秒流出多少请求,水流速度/秒
	mu            sync.Mutex // 锁
}

func NewLeakyBucket(rate int) *LeakyBucket {
	return &LeakyBucket{
		capacity: MAXREQUEST, //容量
		lastTime: time.Now(),
		rate:     rate,
	}
}

func (lb *LeakyBucket) ReqLimit() bool {
	lb.mu.Lock()
	lb.mu.Unlock()

	now := time.Now()
	// 计算距离上次放水时间间隔
	gap := now.Sub(lb.lastTime)
	fmt.Println("gap：", gap)
	if gap >= time.Second {
		// gap 这段时间流出的请求数=gap时间 * 每秒流出速率
		out := int(gap/time.Second) * lb.rate

		// 计算当前桶中请求数
		lb.currentReqNum = maxInt(0, lb.currentReqNum-out)
		lb.lastTime = now
	}

	// 桶中的当前请求数大于桶容量，请求失败
	if lb.currentReqNum >= lb.capacity {
		return false
	}

	// 若没超过桶容量，桶中请求量+1，返回true
	lb.currentReqNum++
	fmt.Println("curReqNum:", lb.currentReqNum)
	return true
}

func maxInt(a, b int) int {
	if a > b {
		return a
	}
	return b
}

// 测试
func main() {
	var wg sync.WaitGroup

	lb := NewLeakyBucket(1)
	fmt.Println("cap:", lb.capacity)

	for i := 0; i < 15; i++ {
		wg.Add(1)

		fmt.Println("req start:", i, time.Now())

		go func(i int) {
			if lb.ReqLimit() {
				fmt.Println("req counter: ", time.Now())
			}
			wg.Done()
		}(i)
		time.Sleep(10 * time.Millisecond)
	}
	wg.Wait()
}
```

**Nhược điểm:**

> Thuật toán Leaky Bucket bảo vệ tốt cho hệ thống, nhưng khi có lượng lớn request ập đến cùng lúc vẫn sẽ loại bỏ rất nhiều request, dẫn đến tỷ lệ request thất bại cao.

### 3.4 Thuật toán Token Bucket (Thùng thẻ bài)

Ở thuật toán Leaky Bucket, tốc độ đi vào không ổn định còn tốc độ đi ra ổn định.

Nếu Leaky Bucket đưa trực tiếp request vào thùng thì **Token Bucket** (đúng như tên gọi) lại đưa các thẻ bài (token) vào thùng. Một request muốn được xử lý tiếp thì phải lấy được một token từ thùng; nếu không lấy được thì bị từ chối.

Khi số token đạt đến dung lượng tối đa của thùng, token dư sẽ bị bỏ qua. Vì token được sinh ra đều đặn nên tốc độ token đi vào thùng là ổn định.

Do ta tự chủ động sinh token nên có thể kiểm soát tốc độ sinh nhanh hay chậm, nhờ vậy hệ thống có khả năng ứng phó với lưu lượng đột biến (burst traffic) ở một mức độ nhất định. Tất nhiên không thể chịu tải đột biến vô hạn vì tài nguyên có giới hạn, do đó dung lượng tối đa của thùng token vẫn phải bị khống chế.

Thuật toán Token Bucket được minh họa như sau:

![image-20220512024641528](https://img2022.cnblogs.com/blog/650581/202205/650581-20220512195938674-2080220806.png)

Tóm tắt một số tham số quan trọng của thuật toán Token Bucket:

> 1. Dung lượng của thùng token (`capacity`)
> 2. Tốc độ sinh token, ví dụ số token sinh ra mỗi giây (`rate`)
> 3. Lưu lượng giới hạn tối đa, dung lượng request tối đa (liên quan đến tổng số token trong thùng)

Bản demo bằng Go:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

const (
	MAXREQUEST = 5
)

type TokenBucket struct {
	capacity        int       // 桶的容量
	currentTokenNum int       // 当前桶中tokent总量
	lastTime        time.Time // 上次发放 tokent 时间
	rate            int       // 流出(发放) tokent 速率， token/s - 每秒发放多少个token
	mu              sync.Mutex
}

func NewTokenBucket(rate int) *TokenBucket {
	return &TokenBucket{
		capacity: MAXREQUEST,
		lastTime: time.Now(),
		rate:     rate,
	}
}

func (tb *TokenBucket) ReqLimit() bool {
	tb.mu.Lock()
	tb.mu.Unlock()

	now := time.Now()
	// 距离上次发放令牌间隔时间
	gap := now.Sub(tb.lastTime)
	fmt.Println("gap: ", gap)
	if gap >= time.Second {
		// 这段时间发放的token数 = gap时间(秒为单位) * 每秒发放token速率
		in := int(gap/time.Second) * tb.rate
		// 这段时间桶中的token总量
		// tb.currentTokenNum+in : 当前已有的token总量+发放的token树
		// 当前桶中的token数量当然不能超过桶的最大容量
		tb.currentTokenNum = minInt(tb.capacity, tb.currentTokenNum+in)
		tb.lastTime = now
	}

	// 没有token，请求失败
	if tb.currentTokenNum <= 0 {
		return false
	}

	// 如果有token，当前 token 数量-1，也就是发放token，请求成功
	tb.currentTokenNum--
	fmt.Println("curTokenNum:", tb.currentTokenNum)
	return true
}

func minInt(a, b int) int {
	if a < b {
		return a
	}
	return b
}

// 测试
func main() {
	var wg sync.WaitGroup

	tb := NewTokenBucket(3)
	fmt.Println("cap:", tb.capacity)

	for i := 0; i < 15; i++ {
		wg.Add(1)

		fmt.Println("req start:", i, time.Now())

		go func(i int) {
			if tb.ReqLimit() {
				fmt.Println("req counter: ", time.Now())
			}
			wg.Done()
		}(i)
		time.Sleep(1 * time.Second)
	}
	wg.Wait()
}
```

Vì thùng có thể tích trữ sẵn token nên thuật toán Token Bucket hỗ trợ xử lý các đợt lưu lượng đột biến ở một mức độ nhất định, mang lại trải nghiệm thân thiện hơn cho người dùng.

## 4. Tham khảo

- https://www.cnblogs.com/liqiangchn/p/14253924.html Tác giả: 我又不乱来
- https://juejin.cn/post/6870396751178629127 Tác giả: 超悦人生
- https://en.wikipedia.org/wiki/Rate_limiting
- https://en.wikipedia.org/wiki/Token_bucket
- https://medium.com/figma-design/an-alternative-approach-to-rate-limiting-f8a06cf7c94c Tác giả: Nikrad Mahdi
- http://dockone.io/article/10569
- https://gobyexample.com/rate-limiting
- https://www.cnblogs.com/Tony100/p/14416305.html Tác giả: tony
