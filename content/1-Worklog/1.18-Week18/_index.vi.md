---
title: "Worklog Tuần 18"
date: 2027-01-18
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Mục tiêu tuần 18

Mở đầu phần Reliability với AWS Backup: dựng backup plan bao phủ nhiều dịch vụ, thực hiện restore, và đối chiếu mục tiêu phục hồi với những gì plan thực sự mang lại. Tuần này kiểm tra đúng đường phục hồi mà tuần 8 và tuần 13 đã chỉ ra là còn thiếu.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Dựng backup plan đầu tiên: <br>&emsp; + Tạo backup vault và đọc access policy của vault <br>&emsp; + Tạo plan với schedule, backup window và lifecycle <br>&emsp; + Gán tài nguyên theo tag thay vì theo định danh <br>&emsp; + Chạy một bản backup on-demand và đọc chi tiết job | 18/01/2027 | 18/01/2027 | [Kế hoạch sao lưu hệ thống với AWS Backup](https://000013.awsfcaj.com/) |
| 2 | Bao phủ nhiều dịch vụ: <br>&emsp; + Thêm EBS volume, một RDS instance và một EFS file system vào plan <br>&emsp; + Đọc những dịch vụ nào hỗ trợ continuous backup <br>&emsp; + Đọc cách service role cấp quyền backup và restore <br>&emsp; + Xác nhận mỗi loại tài nguyên đều tạo được recovery point | 19/01/2027 | 19/01/2027 | [Kế hoạch sao lưu hệ thống với AWS Backup](https://000013.awsfcaj.com/) |
| 3 | Kiểm tra restore: <br>&emsp; + Restore một EBS volume và gắn vào instance <br>&emsp; + Restore cơ sở dữ liệu sang một instance mới và kiểm tra dữ liệu <br>&emsp; + Thực hiện point-in-time restore và đọc khoảng thời gian phục hồi được <br>&emsp; + Đo thời gian của từng lần restore | 20/01/2027 | 20/01/2027 | [Kế hoạch sao lưu hệ thống với AWS Backup](https://000013.awsfcaj.com/) |
| 4 | Gia cố và báo cáo: <br>&emsp; + Sao một recovery point sang vault ở Region khác <br>&emsp; + Bật vault lock ở chế độ governance và đọc tác dụng <br>&emsp; + Đọc báo cáo audit về các tài nguyên chưa được bảo vệ <br>&emsp; + Thêm thông báo khi backup job thất bại | 21/01/2027 | 21/01/2027 | [Kế hoạch sao lưu hệ thống với AWS Backup](https://000013.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Ghi lại thời gian phục hồi đo được so với mục tiêu đã nêu <br>&emsp; + Liệt kê những tài nguyên plan chưa bao phủ <br>&emsp; + Xoá recovery point và các tài nguyên đã restore <br>&emsp; + Giữ lại tài liệu về plan để dùng cho phần proposal | 22/01/2027 | 22/01/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Backup | Một plan chạy hằng ngày, giữ 7 ngày, gán tài nguyên theo tag | ap-southeast-1 | Tính phí theo dung lượng backup lưu trữ và dung lượng restore |
| Backup vault | Vault chính cộng một vault đích để sao sang Region thứ hai | ap-southeast-1 và ap-northeast-1 | Sao sang Region khác phát sinh phí truyền dữ liệu và lưu trữ nhân đôi |
| Vault lock | Bật chế độ governance trên vault chính | ap-southeast-1 | Bản thân vault lock không phát sinh phí |
| Amazon RDS | Một instance được backup, restore sang instance mới rồi xoá | ap-southeast-1 | Instance đã restore phát sinh phí tới khi xoá |
| Amazon EFS | Một file system được đưa vào plan và restore sang một đường dẫn mới | ap-southeast-1 | Tính phí theo GB lưu trữ; đã xoá cuối tuần |

### Kiến thức và kỹ năng đạt được

#### Backup plan và cách gán theo tag

Đã nắm được một plan gồm schedule, backup window, lifecycle giữ dữ liệu và phần gán tài nguyên, và việc gán theo tag thay vì theo định danh là điều giữ cho phạm vi bao phủ luôn đúng khi tài nguyên bị thay thế. Giải thích được vì sao điều này quan trọng sau phần Auto Scaling ở tuần 8: instance do group tạo ra không có định danh biết trước, nên chỉ cách gán theo tag mới bao phủ được nó.

Đã đọc access policy của vault và nắm được vault là ranh giới bảo mật quanh các recovery point, đó là lý do một vault riêng với policy riêng là cách tiêu chuẩn để bản sao lưu không bị xoá bởi chính người có quyền xoá nguồn.

#### Bao phủ nhiều dịch vụ và service role

Đã thêm volume, cơ sở dữ liệu và file system vào cùng một plan, nắm được AWS Backup tập trung lại việc mà nếu không sẽ phải làm bằng các lịch snapshot riêng cho từng dịch vụ. Đã đọc những dịch vụ hỗ trợ continuous backup và point-in-time restore, hiểu rằng backup theo snapshot cho các điểm phục hồi rời rạc còn continuous backup cho một khoảng thời gian liên tục.

Đã đọc service role và nắm được nó cần cả quyền backup và quyền restore, hai nhóm quyền này tách biệt, nên một plan sao lưu thành công vẫn có thể thất bại khi restore nếu role chỉ được cấp quyền backup.

#### Kiểm tra restore và mục tiêu phục hồi

Đã restore một volume, một cơ sở dữ liệu và một bản point-in-time, đồng thời đo thời gian từng lần. Đã nắm được khác biệt mà các số đo này làm rõ: recovery point objective là mức mất dữ liệu chấp nhận được, do tần suất backup quyết định, còn recovery time objective là thời gian phục hồi cho phép, và chỉ một lần restore thật mới xác định được.

Nêu được kết luận chính của tuần: một bản sao lưu chưa từng được restore chỉ là một giả định chứ chưa phải một năng lực, và thời gian restore đo được ở đây mới là con số thuộc về kế hoạch phục hồi, không phải lịch sao lưu.

#### Vault lock, sao sang Region khác và audit

Đã sao một recovery point sang Region thứ hai và giải thích được điều này bảo vệ trước điều gì mà bản sao lưu cục bộ không làm được, đó là việc mất hoặc bị xâm phạm Region chính hay vault chính.

Đã bật vault lock ở chế độ governance và đọc tác dụng: thời gian giữ dữ liệu không thể bị rút ngắn và recovery point không bị người dùng xoá sớm nếu không có quyền riêng, trong khi chế độ compliance loại bỏ hẳn ngoại lệ đó và không thể đảo lại. Đã đọc báo cáo audit liệt kê các tài nguyên chưa được bảo vệ, đây là thứ làm cho một khoảng trống bao phủ hiện ra rõ ràng thay vì chỉ được phỏng đoán.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Một tài nguyên không được sao lưu dù plan đã chạy | Tài nguyên không mang tag dùng trong phần gán | Thêm tag, lần chạy tiếp theo đã bao phủ được tài nguyên đó |
| Một job restore thất bại với lỗi phân quyền | Service role có quyền backup nhưng không có quyền restore | Thêm policy restore vào service role |
| Không dùng được point-in-time restore cho một tài nguyên | Loại tài nguyên đó chỉ hỗ trợ backup theo snapshot | Dùng recovery point snapshot gần nhất thay thế |
| Không xoá được một recovery point | Vault lock ở chế độ governance đang áp dụng thời gian giữ dữ liệu | Xác nhận đây là cơ chế bảo vệ đúng thiết kế và chờ tới khi hết hạn |
| Chi phí sao sang Region khác cao hơn dự kiến | Việc sao nhân đôi dung lượng lưu trữ và thêm phí truyền dữ liệu | Giới hạn sao sang Region khác chỉ với recovery point của cơ sở dữ liệu |

### Dọn tài nguyên

- [x] Đã xoá các instance và volume tạo ra trong các phép thử restore
- [x] Đã xoá instance cơ sở dữ liệu đã restore
- [x] Đã xoá dữ liệu EFS đã restore và file system thử nghiệm
- [x] Đã xoá các recovery point nằm ngoài thời gian giữ của vault lock
- [x] Đã ghi lại thời gian restore đo được để đưa vào kế hoạch phục hồi
- [x] Giữ lại tài liệu về backup plan mà không để tài nguyên nào còn được gán

### Tài liệu bổ sung

* [AWS Backup — Backup Plan](https://docs.aws.amazon.com/aws-backup/latest/devguide/about-backup-plans.html): tra cứu schedule, lifecycle và cách gán tài nguyên.
* [AWS Backup — Service Role](https://docs.aws.amazon.com/aws-backup/latest/devguide/iam-service-roles.html): tra cứu quyền backup và quyền restore.
* [AWS Backup — Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html): tra cứu chế độ governance và compliance.
* [AWS Backup — Point-in-Time Recovery](https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery.html): tra cứu các dịch vụ hỗ trợ continuous backup.
