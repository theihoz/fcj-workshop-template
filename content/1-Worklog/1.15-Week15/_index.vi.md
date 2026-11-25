---
title: "Worklog Tuần 15"
date: 2026-12-28
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

### Mục tiêu tuần 15

Tìm hiểu cách kiểm soát việc phân quyền được uỷ quyền: giới hạn những gì một người dùng có thể cấp bằng IAM permission boundary, và ràng buộc việc truyền role cùng việc nhận role bằng các condition trong policy. Tuần này chuyển từ việc cấp quyền sang việc giới hạn cách người khác được phép cấp quyền.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tìm hiểu khái niệm permission boundary: <br>&emsp; + Đọc cách identity policy và boundary giao nhau <br>&emsp; + Viết boundary policy giới hạn theo dịch vụ và Region <br>&emsp; + Gắn vào một user thử nghiệm và xác nhận hành động ngoài phạm vi bị từ chối <br>&emsp; + So sánh boundary với service control policy | 28/12/2026 | 28/12/2026 | [Giới hạn quyền người dùng với IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 2 | Uỷ quyền tạo user một cách an toàn: <br>&emsp; + Cấp cho một delegated administrator quyền tạo user và role <br>&emsp; + Bắt buộc mọi danh tính họ tạo ra đều phải mang boundary <br>&emsp; + Thử tạo một danh tính không kèm boundary và xác nhận bị từ chối <br>&emsp; + Xác nhận danh tính vừa tạo không thể vượt quá boundary | 29/12/2026 | 29/12/2026 | [Giới hạn quyền người dùng với IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 3 | Tìm hiểu việc truyền role: <br>&emsp; + Đọc vì sao có PassRole và nó ngăn chặn điều gì <br>&emsp; + Viết policy chỉ cho phép PassRole với những role cụ thể <br>&emsp; + Thử truyền một role có quyền cao hơn và xác nhận bị từ chối <br>&emsp; + Đọc condition key iam:PassedToService | 30/12/2026 | 30/12/2026 | [Giới hạn việc truyền role bằng condition](https://000044.awsfcaj.com/) |
| 4 | Ràng buộc việc nhận role: <br>&emsp; + Đọc trust policy như nửa còn lại của quyền truy cập role <br>&emsp; + Thêm condition yêu cầu MFA và source identity <br>&emsp; + Thêm condition external identifier cho mô hình truy cập của bên thứ ba <br>&emsp; + Đọc bản ghi CloudTrail của các lệnh assume role | 31/12/2026 | 31/12/2026 | [Giới hạn việc truyền role bằng condition](https://000044.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Vẽ các đường leo thang đặc quyền mà các kiểm soát trong tuần đã khoá lại <br>&emsp; + Dùng policy simulator để xác nhận đúng những trường hợp cần bị từ chối <br>&emsp; + Xoá user, role và boundary policy thử nghiệm <br>&emsp; + Ghi lại mô hình uỷ quyền để dùng lại | 01/01/2027 | 01/01/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS IAM | Một boundary policy giới hạn theo dịch vụ và Region; một policy cho delegated administrator yêu cầu boundary đó | Global | Không phát sinh phí |
| IAM role | Hai role với mức quyền khác nhau để thử PassRole; trust policy có condition MFA và source identity | Global | Không phát sinh phí |
| IAM policy simulator | Dùng để kiểm chứng từng trường hợp allow và deny trước khi thử trên thực tế | Global | Không phát sinh phí |
| AWS CloudTrail | Xem các lệnh assume role và các lệnh bị từ chối trong event history | ap-southeast-1 | Event history trong 90 ngày gần nhất miễn phí |

### Kiến thức và kỹ năng đạt được

#### Cách permission boundary hoạt động

Đã nắm được permission boundary không cấp bất kỳ quyền nào: quyền hiệu dụng của một danh tính là phần giao giữa các identity policy và boundary của nó, nên một hành động phải được cả hai cho phép. Giải thích được vì sao gắn một policy quản trị cho user có boundary hẹp thì user đó vẫn chỉ có quyền hẹp.

Đã so sánh boundary với service control policy và xếp đúng vị trí từng loại: service control policy áp lên toàn bộ một account từ organisation phía trên, còn boundary áp lên một danh tính trong một account. Cả hai đều đặt mức trần và đều không cấp quyền, đó là lý do phải đọc cùng nhau khi chẩn đoán một lần bị từ chối ngoài dự kiến.

#### Uỷ quyền tạo danh tính một cách an toàn

Đã cấp cho delegated administrator khả năng tạo user và role, kèm điều kiện mọi danh tính họ tạo ra đều phải mang boundary. Nắm được chính điều kiện này làm cho việc uỷ quyền trở nên an toàn: nếu thiếu nó, một người có quyền tạo danh tính có thể tạo ra một danh tính có quyền cao hơn chính mình rồi nhận lấy danh tính đó.

Đã kiểm tra cơ chế từ cả hai phía, xác nhận việc tạo danh tính không kèm boundary bị từ chối và danh tính tạo kèm boundary không thể vượt quá boundary. Nêu được hình dạng chung của vấn đề này: mọi quyền được phép sửa đổi phân quyền đều là một đường leo thang đặc quyền tiềm tàng nếu không bị ràng buộc.

#### PassRole và điều nó bảo vệ

Đã nắm được vì sao PassRole là một quyền riêng: khởi chạy một dịch vụ kèm role nghĩa là trao quyền của role đó cho dịch vụ, nên nếu không kiểm soát PassRole, một người có quyền khởi chạy instance có thể gắn vào đó một role quản trị rồi dùng instance để hành động với quyền quản trị.

Đã viết policy chỉ cho phép PassRole với những role được nêu tên và xác nhận việc truyền một role quyền cao hơn bị từ chối. Đã đọc condition key iam:PassedToService và hiểu nó giới hạn role được truyền tới dịch vụ nào, nhờ đó một role dành cho dịch vụ này không thể bị trao cho dịch vụ khác.

#### Trust policy và các condition khi nhận role

Đã nắm được quyền truy cập role có hai nửa: quyền của danh tính được gọi assume role, và trust policy của role nêu ai được phép nhận nó. Giải thích được vì sao phải kiểm tra cả hai khi một lệnh assume role thất bại, vì trust policy mở mà người gọi không có quyền thì vẫn thất bại, giống như người gọi có quyền mà trust policy hẹp.

Đã thêm condition yêu cầu MFA và source identity, đồng thời đọc cách external identifier được dùng trong mô hình truy cập của bên thứ ba. Đã đọc bản ghi CloudTrail và nắm được source identity là thứ giúp một phiên role truy được về một con người cụ thể thay vì chỉ truy được tới role.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Một user có policy quản trị nhưng bị từ chối phần lớn hành động | Permission boundary giao với policy và thu hẹp quyền lại | Xác nhận đây là tác dụng đúng thiết kế và điều chỉnh boundary một cách có chủ đích |
| Delegated administrator không tạo được user nào | Policy yêu cầu phải kèm boundary nhưng user không có quyền gắn boundary đó | Thêm quyền gắn đúng boundary policy đó |
| Khởi chạy instance kèm role thất bại với lỗi quyền truy cập | Người dùng không có quyền PassRole với role đó | Thêm PassRole giới hạn đúng role đã được phê duyệt |
| Lệnh assume role thất bại dù người gọi đã có quyền | Trust policy của role không nêu người gọi làm principal | Thêm principal vào trust policy |
| Condition MFA chặn một phiên vốn đã đăng nhập bằng MFA | Phiên được lấy trước khi xác thực MFA nên không mang condition key | Xác thực lại để phiên mang theo condition key của MFA |

### Dọn tài nguyên

- [x] Đã xoá các user thử nghiệm được tạo kèm boundary
- [x] Đã xoá hai role dùng để so sánh PassRole
- [x] Đã xoá boundary policy và policy của delegated administrator
- [x] Đã xoá role thử nghiệm external identifier cùng trust policy của nó
- [x] Đã ghi lại mô hình uỷ quyền và các đoạn policy vào repository

### Tài liệu bổ sung

* [IAM — Permission Boundary](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html): tra cứu cách boundary giao với các policy.
* [IAM — Cấp quyền PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html): tra cứu điều PassRole bảo vệ.
* [IAM — Trust policy của role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html): tra cứu hai nửa của quyền truy cập role.
* [IAM — Global Condition Key](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html): tra cứu condition MFA, source identity và external identifier.
