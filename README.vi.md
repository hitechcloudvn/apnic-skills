<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="apnic-skills: dữ liệu APNIC cho Go: SDK Go và công cụ dòng lệnh đọc dữ liệu công khai của APNIC"></p>

# apnic-skills: dữ liệu APNIC cho Go

[English](README.md) · **Tiếng Việt**

Thư viện Go và lệnh `apnic` để đọc dữ liệu công khai của APNIC, tổ chức quản lý tài nguyên Internet khu vực châu Á Thái Bình Dương. Công cụ đọc thống kê cấp phát, bản ghi RDAP và whois, chuyển nhượng, cơ sở dữ liệu định tuyến, phân tích bảng BGP và kho RPKI, trả về struct Go hoặc JSON.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/apnic-skills-vi.pptx), [PDF](docs/presentation/apnic-skills-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Dữ liệu đọc được: Thống kê cấp phát; RDAP, whois, DNS ngược; Chuyển nhượng, thay đổi; Dữ liệu định tuyến; Kho RPKI; Bộ lọc"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Lệnh hoặc hàm → Bộ nhớ đệm → Gửi yêu cầu → Tải về → Kết quả"></p>

> [中文版](README.zh-CN.md) · Tra cứu đầy đủ phương thức và tuỳ chọn (tiếng Anh): [docs/REFERENCE.md](docs/REFERENCE.md)

## Cài đặt

SDK cần Go 1.25 trở lên:

```bash
go get github.com/hitechcloudvn/apnic-skills
```

CLI được build từ bản clone, hoặc tải tệp `apnic-linux-amd64` ở
[Releases](https://github.com/hitechcloudvn/apnic-skills/releases):

```bash
go build -o bin/apnic ./cmd/apnic
```

## Dùng SDK

```go
package main

import (
    "context"
    "fmt"
    "log"

    apnic "github.com/hitechcloudvn/apnic-skills"
)

func main() {
    client := apnic.NewClient()
    ctx := context.Background()

    network, err := client.RDAPLookupIP(ctx, "1.1.1.1")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(network.Handle, network.Country, network.Type)

    entries, err := client.GetDelegatedEntries(ctx)
    if err != nil {
        log.Fatal(err)
    }
    vn := apnic.NewFilter(entries).ByCountry("VN").ByType("ipv4").Result()
    fmt.Println("IPv4 delegations in VN:", len(vn))
}
```

## Dùng CLI

```bash
apnic delegated --json | jq '.Entries | length'
apnic filter --source delegated --country VN --type ipv4
apnic rdap ip 1.1.1.1 --date 2020-06-01T00:00:00Z   # thông tin đăng ký tại một thời điểm
apnic whois ip 1.1.1.1
apnic bgp summary --bgp-source au
apnic irr serial
apnic rpki notification
apnic verify integrity --type delegated
```

## Lệnh nào đọc dữ liệu gì

| Dữ liệu | Lệnh | Nguồn |
|---|---|---|
| Thống kê cấp phát | `delegated`, `extended`, `assigned`, `ipv6-assigned`, `legacy`, `history`, `years`, `filter` | `ftp.apnic.net` |
| Thông tin đăng ký | `rdap`, `whois`, `reverse-dns` | `rdap.apnic.net`, `whois.apnic.net:43`, DNS |
| Chuyển nhượng và thay đổi | `transfers`, `transfers-all`, `changes` | `ftp.apnic.net` |
| Cơ sở dữ liệu định tuyến (IRR) | `irr`, 19 loại đối tượng RPSL và số serial hiện tại | `ftp.apnic.net` |
| Phân tích bảng BGP | `bgp`, nguồn `current`, `au`, `hk` | `thyme.apnic.net` |
| Kho RPKI | `rpki`, notification và snapshot qua RRDP | `rrdp.apnic.net` |
| Các RIR khác | `rex`, tài nguyên và chủ sở hữu liên RIR | `api.rex.apnic.net` |
| Số liệu truy vấn dịch vụ | `stats-telemetry` | `ftp.apnic.net` |
| Toàn vẹn dữ liệu | `verify`: đối chiếu MD5 của tệp thống kê; tải chữ ký PGP và khoá công khai | `ftp.apnic.net` |

`apnic <lệnh> --help` liệt kê các cờ. `--json` in JSON thô ở những lệnh có hỗ trợ.

## Cách gửi yêu cầu

1. **Bộ nhớ đệm**: kết quả được giữ 30 phút (`--cache-ttl`, đặt 0 để tắt).
2. **Header và nhịp gửi**: mặc định yêu cầu mang header giống trình duyệt và chờ ngẫu nhiên 200 đến 800 ms.
   `--stealth=false` chỉ gửi user agent và `Accept`. Đặt `--rate-limit` để giới hạn số yêu cầu mỗi giây.
3. **Tệp lớn**: APNIC giới hạn tốc độ từng kết nối FTP, nên tệp lớn được chia thành các đoạn 2 MiB và tải bằng bốn
   luồng. Máy chủ không hỗ trợ range thì tải bằng một kết nối.

Hãy tuân theo điều khoản sử dụng dữ liệu của APNIC và giữ tần suất vừa phải khi chạy theo lịch.

## Phát triển

```bash
APNIC_NO_JITTER=1 go test -cover ./...   # bỏ thời gian chờ ngẫu nhiên
```

Tài liệu thêm: [ví dụ quy trình](docs/workflows.md) và [hướng dẫn mọi lệnh](docs/SKILLS.md), cả hai bằng tiếng Trung.

## Giấy phép

MIT, xem [LICENSE](LICENSE). Dự án đọc các dịch vụ công khai của APNIC, không phải sản phẩm của APNIC.

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
