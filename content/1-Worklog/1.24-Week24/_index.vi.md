---
title: "Worklog Tuần 24"
date: 2027-03-01
weight: 24
chapter: false
pre: " <b> 1.24. </b> "
---

### Mục tiêu tuần 24

Thực hiện loạt bài Serverless của chương Hiện đại hoá ứng dụng: backend bằng Lambda trên S3 và DynamoDB, frontend gọi qua API Gateway, triển khai bằng AWS SAM, xác thực bằng Amazon Cognito, và xử lý đơn hàng bất đồng bộ bằng SQS và SNS. Tuần này dựng lại ứng dụng mà không còn máy chủ nào phải quản lý.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Dựng tầng dữ liệu và tầng hàm: <br>&emsp; + Tạo bảng DynamoDB và chọn partition key cùng sort key <br>&emsp; + Viết các hàm Lambda đọc và ghi bảng <br>&emsp; + Kích hoạt một hàm từ sự kiện upload lên S3 <br>&emsp; + Đọc capacity mode của bảng và hệ quả chi phí | 01/03/2027 | 01/03/2027 | [Serverless: Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/) |
| 2 | Phơi API và frontend: <br>&emsp; + Tạo các route API Gateway map tới các hàm <br>&emsp; + Bật CORS và kiểm tra từ một trang trên trình duyệt <br>&emsp; + Host frontend trên S3 như đã làm ở tuần 5 <br>&emsp; + Đọc phần chuyển đổi request, response và các stage | 02/03/2027 | 02/03/2027 | [Serverless: Frontend gọi API Gateway](https://000079.awsfcaj.com/) |
| 3 | Triển khai bằng SAM: <br>&emsp; + Viết template SAM khai báo các hàm, bảng và API <br>&emsp; + Build và deploy bằng SAM CLI, đọc change set được sinh ra <br>&emsp; + Kiểm thử một hàm ở máy cục bộ trước khi triển khai <br>&emsp; + So sánh template này với template CloudFormation của tuần 13 | 03/03/2027 | 03/03/2027 | [Serverless: Triển khai với SAM](https://000080.awsfcaj.com/) |
| 4 | Thêm xác thực và nhắn tin: <br>&emsp; + Tạo Cognito user pool và một app client <br>&emsp; + Bảo vệ API bằng Cognito authorizer và kiểm tra bằng token <br>&emsp; + Phát sự kiện đơn hàng lên SNS và tiêu thụ từ một SQS queue <br>&emsp; + Thêm dead-letter queue và thử một consumer bị lỗi | 04/03/2027 | 04/03/2027 | [Serverless: Xử lý đơn hàng với SQS và SNS](https://000083.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh thiết kế serverless với bản của tuần 8 và tuần 20 <br>&emsp; + Ghi lại nơi serverless phù hợp và nơi không phù hợp <br>&emsp; + Xoá stack SAM và xác nhận mọi tài nguyên đã bị thu hồi <br>&emsp; + Kiểm tra còn sót bảng, queue hay user pool nào không | 05/03/2027 | 05/03/2027 | [Hiện đại hoá ứng dụng](https://cloudjourney.awsfcaj.com/4-modernize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon DynamoDB | Một bảng với khoá tổ hợp, capacity mode on-demand | ap-southeast-1 | Tính phí theo request; không phát sinh phí khi không dùng |
| AWS Lambda | Năm hàm khai báo trong template SAM, mỗi hàm một role giới hạn riêng | ap-southeast-1 | Nằm trong free tier ở mức lab |
| Amazon API Gateway | HTTP API với route cho từng hàm, bật CORS, có Cognito authorizer | ap-southeast-1 | Tính phí theo mỗi triệu request |
| Amazon Cognito | Một user pool kèm app client và trang đăng nhập có sẵn | ap-southeast-1 | Miễn phí dưới ngưỡng người dùng hoạt động hằng tháng |
| Amazon SNS và SQS | Một topic có queue subscription và một dead-letter queue | ap-southeast-1 | Nằm trong free tier |
| AWS SAM | Một template được triển khai thành CloudFormation stack | ap-southeast-1 | Bản thân công cụ không phát sinh phí |

### Kiến thức và kỹ năng đạt được

#### Thiết kế khoá của DynamoDB

Đã nắm được partition key quyết định cách dữ liệu được phân bố còn sort key quyết định thứ tự trong một partition, nên thiết kế khoá quyết định truy vấn nào hiệu quả và truy vấn nào không thực hiện được nếu không có secondary index. Giải thích được vì sao đây là quyết định phải đưa ra trước khi ghi dữ liệu chứ không phải sau, khác với phần quan hệ ở tuần 4 nơi index có thể thêm về sau.

Đã chọn capacity mode on-demand và nắm được so sánh với provisioned: on-demand đắt hơn trên mỗi request nhưng không tốn gì khi rảnh, phù hợp với workload khó dự đoán hoặc không liên tục như bài này.

#### Hàm chạy theo sự kiện

Đã kích hoạt một hàm từ sự kiện upload lên S3 và nắm được event chỉ mang tham chiếu tới object chứ không mang nội dung, nên hàm phải tự đọc object. Giải thích được hệ quả về kích thước: event luôn nhỏ bất kể tệp lớn bao nhiêu, còn memory và timeout của hàm phải phù hợp với object mà nó sẽ đọc.

Đã giới hạn role của từng hàm đúng một bảng hoặc một bucket mà hàm đó dùng thay vì dùng chung một role, áp dụng bài học của tuần 11. Nêu được vì sao việc này dễ hơn trong thiết kế serverless: các hàm đủ nhỏ để thấy ngay mỗi hàm cần những quyền nào.

#### API Gateway và frontend

Đã tạo các route map tới hàm và nắm được API là ranh giới tích hợp, nên sửa phần bên trong một hàm không làm thay đổi hợp đồng, còn sửa route hay payload thì có.

Đã bật CORS và nắm được hành vi của trình duyệt phía sau nó: request preflight phải được trả lời trước khi request thật được gửi, nên thiếu cấu hình CORS sẽ biểu hiện thành một lỗi mà không request nào tới được hàm. Đã đọc về stage và hiểu đó là các phiên bản đã triển khai của API, chính điều này cho phép một stage kiểm thử tồn tại song song với stage phục vụ thật.

#### So sánh SAM với CloudFormation

Đã viết template SAM và nắm được nó là một transform trên CloudFormation: các resource type ngắn gọn sẽ được mở rộng thành resource CloudFormation đầy đủ, nên cơ chế triển khai, change set và hành vi rollback đều giống tuần 13. Giải thích được lợi ích một cách chính xác, là giảm phần khai báo rườm rà cho các tài nguyên serverless chứ không phải một mô hình triển khai khác.

Đã kiểm thử một hàm ở máy cục bộ trước khi triển khai và nắm được giới hạn của phép thử đó: gọi hàm cục bộ chỉ chạy được phần mã, không kiểm tra được phân quyền, tích hợp API hay hình dạng event, nên nó rút ngắn vòng lặp chứ không thay thế một lần kiểm thử sau triển khai.

#### Xác thực và xử lý bất đồng bộ

Đã bảo vệ API bằng Cognito authorizer và nắm được sự phân chia: Cognito xác thực người dùng và phát token, API Gateway kiểm tra token, còn hàm nhận được các claim đã được xác minh mà không phải tự cài đặt phần nào.

Đã phát sự kiện đơn hàng lên SNS và tiêu thụ từ một queue, nắm được khác biệt mà hai dịch vụ cung cấp: topic phát một thông điệp ra mọi subscriber, còn queue giữ thông điệp tới khi có consumer xử lý, đây chính là điều tách một consumer chậm ra khỏi đường đi của request. Đã thêm dead-letter queue và xác nhận các thông điệp thất bại được giữ lại thay vì mất đi, áp dụng mô hình của tuần 11.

#### Serverless phù hợp ở đâu

Đã ghi lại phần so sánh giữa ba lần dựng cùng một ứng dụng: bản tuần 8 phải quản lý máy chủ và trả tiền cho năng lực nhàn rỗi, bản tuần 20 quản lý container với triển khai nhanh hơn nhưng vẫn trả tiền khi đang chạy, còn bản này không tốn gì khi rảnh nhưng lại ràng buộc về runtime, thời lượng request và các mô hình truy cập dữ liệu. Nêu được kết luận dưới dạng một sự đánh đổi giữa quyền kiểm soát vận hành và việc không phải vận hành.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Request từ trình duyệt thất bại mà log của hàm không ghi gì | Chưa cấu hình CORS nên request preflight bị từ chối | Bật CORS trên API và trên route |
| Một truy vấn buộc phải quét toàn bộ bảng | Mô hình truy cập không khớp với thiết kế khoá | Thêm global secondary index cho mô hình truy cập đó |
| Hàm kích hoạt từ S3 bị timeout với các tệp lớn hơn | Timeout chỉ phù hợp với object nhỏ | Tăng timeout và memory cho hàm đó |
| Request tới API bị trả về unauthorized dù token trông hợp lệ | Token dùng là access token trong khi authorizer cần identity token | Dùng đúng loại token trong kết quả trả về của Cognito |
| Các thông điệp thất bại biến mất khỏi queue | Chưa cấu hình dead-letter queue cho subscription | Thêm dead-letter queue và đặt maximum receive count |

### Dọn tài nguyên

- [x] Đã xoá stack SAM, qua đó thu hồi các hàm, API và bảng
- [x] Đã xoá Cognito user pool và app client của nó
- [x] Đã xoá SNS topic, queue và dead-letter queue
- [x] Đã làm trống và xoá bucket frontend cùng bucket nhận upload
- [x] Đã đặt thời hạn lưu cho các log group của hàm
- [x] Đã xác nhận không còn bảng DynamoDB hay queue nào

### Tài liệu bổ sung

* [DynamoDB — Thiết kế khoá](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices-partition-keys.html): tra cứu cách chọn partition key và sort key.
* [API Gateway — Bật CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html): tra cứu cách xử lý preflight.
* [AWS SAM — Cấu trúc template](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html): tra cứu transform trên CloudFormation.
* [API Gateway — Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html): tra cứu cách kiểm tra token và đọc claim.
