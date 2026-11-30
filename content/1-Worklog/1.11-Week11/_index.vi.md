---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

{{% notice info %}}
Tuần 11 chưa bắt đầu. Trang này ghi lại kế hoạch của tuần: mục tiêu, các buổi dự kiến, cấu hình sẽ thực hiện và kết quả mong đợi. Nội dung sẽ được viết lại thành ghi chép công việc sau khi tuần kết thúc.
{{% /notice %}}

### Mục tiêu tuần 11

Mở đầu phần Operations của chương Tối ưu hệ thống bằng tự động hoá serverless: một hàm AWS Lambda tắt máy chủ theo lịch và báo kết quả sang Slack, sau đó điều phối nhiều bước bằng AWS Step Functions. Mục tiêu của tuần là thay các thao tác thủ công trên Console bằng mã chạy theo sự kiện.

* Viết một hàm Lambda với execution role chỉ gồm những quyền thực sự dùng tới.
* Kích hoạt hàm theo lịch bằng Amazon EventBridge và gửi thông báo vào một channel Slack.
* Xử lý lỗi một cách chủ động: retry, dead-letter target và alarm theo metric lỗi.
* Xây dựng state machine Step Functions có phân nhánh, chờ và xử lý lỗi theo từng bước.

### Kế hoạch học tập và thực hành

