---
title: "Nhật ký công việc"
date: 2026-09-23
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

**Trang này** là nhật ký công việc của kỳ thực tập 13 tuần tại First Cloud Journey — AWS Study Group, diễn ra từ **23/09/2026 đến 18/12/2026**. Mỗi tuần ghi lại mục tiêu đặt ra, công việc theo từng buổi, cấu hình đã thực hiện, vấn đề gặp phải và kiến thức đạt được.

Lộ trình đi theo thứ tự các chương của [First Cloud Journey](https://cloudjourney.awsfcaj.com/): nền tảng AWS trước, sau đó ghép các dịch vụ cốt lõi thành một kiến trúc sẵn sàng cao, tiếp đến là di chuyển hệ thống, và cuối cùng là tự động hoá cùng infrastructure as code. Tài liệu AWS Documentation được bổ sung theo từng chủ đề để tra cứu cấu hình và khái niệm.

Những tuần đã diễn ra được ghi lại như công việc đã hoàn thành. Những tuần chưa bắt đầu được ghi lại dưới dạng kế hoạch: mục tiêu, các buổi dự kiến và kết quả mong đợi.

## Tổng quan theo tuần

### Giai đoạn 1 — Nền tảng AWS (Tuần 1–4)

**Tuần 1:** [Làm quen FCAJ, các nhóm dịch vụ AWS, tài khoản, Console, CLI và EC2 nhập môn](1.1-week1/)
- Nội quy, cách học và cách ghi chép quá trình thực hành
- Các nhóm dịch vụ AWS: compute, storage, networking, database
- Tài khoản AWS, Management Console và cấu hình AWS CLI
- Khởi chạy EC2 instance, kết nối SSH và gắn EBS volume

**Tuần 2:** [Amazon S3, Amazon CloudFront, bộ nhớ đệm và luồng phân phối nội dung](1.2-week2/)
- Bucket, object, object key và prefix
- CloudFront distribution, origin và edge location
- Cache hit, cache miss và ảnh hưởng của thời gian cache tới nội dung mới
- Đường đi của một request: user → CloudFront → S3

**Tuần 3:** [Lưu trữ EC2, EBS snapshot, AMI, IAM role và cân bằng tải với ALB](1.3-week3/)
- EBS so với instance store, mount volume và tạo snapshot
- IAM user, role, policy và nguyên tắc đặc quyền tối thiểu
- Gắn IAM role vào EC2 thay vì lưu access key trên máy chủ
- Listener, target group và health check của Application Load Balancer

**Tuần 4:** [Amazon RDS, Amazon Lightsail, EC2 Auto Scaling và Amazon CloudWatch](1.4-week4/)
- Cơ sở dữ liệu được quản lý, endpoint và kết nối từ ứng dụng
- Plan và blueprint của Lightsail cho một triển khai đơn giản
- Launch template và giới hạn min, desired, max của Auto Scaling
- Metric, log, Logs Insights, alarm và dashboard

### Giai đoạn 2 — Dịch vụ cốt lõi và một kiến trúc hoàn chỉnh (Tuần 5–8)

**Tuần 5:** [DNS hybrid với Route 53, hosting website tĩnh trên S3 và AWS Cloud9](1.5-week5/)
- Public và private hosted zone, các loại record A, CNAME và alias
- Route 53 Resolver inbound, outbound endpoint và rule chuyển tiếp
- Static website hosting, bucket policy, website endpoint so với REST endpoint
- IDE trên trình duyệt với Cloud9 và thông tin xác thực tạm thời được quản lý

**Tuần 6:** [AWS Budgets, Cost Explorer, chọn đúng kích thước EC2 và AWS Support](1.6-week6/)
- Cost budget với cảnh báo theo chi phí thực tế và chi phí dự báo
- Đọc chi phí theo dịch vụ, Region và usage type
- Khuyến nghị của Compute Optimizer và việc đổi instance type
- Các gói Support, mức độ ưu tiên của case và các mục kiểm tra Trusted Advisor

**Tuần 7:** [AWS CLI trên EC2, tag và Resource Groups, phân quyền IAM theo tag](1.7-week7/)
- Instance profile so với access key lưu trên máy chủ
- Tuỳ chọn query, filters và các định dạng output của CLI
- Quy ước đặt tag, Resource Groups và cost allocation tag
- Condition key aws:ResourceTag và aws:RequestTag

**Tuần 8:** [Ứng dụng web sẵn sàng cao trên hai Availability Zone](1.8-week8/)
- Public và private subnet trên hai AZ cùng một NAT gateway
- Auto Scaling Group đặt sau Application Load Balancer
- Triển khai RDS multi-AZ và cơ chế failover
- Kiểm thử sự cố và chỉ ra các điểm lỗi đơn còn lại

### Giai đoạn 3 — Di chuyển hệ thống (Tuần 9–10)

**Tuần 9:** [Di chuyển máy chủ với AWS VM Import/Export](1.9-week9/)
- Ba hướng rehost, replatform và refactor
- Đưa disk image lên S3 và tạo service role vmimport
- Chạy import task cho tới khi tạo được AMI
- Kiểm tra máy chủ sau khi import và ghi lại phần phải sửa thủ công

**Tuần 10:** [Di chuyển cơ sở dữ liệu với AWS DMS và AWS SCT](1.10-week10/)
- Chuyển đổi schema giữa hai database engine và báo cáo đánh giá
- Replication instance, endpoint và table mapping
- Full load kết hợp change data capture
- Kiểm tra dữ liệu, trình tự cutover và điểm quay lui

### Giai đoạn 4 — Tự động hoá, Infrastructure as Code và tổng kết (Tuần 11–13)

**Tuần 11:** [Tự động hoá serverless với AWS Lambda, EventBridge và Step Functions](1.11-week11/) — *kế hoạch*
- Execution role và hàm tắt máy chủ theo tag
- Lịch chạy EventBridge và thông báo sang Slack
- Cơ chế retry, dead-letter target và alarm theo số lỗi
- State machine Step Functions với Task, Choice, Retry và Catch

**Tuần 12:** [Vận hành nhiều máy chủ với Systems Manager và infrastructure as code với CloudFormation](1.12-week12/) — *kế hoạch*
- Managed node, Run Command, Inventory và Patch Manager
- Truy cập shell bằng Session Manager mà không mở port vào
- Cấu trúc template: Resources, Parameters, Outputs và Mappings
- Change set, rollback, DeletionPolicy và UpdateReplacePolicy

**Tuần 13:** [Tổng kết thực tập: workshop, rà soát chi phí và bảo mật, bàn giao](1.13-week13/) — *kế hoạch*
- Tạo lại kiến trúc của tuần 8 từ một template duy nhất
- Hoàn thiện nội dung workshop về truy cập S3 riêng tư qua VPC endpoint
- Rà soát chi phí toàn kỳ và rà soát bảo mật phần còn lại
- Hoàn thiện tài liệu, tự đánh giá và buổi bàn giao

## Sản phẩm cuối kỳ

Kết thúc tuần 13, kỳ thực tập để lại:

- **Worklog:** 13 tuần mục tiêu, cấu hình, vấn đề và kết quả
- **Workshop:** hướng dẫn đầy đủ cách truy cập Amazon S3 riêng tư từ VPC và từ on-premises
- **Infrastructure as code:** các template CloudFormation cho kiến trúc sẵn sàng cao
- **Ghi chú vận hành:** quy trình dọn tài nguyên hằng tuần, quy ước tag và nền tảng kiểm soát chi phí
- **Tự đánh giá:** các dịch vụ đã thực hành, các dịch vụ chỉ mới đọc và hướng học tiếp
