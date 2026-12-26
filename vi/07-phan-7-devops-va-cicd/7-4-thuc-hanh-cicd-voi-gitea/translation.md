## Giới thiệu Gitea

[Gitea](https://about.gitea.com/) là một nền tảng lưu trữ mã nguồn và cộng tác phát triển mã nguồn mở, gọn nhẹ, do cộng đồng Gitea phát triển và duy trì. Nó là giải pháp dịch vụ Git tự host (self-hosted) được viết bằng ngôn ngữ Go, với triết lý thiết kế là cung cấp một nền tảng quản lý mã nguồn đơn giản, dễ triển khai và dễ bảo trì.

Gitea có giao diện trực quan, tinh gọn, tính năng phong phú và thực dụng, đặc biệt phù hợp với các đội ngũ quy mô vừa và nhỏ cũng như lập trình viên cá nhân. Là một dự án hoàn toàn mã nguồn mở, mã nguồn của Gitea được lưu trữ trên GitHub và đón nhận đóng góp cũng như rà soát từ lập trình viên toàn cầu, đảm bảo tính minh bạch và khả năng cải tiến liên tục. Tên gọi Gitea kết hợp giữa "Git" và "Tea", tượng trưng cho tầm nhìn cộng tác viết code trong một không khí thoải mái.

> https://github.com/go-gitea/gitea

> docs.gitea.com

Các tính năng cốt lõi của Gitea xoay quanh lưu trữ mã nguồn Git, cung cấp quản lý repository, duyệt code, theo dõi issue, cộng tác Pull Request và các chức năng thiết yếu khác cho công việc hằng ngày của lập trình viên.

So với các nền tảng lưu trữ mã nguồn thương mại khác, điểm nổi bật nhất của Gitea là thiết kế gọn nhẹ và khả năng triển khai private (self-hosted). Người dùng có thể triển khai Gitea trên máy chủ của riêng mình, hoàn toàn kiểm soát mã nguồn và dữ liệu mà không cần phụ thuộc vào dịch vụ bên thứ ba.

Mô hình triển khai này cực kỳ hấp dẫn đối với các tổ chức có yêu cầu bảo mật dữ liệu, tuân thủ quy định (compliance) hoặc muốn tối ưu chi phí. Gói cài đặt của Gitea rất nhỏ, tiêu thụ ít tài nguyên, ngay cả máy chủ cấu hình thấp cũng chạy mượt mà, khiến nó trở thành lựa chọn lý tưởng cho môi trường hạn chế tài nguyên.

## Tính năng của Gitea

https://docs.gitea.com/zh-cn/

- Thiết kế gọn nhẹ: file binary của Gitea rất nhỏ, thường chỉ vài chục MB, tiêu thụ bộ nhớ thấp; hỗ trợ nhiều lựa chọn cơ sở dữ liệu như SQLite, MySQL, PostgreSQL...
- Dễ triển khai: Gitea hỗ trợ nhiều cách cài đặt như chạy trực tiếp file binary, triển khai bằng Docker container, triển khai bằng Kubernetes Helm Chart...
- Cung cấp đầy đủ tính năng cộng tác phát triển: quản lý repository, duyệt code, theo dõi issue, Pull Request, Wiki, quản lý milestone...
- Hỗ trợ Git Hooks, cho phép người dùng kích hoạt script tùy chỉnh khi có thao tác Git cụ thể.
- Tính năng Pull Request hỗ trợ code review trực tuyến; người review có thể bình luận trực tiếp trên từng dòng code và thảo luận chi tiết thay đổi.
- Hệ thống theo dõi Issue hoàn chỉnh, hỗ trợ tạo issue, giao người phụ trách, gắn nhãn và milestone, theo dõi trạng thái xử lý...
- Kho Package/Artifact: Gitea hỗ trợ quản lý hơn 20 loại gói phần mềm công khai hoặc riêng tư, bao gồm Cargo, Chef, Composer, Conan, Conda, Container, Helm, Maven, npm, NuGet, Pub, PyPI, RubyGems, Vagrant...
- CI/CD: Gitea Actions hỗ trợ tính năng CI/CD tương thích với GitHub Actions; người dùng có thể viết workflow bằng định dạng YAML quen thuộc và tái sử dụng rất nhiều plugin Actions có sẵn. Các plugin Actions có thể được tải từ bất kỳ website Git nào.
- Quản lý Organization và Team: Organization là đơn vị tổ chức cấp cao nhất, có thể chứa nhiều team và repository. Team là đơn vị con thuộc Organization, dùng để nhóm thành viên và phân quyền truy cập. Một Organization có thể tạo nhiều team với các quyền truy cập khác nhau.

Tài liệu so sánh với các công cụ lưu trữ Git khác: https://docs.gitea.com/zh-tw/installation/comparison

## Công tác chuẩn bị cho Gitea CI/CD

### Giới thiệu Gitea Actions

Gitea Actions là tính năng nổi bật được đưa vào từ phiên bản Gitea 1.19, mang lại khả năng Continuous Integration và Continuous Deployment nguyên bản (native) cho Gitea.

Trước đó, người dùng Gitea thường phải tích hợp công cụ CI/CD bên thứ ba như Jenkins, Drone... để tự động hóa build và triển khai. Sự ra đời của Gitea Actions khiến mọi thứ trở nên đơn giản hơn nhiều: người dùng có thể hoàn thành toàn bộ công việc lưu trữ mã nguồn và CI/CD ngay trên cùng một nền tảng.

Thiết kế của Gitea Actions kế thừa kinh nghiệm thành công từ GitHub Actions với định dạng định nghĩa workflow tương tự, nghĩa là người dùng đã quen với GitHub Actions có thể dễ dàng chuyển sang nền tảng Gitea.

Các khái niệm cốt lõi của Gitea Actions gồm ba cấp: Workflow, Job và Step. Workflow được định nghĩa trong file YAML, thường đặt trong thư mục gốc của repository.

- Workflow sử dụng Trigger để xác định thời điểm thực thi, có thể phản hồi các sự kiện như push, tạo Pull Request, phát hành tag, chạy định kỳ hoặc kích hoạt thủ công.

- Job là đơn vị tác vụ độc lập trong workflow, có thể cấu hình chạy song song hoặc tuần tự.

- Step là thao tác cụ thể trong job, chẳng hạn checkout code, cài đặt dependency, chạy lệnh hoặc gọi một Action.

### Giới thiệu Runner

Tương tự các giải pháp CI/CD khác như GitHub, Gitea không tự chạy Job mà ủy quyền cho Runner. Runner của Gitea Actions có tên là [act runner](https://gitea.com/gitea/act_runner), là một chương trình độc lập cũng được viết bằng Go, dựa trên một [fork](https://gitea.com/gitea/act) của [nektos/act](http://github.com/nektos/act).

Gitea Actions Runner là agent thực thi các tác vụ workflow, chịu trách nhiệm lắng nghe hàng đợi tác vụ, thực thi các step cụ thể và báo cáo kết quả thực thi để hoàn tất nhiệm vụ build, kiểm thử hoặc triển khai.

### Cài đặt Gitea bằng Docker

Tạo một thư mục `gitea-cicd`, trong thư mục đó tạo file `docker-compose.yml` và dán nội dung sau vào:

```bash
version: "3"

networks:
  gitea:
    external: false

services:
  server:
    image: docker.gitea.com/gitea:1.26.0
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    networks:
      - gitea
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3000:3000"
      - "222:22"
```

Khởi chạy từ `docker-compose.yml` bằng lệnh `docker-compose up -d` để chạy Gitea ở chế độ nền. Dùng `docker-compose ps` để kiểm tra xem Gitea đã chạy chưa. Đây chính là máy chủ Gitea.

Để dừng Gitea, chạy `docker-compose down`. Lệnh này sẽ dừng và xóa container, nhưng dữ liệu trong các volume vẫn được giữ nguyên.

> Bạn cũng có thể đưa gitea runner vào file `docker-compose.yml` ở trên để khởi chạy cùng nhau, tham khảo thêm tài liệu chính thức.

Sau khi cài đặt và khởi chạy xong Gitea, truy cập trên trình duyệt web:

- `http://<IP của bạn>:3000`

Hoàn tất thiết lập ban đầu:

- Cơ sở dữ liệu: SQLite (dùng cho đơn giản)
- Tài khoản admin: điền username, mật khẩu và các thông tin liên quan

**Kích hoạt Actions:**

- Từ phiên bản 1.21.0 trở đi, Actions được bật mặc định.
- Với các phiên bản trước 1.21.0, bạn cần thêm đoạn sau vào file cấu hình để bật:

> [actions]
> ENABLED=true

### Cài đặt Runner

Trong bài viết này, mình cài và sử dụng `act_runner` bằng file binary. Truy cập trang sau để tải `act_runner` phù hợp với hệ điều hành: https://gitea.com/gitea/act_runner/releases.

Tải `act_runner` trên Ubuntu:

```bash
sudo curl -L -o act_runner https://gitea.com/gitea/act_runner/releases/download/v0.4.1/act_runner-0.4.1-
linux-amd64
```

Cấp quyền thực thi:

```bash
sudo chmod a+x act_runner
```

**Cấu hình và đăng ký Runner với Gitea**

Trước khi chạy Runner, bạn cần dùng lệnh sau để đăng ký nó vào instance Gitea:

```bash
./act_runner register --no-interactive --instance <instance> --token <token>
```

Tài liệu: https://docs.gitea.com/zh-cn/usage/actions/quickstart

- Cần hai tham số bắt buộc: `instance` và `token`.

`instance` là địa chỉ instance Gitea của bạn, ví dụ `http://192.168.8.8:3000` hoặc `https://gitea.com`. Runner và các job container (do Runner khởi chạy để thực thi Job) sẽ kết nối tới địa chỉ này. Điều này nghĩa là nó có thể khác với `ROOT_URL` dùng cho truy cập web. Dùng địa chỉ loopback (như `127.0.0.1` hoặc `localhost`) không phải là lựa chọn tốt; nếu không chắc dùng địa chỉ nào thì thường nên chọn địa chỉ mạng LAN.

```
`token` dùng để xác thực và định danh, ví dụ `P2U1U0oB4XaRCi8azcngmPCLbRpUGapalhmddh23`. Nó chỉ dùng được một lần và không thể dùng để đăng ký nhiều Runner. Bạn có thể lấy `token` ở các cấp độ khác nhau để tạo Runner tương ứng:

- Cấp instance: trang cài đặt admin, ví dụ `<your_gitea.com>/admin/actions/runners`.
- Cấp organization: trang cài đặt organization, ví dụ `<your_gitea.com>/<org>/settings/actions/runners`.
- Cấp repository: trang cài đặt repository, ví dụ `<your_gitea.com>/<owner>/<repo>/settings/actions/runners`.
```

**Hướng dẫn lấy token cấp instance**

Để lấy token cấp instance, sau khi đăng nhập Gitea (ở đây mình cài Gitea v1.26.0), nhấn vào ảnh đại diện admin ở góc trên bên phải, sau đó chọn menu Settings:

![Lấy token](../../../images/gitea-cicd-setting-runner-token-img.png)

![Lấy token 02](../../../images/gitea-cicd-setting-runner-token-img02.png)

![Lấy token 03](../../../images/gitea-cicd-setting-runner-token-img03.png)

### Đăng ký Runner vào Gitea

Ví dụ lệnh đăng ký với Gitea:

```bash
./act_runner register \
  --no-interactive \
  --instance http://127.0.0.1:3000 \
  --token wPeu9wd9pzQvKujSgeqRDoUWDRqr8aoIxOB7mkRS \
  --name node-01 \
  --labels ubuntu-latest
```

- `--instance`: địa chỉ truy cập Gitea, thông thường là địa chỉ LAN `192.168..:3000`; ở đây mình ghi địa chỉ loopback cho tiện (thực tế không khuyến khích).
- `--labels`: khi viết cấu hình CI/CD có thể dùng labels để khớp với runner này, tức là file CI đó sẽ chạy trên runner này.
- `--name`: tên của runner.

> Thông tin hiển thị khi đăng ký thành công:
>
> INFO Registering runner, arch=amd64, os=linux, version=v0.4.1.
> WARN Runner in user-mode.
> DEBU Successfully pinged the Gitea instance server
> INFO Runner registered successfully.

Hiển thị trong trang quản trị sau khi đăng ký và chạy:

![Hiển thị labels](../../../images/gitea-cicd-setting-runner-label-img.png)

### Khởi chạy Runner

Cuối cùng, khởi chạy Runner:

```bash
./act_runner daemon
```

Hiển thị trong trang quản trị:

![Trạng thái runner](../../../images/gitea-cicd-setting-runner-running-img.png)

### Sử dụng Actions và bật workflow cho repository

Ngay cả khi instance Gitea đã bật Actions, các repository mặc định vẫn tắt Actions.

Để bật, hãy vào trang Settings của repository (ví dụ `your_gitea.com/<owner>/repo/settings`) và bật tùy chọn `Enable Repository Actions`.

### Cú pháp workflow

Cú pháp workflow của GitHub Actions:

- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax

## Thực hành Gitea CI/CD

### CI đơn giản nhất

Tạo thư mục dự án `go-demo-actions`, bên trong tạo thư mục `.gitea/workflows`, rồi tạo file `demo.yaml` trong `workflows` với nội dung như sau:

```yaml
name: Gitea Actions Demo
run-name: ${{ gitea.actor }} is testing out Gitea Actions 🚀
on: [push]

jobs:
  Explore-Gitea-Actions:
    runs-on: ubuntu-latest
    steps:
      - run: echo "🎉 The job was automatically triggered by a ${{ gitea.event_name }} event."
      - run: echo "🐧 This job is now running on a ${{ runner.os }} server hosted by Gitea!"
      - run: echo "🔎 The name of your branch is ${{ gitea.ref }} and your repository is ${{ gitea.repository }}."
      - name: Check out repository code
        uses: actions/checkout@v4
      - run: echo "💡- The ${{ gitea.repository }} repository has been cloned to the runner."
      - run: echo "🖥️ The workflow is now ready to test your code on the runner."
      - name: List files in the repository
        run: |
          ls ${{ gitea.workspace }}
      - run: echo "🍏 This job's status is ${{ job.status }}."
```

Thực hiện `git push` lên máy chủ Gitea, workflow sẽ tự động chạy với kết quả như hình dưới:

![cicd-go-demo-action](../../../images/gitea-cicd-demo-actions-img.png)

### CI cho chương trình Go đơn giản nhất

Cấu trúc thư mục chương trình Go như hình dưới:

![Cấu trúc thư mục chương trình Go](../../../images/gitea-cicd-go-app-img.png)

`main.go`

```go
package main

import (
	"fmt"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello CI/CD")
	})

	// 健康检查端点
	http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello health")
	})

	http.ListenAndServe(":8080", nil)
}
```

`go.mod`

```go
module my-go-app

go 1.23.11
```

`ci.yml`

```yaml
name: Go CI/CD

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest  # 使用已部署的 act_runner
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.23.11'

      - name: Install dependencies
        run: go mod download

      - name: Run Tests
        run: go test -v ./...

      - name: Build
        run: CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -v -o my-app .

      # (可选) 将构建的二进制文件或Docker镜像推送到服务器，
      # 这里示例可以上传 artifacts 用于发布
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: my-go-app
          path: my-app
```

Sau đó `git push` lên repository trên Gitea, runner sẽ tự động chạy `ci.yml`:

![Chạy CI](../../../images/gitea-cicd-run-my-go-app-img.png)

### Thêm test cho chương trình Go

Vẫn giữ nguyên cấu trúc thư mục ở trên:

- Mã nguồn `main.go`

```go
package main

import (
	"fmt"
	"net/http"
	"os"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	// 配置信息
	port := getEnv("PORT", "8080")
	env := getEnv("APP_ENV", "development")

	r := gin.Default()

	// 健康检查端点
	r.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"status":    "healthy",
			"timestamp": time.Now().Format(time.RFC3339),
			"env":       env,
		})
	})

	// 主页面
	r.GET("/", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"message":    "Hello from Gitea Actions!",
			"version":    "1.0.0",
			"framework":  "Gin",
			"env":        env,
			"hostname":   getHostname(),
			"timestamp":  time.Now().Format(time.RFC3339),
		})
	})

	// 版本信息
	r.GET("/version", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"version":   "1.0.0",
			"buildTime": time.Now().Format(time.RFC3339),
			"gitCommit": getEnv("GIT_COMMIT", "unknown"),
		})
	})

	fmt.Printf("Server starting on port %s (env: %s)\n", port, env)
	if err := r.Run(":" + port); err != nil {
		fmt.Printf("Failed to start server: %v\n", err)
		os.Exit(1)
	}
}

func getEnv(key, defaultValue string) string {
	if value := os.Getenv(key); value != "" {
		return value
	}
	return defaultValue
}

func getHostname() string {
	if hostname, err := os.Hostname(); err == nil {
		return hostname
	}
	return "unknown"
}
```

- Mã nguồn `mian_test.go`

```go
package main

import (
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/gin-gonic/gin"
)

func TestMain(m *testing.M) {
	gin.SetMode(gin.TestMode)
	m.Run()
}

func TestHealthEndpoint(t *testing.T) {
	router := gin.New()
	router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "healthy"})
	})

	req, _ := http.NewRequest("GET", "/health", nil)
	w := httptest.NewRecorder()
	router.ServeHTTP(w, req)

	if w.Code != http.StatusOK {
		t.Errorf("Expected status code %d, got %d", http.StatusOK, w.Code)
	}
}

func TestMainEndpoint(t *testing.T) {
	router := gin.New()
	router.GET("/", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"message": "Hello from Gitea Actions!"})
	})

	req, _ := http.NewRequest("GET", "/", nil)
	w := httptest.NewRecorder()
	router.ServeHTTP(w, req)

	if w.Code != http.StatusOK {
		t.Errorf("Expected status code %d, got %d", http.StatusOK, w.Code)
	}
}
```

- `go.mod` thêm `require github.com/gin-gonic/gin v1.9.1`

```go
module my-go-app

go 1.23.11


require github.com/gin-gonic/gin v1.9.1
```

- `ci.yml`

```yaml
name: Go CI/CD

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest  # 使用已部署的 act_runner
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        env:
          HTTP_PROXY: http://127.0.0.1:10808
          HTTPS_PROXY: http://127.0.0.1:10808

      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.23.11'

      - name: Install dependencies
        env:
          GOPROXY: https://goproxy.cn,direct
          GO111MODULE: "on"
        run: go mod tidy

      - name: Run Tests
        run: go test -v ./...

      - name: Build
        run: CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -v -o my-app .

      # (可选) 将构建的二进制文件或Docker镜像推送到服务器，
      # 这里示例可以上传 artifacts 用于发布
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: my-go-app
          path: my-app
```

Lưu ý:

Trong `ci.yml`, bước tải `actions/checkout` kéo từ GitHub nên đôi khi không tải được và báo lỗi; vì thế ở đây cấu hình thêm proxy.

Ngoài ra, khi tải các gói Go cũng đã cấu hình thêm proxy `GOPROXY: https://goproxy.cn,direct`.

Push các thay đổi trên lên máy chủ Gitea, runner sẽ tự động chạy `ci.yml`.

## Khác: Giới thiệu các mô hình branching

### Mô hình nhánh main / dev / feature

- `main`      → Môi trường production (ổn định)
- `dev`       → Môi trường tích hợp (kiểm thử)
- `feature/*` → Phát triển tính năng

**Nhánh `main`**

- Cấm push trực tiếp
- Bắt buộc merge qua Pull Request (PR)
- Bắt buộc CI pass

**Nhánh `dev`**

- Cho phép lập trình viên merge
- Vẫn khuyến nghị đi qua PR

### Mô hình nhánh chuẩn GitFlow

Cấu trúc nhánh:

```bash
main        → 生产环境（线上）
develop     → 开发主线（集成）
feature/*   → 功能开发
release/*   → 发布准备
hotfix/*    → 紧急修复
```

Quan hệ luân chuyển:

```bash
feature → develop → release → main
                        ↑
                    hotfix
```

### Minh họa GitFlow bằng ví dụ go-shop

#### Thực hành GoShop: từ v0.5 → v0.6

Trạng thái hiện tại:

- `main`: v0.5 (phiên bản đang chạy production)
- Bạn cần phát triển: v0.6

**Step 1: Khởi tạo GitFlow**

------

```
git checkout main
git checkout -b develop
git push origin develop
```

------

👉 Hiện tại:

- `main` = production
- `develop` = nhánh chính cho phiên bản tiếp theo

**Step 2: Phát triển tính năng (`feature`)**

Ví dụ: phát triển "hệ thống đơn hàng"

```
git checkout develop
git checkout -b feature/order
```

------

Sau khi phát triển xong:

```
git add .
git commit -m "feat: order module"
git push origin feature/order
```

------

👉 Trên Gitea:

- Tạo PR: `feature/order` → `develop`
- Code Review
- Merge

**Step 3: Tạo nhánh `release` (bước then chốt)**

------

👉 Khi các tính năng của v0.6 hoàn tất:

```
git checkout develop
git checkout -b release/v0.6
git push origin release/v0.6
```

------

👉 Vai trò của nhánh `release`:

- Thực hiện kiểm thử cuối cùng
- Sửa bug
- Không thêm tính năng mới ❗

**Step 4: Phát hành lên production (merge vào `main`)**

------

```
git checkout main
git merge release/v0.6
git push origin main
```

Gắn Tag (bắt buộc)

```
git tag v0.6
git push origin v0.6
```

**Step 5: Merge ngược về `develop` (nhiều người hay quên)**

------

```
git checkout develop
git merge release/v0.6
git push origin develop
```

------

👉 Mục đích:

Tránh làm mất các bản sửa lỗi từ nhánh `release`

**Step 6: Xóa nhánh `release`**

------

```
git branch -d release/v0.6
git push origin --delete release/v0.6
```

#### Sửa lỗi khẩn cấp (quy trình `hotfix`)

Kịch bản: phiên bản v0.6 trên production gặp bug

**Step 1: Tạo `hotfix` từ `main`**

```
git checkout main
git checkout -b hotfix/v0.6.1
```

**Step 2: Sửa lỗi**

```
git commit -m "fix: payment bug"
```

**Step 3: Merge lại vào `main`**

```
git checkout main
git merge hotfix/v0.6.1
git push origin main
```

**Step 4: Gắn tag bản vá (patch)**

```
git tag v0.6.1
git push origin v0.6.1
```

## Tham khảo

- https://docs.gitea.com/zh-cn/ Tài liệu Gitea docs
- http://github.com/nektos/act
- https://gitea.com/gitea/act_runner runner
- https://docs.gitea.com/zh-cn/installation/install-with-docker Cài đặt Gitea bằng Docker
- https://about.gitea.com/products/runner/ Giới thiệu runner
- https://docs.gitea.com/zh-cn/usage/actions/quickstart Giới thiệu Gitea Actions
- https://docs.gitea.com/zh-cn/usage/actions/act-runner Hướng dẫn chi tiết cài đặt, cấu hình, đăng ký và chạy act_runner
- https://docs.github.com/en/actions/get-started/quickstart Giới thiệu GitHub Actions
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax Cú pháp workflow của Actions
