---
title: "Worklog Tuần 14"
date: 2026-12-21
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Mục tiêu tuần 14

Mở đầu phần Bảo mật với danh tính trên nhiều tài khoản: tổ chức các account bằng AWS Organizations và cấp quyền truy cập cho người dùng qua IAM Identity Center thay vì tạo IAM user trên từng account. Tuần này thay mô hình truy cập một account dùng từ tuần 1 bằng mô hình mà danh tính được quản lý ở một nơi duy nhất.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Thiết lập organisation: <br>&emsp; + Tạo organisation và đọc vai trò của management account <br>&emsp; + Tạo organisational unit cho account workload và account sandbox <br>&emsp; + Mời hoặc tạo một member account <br>&emsp; + Đọc cách consolidated billing thay đổi báo cáo chi phí | 21/12/2026 | 21/12/2026 | [Thiết lập Single Sign-On cho Organization](https://000012.awsfcaj.com/) |
| 2 | Bật IAM Identity Center: <br>&emsp; + Bật dịch vụ và chọn nguồn danh tính <br>&emsp; + Tạo user và group trong directory <br>&emsp; + Đọc URL của access portal và luồng đăng nhập <br>&emsp; + Bật xác thực đa yếu tố cho các user | 22/12/2026 | 22/12/2026 | [Thiết lập Single Sign-On cho Organization](https://000012.awsfcaj.com/) |
| 3 | Gán quyền truy cập: <br>&emsp; + Tạo permission set từ các managed policy <br>&emsp; + Viết inline policy trong một permission set cho vai trò hẹp hơn <br>&emsp; + Gán group vào account thông qua permission set <br>&emsp; + Đăng nhập qua portal và chuyển qua lại giữa các account | 23/12/2026 | 23/12/2026 | [Thiết lập Single Sign-On cho Organization](https://000012.awsfcaj.com/) |
| 4 | Áp dụng guardrail ở cấp organisation: <br>&emsp; + Đọc khác biệt giữa service control policy và identity policy <br>&emsp; + Gắn policy từ chối các Region ngoài danh sách được phê duyệt <br>&emsp; + Xác nhận administrator trong member account vẫn bị chặn <br>&emsp; + Đọc bản ghi CloudTrail của các lệnh bị từ chối | 24/12/2026 | 24/12/2026 | [Thiết lập Single Sign-On cho Organization](https://000012.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh IAM user với Identity Center về luân phiên khoá, kiểm toán và thu hồi quyền <br>&emsp; + Ghi lại các permission set thành mô hình truy cập dùng lại được <br>&emsp; + Xoá các assignment và user thử nghiệm <br>&emsp; + Giữ lại organisation và ghi lại những gì còn duy trì | 25/12/2026 | 25/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Organizations | Một organisation bật all features; hai organisational unit; một member account | Global | Dịch vụ không phát sinh phí |
| IAM Identity Center | Dùng directory của Identity Center làm nguồn; ba user và hai group; bắt buộc MFA | ap-southeast-1 | Không phát sinh phí |
| Permission set | Một bộ quyền quản trị, một bộ chỉ đọc và một bộ hẹp có inline policy | ap-southeast-1 | Không phát sinh phí |
| Service control policy | Một policy từ chối hành động ngoài danh sách Region được phê duyệt | Global | Không phát sinh phí; yêu cầu organisation bật all features |
| AWS CloudTrail | Xem organisation trail để đọc các lệnh bị từ chối | ap-southeast-1 | Bản sao đầu tiên của management event miễn phí; lưu trên S3 có phí |

### Kiến thức và kỹ năng đạt được

#### Organisation và ranh giới account

Đã nắm được account là ranh giới cô lập mạnh nhất trên AWS, nên tách workload theo account là tách phạm vi ảnh hưởng theo cách mà các policy trong cùng một account không làm được. Organisational unit nhóm các account lại để một policy áp lên cả nhóm thay vì phải gắn cho từng account.

Đã đọc cách consolidated billing thay đổi báo cáo chi phí: mức sử dụng được cộng gộp giữa các account để tính bậc giá và năng lực đã mua trước, trong khi chi phí vẫn quy được về từng account. Giải thích được vì sao điều này làm việc tách account rẻ hơn so với cảm nhận ban đầu.

#### So sánh Identity Center với IAM user

Đã nắm được khác biệt thực sự quan trọng: IAM user là một danh tính tồn tại lâu dài, nằm trong một account và mang thông tin xác thực dài hạn, còn Identity Center giữ danh tính một lần rồi cấp thông tin xác thực ngắn hạn cho account và role mà người dùng chọn. Giải thích được hệ quả khi thu hồi quyền: vô hiệu hoá một user trong directory là chấm dứt quyền truy cập ở mọi nơi, thay vì phải rà soát từng account.

Đã tạo user và group, bắt buộc MFA và đăng nhập qua access portal để chuyển giữa các account. Nắm được permission set là mắt nối giữa group và account, nên quyền truy cập được diễn đạt theo dạng ai, ở đâu và được làm gì, thay vì là một policy gắn vào một con người.

#### Permission set và nguyên tắc quyền tối thiểu

Đã dựng permission set từ managed policy cho các trường hợp rộng và viết inline policy cho một vai trò hẹp. Nắm được permission set được cấp vào mỗi account dưới dạng một role, đó là lý do một thay đổi trên permission set lan tới mọi account mà nó được gán.

Giải thích được vì sao gán theo group tốt hơn gán theo từng người: group phát biểu rõ ý định, và việc thêm một người vào group là hành động có thể soát xét, còn các assignment riêng lẻ sẽ tích tụ tới mức không ai nói được ai đang có quyền gì.

#### Service control policy như một guardrail

Đã nắm được service control policy đặt ra mức quyền tối đa cho các account trong organisation và không bao giờ cấp quyền, nên một hành động phải được cho phép bởi cả identity policy và service control policy. Đã xác nhận điều này bằng cách gắn policy từ chối theo Region và quan sát một administrator trong member account vẫn bị chặn.

Đã đọc bản ghi CloudTrail của các lệnh bị từ chối và giải thích được giá trị của guardrail: giới hạn vẫn có hiệu lực ngay cả với administrator của account, điều mà không policy nào bên trong account làm được.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Không thấy tuỳ chọn service control policy | Organisation được tạo chỉ với tính năng consolidated billing | Bật all features cho organisation rồi gắn policy |
| Người dùng đăng nhập được nhưng không thấy account nào trong portal | Chưa gán permission set nào cho group của người dùng | Gán group vào account thông qua một permission set |
| Administrator trong member account bị từ chối một hành động ngoài dự kiến | Phần từ chối theo Region trong service control policy áp lên cả họ | Xác nhận đây là hành vi đúng thiết kế và ghi lại danh sách Region được phê duyệt |
| Thay đổi trên permission set không có hiệu lực ở một account | Permission set chưa được cấp lại sau khi sửa policy | Cấp lại permission set cho các account đã gán |
| Yêu cầu MFA chặn một user thử nghiệm đăng nhập | MFA bắt buộc trước khi user kịp đăng ký thiết bị | Hoàn tất đăng ký thiết bị ngay trong lần đăng nhập đầu |

### Dọn tài nguyên

- [x] Đã xoá các assignment account thử nghiệm khỏi permission set
- [x] Đã vô hiệu hoá các user thử nghiệm trong directory của Identity Center
- [x] Giữ lại organisation, organisational unit và guardrail theo Region
- [x] Đã ghi lại ba permission set cùng đối tượng sử dụng dự kiến
- [x] Đã xác nhận organisation trail vẫn ghi dữ liệu về bucket của nó

### Tài liệu bổ sung

* [Organizations — All Features](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org_support-all-features.html): tra cứu những gì được mở khi bật all features.
* [IAM Identity Center — Permission Set](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html): tra cứu cách permission set được cấp vào account.
* [Service Control Policy](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html): tra cứu cách mức quyền tối đa được đánh giá.
* [IAM — Logic đánh giá policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html): tra cứu cách allow và deny kết hợp với nhau.
