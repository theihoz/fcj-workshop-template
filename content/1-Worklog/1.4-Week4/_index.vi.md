---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

Tìm hiểu Amazon RDS, Amazon Lightsail, Amazon EC2 Auto Scaling và Amazon CloudWatch qua các workshop của First Cloud Journey. Tuần này đưa phần EC2, IAM role và load balancer của tuần 3 vào ba nội dung còn thiếu trước khi có thể dựng một kiến trúc hoàn chỉnh: kết nối cơ sở dữ liệu, mở rộng ứng dụng và giám sát hệ thống.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tạo cơ sở dữ liệu được quản lý: <br>&emsp; + Đọc về database engine, DB instance, endpoint và port <br>&emsp; + Chuẩn bị DB subnet group và các rule của security group <br>&emsp; + Tạo DB instance và kết nối tới nó từ EC2 <br>&emsp; + Tạo snapshot và restore ra một instance mới | 12/10/2026 | 12/10/2026 | [Tạo cơ sở dữ liệu với Amazon RDS](https://000005.awsfcaj.com/) |
| 2 | Triển khai bằng Lightsail: <br>&emsp; + So sánh plan và blueprint, đọc nội dung từng plan bao gồm những gì <br>&emsp; + Triển khai một ứng dụng mẫu từ blueprint <br>&emsp; + Cấu hình phần mạng và kiểm tra truy cập bằng trình duyệt <br>&emsp; + Tạo snapshot và đọc quy trình nâng cấp instance | 13/10/2026 | 13/10/2026 | [Tối ưu chi phí với Amazon Lightsail](https://000045.awsfcaj.com/) |
| 3 | Mở rộng ứng dụng tự động: <br>&emsp; + Tạo launch template từ cấu hình của tuần 3 <br>&emsp; + Tạo Auto Scaling Group với capacity min, desired và max <br>&emsp; + Gắn group vào target group của load balancer <br>&emsp; + Kiểm thử scaling thủ công, theo lịch và theo metric | 14/10/2026 | 14/10/2026 | [Mở rộng ứng dụng với EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | Giám sát hệ thống: <br>&emsp; + Đọc metric, sau đó là log group và log stream <br>&emsp; + Truy vấn log bằng Logs Insights và tạo một metric filter <br>&emsp; + Tạo alarm theo metric CPU và kiểm thử alarm <br>&emsp; + Tạo dashboard kết hợp metric của instance và load balancer | 15/10/2026 | 15/10/2026 | [Giám sát hệ thống với CloudWatch](https://000008.awsfcaj.com/) |
| 5 | Rà soát và dọn tài nguyên: <br>&emsp; + Tổng hợp cấu hình, các bước kiểm tra và quan sát trong tuần <br>&emsp; + Giải thích vai trò của bốn dịch vụ trong cùng một ứng dụng <br>&emsp; + Xoá tài nguyên theo hướng dẫn <br>&emsp; + Kiểm tra các snapshot và volume còn lại | 16/10/2026 | 16/10/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon RDS | Một instance db.t3.micro; DB subnet group trên hai subnet; security group chỉ nhận từ group của ứng dụng | ap-southeast-1 | Tính theo giờ chạy và dung lượng; đã xoá cuối tuần |
| Amazon Lightsail | Một instance ứng dụng mẫu ở plan nhỏ nhất; một snapshot | ap-southeast-1 | Giá tháng cố định nhưng tính theo giờ; instance và snapshot đã xoá |
| EC2 Auto Scaling | Launch template từ AMI của tuần 3; min 1, desired 2, max 4; một policy theo lịch và một target tracking | ap-southeast-1 | Chỉ tính giờ chạy instance; giữ ở t3.micro |
| Elastic Load Balancing | Dùng lại Application Load Balancer của tuần 3 làm đích của Auto Scaling Group | ap-southeast-1 | Tính theo giờ; xoá cùng với Auto Scaling Group |
| Amazon CloudWatch | Một metric filter, một alarm CPU, một dashboard và các truy vấn Logs Insights | ap-southeast-1 | Metric cơ bản miễn phí; alarm và dashboard nằm trong mức miễn phí |

### Kiến thức đã học và kết quả thực hành

#### Amazon RDS

Hiểu "được quản lý" nghĩa là gì trong thực tế: engine, bản vá, backup và failover do dịch vụ đảm nhiệm, còn schema, câu truy vấn và thông tin kết nối vẫn thuộc trách nhiệm của ứng dụng. Phân biệt được engine, DB instance class, endpoint và port, và biết ứng dụng kết nối tới tên endpoint chứ không tới một địa chỉ cụ thể.

Đã tạo DB instance và kết nối từ một EC2 instance. Học được thứ tự cần kiểm tra khi kết nối thất bại: trạng thái instance trước, rồi endpoint và port, rồi rule của security group, sau đó mới tới thông tin đăng nhập — vì thông báo lỗi thường không phân biệt được chặn mạng với sai mật khẩu.

Đã tạo snapshot và restore ra một instance mới, từ đó biết restore sinh ra một instance mới với endpoint mới chứ không ghi đè instance cũ. Đây là chi tiết quyết định cách dùng restore trong một sự cố thật.

#### Amazon Lightsail

Lightsail gộp instance, dung lượng lưu trữ và mức data transfer vào một giá tháng cố định, nên dự đoán được chi phí theo cách mà một hệ EC2 tự lắp không có. Đã đọc nội dung từng plan và những thành phần bị tính phí riêng trước khi chọn.

Đã triển khai một ứng dụng mẫu từ blueprint và truy cập được bằng trình duyệt. Thấy rõ điểm đánh đổi: sự đơn giản đến từ việc ít tuỳ chọn được phơi ra, nên một hệ sau này cần kiểm soát ở mức VPC, cần Auto Scaling hoặc cần load balancer với rule riêng sẽ vượt khỏi Lightsail và phải quay về EC2.

Đã tạo snapshot và đọc quy trình nâng cấp: tạo một instance lớn hơn từ snapshot thay vì thay đổi kích thước tại chỗ.

#### Amazon EC2 Auto Scaling

Hiểu phần phân chia trách nhiệm mà tuần 3 còn để dở: load balancer phân phối request cho những instance đang tồn tại, còn Auto Scaling Group thay đổi số lượng instance tồn tại. Hai cơ chế không thay thế nhau, và chỉ khi có cả hai thì ứng dụng mới vừa truy cập được vừa đúng kích thước với tải.

Đã tạo launch template và một group trên hai subnet, gắn vào target group của tuần 3 rồi xác nhận instance mới được đăng ký và chuyển sang healthy. Đã kiểm thử ba cách thay đổi capacity: đặt desired capacity thủ công, một scheduled action, và một target tracking policy chạy theo metric.

Đã đọc activity history sau mỗi lần kiểm thử và hiểu đây là bản ghi giải thích vì sao capacity thay đổi, cũng là thứ cần đọc đầu tiên khi số instance khác dự kiến. Đồng thời biết một group chỉ nằm trong một subnet sẽ không bù được capacity nếu Availability Zone đó gặp sự cố — đúng điểm mà tuần 8 xây tiếp.

#### Amazon CloudWatch

Phân biệt bốn thứ dịch vụ cung cấp: metric là số đo theo thời gian, log là nội dung sự kiện, alarm là việc đánh giá một metric so với ngưỡng, và dashboard là góc nhìn tổng hợp. Hiểu một metric không nói lên điều gì nếu chưa chọn đúng khoảng thời gian và statistic, nên việc đọc bắt đầu từ hai lựa chọn đó.

Đã truy vấn log bằng Logs Insights và tạo một metric filter, thứ biến một mẫu log lặp lại thành metric để alarm có thể theo dõi. Đã tạo alarm theo mức sử dụng CPU và quan sát nó đi qua các trạng thái insufficient data, OK và in alarm.

Đã đối chiếu metric CPU với activity history của Auto Scaling và giải thích được chuỗi diễn biến: tải tăng, metric vượt ngưỡng, policy thêm capacity, metric trở lại mức ổn định. Đọc được chuỗi đó chính là kết quả thực hành của tuần.

### Vấn đề gặp phải và cách xử lý

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Ứng dụng không kết nối được tới endpoint của RDS | Security group của database chưa cho phép security group của ứng dụng trên port database | Thêm rule tham chiếu tới group của ứng dụng thay vì một dải CIDR |
| Dữ liệu sau khi restore snapshot không xuất hiện trong ứng dụng | Restore tạo ra một instance mới với endpoint mới | Trỏ ứng dụng sang endpoint mới và ghi lại đây là hành vi đúng của dịch vụ |
| Instance mới của Auto Scaling luôn unhealthy trong target group | Launch template dùng AMI chưa cài ứng dụng | Tạo lại AMI từ instance đã cấu hình ở tuần 3 rồi cập nhật launch template |
| Target tracking policy không thêm capacity khi có tải | Thời gian tạo tải quá ngắn so với chu kỳ của metric | Chạy bài tải dài hơn và quan sát metric trước khi chờ hành động scaling |
| Alarm CPU nằm ở trạng thái insufficient data | Period của alarm ngắn hơn chu kỳ gửi metric | Đặt period khớp với basic monitoring là năm phút |

### Dọn dẹp tài nguyên

- [x] Đã xoá DB instance và instance được restore từ snapshot
- [x] Đã xoá DB snapshot tạo thủ công
- [x] Đã xoá instance Lightsail và snapshot của nó
- [x] Đã xoá Auto Scaling Group, sau đó xoá launch template
- [x] Đã xoá load balancer và target group dùng lại từ tuần 3
- [x] Đã xoá alarm và dashboard, giữ lại các truy vấn Logs Insights trong ghi chú
- [x] Đã xác nhận không còn EBS volume hay snapshot bị bỏ lại

### Tài liệu bổ sung

* [Amazon RDS — Getting Started](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html): tra cứu cách tạo và kết nối DB instance.
* [Amazon Lightsail — Overview](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html): tra cứu các plan và thành phần kèm theo.
* [EC2 Auto Scaling — Capacity Limits](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-capacity-limits.html): tra cứu capacity min, desired và max.
* [CloudWatch — Metric Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html): tra cứu cách biến mẫu log thành metric.
