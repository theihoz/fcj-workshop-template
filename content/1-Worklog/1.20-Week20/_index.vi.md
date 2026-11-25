---
title: "Worklog Tuần 20"
date: 2027-02-01
weight: 20
chapter: false
pre: " <b> 1.20. </b> "
---

### Mục tiêu tuần 20

Mở đầu phần Performance với container: đóng gói ứng dụng bằng Docker, lưu image trên Amazon ECR và chạy image đó thành một service trên Amazon ECS. Tuần này thay mô hình triển khai dùng instance kèm user data áp dụng từ tuần 8 bằng mô hình dựa trên image.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tìm hiểu nền tảng Docker: <br>&emsp; + Đọc khác biệt giữa image, layer và container <br>&emsp; + Viết Dockerfile cho ứng dụng của tuần 8 <br>&emsp; + Build image và chạy cục bộ kèm port mapping <br>&emsp; + Giảm kích thước image bằng cách sắp lại layer và dùng base image gọn | 01/02/2027 | 01/02/2027 | [Triển khai ứng dụng với Docker](https://000015.awsfcaj.com/) |
| 2 | Đẩy image lên registry: <br>&emsp; + Tạo ECR repository và đọc các policy của nó <br>&emsp; + Xác thực Docker client bằng login helper của CLI <br>&emsp; + Gắn tag và push image, rồi pull về để kiểm chứng <br>&emsp; + Bật image scanning và đọc các finding | 02/02/2027 | 02/02/2027 | [Triển khai ứng dụng với Docker](https://000015.awsfcaj.com/) |
| 3 | Dựng nền tảng ECS: <br>&emsp; + Tạo cluster và đọc các tuỳ chọn launch type <br>&emsp; + Viết task definition với thiết lập container, port và tài nguyên <br>&emsp; + Tách task role khỏi task execution role <br>&emsp; + Chạy một task độc lập và đọc log của task | 03/02/2027 | 03/02/2027 | [Triển khai ứng dụng lên Amazon ECS](https://000016.awsfcaj.com/) |
| 4 | Chạy service phía sau load balancer: <br>&emsp; + Tạo service với desired count trải trên hai subnet <br>&emsp; + Đăng ký service vào target group của load balancer <br>&emsp; + Triển khai một phiên bản image mới và quan sát rolling update <br>&emsp; + Cấu hình service auto scaling theo mục tiêu CPU | 04/02/2027 | 04/02/2027 | [Triển khai ứng dụng lên Amazon ECS](https://000016.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh cách triển khai bằng container với mô hình tuần 8 <br>&emsp; + Ghi lại task definition như đơn vị triển khai <br>&emsp; + Xoá service, cluster và các image trong repository <br>&emsp; + Xác nhận không còn load balancer hay task nào đang chạy | 05/02/2027 | 05/02/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Docker | Dockerfile nhiều stage; base image gọn; build và chạy cục bộ | Chạy cục bộ | Không phát sinh phí |
| Amazon ECR | Một private repository bật image scanning khi push và có lifecycle policy | ap-southeast-1 | Tính phí theo GB lưu trữ; lifecycle policy giới hạn việc tích tụ |
| Amazon ECS | Một cluster chạy trên Fargate; một task definition; một service với desired count 2 | ap-southeast-1 | Fargate tính phí theo vCPU và GB mỗi giây task chạy |
| Application Load Balancer | Target group kiểu IP cho các task Fargate | ap-southeast-1 | Tính phí theo giờ; đã xoá cuối tuần |
| Application Auto Scaling | Policy target tracking theo CPU utilization trung bình | ap-southeast-1 | Không phát sinh phí riêng |
| Amazon CloudWatch | Log group nhận output của container qua driver awslogs | ap-southeast-1 | Nạp và lưu log có phát sinh phí |

### Kiến thức và kỹ năng đạt được

#### Image, layer và container

Đã nắm được image là một artefact đã build gồm nhiều layer, còn container là một thực thể đang chạy của image đó, nên image mới là thứ được đánh phiên bản và vận chuyển. Giải thích được vì sao thứ tự layer ảnh hưởng tới tốc độ build: một thay đổi làm vô hiệu layer của nó và mọi layer phía sau, nên bước cài phụ thuộc phải nằm trên bước sao chép mã nguồn.

Đã giảm kích thước image bằng base image gọn và build nhiều stage, hiểu được lý do sâu hơn việc tiết kiệm dung lượng: image nhỏ pull nhanh hơn, rút ngắn thời gian khởi động một task thay thế, và chứa ít package hơn, giảm số thứ mà một lần scan có thể phát hiện.

#### ECR và nguồn gốc của image

Đã push và pull image, nắm được việc xác thực với registry dùng một token ngắn hạn lấy qua CLI chứ không phải mật khẩu được lưu sẵn. Đã bật scanning khi push và đọc các finding, nhận ra base image thường là nguồn của các lỗ hổng được báo thay vì mã nguồn ứng dụng.

Đã thêm lifecycle policy và giải thích được vì sao cần nó: mỗi lần build là một image mới được push, nên nếu không có cơ chế hết hạn thì repository sẽ phình ra vô hạn cùng với chi phí của nó.

#### Task definition và hai loại role

Đã nắm được task definition là đơn vị triển khai, khai báo image, tài nguyên, port, biến môi trường và cách ghi log, và nó được đánh phiên bản, nên một lần triển khai là chuyển từ revision này sang revision khác chứ không phải sửa tại chỗ.

Đã tách task execution role, do agent dùng để pull image và ghi log, khỏi task role, do mã ứng dụng dùng để gọi các dịch vụ AWS. Giải thích được vì sao gộp hai role lại sẽ cấp cho ứng dụng nhiều quyền hơn mức cần, và vì sao lỗi pull image chỉ về execution role còn lỗi gọi API của ứng dụng chỉ về task role.

#### Service, rolling update và scaling

Đã chạy một service với desired count trải trên hai subnet và đăng ký vào load balancer, nắm được service duy trì số lượng mong muốn theo cách mà Auto Scaling Group làm với instance, nhưng đơn vị được thay thế là một task thay vì một máy chủ.

Đã triển khai một revision image mới và quan sát rolling update, nắm được thiết lập minimum healthy percentage và maximum percentage kiểm soát số task chạy trong lúc triển khai, và chính các thiết lập này quyết định việc triển khai có làm giảm năng lực phục vụ hay không.

Đã cấu hình target tracking theo CPU và nêu được so sánh với tuần 8: cơ chế có cùng hình dạng, nhưng task khởi động nhanh hơn instance, nên hệ thống phản ứng với tải sớm hơn.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Image build được nhưng container thoát ngay lập tức | Lệnh trong Dockerfile chạy rồi kết thúc thay vì giữ tiến trình ở foreground | Sửa lệnh để tiến trình chạy ở foreground |
| Push lên ECR thất bại với lỗi xác thực | Docker client không có token hợp lệ với registry | Chạy login helper của CLI để lấy token trước khi push |
| Task không khởi động được, báo lỗi pull image | Task execution role thiếu quyền pull từ ECR | Gắn policy cho execution role, sau đó task khởi động được |
| Task chạy nhưng load balancer báo unhealthy | Target group ở kiểu instance thay vì kiểu IP | Tạo lại target group ở kiểu IP cho các task Fargate |
| Một lần triển khai làm giảm năng lực phục vụ trong thời gian ngắn | Minimum healthy percentage cho phép task dừng trước khi task thay thế sẵn sàng | Tăng minimum healthy percentage cho service |

### Dọn tài nguyên

- [x] Đã đặt desired count của service về 0 rồi xoá service
- [x] Đã xoá ECS cluster và deregister các revision của task definition
- [x] Đã xoá load balancer và target group của nó
- [x] Đã xoá các image trong ECR repository rồi xoá repository
- [x] Đã đặt thời hạn lưu cho log group của container
- [x] Đã xác nhận không còn task Fargate nào ở trạng thái đang chạy

### Tài liệu bổ sung

* [ECS — Tham số của task definition](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html): tra cứu các trường được khai báo.
* [ECS — Task role và execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html): tra cứu sự tách biệt giữa hai role.
* [ECS — Cấu hình triển khai](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html): tra cứu minimum healthy và maximum percentage.
* [ECR — Lifecycle Policy](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html): tra cứu cách cho image cũ hết hạn.
