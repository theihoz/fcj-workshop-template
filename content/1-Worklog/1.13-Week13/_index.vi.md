---
title: "Worklog Tuần 13"
date: 2026-12-14
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu tuần 13

Khép lại phần Vận hành bằng infrastructure as code với AWS CloudFormation: viết template, tạo và cập nhật stack, đọc change set trước khi áp dụng, và xử lý rollback. Tuần này dựng lại kiến trúc của tuần 8 dưới dạng template để có thể tạo và xoá lặp lại được.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tìm hiểu cấu trúc template: <br>&emsp; + Đọc các mục Resources, Parameters, Outputs và Mappings <br>&emsp; + Viết template đầu tiên tạo một VPC và một subnet <br>&emsp; + Tạo stack và đọc danh sách event theo thứ tự <br>&emsp; + Xoá stack và quan sát tài nguyên bị xoá theo thứ tự ngược | 14/12/2026 | 14/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 2 | Tham số hoá và tham chiếu: <br>&emsp; + Thêm parameter có kiểu, giá trị mặc định và danh sách giá trị cho phép <br>&emsp; + Dùng Ref và GetAtt để liên kết các tài nguyên <br>&emsp; + Thêm Outputs xuất định danh subnet và security group <br>&emsp; + Dùng pseudo parameter cho Region và account | 15/12/2026 | 15/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 3 | Cập nhật stack một cách an toàn: <br>&emsp; + Tạo change set và đọc các hành động dự kiến trước khi áp dụng <br>&emsp; + Thực hiện một cập nhật buộc phải thay thế tài nguyên và đọc cảnh báo <br>&emsp; + Chủ động gây lỗi cập nhật và quan sát rollback tự động <br>&emsp; + Đọc thuộc tính DeletionPolicy và UpdateReplacePolicy | 16/12/2026 | 16/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 4 | Dựng lại kiến trúc tuần 8 bằng template: <br>&emsp; + Khai báo VPC, subnet, load balancer, Auto Scaling Group và cơ sở dữ liệu <br>&emsp; + Dùng DependsOn ở những chỗ thứ tự không tự suy ra được <br>&emsp; + Tạo toàn bộ stack từ một template và kiểm tra ứng dụng <br>&emsp; + Xoá cả stack bằng một hành động và xác nhận không còn gì sót lại | 17/12/2026 | 17/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh tạo bằng console với tạo bằng template về khả năng lặp lại và soát xét <br>&emsp; + Liệt kê giá trị nào nên đặt ở parameter, giá trị nào nên nằm trong thân template <br>&emsp; + Lưu các template vào repository <br>&emsp; + Xác nhận mọi stack đã xoá và không có tài nguyên mồ côi | 18/12/2026 | 18/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS CloudFormation | Đã tạo và xoá bốn stack; dùng change set trước mọi lần cập nhật | ap-southeast-1 | Dịch vụ miễn phí; tài nguyên do nó tạo ra mới phát sinh phí |
| Amazon VPC | VPC, subnet, route table và internet gateway khai báo trong template | ap-southeast-1 | Bản thân các thành phần này không phát sinh phí |
| Application Load Balancer | Khai báo kèm listener và target group, tạo và xoá qua stack | ap-southeast-1 | Tính phí theo giờ trong thời gian stack tồn tại |
| EC2 Auto Scaling | Launch template và group khai báo với capacity tham số hoá | ap-southeast-1 | Chỉ phát sinh giờ chạy instance; giữ capacity ở mức tối thiểu |
| Amazon RDS | Khai báo với DeletionPolicy đặt là Delete cho mục đích lab | ap-southeast-1 | Phát sinh giờ chạy và dung lượng; bị xoá cùng stack |

### Kiến thức và kỹ năng đạt được

#### Cấu trúc template và vòng đời stack

Đã nắm được các mục trong template và vai trò của từng mục: Resources khai báo những gì tồn tại, Parameters nhận giá trị lúc tạo, Outputs công bố giá trị để tham chiếu, còn Mappings giữ các bảng tra như định danh image theo từng Region. Giải thích được stack là đơn vị của vòng đời, nên tạo, cập nhật và xoá đều áp dụng cho cả tập thay vì cho từng tài nguyên riêng lẻ.

Đã đọc danh sách event trong lúc tạo và xoá, nắm được CloudFormation sắp thứ tự thao tác từ đồ thị phụ thuộc, tạo theo thứ tự phụ thuộc và xoá theo thứ tự ngược. Việc đọc được event lỗi đầu tiên là đường nhanh nhất để tìm nguyên nhân, vì các event sau chỉ là hệ quả của nó.

