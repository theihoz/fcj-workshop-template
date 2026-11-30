---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

Dùng EC2 để tìm hiểu quản lý dữ liệu, phân quyền cho ứng dụng và cân bằng tải: EBS snapshot, AMI, IAM role gắn vào instance, và một Application Load Balancer đặt trước hai máy chủ. Tuần này đi tiếp từ một máy chủ đơn lẻ của tuần 1 và biến nó thành một ứng dụng nhỏ với phần lưu trữ, phần quyền và cửa vào của lưu lượng được cấu hình có chủ ý.

* Phân biệt EBS với instance store, và snapshot với AMI.
* Đọc được một IAM policy và nói rõ nó cho phép làm gì trên tài nguyên nào.
* Cấp quyền cho ứng dụng bằng role thay vì lưu access key trên máy chủ.
* Đặt Application Load Balancer trước các instance và quan sát health check quyết định.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Quản lý lưu trữ của EC2: <br>&emsp; + So sánh EBS với instance store về tính bền vững của dữ liệu <br>&emsp; + Mount volume đã gắn và ghi dữ liệu thử lên đó <br>&emsp; + Tạo EBS snapshot và đọc xem snapshot lưu lại những gì <br>&emsp; + Tạo volume từ snapshot và kiểm tra lại dữ liệu | 05/10/2026 | 05/10/2026 | [Bắt đầu với Amazon EC2](https://000004.awsfcaj.com/) |
| 2 | Đọc IAM và phạm vi quyền: <br>&emsp; + Phân biệt user, group, role và policy <br>&emsp; + Đọc Effect, Action, Resource và Condition trong một policy <br>&emsp; + Tách trust policy khỏi permissions policy <br>&emsp; + Áp dụng đặc quyền tối thiểu cho một ứng dụng chỉ đọc | 06/10/2026 | 06/10/2026 | [Quản lý truy cập với IAM](https://000002.awsfcaj.com/) |
| 3 | Cấp quyền cho ứng dụng: <br>&emsp; + Tạo role với quyền đọc S3 và trust policy cho EC2 <br>&emsp; + Gắn role vào instance thông qua instance profile <br>&emsp; + Liệt kê một bucket từ instance mà không lưu access key <br>&emsp; + Chủ động bỏ một quyền và đọc thông báo lỗi nhận được | 07/10/2026 | 07/10/2026 | [Cấp quyền cho ứng dụng bằng IAM Role](https://000048.awsfcaj.com/) |
| 4 | Triển khai ứng dụng và lưu lại môi trường: <br>&emsp; + Cài một ứng dụng web mẫu và kiểm tra trạng thái service <br>&emsp; + Đối chiếu port mà service lắng nghe với các rule của security group <br>&emsp; + Tạo AMI từ instance đã cấu hình <br>&emsp; + Khởi chạy instance thứ hai từ AMI đó và xác nhận cùng trả về một trang | 08/10/2026 | 08/10/2026 | [Bắt đầu với Amazon EC2](https://000004.awsfcaj.com/) |
| 5 | Cân bằng tải và dọn tài nguyên: <br>&emsp; + So sánh trường hợp dùng ALB với NLB <br>&emsp; + Tạo target group, đăng ký hai instance và đặt đường health check <br>&emsp; + Tạo listener internet-facing và kiểm thử việc phân phối request <br>&emsp; + Xoá load balancer, instance, snapshot và AMI | 09/10/2026 | 09/10/2026 | [Phần cân bằng tải trong workshop FCJ](https://000006.awsfcaj.com/) |

### Cấu hình đã thực hiện

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon EC2 | Hai instance t3.micro chạy ứng dụng mẫu; một AMI tạo từ instance đầu tiên | ap-southeast-1 | Giờ chạy nằm trong free tier; cả hai đã xoá cuối tuần |
| Amazon EBS | Một volume bổ sung được mount và ghi dữ liệu; một snapshot; một volume restore từ snapshot | ap-southeast-1 | Snapshot bị tính phí tới khi xoá; tất cả đã được xoá |
| AWS IAM | Một role với quyền đọc S3, trust policy cho EC2 và một instance profile | Global | Không phát sinh chi phí |
| Application Load Balancer | Listener internet-facing trên port 80; target group gồm hai instance; health check theo đường của ứng dụng | ap-southeast-1 | Tính theo giờ và capacity unit; đã xoá trong cùng ngày |

### Kiến thức đã học và kết quả thực hành

#### Lưu trữ và sao lưu của EC2

EBS volume được quản lý tách biệt khỏi instance, còn instance store gắn với máy chủ vật lý và mất đi khi instance stop. Học cách đọc loại lưu trữ và thiết lập delete on termination để biết dữ liệu nào còn lại sau khi instance bị xoá.

Đã mount volume, ghi dữ liệu, tạo snapshot và restore ra một volume mới. Hiểu snapshot là bản sao tại một thời điểm, được lưu độc lập với volume nên vẫn còn sau khi volume bị xoá, và việc restore tạo ra volume mới chứ không đưa volume cũ về trạng thái trước.

Phân biệt được hai thứ trông giống nhau: snapshot giữ dữ liệu của một volume, còn AMI giữ cấu hình của một máy chủ để khởi chạy instance mới từ đó.

#### IAM và phạm vi quyền

Đọc được các thành phần của một policy — Effect, Action, Resource, Condition — và nói rõ policy đó cho phép những gì. Hiểu điểm hay gây nhầm lẫn nhất: trust policy nói ai được assume role, permissions policy nói role đó được làm gì, và một role có trust policy sai sẽ thất bại trước khi quyền được xét tới.

Áp dụng đặc quyền tối thiểu một cách cụ thể: một ứng dụng chỉ đọc object thì không cần quyền ghi hay xoá, và viết policy hẹp trước giúp lỗi về sau trở nên dễ hiểu thay vì khó lần.

#### IAM role cho EC2

Đã tạo role với quyền đọc S3, gắn qua instance profile, rồi liệt kê một bucket từ instance mà không ghi access key nào lên đĩa. Hiểu instance tự nhận thông tin xác thực ngắn hạn và chúng được luân chuyển mà không cần can thiệp.

Đã chủ động bỏ một quyền và đọc thông báo lỗi, trong đó nêu rõ action và resource bị từ chối. Đây là đường ngắn nhất tới nguyên nhân: lỗi cho biết action nào bị chặn, nên policy của role đang gắn chính là thứ cần đọc tiếp.

#### Ứng dụng web và AMI

Đã cài một ứng dụng mẫu, kiểm tra trạng thái service và đối chiếu port lắng nghe với rule của security group. Học được thứ tự cần kiểm tra khi trình duyệt không mở được trang: service có chạy, port có đúng như dự kiến, security group có cho phép, rồi mới tới địa chỉ đang dùng.

Đã tạo AMI từ instance đã cấu hình và khởi chạy instance thứ hai từ AMI đó, máy mới trả về cùng một trang mà không cần cài lại. Đây là bước làm cho bài load balancer khả thi, và cũng là cơ chế mà launch template của tuần 4 dựa vào.

#### Cân bằng tải với ALB

Application Load Balancer làm việc ở mức HTTP và có thể định tuyến theo chính nội dung request, còn Network Load Balancer làm việc ở mức kết nối và phù hợp với lưu lượng không phải HTTP. Xác định được ba thành phần: listener nhận request, target group chứa các máy chủ, và health check quyết định máy nào nên nhận lưu lượng.

Đã đăng ký hai instance, đặt đường health check và quan sát một target đi từ initial sang healthy. Hiểu đường health check định nghĩa thế nào là "healthy", và load balancer chỉ ngừng gửi lưu lượng tới target không khoẻ chứ không thay thế nó — đúng khoảng trống mà Auto Scaling bù vào ở tuần 4.

Lần được đường đi user → load balancer → target group → instance và biết phải kiểm tra gì ở từng chặng khi một target unhealthy: đường health check, port và security group.

### Vấn đề gặp phải và cách xử lý

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Dữ liệu ghi trên volume bổ sung mất sau khi reboot | Volume được mount thủ công, chưa khai báo trong bảng filesystem | Thêm khai báo mount để tự mount khi khởi động, rồi kiểm tra lại sau reboot |
| CLI trên instance báo AccessDenied khi liệt kê bucket | Role cho phép một bucket khác với bucket đang gọi | Đọc resource trong thông báo lỗi rồi sửa resource trong policy |
| Instance thứ hai tạo từ AMI không trả về trang nào | Service của ứng dụng chưa được bật khởi động cùng hệ thống | Bật service, tạo lại AMI và khởi chạy lại instance |
| Cả hai target đều unhealthy trong target group | Đường health check không tồn tại trên ứng dụng | Đặt đường health check về một route mà ứng dụng thực sự phục vụ |
| Địa chỉ của load balancer bị timeout | Security group của instance chưa nhận lưu lượng từ load balancer | Sửa rule để tham chiếu security group của load balancer làm nguồn |

### Dọn dẹp tài nguyên

- [x] Đã xoá load balancer và target group
- [x] Đã xoá hai instance và xác nhận volume của chúng bị xoá theo
- [x] Đã deregister AMI và xoá snapshot nằm sau nó
- [x] Đã xoá EBS snapshot và volume được restore từ snapshot
- [x] Giữ lại IAM role và instance profile để dùng tiếp ở tuần 4

### Tài liệu bổ sung

* [Amazon EBS — Snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html): tra cứu bản sao theo thời điểm và cách restore.
* [IAM Roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html): tra cứu instance profile và thông tin xác thực tạm thời.
* [ALB — Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html): tra cứu target, listener và health check.
* [Amazon EC2 — Creating an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html): tra cứu cách lưu lại một instance đã cấu hình.
