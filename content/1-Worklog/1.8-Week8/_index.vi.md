---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

Xây dựng một ứng dụng web có tính sẵn sàng cao làm bài tổng kết chương Khám phá các dịch vụ AWS, kết hợp các subnet VPC trên hai Availability Zone, Application Load Balancer, Auto Scaling Group và cơ sở dữ liệu multi-AZ. Tuần này ghép những thành phần đã học rời rạc từ tuần 1 đến tuần 7 thành một kiến trúc hoàn chỉnh và kiểm tra hành vi khi xảy ra sự cố.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Chuẩn bị tầng mạng: <br>&emsp; + Tạo VPC với public subnet và private subnet trên hai Availability Zone <br>&emsp; + Thiết lập route table, internet gateway và NAT gateway <br>&emsp; + Lên kế hoạch chuỗi security group từ load balancer tới ứng dụng tới cơ sở dữ liệu <br>&emsp; + Kiểm tra truy cập ra ngoài từ instance trong private subnet | 09/11/2026 | 09/11/2026 | [Ứng dụng web có tính sẵn sàng cao](https://000021.awsfcaj.com/) |
| 2 | Xây tầng ứng dụng: <br>&emsp; + Tạo launch template với user data tự cài ứng dụng <br>&emsp; + Tạo Auto Scaling Group trải trên cả hai private subnet <br>&emsp; + Đăng ký group vào target group của Application Load Balancer <br>&emsp; + Đặt health check path và xác nhận target chuyển sang healthy | 10/11/2026 | 10/11/2026 | [Ứng dụng web có tính sẵn sàng cao](https://000021.awsfcaj.com/) |
| 3 | Xây tầng dữ liệu: <br>&emsp; + Tạo DB subnet group trải trên hai Availability Zone <br>&emsp; + Triển khai RDS instance có bật multi-AZ <br>&emsp; + Kết nối ứng dụng tới endpoint ghi <br>&emsp; + Đọc hành vi failover và endpoint được giữ nguyên | 11/11/2026 | 11/11/2026 | [Ứng dụng web có tính sẵn sàng cao](https://000021.awsfcaj.com/) |
| 4 | Kiểm tra sự cố và phục hồi: <br>&emsp; + Terminate một instance và quan sát group tạo lại instance mới <br>&emsp; + Làm cho health check thất bại và quan sát instance bị loại khỏi target group <br>&emsp; + Kích hoạt failover cơ sở dữ liệu và đo khoảng thời gian mất kết nối <br>&emsp; + Đọc metrics của load balancer và Auto Scaling trong từng phép thử | 12/11/2026 | 12/11/2026 | [Ứng dụng web có tính sẵn sàng cao](https://000021.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Vẽ kiến trúc và ghi rõ từng loại sự cố mà kiến trúc chịu được <br>&emsp; + Liệt kê những điểm vẫn còn là single point of failure <br>&emsp; + Xoá tài nguyên theo đúng thứ tự phụ thuộc <br>&emsp; + Xác nhận NAT gateway và elastic IP đã được thu hồi | 13/11/2026 | 13/11/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon VPC | Hai public subnet và hai private subnet trên hai AZ; internet gateway; một NAT gateway | ap-southeast-1 | NAT gateway tính phí theo giờ cộng lưu lượng xử lý; là khoản chi phí lớn nhất của tuần |
| Application Load Balancer | Listener hướng internet trên cổng 80; target group có health check theo path | ap-southeast-1 | Tính phí theo giờ cộng capacity unit; đã xoá cuối tuần |
| EC2 Auto Scaling | Launch template có user data; minimum 2, desired 2, maximum 4 trên cả hai private subnet | ap-southeast-1 | Chỉ phát sinh giờ chạy instance; giữ ở mức t3.micro |
| Amazon RDS | Triển khai multi-AZ; DB subnet group trên hai AZ; security group chỉ cho phép group của ứng dụng | ap-southeast-1 | Multi-AZ làm chi phí instance tăng khoảng gấp đôi; đã xoá sau phép thử failover |
| Amazon CloudWatch | Quan sát metrics sức khoẻ target, số request và CPU trong các phép thử sự cố | ap-southeast-1 | Metrics cơ bản miễn phí; không giữ lại alarm nào |

### Kiến thức và kỹ năng đạt được

#### Tính sẵn sàng là thuộc tính của cả kiến trúc

Đã nắm được tính sẵn sàng không phải tính năng của một dịch vụ riêng lẻ mà là thuộc tính của cách sắp xếp các tầng: load balancer loại bỏ target không khoẻ, Auto Scaling Group tạo lại instance bị mất, cơ sở dữ liệu multi-AZ chuyển sang bản standby. Mỗi cơ chế xử lý một loại sự cố khác nhau, bỏ đi một cơ chế sẽ để lại khoảng trống mà các cơ chế còn lại không bù được.

Giải thích được vì sao tài nguyên phải trải trên hai Availability Zone để từng cơ chế phát huy tác dụng: Auto Scaling Group gói trong một subnet không thể bù năng lực khi zone đó gặp sự cố, và DB subnet group chỉ nằm trong một zone thì không thể đặt bản standby.

#### Tầng mạng và chuỗi security group

Đã xây public subnet cho load balancer, private subnet cho ứng dụng và cơ sở dữ liệu, với NAT gateway cung cấp đường ra ngoài cho các instance không được phép truy cập từ internet. Nắm được NAT gateway phát sinh phí ngay khi còn tồn tại bất kể có lưu lượng hay không, nên đây là thành phần cần xoá đầu tiên khi dọn tài nguyên.

Đã cấu hình security group theo chuỗi, mỗi group lấy group phía trước làm nguồn thay vì dùng dải địa chỉ: group của load balancer nhận lưu lượng từ internet, group của ứng dụng nhận từ group load balancer, group của cơ sở dữ liệu nhận từ group ứng dụng. Nắm được việc tham chiếu group thay vì CIDR giúp rule luôn đúng khi địa chỉ instance thay đổi.

#### Health check của load balancer

Đã hiểu health check path quyết định định nghĩa thế nào là khoẻ, và một path trả về trang trong khi ứng dụng còn đang khởi động sẽ khiến target được đánh dấu healthy quá sớm. Đã đặt path, interval và threshold một cách có chủ đích rồi quan sát target đi qua các trạng thái initial, healthy và unhealthy.

Đã phân biệt được việc load balancer ngừng gửi lưu lượng tới target không khoẻ, diễn ra ngay lập tức, với việc Auto Scaling tạo lại instance đó, chỉ xảy ra khi group dùng health check type của load balancer. Nắm được nếu để group chỉ dùng EC2 health check thì lỗi ứng dụng trên một instance vẫn đang chạy sẽ không bao giờ được thay thế.

#### Failover của cơ sở dữ liệu

Đã quan sát một lần failover multi-AZ và nắm được tên endpoint không thay đổi: bản ghi DNS được trỏ sang bản standby vừa được đề bạt, nên ứng dụng kết nối lại vào cùng endpoint. Đã đo khoảng thời gian kết nối bị gián đoạn và hiểu ứng dụng cần thử lại thay vì coi đó là lỗi vĩnh viễn.

Nêu được multi-AZ bảo vệ điều gì và không bảo vệ điều gì: nó chống lại việc mất một instance hoặc một zone, nhưng không phải cơ chế mở rộng khả năng đọc và không thay thế được sao lưu, vì cả hai bản đều mang cùng dữ liệu logic.

#### Những điểm còn là single point of failure

Đã xác định được những gì kiến trúc vẫn chưa chịu được: một NAT gateway duy nhất nằm trong một zone, chỉ một Region, và chưa có đường phục hồi từ bản sao lưu nào được kiểm tra trong bài lab. Việc chỉ ra được các điểm này là phần sẽ dùng tiếp ở các chủ đề reliability về sau.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Target vẫn unhealthy sau khi group đã tạo instance | Health check path trả về 404 vì ứng dụng phục vụ một route khác | Sửa lại health check path, sau đó target chuyển sang healthy |
| Instance trong private subnet không cài được package | Route table chưa có đường đi tới NAT gateway | Thêm route rồi chạy lại phần cài đặt trong user data |
| Ứng dụng không kết nối được tới cơ sở dữ liệu | Security group của cơ sở dữ liệu cho phép một CIDR không còn khớp với instance | Đổi rule sang tham chiếu security group của ứng dụng |
| Một instance không khoẻ không nhận lưu lượng nhưng không bao giờ bị thay thế | Auto Scaling Group chỉ dùng EC2 health check | Chuyển group sang health check type của load balancer |
| Chi phí tăng nhanh hơn dự kiến trong tuần | NAT gateway và cơ sở dữ liệu multi-AZ tính phí liên tục | Xoá cả hai ngay sau phép thử failover thay vì để đến cuối tuần |

### Dọn tài nguyên

- [x] Đã xoá Auto Scaling Group rồi xoá launch template
- [x] Đã xoá load balancer và target group của nó
- [x] Đã xoá RDS instance và chọn không giữ snapshot cuối
- [x] Đã xoá NAT gateway và thu hồi elastic IP của nó
- [x] Đã xoá subnet, route table, internet gateway và VPC theo thứ tự phụ thuộc
- [x] Đã kiểm tra trên Cost Explorer để xác nhận phí NAT gateway và load balancer đã dừng

### Tài liệu bổ sung

* [ELB — Health check của target group](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html): tra cứu path, interval và threshold.
* [EC2 Auto Scaling — Health check](https://docs.aws.amazon.com/autoscaling/ec2/userguide/healthcheck.html): tra cứu health check type theo load balancer.
* [Amazon RDS — Triển khai Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html): tra cứu hành vi failover.
* [VPC — NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html): tra cứu đường ra ngoài và cách tính phí.
