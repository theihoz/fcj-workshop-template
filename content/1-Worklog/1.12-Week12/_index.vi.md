---
title: "Worklog Tuần 12"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

{{% notice info %}}
Tuần 12 chưa bắt đầu. Trang này ghi lại kế hoạch của tuần: mục tiêu, các buổi dự kiến, cấu hình sẽ thực hiện và kết quả mong đợi. Nội dung sẽ được viết lại thành ghi chép công việc sau khi tuần kết thúc.
{{% /notice %}}

### Mục tiêu tuần 12

Kết thúc phần Operations với hai năng lực giúp hệ thống dễ bảo trì: vận hành nhiều máy chủ bằng AWS Systems Manager và infrastructure as code bằng AWS CloudFormation. Phần đầu thay cách truy cập bằng key trên từng máy bằng một đường truy cập được quản lý, ghi log và phân quyền; phần sau thay việc bấm trên Console bằng một template có thể review, quản lý phiên bản và xoá sạch trong một thao tác.

* Đưa các instance vào quản lý của Systems Manager và vận hành chúng mà không cần SSH.
* Vá bản cập nhật cho nhiều máy và lưu cấu hình, gồm cả một giá trị bí mật, trong Parameter Store.
* Mở shell bằng Session Manager mà không mở port vào và không dùng key pair.
* Viết template CloudFormation và cập nhật stack an toàn thông qua change set.

### Kế hoạch học tập và thực hành