#### Tham chiếu và parameter

Đã dùng Ref để tham chiếu một tài nguyên hoặc giá trị parameter và GetAtt để lấy thuộc tính của tài nguyên đã tạo, nắm được chính các tham chiếu này tạo nên đồ thị phụ thuộc, nên rất ít khi cần chỉ định thứ tự tường minh. Chỉ dùng DependsOn ở nơi có yêu cầu thứ tự mà không tham chiếu nào diễn đạt được.

Đã thêm parameter có kiểu, giá trị mặc định và danh sách giá trị cho phép, và xác định được ranh giới: những gì khác nhau giữa các môi trường thì đặt ở parameter, còn những gì định hình kiến trúc thì nằm trong thân template. Tham số hoá quá mức làm template dễ cấu hình nhưng không còn là một phát biểu rõ ràng về thiết kế.

#### Change set và rollback

Đã tạo change set trước khi áp dụng cập nhật và học cách đọc hành động dự kiến cho từng tài nguyên, đặc biệt là việc cập nhật diễn ra tại chỗ hay buộc phải thay thế. Giải thích được vì sao điều này quan trọng: thay thế nghĩa là tạo tài nguyên mới và xoá tài nguyên cũ, kéo theo mất toàn bộ dữ liệu mà tài nguyên cũ đang giữ.

Đã chủ động gây lỗi cập nhật và quan sát rollback tự động đưa stack về trạng thái trước đó, nắm được rollback bảo vệ tính nhất quán nhưng bản thân nó cũng có thể thất bại và để stack ở trạng thái cần can thiệp thủ công. Đã đọc DeletionPolicy và UpdateReplacePolicy, hiểu rằng Retain là thiết lập bảo vệ một cơ sở dữ liệu khỏi bị phá huỷ bởi một thay đổi stack, đây là thiết lập mà template cho môi trường thật cần còn template lab thì không.

#### So sánh infrastructure as code với làm trên console

Đã dựng lại kiến trúc tuần 8 từ một template và nêu được thay đổi trong thực tế: kiến trúc trở thành một tệp có thể soát xét, lặp lại được mà không cần checklist, và xoá được bằng một hành động mà không để lại tài nguyên mồ côi. Những vấn đề dọn tài nguyên của tuần 8 và tuần 9 không tái diễn, vì việc xoá đi theo đúng đồ thị phụ thuộc như lúc tạo.

Đồng thời nêu được cái giá phải trả: template phải được viết và gỡ lỗi trước khi phát huy tác dụng, và một sai sót trong template sẽ áp lên mọi tài nguyên mà nó tạo ra, nên việc soát change set thay cho việc phát hiện sai sót ngay trên console.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Tạo stack thất bại tại tài nguyên load balancer | Các subnet được tham chiếu đều nằm trong một Availability Zone | Sửa template để tham chiếu cả hai subnet rồi tạo lại stack |
| Một lần cập nhật thay thế cơ sở dữ liệu thay vì sửa đổi | Thuộc tính bị thay đổi buộc phải thay thế tài nguyên | Các lần cập nhật sau đều đọc change set trước và tránh thuộc tính đó |
| Xoá stack thất bại và để lại tài nguyên | Bucket S3 trong stack chưa được làm trống | Làm trống bucket rồi xoá lại stack |
| Một lần rollback để stack ở trạng thái không cập nhật được | Bản thân quá trình rollback thất bại giữa đường | Tiếp tục rollback từ console rồi xoá và tạo lại stack |
| Định danh AMI dùng được ở Region này nhưng lỗi ở Region khác | Định danh image khác nhau theo từng Region | Chuyển các định danh vào mục Mappings theo khoá Region |

### Dọn tài nguyên

- [x] Đã xoá cả bốn CloudFormation stack tạo trong tuần
- [x] Đã xác nhận load balancer, Auto Scaling Group và cơ sở dữ liệu bị xoá cùng stack
- [x] Đã làm trống và xoá bucket từng làm nghẽn một lần xoá stack
- [x] Đã kiểm tra tài nguyên mồ côi do các lần rollback thất bại để lại
- [x] Đã commit các template vào repository để dùng lại

### Tài liệu bổ sung

* [CloudFormation — Cấu trúc template](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): tra cứu các mục trong template.
* [CloudFormation — Change Set](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html): tra cứu cách soát cập nhật trước khi áp dụng.
* [CloudFormation — Thuộc tính tài nguyên](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html): tra cứu DeletionPolicy và UpdateReplacePolicy.
* [CloudFormation — Intrinsic Function](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html): tra cứu Ref, GetAtt và pseudo parameter.