| Buổi | Công việc | Ngày bắt đầu dự kiến | Ngày hoàn thành dự kiến | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Xây dựng hàm Lambda đầu tiên: <br>&emsp; + Tạo execution role với quyền EC2 và quyền ghi log cần thiết <br>&emsp; + Viết handler liệt kê instance theo tag và tắt chúng <br>&emsp; + Chạy thử bằng test event trên Console và đọc log trong CloudWatch Logs <br>&emsp; + Điều chỉnh timeout và memory sau khi đọc metric duration | 30/11/2026 | 30/11/2026 | [Tự động tắt máy chủ và gửi tin nhắn Slack với Lambda](https://000022.awsfcaj.com/) |
| 2 | Thêm lịch chạy và thông báo: <br>&emsp; + Tạo schedule rule trên EventBridge và đặt hàm làm target <br>&emsp; + Lưu webhook Slack ở ngoài phần mã nguồn <br>&emsp; + Gửi bản tóm tắt lần chạy vào channel Slack <br>&emsp; + Xác nhận lịch đã chạy và tin nhắn đã tới | 01/12/2026 | 01/12/2026 | [Tự động tắt máy chủ và gửi tin nhắn Slack với Lambda](https://000022.awsfcaj.com/) |
| 3 | Xử lý lỗi của hàm: <br>&emsp; + Đọc cơ chế retry khi gọi hàm theo kiểu asynchronous <br>&emsp; + Cấu hình dead-letter target cho các event lỗi <br>&emsp; + Chủ động gây lỗi và xác nhận event được giữ lại <br>&emsp; + Tạo alarm theo metric số lỗi của hàm | 02/12/2026 | 02/12/2026 | [Tự động tắt máy chủ và gửi tin nhắn Slack với Lambda](https://000022.awsfcaj.com/) |
| 4 | Điều phối bằng Step Functions: <br>&emsp; + Tạo state machine với các state Task, Choice và Wait <br>&emsp; + Truyền dữ liệu giữa các state, đọc input path và output path <br>&emsp; + Thêm Retry và Catch cho một task bị lỗi <br>&emsp; + Đọc execution history để lần theo một lần chạy | 03/12/2026 | 03/12/2026 | [Bắt đầu với AWS Step Functions](https://000047.awsfcaj.com/) |
| 5 | Rà soát và dọn tài nguyên: <br>&emsp; + So sánh một hàm đơn lẻ với một workflow được điều phối <br>&emsp; + Ghi lại các quyền thực sự cần trong execution role <br>&emsp; + Xoá schedule rule, hàm Lambda và state machine <br>&emsp; + Giữ lại log group để tra cứu và đặt thời gian lưu | 04/12/2026 | 04/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình dự kiến

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Lambda | Một hàm Python; memory 128 MB; timeout 30 giây; biến môi trường chứa webhook | ap-southeast-1 | Dự kiến nằm trong free tier với số lần gọi của bài lab |
| AWS IAM | Execution role với quyền describe và stop instance giới hạn theo tag, kèm quyền ghi log | Global | Không phát sinh chi phí |
| Amazon EventBridge | Một schedule rule chạy hằng ngày ngoài giờ làm việc | ap-southeast-1 | Schedule rule không tính phí |
| Amazon SQS | Một queue làm dead-letter target cho các lần gọi asynchronous bị lỗi | ap-southeast-1 | Dự kiến nằm trong free tier |
| AWS Step Functions | Một standard state machine với Task, Choice, Wait, Retry và Catch | ap-southeast-1 | Tính phí theo state transition; không đáng kể ở mức lab |
| Amazon CloudWatch | Log group đặt thời gian lưu 7 ngày; một alarm theo metric lỗi của hàm | ap-southeast-1 | Đặt thời gian lưu để tránh chi phí lưu log vô hạn |

### Kiến thức và kỹ năng mong đợi

#### Cơ chế thực thi và quyền của Lambda

Hiểu một hàm Lambda có hai phía quyền tách biệt: execution role quyết định hàm được làm gì, còn resource policy quyết định ai được gọi hàm. Giải thích được vì sao một hàm chạy nhưng lỗi ở lệnh gọi API là vấn đề của execution role, trong khi một hàm không chạy là vấn đề của quyền gọi hoặc của trigger.

Giới hạn execution role đúng các action được dùng và ràng buộc action stop theo tag, để hàm không tắt được instance ngoài phạm vi của nó. Chủ ý là viết policy hẹp ngay từ đầu thay vì gắn managed policy rộng rồi thu hẹp sau, vì bản rộng che mất những quyền thực sự cần.

Đọc metric duration và memory rồi điều chỉnh cấu hình. Trên Lambda, memory và CPU tăng cùng nhau, nên tăng memory có thể rút ngắn thời gian chạy đủ để chi phí gần như không đổi; kế hoạch là kiểm chứng điều đó trên metric của chính hàm.

#### Lịch chạy và thông báo ra ngoài

Tạo schedule rule trên EventBridge làm trigger. Biểu thức lịch được tính theo UTC nếu không đặt múi giờ, đây là nguyên nhân thường gặp khi một automation chạy vào giờ địa phương không mong muốn, nên thời điểm chạy kế tiếp sẽ được kiểm tra ngay sau khi tạo rule.

Giữ webhook Slack ngoài mã nguồn bằng biến môi trường, vì giá trị này khác nhau giữa các môi trường và cần đổi được mà không phải sửa mã. Ghi nhận giới hạn của cách làm: biến môi trường hiển thị với bất kỳ ai đọc được cấu hình hàm, nên một giá trị cần bí mật thì phải nằm trong secret store.

#### Xử lý lỗi khi gọi asynchronous

Hiểu rằng lời gọi asynchronous tự động retry, và nếu không có dead-letter target thì event hết lượt retry sẽ mất đi mà không có dấu vết. Cấu hình một queue làm dead-letter target, chủ động gây lỗi và xác nhận event tới được queue đó.

Tạo alarm theo metric số lỗi của hàm. Với automation chạy theo lịch, việc này quan trọng hơn so với hàm chạy theo request: không có người dùng nào ở đó để nhận ra lỗi, nên tín hiệu duy nhất là tín hiệu đã được cấu hình trước.

#### Điều phối bằng Step Functions

Xác định khi nào một state machine thực sự cần thiết: khi công việc gồm nhiều bước có phân nhánh, chờ hoặc retry riêng từng bước, mô tả bằng state machine giúp logic hiện rõ thay vì nằm lẫn trong mã của một hàm. Xây dựng workflow với các state Task, Choice, Wait và truyền dữ liệu giữa chúng.

Thêm Retry và Catch cho một task bị lỗi và phân biệt hai cơ chế: Retry chạy lại cùng state theo chính sách backoff, còn Catch chuyển sang state khác sau khi đã hết lượt retry. Đọc execution history và lần theo một lần chạy qua từng state, đây là khả năng mà một hàm lớn duy nhất không cung cấp.

### Rủi ro dự đoán và cách kiểm tra

| Rủi ro | Lý do dự đoán | Cách kiểm tra |
| --- | --- | --- |
| Hàm ghi log AccessDenied ở lệnh stop | Execution role viết hẹp, có thể chỉ cho describe mà chưa cho stop | Đọc log trong CloudWatch Logs và chỉ thêm đúng action còn thiếu, giới hạn theo tag |
| Lịch chạy vào giờ không mong muốn | Biểu thức lịch mặc định tính theo UTC | Đặt múi giờ cho rule và xác nhận thời điểm chạy kế tiếp trước khi để rule hoạt động |
| Không thấy log group của hàm | Execution role thiếu quyền ghi log | Kiểm tra policy của role trước khi kết luận hàm không chạy |
| Các lần gọi lỗi mất dấu | Lời gọi asynchronous loại bỏ event sau khi hết lượt retry | Cấu hình dead-letter queue trước, rồi chủ động gây lỗi để xác nhận event được giữ |
| State machine kết thúc thành công dù có task lỗi | Nhánh Catch trỏ về một state thành công | Trỏ nhánh Catch sang state thất bại để kết quả chạy phản ánh đúng thực tế |

### Kế hoạch dọn tài nguyên

- [ ] Xoá schedule rule trên EventBridge
- [ ] Xoá hàm Lambda và execution role của nó
- [ ] Xoá dead-letter queue
- [ ] Xoá state machine của Step Functions
- [ ] Đặt thời gian lưu 7 ngày cho các log group còn lại
- [ ] Xoá webhook Slack khỏi cấu hình workspace

### Tài liệu bổ sung

* [Lambda — Execution Role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html): tra cứu quyền mà hàm chạy dưới.
* [Lambda — Asynchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html): tra cứu retry và dead-letter target.
* [EventBridge — Schedule Expressions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html): tra cứu cú pháp cron và múi giờ.
* [Step Functions — Error Handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html): tra cứu Retry và Catch.