| Buổi | Công việc | Ngày bắt đầu dự kiến | Ngày hoàn thành dự kiến | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Đưa instance vào quản lý: <br>&emsp; + Đọc các điều kiện để SSM Agent đăng ký được <br>&emsp; + Gắn managed instance role cho các instance <br>&emsp; + Xác nhận instance xuất hiện trong danh sách managed node <br>&emsp; + Chạy một lệnh shell trên nhóm target chọn theo tag bằng Run Command | 07/12/2026 | 07/12/2026 | [Quản lý dịch vụ và tự động hoá công việc với Systems Manager](https://000031.awsfcaj.com/) |
| 2 | Vá bản cập nhật, lưu cấu hình và mở session: <br>&emsp; + Đọc patch baseline, chạy Patch Manager ở chế độ scan rồi install <br>&emsp; + Lưu giá trị cấu hình trong Parameter Store, gồm một SecureString <br>&emsp; + Mở shell bằng Session Manager và xoá rule SSH khỏi security group <br>&emsp; + Bật ghi log session và giới hạn session theo tag của instance | 08/12/2026 | 08/12/2026 | [Làm việc với Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 3 | Tìm hiểu cấu trúc template CloudFormation: <br>&emsp; + Đọc các phần Resources, Parameters, Outputs và Mappings <br>&emsp; + Viết template đầu tiên tạo một VPC và một subnet <br>&emsp; + Tạo stack và đọc danh sách event theo thứ tự <br>&emsp; + Xoá stack và theo dõi tài nguyên bị xoá theo thứ tự ngược lại | 09/12/2026 | 09/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 4 | Tham số hoá và cập nhật an toàn: <br>&emsp; + Thêm parameter với kiểu, giá trị mặc định và danh sách giá trị cho phép <br>&emsp; + Dùng Ref, GetAtt để liên kết tài nguyên và Outputs để xuất identifier <br>&emsp; + Tạo change set và đọc các thao tác dự kiến trước khi áp dụng <br>&emsp; + Chủ động gây lỗi cập nhật, quan sát rollback và đọc DeletionPolicy | 10/12/2026 | 10/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | Rà soát và dọn tài nguyên: <br>&emsp; + So sánh Session Manager với SSH dùng key về truy cập, kiểm toán và chi phí <br>&emsp; + Ghi lại managed instance role như một cấu hình nền dùng lại được <br>&emsp; + Xoá instance thử nghiệm, parameter, association và các stack <br>&emsp; + Đặt thời gian lưu cho log group của session và command | 11/12/2026 | 11/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình dự kiến

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon EC2 | Hai instance t3.micro làm managed node, một Linux và một Windows | ap-southeast-1 | Chỉ tính giờ chạy; xoá vào cuối tuần |
| AWS IAM | Managed instance role với policy SSM core, kèm policy giới hạn session theo tag | Global | Không phát sinh chi phí |
| AWS Systems Manager | Managed node, một document Run Command, bật Inventory, một patch baseline chạy scan rồi install | ap-southeast-1 | Quản lý node ở standard tier không tính phí; advanced parameter có phí |
| Parameter Store | Standard parameter cho cấu hình và một SecureString mã hoá bằng khoá AWS managed | ap-southeast-1 | Standard parameter miễn phí; lượng request KMS không đáng kể |
| Session Manager | Session không mở port vào; ghi log session sang CloudWatch Logs | ap-southeast-1 | Dịch vụ không tính phí; chi phí nằm ở lưu log |
| AWS CloudFormation | Một template VPC và subnet, sau đó một template có parameter, Outputs và change set | ap-southeast-1 | Stack không tính phí; tài nguyên do stack tạo ra thì có |

### Kiến thức và kỹ năng mong đợi

#### Đưa nhiều máy chủ vào quản lý

Hiểu ba điều kiện để một instance đăng ký thành managed node: SSM Agent đang chạy, instance profile có quyền SSM core, và có đường mạng tới các endpoint của Systems Manager, qua internet hoặc qua VPC endpoint. Dự kiến sẽ phải xử lý ít nhất một instance không đăng ký được, và kiểm tra ba điều kiện trên theo đúng thứ tự đó.

Chạy lệnh trên một nhóm chọn theo tag thay vì từng instance, rồi đọc output theo từng máy và lịch sử lệnh. Điểm cần ghi lại là target được chọn theo thuộc tính, nên một quy ước tag đúng — quy ước đã thiết lập ở tuần 7 — mới là điều kiện để vận hành theo nhóm.

#### Vá bản cập nhật và lưu cấu hình

Đọc cách một patch baseline mô tả các quy tắc phê duyệt, để việc vá trở thành một chính sách áp dụng theo lịch thay vì một quyết định thủ công trên từng máy chủ. Chạy Patch Manager ở chế độ scan trước để thấy những gì sẽ thay đổi, sau đó chạy install và đọc báo cáo compliance.

Lưu cấu hình trong Parameter Store và so sánh String thường với SecureString, loại được mã hoá bằng khoá KMS nên người đọc còn cần quyền decrypt. Đây mới là nơi phù hợp cho loại giá trị đã tạm đặt trong biến môi trường của Lambda ở tuần 11.

#### Session Manager so với SSH dùng key

Mở shell khi không có port vào nào được mở và không có key pair trên instance, sau đó xoá rule SSH khỏi security group và xác nhận vẫn truy cập được. Nêu được ba điểm khác biệt quan trọng: không phơi port vào, quyền truy cập do IAM policy quyết định thay vì do giữ key, và mọi session đều có thể được ghi log.

Viết policy giới hạn session theo tag của instance, và nhận ra đúng khoảng trống đã ghi ở tuần 7: nếu người gọi cũng được sửa tag thì điều kiện theo tag có thể bị lách, nên phải giới hạn cả hành động gắn tag.

#### Cấu trúc template CloudFormation

Đọc template theo bốn phần: Resources khai báo những gì tồn tại, Parameters nhận các giá trị khác nhau theo từng lần triển khai, Outputs xuất các identifier mà stack khác hoặc người vận hành cần, và Mappings giữ các giá trị tra cứu như AMI theo từng Region. Tạo stack đầu tiên và đọc danh sách event để thấy thứ tự tạo, sau đó xoá stack và theo dõi việc xoá diễn ra theo thứ tự phụ thuộc ngược lại.

Dùng Ref và GetAtt để liên kết tài nguyên, và hiểu vì sao điều này quan trọng hơn vẻ ngoài của nó: một giá trị được tham chiếu giúp CloudFormation suy ra được đồ thị phụ thuộc, nên chỉ cần khai báo DependsOn ở nơi không có tham chiếu nào.

#### Cập nhật an toàn và rollback

Tạo change set và đọc các thao tác dự kiến trước khi áp dụng, chú ý những thao tác bị đánh dấu là cần replacement, vì replacement sẽ xoá và tạo lại tài nguyên cùng mọi dữ liệu nằm trên đó. Chủ động gây lỗi một lần cập nhật và quan sát rollback tự động về trạng thái trước đó.

Đọc DeletionPolicy và UpdateReplacePolicy, giải thích được tài nguyên nào xứng đáng đặt Retain: một database hoặc một bucket giữ dữ liệu cần tồn tại lâu hơn stack. Kết luận mong đợi của tuần là template có thể review được theo cách mà việc bấm trên Console không có, và việc review diễn ra ở change set, không phải sau khi đã áp dụng.

### Rủi ro dự đoán và cách kiểm tra

| Rủi ro | Lý do dự đoán | Cách kiểm tra |
| --- | --- | --- |
| Instance không xuất hiện trong danh sách managed node | Thiếu instance profile, agent không chạy, hoặc không có đường tới endpoint SSM | Kiểm tra ba điều kiện theo thứ tự thay vì tạo lại instance |
| Đọc SecureString thất bại | Người gọi có quyền Parameter Store nhưng thiếu quyền decrypt của KMS | Đọc nội dung lỗi rồi thêm quyền decrypt cho khoá đang dùng |
| Session Manager không kết nối được từ private subnet | Không có route ra internet và cũng không có VPC endpoint cho các dịch vụ SSM | Chọn giữa đường NAT và interface endpoint, ghi lại khác biệt chi phí |
| Một lần cập nhật stack thay thế tài nguyên ngoài dự kiến | Một số thay đổi thuộc tính bắt buộc replacement thay vì cập nhật tại chỗ | Đọc change set trước khi áp dụng và dừng lại nếu thấy replacement |
| Xoá stack nhưng vẫn còn tài nguyên | Bucket S3 chưa trống, hoặc tài nguyên được đặt Retain | Làm trống bucket trước, sau đó xác nhận stack xoá sạch |

### Kế hoạch dọn tài nguyên

- [ ] Xoá các instance thử nghiệm làm managed node và xác nhận volume đã bị xoá
- [ ] Xoá các parameter thử nghiệm, giữ lại quy ước đặt tên parameter trong tài liệu
- [ ] Xoá các association của Run Command và patch baseline tạo riêng cho bài lab
- [ ] Xoá toàn bộ stack CloudFormation và xác nhận không còn tài nguyên bị bỏ lại
- [ ] Lưu các template vào repository thay vì chỉ để trên Console
- [ ] Đặt thời gian lưu cho log group của session và command

### Tài liệu bổ sung

* [Systems Manager — Managed Node Requirements](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-prereqs.html): tra cứu yêu cầu về agent, role và kết nối.
* [Session Manager — Getting Started](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started.html): tra cứu phân quyền và ghi log session.
* [Parameter Store — Parameter Types](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-about-examples.html): tra cứu String và SecureString.
* [CloudFormation — Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): tra cứu các phần của template.
* [CloudFormation — Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html): tra cứu cách review một lần cập nhật trước khi áp dụng.
