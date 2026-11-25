---
title: "Worklog Tuần 12"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

Tìm hiểu vận hành nhiều máy chủ với AWS Systems Manager: thu thập inventory và vá lỗi trên nhiều instance, chạy lệnh từ xa mà không cần SSH, và truy cập shell qua Session Manager. Tuần này thay cách truy cập bằng key pair trên từng instance bằng một đường truy cập được quản lý, có ghi log và kiểm soát bằng phân quyền.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Đưa instance vào diện được quản lý: <br>&emsp; + Đọc các điều kiện để SSM Agent đăng ký được <br>&emsp; + Gắn managed instance role cho các instance <br>&emsp; + Xác nhận instance xuất hiện trong danh sách managed node <br>&emsp; + Chẩn đoán một instance không đăng ký được | 07/12/2026 | 07/12/2026 | [Quản lý dịch vụ và tự động hoá với Systems Manager](https://000031.awsfcaj.com/) |
| 2 | Chạy lệnh và thu thập inventory: <br>&emsp; + Chạy một lệnh shell trên nhóm target chọn theo tag bằng Run Command <br>&emsp; + Đọc output theo từng instance và xem lịch sử lệnh <br>&emsp; + Bật Inventory, đọc danh sách ứng dụng và cấu hình thu thập được <br>&emsp; + Ghi output của lệnh ra S3 và CloudWatch Logs | 08/12/2026 | 08/12/2026 | [Quản lý dịch vụ và tự động hoá với Systems Manager](https://000031.awsfcaj.com/) |
| 3 | Vá lỗi và lưu cấu hình: <br>&emsp; + Đọc patch baseline và các quy tắc phê duyệt bên trong <br>&emsp; + Chạy Patch Manager ở chế độ scan rồi tới chế độ install <br>&emsp; + Đọc báo cáo compliance sau khi vá <br>&emsp; + Lưu giá trị cấu hình vào Parameter Store, gồm cả một SecureString | 09/12/2026 | 09/12/2026 | [Quản lý dịch vụ và tự động hoá với Systems Manager](https://000031.awsfcaj.com/) |
| 4 | Sử dụng Session Manager: <br>&emsp; + Mở phiên shell mà không mở cổng inbound và không cần key pair <br>&emsp; + Xoá SSH khỏi security group và xác nhận vẫn truy cập được <br>&emsp; + Bật ghi log phiên làm việc ra CloudWatch Logs <br>&emsp; + Viết IAM policy giới hạn phiên theo tag của instance | 10/12/2026 | 10/12/2026 | [Làm việc với Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh Session Manager với SSH dùng key về truy cập, kiểm toán và chi phí <br>&emsp; + Ghi lại managed instance role thành cấu hình nền dùng lại được <br>&emsp; + Xoá instance thử nghiệm, parameter và các association <br>&emsp; + Đặt thời hạn lưu cho log group của phiên và của lệnh | 11/12/2026 | 11/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon EC2 | Ba instance t3.micro, một trong số đó nằm ở private subnet không có rule inbound | ap-southeast-1 | Phát sinh giờ chạy; đã terminate cuối tuần |
| AWS IAM | Managed instance role dựa trên managed policy của SSM; một policy giới hạn phiên theo tag instance | Global | Không phát sinh phí |
| Systems Manager | Đã đăng ký managed node; dùng Run Command, Inventory, Patch Manager scan và install | ap-southeast-1 | Các tính năng này miễn phí ở standard tier |
| Parameter Store | Parameter dạng chuỗi thường và dạng SecureString dưới một tiền tố đường dẫn | ap-southeast-1 | Standard parameter miễn phí; SecureString dùng KMS key |
| Session Manager | Ghi log phiên ra CloudWatch Logs; đã xoá SSH khỏi security group | ap-southeast-1 | Phiên làm việc không phát sinh phí; lưu log có phát sinh phí |

### Kiến thức và kỹ năng đạt được

#### Đưa instance vào diện được quản lý

Đã nắm được ba điều kiện để một instance trở thành managed node: SSM Agent đang chạy, instance role cấp đủ quyền Systems Manager, và có đường mạng tới các endpoint của Systems Manager, dù qua đường internet hay qua VPC endpoint. Giải thích được vì sao một instance trong private subnet không có NAT và không có VPC endpoint sẽ không bao giờ đăng ký được dù đã gắn role.

Đã chẩn đoán một instance không đăng ký được bằng cách kiểm tra ba điều kiện đó theo thứ tự, cách này nhanh hơn việc đi đọc log của agent trước.

#### Run Command và Inventory

Đã chạy lệnh trên nhóm target chọn theo tag thay vì theo định danh instance, và giải thích được vì sao chọn theo tag mới là điểm quan trọng: lệnh áp dụng cho bất kỳ instance nào đang mang tag đó, nên một instance được tạo lại vẫn được bao phủ mà không cần sửa lệnh.

Đã đọc output theo từng instance và nhận ra output bị cắt ngắn trên console, đó là lý do phải gửi ra S3 hoặc CloudWatch Logs với mọi kết quả dài hơn một đoạn ngắn. Đã bật Inventory và đọc danh sách ứng dụng cùng cấu hình thu thập được, hiểu đây là ảnh chụp theo chu kỳ chứ không phải truy vấn tức thời.

#### Patch Manager và Parameter Store

Đã nắm được patch baseline định nghĩa những bản vá nào được phê duyệt, theo classification và severity, kèm tuỳ chọn trì hoãn sau ngày phát hành. Đã chạy scan để xem tình trạng compliance mà không thay đổi gì, rồi mới chạy install, và giải thích được vì sao scan trước là thứ tự an toàn hơn.

Đã lưu cấu hình vào Parameter Store dưới một tiền tố đường dẫn và nắm được khác biệt giữa chuỗi thường và SecureString, dạng được mã hoá bằng KMS key và chỉ giải mã cho những bên được phép dùng key đó. Giải thích được vì sao đây mới là nơi đúng cho Slack webhook còn nằm trong biến môi trường của Lambda ở tuần 11.

#### So sánh Session Manager với SSH

Đã mở phiên shell khi không có cổng inbound nào mở và không có key pair, sau đó xoá rule SSH khỏi security group và xác nhận vẫn truy cập được. Giải thích được thay đổi về bảo mật ở đây: không còn cổng nào đang lắng nghe để bị tấn công, không còn private key phải phân phát hay lo mất, và quyền truy cập được cấp qua IAM thay vì qua việc nắm giữ một key.

Đã bật ghi log phiên và viết policy giới hạn phiên theo tag instance, nắm được sự kết hợp này mang lại điều mà SSH mặc định không có: mọi phiên đều truy được về một danh tính IAM và đều được ghi lại. Đồng thời ghi nhận đánh đổi là quyền truy cập giờ phụ thuộc vào agent và khả năng tiếp cận endpoint của Systems Manager, nên agent lỗi là mất luôn đường truy cập.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Một instance không bao giờ xuất hiện trong danh sách managed node | Private subnet không có đường tới các endpoint của Systems Manager | Thêm VPC endpoint cho các service của Systems Manager, sau đó instance đăng ký được |
| Run Command báo thành công nhưng output bị cắt | Output trên console bị cắt khi vượt một giới hạn dung lượng | Cấu hình lệnh ghi output ra S3 rồi đọc tại đó |
| Không mở được phiên Session Manager | Instance role thiếu managed policy của Systems Manager | Gắn policy rồi mở phiên mới |
| Patch Manager báo non-compliant dù đã install thành công | Baseline yêu cầu khởi động lại nhưng instance chưa reboot | Reboot instance, sau đó compliance được báo đúng |
| Đọc SecureString trả về giá trị đã mã hoá | Lệnh gọi yêu cầu parameter mà không kèm tuỳ chọn giải mã | Thêm tuỳ chọn giải mã và cấp quyền sử dụng KMS key |

### Dọn tài nguyên

- [x] Đã terminate ba instance thử nghiệm được quản lý
- [x] Đã xoá các VPC endpoint tạo cho private subnet
- [x] Đã xoá các parameter tạo dưới tiền tố đường dẫn thử nghiệm
- [x] Đã xoá association của Inventory và association của patch
- [x] Đã đặt thời hạn lưu cho log group của phiên và của output lệnh
- [x] Giữ lại tài liệu về managed instance role làm nền cho các tuần sau

### Tài liệu bổ sung

* [Systems Manager — Điều kiện của managed node](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-prereqs.html): tra cứu agent, role và kết nối mạng.
* [Run Command — Chọn target theo tag](https://docs.aws.amazon.com/systems-manager/latest/userguide/send-commands-multiple.html): tra cứu cách lập nhóm target.
* [Patch Manager — Patch Baseline](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-patch-baselines.html): tra cứu quy tắc phê duyệt bản vá.
* [Session Manager — Ghi log](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html): tra cứu bản ghi kiểm toán phiên làm việc.
