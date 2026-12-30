<p align="center"><img src="images/banner-vi.png" alt="apnic-skills: dữ liệu APNIC cho Go"></p>

# Showcase: apnic-skills: dữ liệu APNIC cho Go

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

SDK Go và công cụ dòng lệnh đọc dữ liệu công khai của APNIC.

Tải về: [PowerPoint](apnic-skills-vi.pptx) · [PDF](apnic-skills-vi.pdf)

## Một client cho nhiều định dạng dữ liệu

| Trước đây | Với dự án này |
| --- | --- |
| Mỗi dịch vụ APNIC có định dạng và địa chỉ riêng | Một client Go và một CLI trả kết quả có cấu trúc |
| Tải bản dump IRR qua một kết nối chậm rất lâu | Tệp lớn được tải theo đoạn 2 MiB bằng bốn luồng |
| Thường chỉ xem được bản ghi đăng ký hiện tại | Tra RDAP nhận thêm ngày để xem bản ghi trong quá khứ |

## Dữ liệu đọc được

<img src="images/features-vi.png" alt="Thống kê cấp phát; RDAP, whois, DNS ngược; Chuyển nhượng, thay đổi; Dữ liệu định tuyến; Kho RPKI; Bộ lọc">

## Một yêu cầu chạy thế nào

<img src="images/flow-vi.png" alt="Lệnh hoặc hàm → Bộ nhớ đệm → Gửi yêu cầu → Tải về → Kết quả">

## Trong repo có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| Gói gốc | Gói Go apnic: client, tuỳ chọn, hàm lấy dữ liệu và bộ lọc |
| cmd/apnic | Công cụ dòng lệnh, viết bằng cobra |
| internal/ | Tầng truyền tải, bộ phân tích, model và lịch sử |
| docs/ | Tra cứu đầy đủ tiếng Anh; quy trình và hướng dẫn lệnh tiếng Trung |
| website/ | Mã nguồn MkDocs của trang dự án |

## Bắt đầu với CLI

1. Build CLI bằng Go 1.25 trở lên
2. Chạy apnic delegated để tải tệp cấp phát trong ngày
3. Thêm --json rồi đưa kết quả qua jq
4. Import gói khi cần dữ liệu trong mã Go

```bash
go get github.com/hitechcloudvn/apnic-skills
go build -o bin/apnic ./cmd/apnic

apnic filter --source delegated --country VN --type ipv4
apnic rdap ip 1.1.1.1 --date 2020-06-01T00:00:00Z
apnic bgp summary --bgp-source au
apnic irr serial
apnic verify integrity --type delegated
```

## Điều cần biết

- **Không phải của APNIC.** Dự án đọc dịch vụ công khai nên phụ thuộc định dạng và tình trạng của chúng
- **Header giống trình duyệt.** Đây là mặc định, tắt bằng --stealth=false; nên giữ tần suất vừa phải
- **PGP chỉ được tải về.** verify integrity so MD5; bạn tự kiểm chữ ký bằng GPG của mình
- **Một bản dựng sẵn.** Release có linux-amd64; nền tảng khác thì build từ mã nguồn

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](apnic-skills-vi.pdf)
