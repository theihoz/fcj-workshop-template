---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

Tìm hiểu quản lý chi phí và hỗ trợ trên AWS: theo dõi ngân sách với AWS Budgets, trực quan hoá chi phí sử dụng với Cost Explorer, chọn đúng kích thước instance cho Amazon EC2 và quy trình tạo yêu cầu với AWS Support. Tuần này biến các tài nguyên đã tạo từ tuần 1 đến tuần 5 thành đối tượng để quan sát chi phí, không chỉ để cấu hình.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Thiết lập theo dõi ngân sách: <br>&emsp; + Bật quyền truy cập dữ liệu Billing cho IAM user <br>&emsp; + Tạo cost budget với ngưỡng theo tháng <br>&emsp; + Thêm cảnh báo tại mức 80% và 100% ngưỡng <br>&emsp; + Đăng ký email và kiểm tra thông báo nhận được | 26/10/2026 | 26/10/2026 | [Quản lý chi phí sử dụng với AWS Budgets](https://000007.awsfcaj.com/) |
| 2 | Đọc dữ liệu chi phí: <br>&emsp; + Mở Cost Explorer, chọn khoảng thời gian và độ chi tiết <br>&emsp; + Nhóm chi phí theo dịch vụ, Region và usage type <br>&emsp; + Lọc theo các tài nguyên đã tạo ở những tuần trước <br>&emsp; + Đọc phần dự báo và khoảng tin cậy của dự báo | 27/10/2026 | 27/10/2026 | [Trực quan hoá chi phí sử dụng trên AWS](https://000034.awsfcaj.com/) |
| 3 | Tìm hiểu chọn đúng kích thước instance: <br>&emsp; + Đọc các metrics CloudWatch dùng để đánh giá mức sử dụng <br>&emsp; + Mở Compute Optimizer và đọc các khuyến nghị <br>&emsp; + So sánh họ instance và kích thước với khối lượng công việc <br>&emsp; + Đổi instance type trên một instance thử nghiệm đã dừng | 28/10/2026 | 28/10/2026 | [Chọn đúng kích thước tài nguyên Amazon EC2](https://000032.awsfcaj.com/) |
| 4 | Làm việc với AWS Support: <br>&emsp; + So sánh các gói hỗ trợ và mục tiêu thời gian phản hồi <br>&emsp; + Đọc phân loại case và các mức severity <br>&emsp; + Tạo một case xin tăng service limit <br>&emsp; + Đọc các mục kiểm tra Trusted Advisor có trên gói hiện tại | 29/10/2026 | 29/10/2026 | [Yêu cầu hỗ trợ với AWS Support](https://000009.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Tổng hợp các nguồn phát sinh chi phí của sáu tuần đầu <br>&emsp; + Liệt kê tài nguyên vẫn tính phí khi không sử dụng <br>&emsp; + Giữ lại budget và xoá các tài nguyên thử nghiệm <br>&emsp; + Ghi lại quy trình dọn tài nguyên để dùng lại mỗi tuần | 30/10/2026 | 30/10/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Budgets | Một cost budget với ngưỡng theo tháng; cảnh báo tại 80% chi phí thực tế và 100% dự báo | Global | Hai budget đầu tiên không phát sinh phí |
| Cost Explorer | Độ chi tiết theo ngày; nhóm theo dịch vụ và usage type; bật dự báo | Global | Xem trên console miễn phí; gọi qua API tính phí theo request |
| Compute Optimizer | Đã bật opt-in cho tài khoản; xem khuyến nghị cho EC2 | ap-southeast-1 | Bản thân khuyến nghị không phát sinh phí |
| Amazon EC2 | Một instance thử nghiệm đổi từ t3.micro sang t3.small khi đã dừng | ap-southeast-1 | Đã terminate sau khi so sánh, EBS volume được xoá kèm |
| AWS Support | Một case xin tăng service limit trên gói Basic | Global | Gói Basic hỗ trợ miễn phí các case về tài khoản và thanh toán |

### Kiến thức và kỹ năng đạt được

#### AWS Budgets

Budget đặt ra một ngưỡng, đánh giá chi phí so với ngưỡng đó rồi thông báo qua danh sách người nhận. Đã nắm được khác biệt giữa cảnh báo theo chi phí thực tế, chỉ phát sau khi chi phí đã phát sinh, và cảnh báo theo dự báo, phát sớm hơn nhưng có thể thay đổi khi dự báo thay đổi.

Đã tạo cost budget và xác nhận thông báo đến được địa chỉ email đã đăng ký. Nắm được rằng dữ liệu Billing không hiển thị với IAM user cho tới khi bật thiết lập truy cập ở cấp tài khoản, đây là nguyên nhân phổ biến khiến budget trông như trống rỗng với người dùng không phải root.

Giải thích được vì sao budget là công cụ kiểm soát bất ngờ chứ không phải giới hạn: nó báo cáo và thông báo, nhưng không ngăn tài nguyên tiếp tục chạy. Khác biệt này quan trọng khi muốn giữ chi phí tài khoản học tập ở mức thấp.

#### Đọc chi phí bằng Cost Explorer

Đã chọn được khoảng thời gian và độ chi tiết, rồi nhóm chi phí theo dịch vụ, Region và usage type để xác định chi phí thực tế nằm ở đâu. Nắm được usage type là cấp độ mà một dịch vụ tách ra thành các thành phần tính phí riêng, chính nhờ đó mà khoản phí của Route 53 Resolver endpoint ở tuần 5 trở nên rõ ràng.

Đã đọc dự báo cùng khoảng tin cậy và hiểu rằng lịch sử ngắn sẽ cho khoảng tin cậy rộng. Nắm được dữ liệu chi phí không xuất hiện tức thời: các khoản phí hiện lên sau một khoảng xử lý, nên budget và biểu đồ có thể lệch nhau trong vài giờ mà không bên nào sai.

#### Chọn đúng kích thước EC2

Việc chọn đúng kích thước là so sánh năng lực đã cấp với năng lực thực sự dùng, đánh giá dựa trên metrics trong một khoảng thời gian thay vì một lần đọc. Đã biết các chỉ số quan trọng: CPU utilization, lưu lượng mạng và, nếu đã cài agent, memory utilization, vì bộ nhớ không được báo cáo mặc định.

Đã xem khuyến nghị của Compute Optimizer và đọc cách một kết quả được phân loại là over-provisioned, under-provisioned hay optimized. Đã đổi instance type trên một instance đã dừng và xác nhận thay đổi có hiệu lực khi khởi động lại, qua đó nắm được instance phải ở trạng thái stopped mới đổi được loại, còn root volume và địa chỉ private vẫn được giữ.

#### AWS Support và Trusted Advisor

Đã so sánh các gói hỗ trợ theo mục tiêu thời gian phản hồi và loại case, nắm được gói Basic chỉ hỗ trợ case về tài khoản và thanh toán, còn tư vấn kỹ thuật cần gói trả phí. Đã tạo case xin tăng service limit và biết rằng limit được tính theo từng Region, đây là lý do một quota đủ dùng ở Region này lại chặn công việc ở Region khác.

Đã đọc các mục kiểm tra Trusted Advisor có trên gói hiện tại và xếp được chúng vào các nhóm chi phí, bảo mật, khả năng chịu lỗi, hiệu năng và service limit.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| IAM user không thấy các trang Billing | Chưa bật quyền truy cập dữ liệu Billing cho IAM ở cấp tài khoản | Bật thiết lập từ root user rồi đăng nhập lại bằng IAM user |
| Budget không hiển thị chi phí trong ngày vừa tạo | Dữ liệu chi phí xuất hiện sau một khoảng xử lý | Chờ lần cập nhật dữ liệu tiếp theo thay vì tạo lại budget |
| Không đổi được instance type | Instance vẫn đang chạy | Dừng instance, đổi loại rồi khởi động lại |
| Không thấy memory utilization trong phần khuyến nghị | Chưa cài CloudWatch agent trên instance | Ghi nhận bộ nhớ cần agent, chỉ đánh giá khuyến nghị theo CPU và mạng |
| Case xin tăng service limit được phản hồi chậm hơn dự kiến | Case tạo trên gói Basic, không có mục tiêu thời gian phản hồi kỹ thuật | Tiếp tục bài lab trong giới hạn hiện có trong khi case còn mở |

### Dọn tài nguyên

- [x] Đã terminate instance thử nghiệm sau khi đổi loại và xác nhận EBS volume đã xoá
- [x] Giữ lại cost budget làm công cụ kiểm soát lâu dài
- [x] Đã xem Cost Explorer nhóm theo dịch vụ để phát hiện khoản phí bất thường
- [x] Đã xác nhận không còn Route 53 Resolver endpoint nào sót lại từ tuần 5
- [x] Đã ghi lại quy trình dọn hằng tuần: elastic IP, snapshot, volume, endpoint, load balancer

### Tài liệu bổ sung

* [AWS Budgets — Tạo budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html): tra cứu ngưỡng và các loại cảnh báo.
* [Cost Explorer — Usage Type](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html): tra cứu cách nhóm và lọc dữ liệu chi phí.
* [Compute Optimizer — Khuyến nghị cho EC2](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html): tra cứu cách phân loại kết quả.
* [Service Quotas — Yêu cầu tăng giới hạn](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html): tra cứu giới hạn theo từng Region.
