

## Tại sao lại có Service Registry (Trung tâm đăng ký dịch vụ)

Tại sao lại cần có Service Registry?

Trong mô hình giao tiếp yêu cầu Client-Server (máy khách - máy chủ), máy khách gửi yêu cầu HTTP đến máy chủ, máy chủ xử lý yêu cầu HTTP, như vậy là hoàn thành một lần yêu cầu - phản hồi dịch vụ HTTP. Khi phát triển các ứng dụng web nguyên khối (Monolithic) có chức năng đơn giản, mô hình giao tiếp này về cơ bản đáp ứng được nhu cầu.

![客户端-服务端](https://github.com/user-attachments/assets/71909f22-fc3f-411d-ad7e-01d4ae63b124)


Tuy nhiên, khi nghiệp vụ phát triển, chức năng ngày càng nhiều, lúc này người ta sẽ tách khối nguyên khối lớn phức tạp thành nhiều ứng dụng (tách ứng dụng theo chiều dọc), và các dịch vụ giữa mỗi ứng dụng có thể gọi nhau thông qua HTTP API.

Tách sâu hơn nữa, kiến trúc Microservices sẽ được sử dụng để tiếp tục chia nhỏ kiến trúc ứng dụng ban đầu thành nhiều dịch vụ "siêu nhỏ" (micro) hơn.

Số lượng dịch vụ ngày càng nhiều, làm thế nào để tìm thấy nhà cung cấp dịch vụ (Service Provider) cần thiết trong hàng loạt dịch vụ?

![服务调用者-服务提供者](https://github.com/user-attachments/assets/5a3aa211-9415-4c1c-abf4-755dbe881fb0)


Số lượng dịch vụ ngày càng nhiều, làm thế nào để quản lý chúng một cách đơn giản và hiệu quả?

Ví dụ: khi địa chỉ dịch vụ thay đổi (thêm, xóa, cập nhật địa chỉ dịch vụ, v.v.), làm sao để thông báo kịp thời cho bên gọi dịch vụ (Service Caller) mà không cần sửa code hoặc cấu hình thủ công?

Nếu dịch vụ thay đổi thường xuyên nhưng không làm gián đoạn hệ thống, đồng thời bên gọi vẫn nhận biết được sự thay đổi của dịch vụ, phải làm thế nào? Điều này đòi hỏi khả năng nhận biết động (dynamic awareness) khi dịch vụ trực tuyến hoặc ngoại tuyến (online/offline).

Tất cả những vấn đề trên đều liên quan đến giao tiếp giữa các dịch vụ.

Lúc này, có thể cung cấp một phần mềm chuyên dụng (trung tâm đăng ký và khám phá dịch vụ - Service Registry & Service Discovery) để giải quyết các vấn đề sau:

- Tính động (Dynamicity): Vấn đề thay đổi của các instance dịch vụ, thường xuyên khởi chạy (online), ngừng hoạt động (offline), mở rộng (scale out), v.v.

- Vị trí mạng (Network Location): Bên gọi dịch vụ, tức là Service Consumer (bên tiêu thụ dịch vụ), không cần quan tâm đến vị trí mạng cụ thể của Service Provider (nhà cung cấp dịch vụ).

Ngoài ra còn có thể mở rộng thêm các chức năng như: cân bằng tải (Load Balancing), khả năng chịu lỗi (Fault Tolerance), v.v.


## Trung tâm đăng ký và khám phá dịch vụ (Service Registry & Discovery)

### Service Registry và Service Discovery là gì

**Đăng ký dịch vụ (Service Registration)**: Khi dịch vụ khởi động, Service Provider đăng ký "vị trí" của mình (IP + Port) cùng một số metadata (phiên bản, nhãn/tag, v.v.) vào **Service Registry**.

**Khám phá dịch vụ (Service Discovery)**: Trước khi gọi đến dịch vụ đó, các dịch vụ khác sẽ truy vấn Service Registry để lấy dữ liệu vị trí của nó, sau khi nhận được dữ liệu mới tiến hành gửi yêu cầu.

> Service Registry giống như một cuốn danh bạ điện thoại ghi lại các số điện thoại: nếu muốn gọi điện cho ai đó, trước tiên bạn tra danh bạ để tìm số điện thoại của người đó, rồi mới bấm số gọi.

![服务注册与发现中心简图](https://github.com/user-attachments/assets/8b84b9d7-3bf1-48f9-9293-b6ce7bdd96e3)

(Sơ đồ đơn giản về trung tâm đăng ký và khám phá dịch vụ)


### Chức năng của Service Registry

Làm thế nào để xây dựng một Service Registry? Trước tiên cần suy nghĩ xem Service Registry phải cung cấp những chức năng gì.


Ban đầu, mô hình giao tiếp đơn giản nhất là mô hình Client gửi yêu cầu - Server phản hồi. Bây giờ, ở giữa xuất hiện thêm một Service Registry, như sơ đồ đơn giản bên dưới.


![服务注册与发现中心简图](https://github.com/user-attachments/assets/8b84b9d7-3bf1-48f9-9293-b6ce7bdd96e3)


**Giới thiệu chức năng**:

- Lưu trữ dữ liệu liên quan đến dịch vụ
- Tự động nhận biết khi dịch vụ online/offline
- Chịu lỗi và kiểm tra sức khỏe (Health Check), tự động loại bỏ các instance dịch vụ bị lỗi
- Cân bằng tải (Load Balancing), tự động phân phối yêu cầu đến nhiều instance dịch vụ

### Mô tả quy trình các chức năng liên quan

**Đăng ký dịch vụ (Service Registration)**:

- Khi dịch vụ khởi động, Service Provider gửi và đăng ký dữ liệu liên quan đến dịch vụ vào Service Registry — "Tôi là ai, tôi ở đâu".

Ví dụ khi đăng ký dịch vụ `UserService`, dưới đây là một mẫu dữ liệu liên quan của nó:

```json
{
  "serviceName": "UserService",
  "instanceId": "user-service-001", 
  "host": "192.168.1.10",
  "port": 8080,
  "healthCheckUrl": "http://192.168.1.10:8080/health",
  "metadata": {
    "version": "1.0.0",
    "weight": 100
  }
}
```

**Kiểm tra sức khỏe (Health Check)**:

- Cách thứ nhất: Heartbeat (nhịp tim) — dịch vụ cần gửi heartbeat định kỳ (ví dụ mỗi 30 giây) để báo cho Service Registry biết "Tôi vẫn còn sống".

- Cách thứ hai: Kiểm tra HTTP — truy cập vào endpoint kiểm tra sức khỏe.

- Cách thứ ba: Kiểm tra TCP — kiểm tra khả năng kết nối của port.


**Khám phá dịch vụ (Service Discovery)**:

- Client (bên gọi dịch vụ hoặc Service Consumer) trước tiên tìm kiếm và lấy dữ liệu vị trí dịch vụ từ Service Registry, thông thường sẽ nhận được danh sách các instance khả dụng của một dịch vụ nào đó.

Thông tin trả về:

```json
[
  {
    "host": "192.168.1.10",
    "port": 8080,
    "weight": 100,
    "status": "UP"
  },
  {
    "host": "192.168.1.11", 
    "port": 8080,
    "weight": 100,
    "status": "UP"
  }
]
```


**Gọi dịch vụ (Service Invocation)**:

- Dựa trên vị trí dịch vụ đã lấy được để gửi yêu cầu đến Server (Service Provider) và nhận dữ liệu liên quan.

Nếu có chiến lược cân bằng tải, hệ thống sẽ chọn một instance khả dụng để gửi yêu cầu dựa trên các chiến lược như Round Robin (xoay vòng), Random (ngẫu nhiên), Least Connections (ít kết nối nhất), Weight (trọng số), v.v.


**Hủy đăng ký dịch vụ (Service Deregistration / Offline)**:

Nếu một dịch vụ ngừng cung cấp dịch vụ, cần phải hủy đăng ký (deregister) dịch vụ đó.

- Thứ nhất: Chủ động hủy đăng ký dịch vụ. Service Provider chủ động gửi yêu cầu hủy đăng ký dịch vụ đến Service Registry.

- Thứ hai: Service Registry kiểm tra sức khỏe dịch vụ (heartbeat, kiểm tra health endpoint) và loại bỏ các dịch vụ bất thường.


Nếu một dịch vụ đã offline, làm thế nào để Client (bên gọi dịch vụ) biết được? Nếu không biết, dịch vụ sẽ không khả dụng và ảnh hưởng đến trải nghiệm người dùng.

- Cách thứ nhất: Client định kỳ kiểm tra tại Service Registry xem dịch vụ có còn tồn tại hay không.

- Cách thứ hai: Service Registry chủ động thông báo cho Client biết một dịch vụ nào đó đã offline để Client xử lý, chẳng hạn chuyển sang dịch vụ mới hoặc ngừng gọi dịch vụ đó.

Về bản chất, điều này đảm bảo khi dịch vụ gặp sự cố bất thường, Client có thể nhận biết để xử lý kịp thời, tránh tình trạng dịch vụ không khả dụng.

### Sơ đồ quy trình tổng thể

```text
                    ┌─────────────────────┐
                    │   服务注册中心      │
                    │  (Registry Center)  │
                    │                     │
                    │ ┌─────────────────┐ │
                    │ │   服务列表      │ │
                    │ │                 │ │
                    │ │ UserService:    │ │
                    │ │ - 192.168.1.10  │ │
                    │ │ - 192.168.1.11  │ │
                    │ │                 │ │
                    │ │ OrderService:   │ │
                    │ │ - 192.168.1.20  │ │
                    │ │ - 192.168.1.21  │ │
                    │ └─────────────────┘ │
                    └─────────────────────┘
                           ↑         ↑
                    注册   │         │ 查询
                           │         │
         ┌─────────────────┴───┐   ┌─┴─────────────────┐
         │                     │   │                   │
         │   UserService       │   │   OrderService    │
         │   实例A             │   │   实例B           │ 
         │                     │-->│                   │
         │ IP: 192.168.1.10    │   │ IP: 192.168.1.20  │
         │ Port: 8080          │   │ Port: 8081        │
         │ Health: OK          │   │ Health: OK        │
         └─────────────────────┘   └───────────────────┘
                                            │
                                            │ OrderService调用UserService
                                            ↓
                                   ┌─────────────────┐
                                   │   UserService   │
                                   │   实例A         │
                                   │                 │
                                   │ 192.168.1.10    │
                                   └─────────────────┘

```


### Các chức năng khác cần cân nhắc

Phần trên đã tóm tắt các chức năng cơ bản của một Service Registry.

Tuy nhiên, đối với một Service Registry cấp doanh nghiệp (enterprise-grade), còn rất nhiều vấn đề khác cần cân nhắc:

1. Tính sẵn sàng cao (High Availability - HA)

   Nếu một Service Registry bị sập (down) và kéo theo các dịch vụ không thể sử dụng được, thì hệ thống chưa đạt được High Availability.

   Điều này liên quan đến việc bản thân Service Registry có tính sẵn sàng cao hay không.

   Ngoài ra còn có tính sẵn sàng cao của chính bản thân từng dịch vụ.

2. Xử lý ngoại lệ (Exception Handling)

   Khi dịch vụ gặp sự cố bất thường thì xử lý thế nào? Nên thực hiện Degradation (giáng cấp/hạ cấp), Circuit Breaking (ngắt mạch), hay phương án xử lý khác.


## Các mô hình đăng ký dịch vụ (Service Registration Patterns)

### Mô hình đăng ký dịch vụ

Các mô hình đăng ký dịch vụ bao gồm: Self-Registration (tự đăng ký) và Third-Party Registration (đăng ký thông qua bên thứ ba).

#### 1. Mô hình tự đăng ký (Self-Registration Pattern):

Bản thân Service Provider (hoặc thư viện client bên trong nó) tự đăng ký và hủy đăng ký chính nó với Service Registry.

Ví dụ: Eureka client chịu trách nhiệm xử lý mọi khía cạnh của việc đăng ký và hủy đăng ký instance dịch vụ.

Ưu điểm:

Đơn giản, không cần thêm thành phần phụ trợ.

Nhược điểm:

Instance dịch vụ bị phụ thuộc (coupled) vào Service Registry, phải triển khai code đăng ký cho từng ngôn ngữ lập trình khác nhau, khá bất tiện.

#### 2. Mô hình đăng ký qua bên thứ ba (Third-Party Registration Pattern):

Việc đăng ký và hủy đăng ký dịch vụ không do chính dịch vụ thực hiện, mà do một bên thứ ba đảm nhiệm. Bên thứ ba này được gọi là Service Registrar (bộ đăng ký dịch vụ).

Nó sẽ chịu trách nhiệm gọi thao tác liên quan đến dịch vụ thông qua bên thứ ba.

Service Registrar theo dõi sự thay đổi của các instance dịch vụ bằng cách polling (hỏi vòng) môi trường triển khai hoặc đăng ký nhận sự kiện (subscribe to events).

> Ứng dụng điển hình: `kube-proxy` và `kube-dns` của Kubernetes, cũng như các Sidecar proxy trong các giải pháp Service Mesh (như Istio).

Ưu điểm:

Giảm phụ thuộc (Decoupling) — các thao tác liên quan đến dịch vụ được tách rời khỏi Service Registry.

Nhược điểm:

Phát sinh thêm thành phần bên thứ ba, chuỗi xử lý dài hơn và độ phức tạp tăng lên.

## So sánh đặc tính của các Service Registry phổ biến

Như hình bên dưới:


![常用的服务注册中心特性](https://github.com/user-attachments/assets/07624596-8e75-4cfc-b330-638f1e04245c)



Từ các đặc tính trên có thể thấy, các phần mềm phổ biến này cung cấp nhiều chức năng phong phú hơn.

Bạn có thể tìm hiểu sâu hơn về một số phần mềm trên như etcd, Eureka, ZooKeeper, Consul, v.v.

## Giới thiệu etcd làm Service Registry

Trước đây tác giả có viết hai bài [etcd服务注册和服务发现](https://www.cnblogs.com/jiujuan/p/13200898.html) và [golang操作etcd基本例子](https://www.cnblogs.com/jiujuan/p/10930664.html), bạn có thể tham khảo.

etcd là một phần mềm lưu trữ dịch vụ có tính sẵn sàng cao (High Availability) và tính nhất quán mạnh (Strong Consistency) dựa trên thuật toán Raft.

Nó cung cấp cơ chế đăng ký dịch vụ và giám sát trạng thái sức khỏe dịch vụ: người dùng có thể đăng ký dịch vụ, thiết lập key TTL, lease (hợp đồng thuê) cho dịch vụ đã đăng ký, duy trì heartbeat định kỳ để giám sát dịch vụ, đồng thời hỗ trợ tính năng watch.



**Lease (hợp đồng thuê)**: Cụm etcd hỗ trợ các lease có vòng đời. Nếu cụm etcd không nhận được phản hồi trong khoảng thời gian TTL được thiết lập cho key, lease sẽ hết hạn. Khi lease hết hạn hoặc bị thu hồi (revoke), tất cả các cặp key-value gắn với lease đó sẽ bị xóa. Nếu không muốn bị xóa, có thể gia hạn định kỳ thông qua `KeepAlive`.

**Prefix (tiền tố)**: etcd có thể truy vấn tất cả các giá trị có cùng tiền tố key. Khi đăng ký dịch vụ, tính năng này có thể được dùng để nhóm các dịch vụ (service group).

**Watch (theo dõi/lắng nghe)**: Cơ chế watch có thể lắng nghe sự thay đổi giá trị của một key cụ thể, hoặc lắng nghe theo một phạm vi (range). Có thể tận dụng watch để theo dõi các thay đổi như xóa, cập nhật dịch vụ đã đăng ký, sau đó thông báo cho tất cả người dùng đã watch dịch vụ đó.



**High Availability (tính sẵn sàng cao)**: Bản thân etcd sử dụng kiến trúc phân tán và thiết kế dạng cụm (cluster), do đó nó có khả năng sẵn sàng cao.



Trong thư mục `clientv3` của etcd:

`client.go`

Struct chính là `Client`, cùng với các trường (field) chứa bên trong:

```go
// https://github.com/etcd-io/etcd/blob/release-3.4/clientv3/client.go#L72

type Client struct {
	Cluster
	KV
	Lease
	Watcher
	Auth
	Maintenance
    
    ... ...
}
```

`kv.go`, các thao tác chính của KV:

```go
// https://github.com/etcd-io/etcd/blob/release-3.4/clientv3/kv.go
type KV interface {
	// Put puts a key-value pair into etcd.
	Put(ctx context.Context, key, val string, opts ...OpOption) (*PutResponse, error)

	// Get retrieves keys.
	Get(ctx context.Context, key string, opts ...OpOption) (*GetResponse, error)

	// Delete deletes a key, or optionally using WithRange(end), [key, end).
	Delete(ctx context.Context, key string, opts ...OpOption) (*DeleteResponse, error)

	// Compact compacts etcd KV history before the given rev.
	Compact(ctx context.Context, rev int64, opts ...CompactOption) (*CompactResponse, error)

	Do(ctx context.Context, op Op) (OpResponse, error)

	// Txn creates a transaction.
	Txn(ctx context.Context) Txn
}
```

### Code mẫu Service Registration và Service Discovery

```go
package main

import (
	"log"
	"time"

	"go.etcd.io/etcd/clientv3"
    "go.etcd.io/etcd/mvcc/mvccpb"
)

const (
    dialTimeout = time.Second * 3
    endpoints   = []string{"192.168.1.109:2379"},
)

func NewConfig(dialTimeout time.Duration, endpoints []string) clientv3.Config {
	return clientv3.Config{
		DialTimeout: dialTimeout,
		Endpoints:   endpoints,
	}
}

func NewClient(cfg clientv3.Config) clientv3.Client {
	client, err := clientv3.New(cfg)
	if err != nil {
		log.Fatal(err)
	}
	return client
}

// func NewKV(client clientv3.Client) clientv3.KV {
//     return clientv3.NewKV(client)
// }

type Service struct {
    key string
    val string
	client *clientv3.Client
    keepAliveChan <-chan *clientv3.LeaseKeepAliveResponse
    leaseId clientv3.LeaseID
}

func NewService(key, val string) *Service {
    cli := NewClient(NewConfig(dialTimeout, endpoints))
    return &Service{
        client: cli, 
        key: key,
        val: val,
    }
}

// 注册服务并给定一个租期（租约）
func (s *Service) RegisterServiceWithLease(lease int64) error {
    // 申请一个 lease 时长的租约
    respLease, err := s.client.Grant(context.TODO(), lease)
    if err != nil {
        return err
    }
    // 注册服务并绑定租约
    _, err = s.client.Put(context.TODO(), s.key, s.val, clientv3.WithLease(respLease.ID))
    if err != nil {
        return err
    }

    // 续租
    keepAliveChan, err := s.client.KeepAlive(context.TODO(), respLease.ID)
    if err != nil {
        return err
    }
    s.keepAliveChan = keepAliveChan
    s.leaseID = respLease.ID
    return nil
}

// 获取服务，根据前缀获取所有服务
func (s *Service) GetServiceWithPrefix(prefix string) (map[string]string, error) {
    serviceMap = make(map[string]string, 0)

    resp, err := s.client.Get(context.TODO(), prefix, clientv3.WithPrefix())
    if err != nil {
        return serviceMap, err
    }
    if resp.Kvs == nil || len(resp.Kvs) == 0 {
        return serviceMap, errors.New("this is no service")
    }

    for i := range resp.Kvs {
        if val := resp.Kvs[i].Value; val != nil {
            key := string(resp.Kvs[i].Key)
            serviceMap[key] = string(resp.Kvs[i].Value)
        }
    }
    return serviceMap, nil
}

// 监听续租情况
func (s *Service) ListenLease() error {
    go func() {
        for {
            select {
            case keepResp := <-s.keepAliveChan:
                if keepResp == nil {
                    log.Println("lease is failed")
                    goto END
                } else {
                    log.Printfln("grant lease: ", s.leaseID)
                }
            }
        }
    END:
    }()
}

// 撤销租约
func (s *Service) RevokeLease() error {
    if _, err := s.client.Revoke(context.TODO(), s.leaseID); err != nil {
        return err
    }
    return nil
}

// 删除服务，根据前缀删除服务
func (s *Service) DeleteServiceWithPrefix(prefix string) error {
    deleteResp, err := s.client.Delete(context.TODO(), prefix, clientv3.WithPrefix())
    if err != nil {
        log.Println(err)
        return err
    }

    return nil
}

// 监听服务变化，根据前缀来监听服务操作变化
func (s *Service) ListenServiceWithPrefix(prefix string) error {
    watchRespChan := s.client.Watch(context.TODO(), prefix, clientv3.WithPrefix())

    for watchResp := range watchRespChan {
        for _, event := range watchResp.Events {
            switch event.Type {
            case mvccpb.PUT:
                log.Println("etcd put operation", string(event.Kv.Value))
            case mvccpb.DELETE:
                log.Printfln("etcd delete operation")
            }
        }
    }
}
```

## Tài liệu tham khảo

[etcd demo](https://etcd.io/docs/v3.4/demo/)

[etcd clientv3](https://github.com/etcd-io/etcd/tree/v3.3.18/clientv3)

[etcd服务发现](https://blog.csdn.net/blogsun/article/details/102861648)
