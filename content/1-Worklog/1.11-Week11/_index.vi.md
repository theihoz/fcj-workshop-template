---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

Mở đầu phần Vận hành của chương Tối ưu hệ thống bằng tự động hoá serverless: một hàm AWS Lambda tự tắt máy chủ theo lịch và báo kết quả về Slack, sau đó điều phối nhiều bước công việc với AWS Step Functions. Tuần này thay các thao tác thủ công trên console bằng mã nguồn chạy theo sự kiện.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Xây hàm Lambda đầu tiên: <br>&emsp; + Tạo execution role với đúng quyền EC2 và quyền ghi log cần thiết <br>&emsp; + Viết handler liệt kê instance theo tag rồi dừng chúng <br>&emsp; + Kiểm tra bằng event trên console và đọc output trong CloudWatch Logs <br>&emsp; + Điều chỉnh timeout và memory sau khi đọc metric duration | 30/11/2026 | 30/11/2026 | [Tự động tắt máy chủ và gửi thông báo Slack với Lambda](https://000022.awsfcaj.com/) |
| 2 | Thêm lịch chạy và thông báo: <br>&emsp; + Tạo schedule rule trên EventBridge và đặt hàm làm target <br>&emsp; + Lưu Slack webhook ra ngoài phần mã nguồn <br>&emsp; + Gửi bản tóm tắt kết quả vào một channel Slack <br>&emsp; + Xác nhận lịch đã chạy và thông báo đã đến | 01/12/2026 | 01/12/2026 | [Tự động tắt máy chủ và gửi thông báo Slack với Lambda](https://000022.awsfcaj.com/) |
| 3 | Xử lý thất bại trong hàm: <br>&emsp; + Đọc hành vi retry khi gọi hàm theo kiểu asynchronous <br>&emsp; + Cấu hình dead-letter target cho các event thất bại <br>&emsp; + Chủ động gây lỗi và xác nhận event được giữ lại <br>&emsp; + Thêm alarm trên metric lỗi của hàm | 02/12/2026 | 02/12/2026 | [Tự động tắt máy chủ và gửi thông báo Slack với Lambda](https://000022.awsfcaj.com/) |
| 4 | Điều phối bằng Step Functions: <br>&emsp; + Dựng state machine với các state Task, Choice và Wait <br>&emsp; + Truyền dữ liệu giữa các state, đọc input path và output path <br>&emsp; + Thêm Retry và Catch cho một task bị lỗi <br>&emsp; + Đọc execution history để truy lại một lần chạy | 03/12/2026 | 03/12/2026 | [Bắt đầu với AWS Step Functions](https://000047.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh một hàm đơn lẻ với một workflow được điều phối <br>&emsp; + Ghi lại đúng những quyền mà execution role thực sự cần <br>&emsp; + Xoá schedule rule, hàm và state machine <br>&emsp; + Giữ lại log group để tham khảo và đặt thời hạn lưu | 04/12/2026 | 04/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Lambda | Một hàm Python; memory 128 MB; timeout 30 giây; biến môi trường chứa webhook | ap-southeast-1 | Nằm trong free tier với số lần gọi ở mức này |
| AWS IAM | Execution role có quyền describe và stop instance giới hạn theo tag, kèm quyền ghi log | Global | Không phát sinh phí |
| Amazon EventBridge | Một schedule rule chạy hằng ngày ngoài giờ làm việc | ap-southeast-1 | Schedule rule không phát sinh phí |
| Amazon SQS | Một queue làm dead-letter target cho các lần gọi asynchronous thất bại | ap-southeast-1 | Nằm trong free tier |
| AWS Step Functions | Một state machine kiểu standard với Task, Choice, Wait, Retry và Catch | ap-southeast-1 | Tính phí theo số state transition; không đáng kể ở mức lab |
| Amazon CloudWatch | Log group đặt thời hạn lưu 7 ngày; một alarm trên metric lỗi của hàm | ap-southeast-1 | Đặt thời hạn lưu để tránh chi phí lưu log vô hạn |

### Kiến thức và kỹ năng đạt được

#### Mô hình thực thi và phân quyền của Lambda

Đã nắm được một hàm có hai phía phân quyền riêng biệt: execution role quyết định hàm được làm gì, còn resource policy quyết định ai được gọi hàm. Giải thích được một hàm chạy nhưng thất bại khi gọi API là vấn đề của execution role, còn một hàm không bao giờ chạy là vấn đề của quyền gọi hoặc của trigger.

Đã giới hạn execution role đúng các hành động thực sự dùng và ràng buộc hành động stop theo tag, nhờ đó hàm không thể dừng những instance ngoài phạm vi của nó. Rút ra rằng bắt đầu từ một managed policy rộng rồi thu hẹp sau sẽ khó hơn là viết policy hẹp từ đầu, vì bản rộng che mất những quyền thực sự cần thiết.

Đã đọc metric duration và memory rồi điều chỉnh cấu hình, nắm được trên Lambda memory và CPU tăng cùng nhau, nên tăng memory có thể rút ngắn thời gian chạy đủ để chi phí không đổi.

#### Lịch chạy và thông báo ra ngoài

Đã tạo schedule rule trên EventBridge làm trigger và nắm được biểu thức lịch được tính theo UTC nếu không đặt múi giờ, đây là lý do thường gặp khiến một tác vụ tự động chạy vào giờ địa phương không mong đợi.

Đã giữ Slack webhook ngoài phần mã nguồn bằng biến môi trường và hiểu vì sao cần tách ra: giá trị này khác nhau theo từng môi trường và phải thay được mà không sửa mã. Đồng thời ghi nhận biến môi trường vẫn hiển thị với bất kỳ ai đọc được cấu hình hàm, nên một dịch vụ lưu secret mới là nơi đúng cho giá trị cần được che kín.

#### Xử lý thất bại khi gọi asynchronous

Đã nắm được cách gọi asynchronous tự động retry, và nếu không có dead-letter target thì một event hết lượt retry sẽ mất đi mà không để lại dấu vết. Đã cấu hình một queue làm dead-letter target, chủ động gây lỗi và xác nhận event rơi vào đó.

Đã thêm alarm trên metric lỗi của hàm và giải thích được vì sao việc này quan trọng với tác vụ tự động theo lịch hơn là với hàm phục vụ request: không có người dùng nào đang chờ để phát hiện lỗi, nên tín hiệu duy nhất là tín hiệu đã cấu hình trước.

#### Điều phối bằng Step Functions

Đã xác định được khi nào state machine thực sự cần thiết: khi công việc có nhiều bước kèm phân nhánh, chờ đợi hoặc retry riêng cho từng bước, việc mã hoá vào state machine giúp logic hiển thị rõ thay vì bị chôn trong mã của một hàm. Đã dựng workflow với các state Task, Choice, Wait và truyền dữ liệu giữa chúng.

Đã thêm Retry và Catch cho một task bị lỗi và nắm được khác biệt: Retry lặp lại chính state đó theo chính sách backoff, còn Catch chuyển sang state khác sau khi đã hết lượt retry. Đã đọc execution history và truy được một lần chạy theo từng state, đây là khả năng mà một hàm lớn đơn lẻ không cung cấp.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Hàm ghi log lỗi AccessDenied khi gọi lệnh stop | Execution role chỉ cho phép describe mà chưa cho phép stop | Thêm hành động stop giới hạn theo tag vào policy của role |
| Lịch chạy vào giờ không mong đợi | Biểu thức lịch được tính theo UTC | Đặt múi giờ cho rule rồi xác nhận thời điểm chạy tiếp theo |
| Không thấy log group nào của hàm | Execution role thiếu quyền ghi log | Thêm quyền ghi log, sau đó log xuất hiện ở lần chạy tiếp theo |
| Các lần gọi thất bại biến mất không dấu vết | Chưa cấu hình dead-letter target cho lần gọi asynchronous | Thêm dead-letter target là SQS và xác nhận lỗi chủ động gây ra rơi vào đó |
| State machine kết thúc thành công dù một task đã lỗi | Nhánh Catch dẫn tới một state thành công | Đổi nhánh Catch sang state thất bại để kết quả chạy phản ánh đúng thực tế |

### Dọn tài nguyên

- [x] Đã xoá schedule rule trên EventBridge
- [x] Đã xoá hàm Lambda và execution role của hàm
- [x] Đã xoá dead-letter queue
- [x] Đã xoá state machine của Step Functions
- [x] Đã đặt thời hạn lưu 7 ngày cho các log group còn lại
- [x] Đã thu hồi Slack webhook trong cấu hình workspace

### Tài liệu bổ sung

* [Lambda — Execution Role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html): tra cứu quyền mà hàm chạy dưới.
* [Lambda — Gọi asynchronous](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html): tra cứu retry và dead-letter target.
* [EventBridge — Biểu thức lịch](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html): tra cứu cú pháp cron và múi giờ.
* [Step Functions — Xử lý lỗi](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html): tra cứu Retry và Catch.
