---
title: "Worklog Tuần 1"
date: 2026-09-23
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

Làm quen với môi trường thực tập First Cloud Journey, các nhóm dịch vụ AWS và cách quản lý tài nguyên bằng AWS Management Console cùng AWS CLI. Mục tiêu thực hành là khởi chạy một EC2 instance, kết nối SSH và gọi tên được các thành phần tạo nên một máy chủ cơ bản.

Kỳ thực tập bắt đầu vào thứ Tư, nên tuần đầu tiên chỉ gồm ba buổi thay vì năm.

* Làm quen với các thành viên, đọc nội quy và thống nhất cách ghi chép quá trình thực hành.
* Xếp được các dịch vụ AWS chính vào các nhóm compute, storage, networking và database.
* Tạo tài khoản, làm quen Console và cấu hình AWS CLI trên máy cá nhân.
* Khởi chạy EC2 instance, kết nối SSH và gắn một EBS volume.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Làm quen và nhìn tổng thể các dịch vụ: <br>&emsp; + Gặp các thành viên FCAJ và đọc nội quy thực tập <br>&emsp; + Thống nhất cách ghi lại cấu hình và các bước kiểm tra <br>&emsp; + Đọc về điện toán đám mây và các nhóm compute, storage, networking, database <br>&emsp; + Xác định vai trò của EC2, S3, VPC và RDS trong một ứng dụng đơn giản | 23/09/2026 | 23/09/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 2 | Tài khoản, Console và CLI: <br>&emsp; + Tạo tài khoản AWS và bảo vệ root user <br>&emsp; + Làm quen Console, bộ chọn Region và các trang quản lý tài nguyên <br>&emsp; + Cài AWS CLI và cấu hình credentials, Region, định dạng output <br>&emsp; + Xác nhận danh tính đang dùng bằng sts get-caller-identity | 24/09/2026 | 24/09/2026 | [Tạo tài khoản AWS](https://000001.awsfcaj.com/) |
| 3 | Thực hành EC2 nhập môn: <br>&emsp; + Đọc về instance, AMI, instance type, key pair và security group <br>&emsp; + Khởi chạy instance theo hướng dẫn và kết nối qua SSH <br>&emsp; + Tạo và gắn một EBS volume vào instance <br>&emsp; + Đối chiếu thông tin instance trên Console với kết quả từ CLI | 25/09/2026 | 25/09/2026 | [Bắt đầu với Amazon EC2](https://000004.awsfcaj.com/) |

### Cấu hình đã thực hiện

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Tài khoản AWS | Root user được bảo vệ bằng MFA; tạo một IAM user cho công việc hằng ngày | Global | Không phát sinh chi phí |
| AWS CLI | Profile cục bộ với credentials, Region mặc định ap-southeast-1 và output json | Local | Không phát sinh chi phí |
| Amazon EC2 | Một instance t3.micro từ AMI Amazon Linux; một key pair; security group mở SSH từ một địa chỉ | ap-southeast-1 | Nằm trong free tier; đã xoá vào cuối tuần |
| Amazon EBS | Volume root 8 GiB và một volume bổ sung được gắn, định dạng và mount | ap-southeast-1 | Nằm trong free tier; cả hai volume xoá cùng instance |

### Kiến thức đã học và kết quả thực hành

#### Môi trường thực tập và cách làm việc

Đã làm quen với các thành viên và nội quy của đơn vị thực tập. Thống nhất cách làm việc được dùng cho toàn bộ worklog: chọn một workshop trên Cloud Journey, đọc phần chuẩn bị trước khi mở Console, ghi lại cấu hình ngay khi thực hiện, và ghi lại cả những gì đã kiểm tra chứ không chỉ kết quả cuối.

Điểm cuối cùng tỏ ra cần thiết ngay trong tuần: những thiết lập gây lỗi về sau đúng là những thiết lập đã làm mà không ghi lại.

#### Các nhóm dịch vụ AWS

Xếp được các dịch vụ gặp trong tuần: EC2 cung cấp máy chủ ảo, S3 lưu tệp dưới dạng object, VPC tổ chức phần mạng và RDS cung cấp cơ sở dữ liệu quan hệ. Với một nhu cầu đơn giản — chạy ứng dụng, lưu tệp, lưu dữ liệu có cấu trúc — có thể gọi tên nhóm dịch vụ phù hợp.

Hiểu Region là nơi tài nguyên được triển khai, và phải kiểm tra bộ chọn Region khi không tìm thấy tài nguyên trên Console hoặc khi một lệnh CLI không trả về gì. Mức này đủ để theo một bài lab nhập môn và đọc một sơ đồ kiến trúc đơn giản.

#### Tài khoản, Console và CLI

Đã tạo tài khoản, bảo vệ root user rồi tạo một IAM user cho công việc hằng ngày thay vì dùng root. Đã thực hành tìm dịch vụ, mở trang tài nguyên, chọn Region và đọc bảng cấu hình. Biết kiểm tra trạng thái tài nguyên sau khi tạo thay vì tin vào thông báo hoàn tất.

Đã cài và cấu hình AWS CLI, hiểu ba phần cấu hình làm gì: credentials xác định ai đang gọi, Region mặc định xác định lệnh đi tới đâu, và profile cho phép nhiều bộ cấu hình cùng tồn tại. Từ tuần này, việc xác nhận danh tính bằng sts get-caller-identity trước khi chạy lệnh thay đổi trạng thái trở thành một thói quen.

Đã dùng các lệnh cơ bản để đọc thông tin tài khoản, danh sách Region, instance và key pair, rồi đối chiếu instance ID, trạng thái và địa chỉ với Console. Mức sử dụng hiện tại là các lệnh riêng lẻ kèm theo tài liệu.

#### Thực hành EC2 nhập môn

Phân biệt được bốn thứ phải chọn khi khởi chạy: AMI là bản mẫu hệ điều hành, instance type là kích thước máy, key pair là thông tin xác thực SSH và security group là bộ lọc mạng. Biết EBS là ổ lưu trữ gắn với instance và Elastic IP là địa chỉ IPv4 công cộng được cấp phát riêng.

Đã khởi chạy instance, kết nối SSH và gắn một EBS volume. Học được rằng gắn volume trên Console chưa đủ để dùng: hệ điều hành còn phải định dạng và mount volume đó. Khi kết nối thất bại, biết kiểm tra địa chỉ, tên người dùng, key pair và rule SSH trong security group.

### Vấn đề gặp phải và cách xử lý

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Kết nối SSH bị timeout | Security group chưa có rule inbound cho SSH từ địa chỉ đang dùng | Thêm rule SSH giới hạn đúng địa chỉ đó thay vì mở 0.0.0.0/0 |
| SSH từ chối tệp private key | Quyền của tệp key quá mở | Thu hẹp quyền của tệp rồi kết nối lại |
| Volume đã gắn nhưng không thấy như một ổ dùng được | Volume đã attach nhưng chưa định dạng và mount | Định dạng, mount rồi xác nhận lại bằng danh sách ổ đĩa |
| Lệnh CLI trả về danh sách rỗng dù tài nguyên đang tồn tại | Lệnh chạy ở một Region mặc định khác | Chỉ định Region tường minh rồi chạy lại lệnh |

### Dọn dẹp tài nguyên

- [x] Đã xoá EC2 instance và xác nhận cả hai volume bị xoá theo
- [x] Đã xoá key pair tạo riêng cho bài lab
- [x] Đã xác nhận không còn Elastic IP nào được cấp phát
- [x] Giữ lại IAM user và profile CLI cục bộ cho các tuần sau

### Tài liệu bổ sung

* [AWS CLI — Initial Configuration](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html): tra cứu profile, Region và phương thức xác thực.
* [Amazon EC2 — Instance Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html): tra cứu cách chọn kích thước instance.
* [Amazon EBS — Making a Volume Available](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html): tra cứu cách định dạng và mount volume đã gắn.
