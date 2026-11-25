---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

Hoàn thành các nội dung còn lại của chương Khám phá các dịch vụ AWS: phân giải tên miền với Amazon Route 53 theo mô hình hybrid, hosting website tĩnh trên Amazon S3 và môi trường phát triển trên trình duyệt AWS Cloud9. Tuần này mở rộng phần VPC, EC2 và S3 đã học ở tuần 1 đến tuần 3 bằng việc bổ sung khả năng phân giải tên và đường truy cập công khai cho nội dung.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tìm hiểu Route 53 và chuẩn bị môi trường: <br>&emsp; + Phân biệt public hosted zone và private hosted zone <br>&emsp; + Đọc các loại record A, CNAME và alias <br>&emsp; + Tạo private hosted zone gắn với VPC <br>&emsp; + Dựng VPC thứ hai để mô phỏng phía on-premises | 19/10/2026 | 19/10/2026 | [Hệ thống DNS hybrid với Amazon Route 53](https://000010.awsfcaj.com/) |
| 2 | Cấu hình và kiểm tra phân giải hybrid: <br>&emsp; + Tạo Resolver inbound endpoint và outbound endpoint <br>&emsp; + Đặt forwarding rule theo tên miền <br>&emsp; + Phân giải tên từ hai chiều bằng dig và nslookup <br>&emsp; + Đọc phần cấu hình query logging | 20/10/2026 | 20/10/2026 | [Hệ thống DNS hybrid với Amazon Route 53](https://000010.awsfcaj.com/) |
| 3 | Hosting website tĩnh trên S3: <br>&emsp; + Bật static website hosting, đặt index document và error document <br>&emsp; + Mở quyền đọc công khai bằng bucket policy <br>&emsp; + Kiểm tra website endpoint trên trình duyệt <br>&emsp; + So sánh website endpoint với REST endpoint | 21/10/2026 | 21/10/2026 | [Hosting website tĩnh với Amazon S3](https://000057.awsfcaj.com/) |
| 4 | Làm việc trong môi trường Cloud9: <br>&emsp; + Tạo environment và kiểm tra EC2 instance đứng sau <br>&emsp; + Sử dụng terminal, editor và tính năng preview <br>&emsp; + Chạy lệnh AWS CLI ngay trong environment <br>&emsp; + Kiểm tra thiết lập tự động dừng khi không sử dụng | 22/10/2026 | 22/10/2026 | [Cloud IDE với AWS Cloud9](https://000049.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Ghi lại cấu hình và cách kiểm tra của từng bài <br>&emsp; + Giải thích ba dịch vụ trong một luồng phân phối nội dung <br>&emsp; + Xoá tài nguyên theo hướng dẫn <br>&emsp; + Kiểm tra hosted zone, bucket và instance còn lại | 23/10/2026 | 23/10/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Route 53 | Một private hosted zone gắn với VPC chính; record A và CNAME cho tên nội bộ | Global | Hosted zone và số lượng query có phát sinh phí; đã xoá sau bài lab |
| Route 53 Resolver | Inbound và outbound endpoint trên hai subnet; forwarding rule theo tên miền | ap-southeast-1 | Tính phí theo từng network interface của endpoint mỗi giờ; là khoản chi phí chính của tuần |
| Amazon VPC | VPC thứ hai mô phỏng on-premises; peering connection và security group mở UDP/TCP 53 | ap-southeast-1 | Lưu lượng peering trong cùng Region không phát sinh phí |
| Amazon S3 | Bật static website hosting; index.html và error.html; bucket policy cho phép đọc công khai | ap-southeast-1 | Dung lượng và số request nằm trong phạm vi free tier |
| AWS Cloud9 | Environment chạy trên instance t3.micro; tự động dừng sau 30 phút không dùng | ap-southeast-1 | EC2 instance và EBS volume đứng sau có phát sinh phí; đã dừng khi không sử dụng |

### Kiến thức và kỹ năng đạt được

#### Amazon Route 53 và DNS hybrid

Đã hiểu khác biệt giữa public hosted zone phục vụ phân giải từ internet và private hosted zone chỉ phục vụ các VPC được gắn vào. Đọc được record A trỏ tới địa chỉ, CNAME trỏ tới tên khác và alias trỏ tới tài nguyên AWS, đồng thời giải thích được vì sao phải dùng alias ở zone apex nơi CNAME không được phép.

Đã tạo private hosted zone, gắn vào VPC và xác nhận phân giải thành công từ một EC2 instance bên trong VPC đó. Nắm được rằng tên trong private zone không phân giải được từ bên ngoài các VPC đã gắn, và đây là hành vi đúng thiết kế chứ không phải lỗi cấu hình.

Đã cấu hình Resolver endpoint cho phân giải hai chiều: outbound endpoint chuyển tiếp truy vấn tới tên miền on-premises mô phỏng, inbound endpoint nhận truy vấn tới tên miền phía AWS. Forwarding rule chọn đích theo tên miền, và security group gắn trên endpoint phải cho phép lưu lượng DNS cổng 53 trên cả UDP và TCP.

Hiện đã truy được đường phân giải theo trình tự: resolver nào nhận truy vấn, rule nào khớp, chuyển tiếp tới đâu và zone nào giữ record. Chính trình tự này giúp xác định nguyên nhân các lần phân giải thất bại trong bài lab.

#### Hosting website tĩnh trên Amazon S3

Static website hosting biến bucket thành nơi phục vụ các tệp tĩnh, với index document cho đường dẫn thư mục và error document cho request thất bại. Tính năng này chỉ phục vụ HTTP và không tự cung cấp HTTPS, đây là lý do CloudFront được đặt phía trước bucket ở tuần 2.

Đã bật hosting, tải nội dung lên và mở quyền đọc công khai bằng bucket policy. Nắm được rằng phải điều chỉnh Block Public Access trước khi bucket policy công khai có hiệu lực, và object ACL cùng bucket policy là hai cơ chế riêng biệt, mỗi cơ chế đều có thể tự từ chối một request.

Đã phân biệt được website endpoint có áp dụng index và error document với REST endpoint trả về danh sách hoặc lỗi dạng XML. Chỉ cần đọc dạng endpoint trong URL là biết request đi theo đường nào.

#### AWS Cloud9

Environment của Cloud9 là một IDE trên trình duyệt chạy dựa trên một EC2 instance, nên loại instance, EBS volume và thời gian chạy đều phát sinh chi phí. Đã kiểm tra thiết lập tự động dừng để environment không chạy và tính phí khi không có người dùng.

Đã sử dụng terminal, editor và tính năng preview, đồng thời chạy lệnh AWS CLI ngay trong environment. Environment tự cấp thông tin xác thực tạm thời qua AWS managed temporary credentials, đó là lý do lệnh CLI chạy được mà không cần cấu hình access key, trong khi quyền của danh tính gọi lệnh vẫn quyết định phạm vi thao tác được phép.

#### Liên kết các dịch vụ trong tuần

Đã mô tả được một luồng hoàn chỉnh: nội dung lưu trên bucket S3 có bật hosting, record Route 53 trỏ một tên dễ đọc tới nội dung đó, và environment Cloud9 dùng để sửa và phát hành nội dung. Biết dịch vụ nào phụ trách phần nào trong đường đi, và cần kiểm tra thành phần nào trước khi tên phân giải được nhưng trang không tải.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Tên trong private hosted zone không phân giải được từ EC2 instance | Hosted zone chưa được gắn với VPC mà instance đang chạy | Thêm VPC association trên hosted zone rồi phân giải lại |
| Lệnh dig tới tên miền on-premises mô phỏng bị timeout | Security group của outbound endpoint chưa cho phép cổng 53 | Thêm rule UDP và TCP 53, sau đó forwarding rule hoạt động |
| Website endpoint của S3 trả về AccessDenied trên trình duyệt | Block Public Access vẫn đang bật nên bucket policy không có hiệu lực | Tắt thiết lập Block Public Access liên quan rồi tải lại trang |
| URL S3 trả về lỗi dạng XML thay vì index.html | Đã dùng REST endpoint thay vì website endpoint | Chuyển sang dạng website endpoint để áp dụng index document |
| Environment Cloud9 mở chậm sau khi tạm nghỉ | EC2 instance đứng sau đã tự động dừng và cần khởi động lại | Chờ instance chuyển sang trạng thái running thay vì tạo lại environment |

### Dọn tài nguyên

- [x] Đã xoá Resolver inbound endpoint và outbound endpoint
- [x] Đã xoá các forwarding rule và VPC association của chúng
- [x] Đã xoá private hosted zone cùng các record bên trong
- [x] Đã xoá VPC peering connection và VPC mô phỏng on-premises
- [x] Đã làm trống và xoá bucket chứa website tĩnh
- [x] Đã xoá environment Cloud9 và xác nhận EC2 instance cùng EBS volume đã được thu hồi
- [x] Đã kiểm tra trang Billing để xác nhận không còn tài nguyên phát sinh phí

### Tài liệu bổ sung

* [Route 53 — Làm việc với Hosted Zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html): tra cứu public zone và private zone.
* [Route 53 Resolver — Quản lý rule](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing.html): tra cứu inbound và outbound endpoint.
* [Amazon S3 — Website Endpoint](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html): tra cứu khác biệt giữa website endpoint và REST endpoint.
* [AWS Cloud9 — Thiết lập Environment](https://docs.aws.amazon.com/cloud9/latest/user-guide/settings-env.html): tra cứu thiết lập tự động dừng.
