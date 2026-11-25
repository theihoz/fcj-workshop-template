---
title: "Worklog Tuần 21"
date: 2027-02-08
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

### Mục tiêu tuần 21

Tìm hiểu continuous delivery với AWS CodePipeline, CodeBuild và CodeDeploy: build image container từ mã nguồn mỗi khi commit, triển khai tự động, và kiểm soát việc phát hành bằng bước phê duyệt cùng cơ chế rollback. Tuần này tự động hoá các bước build và deploy mà tuần 20 còn làm thủ công.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Dựng stage source và build: <br>&emsp; + Kết nối repository làm source của pipeline <br>&emsp; + Viết tệp buildspec với các phase install, build và post-build <br>&emsp; + Build image trong CodeBuild và push lên ECR <br>&emsp; + Đọc log build và các quyền mà service role cần | 08/02/2027 | 08/02/2027 | [Triển khai ứng dụng với AWS CodePipeline](https://000017.awsfcaj.com/) |
| 2 | Thêm stage deploy: <br>&emsp; + Tạo artefact image definitions từ bước build <br>&emsp; + Triển khai lên ECS service ngay từ pipeline <br>&emsp; + Commit một thay đổi và quan sát pipeline chạy trọn vòng <br>&emsp; + Đọc cách artefact chuyển giữa các stage qua bucket | 09/02/2027 | 09/02/2027 | [Triển khai ứng dụng với AWS CodePipeline](https://000017.awsfcaj.com/) |
| 3 | Thêm kiểm soát cho việc phát hành: <br>&emsp; + Thêm action phê duyệt thủ công trước khi triển khai <br>&emsp; + Thêm action kiểm thử chạy các phép kiểm tra trên image vừa build <br>&emsp; + Chủ động làm một phép kiểm thử thất bại và xác nhận pipeline dừng lại <br>&emsp; + Đọc execution history của pipeline | 10/02/2027 | 10/02/2027 | [Tự động hoá triển khai ứng dụng với CodePipeline](https://000023.awsfcaj.com/) |
| 4 | Tìm hiểu các chiến lược triển khai: <br>&emsp; + Đọc hình dạng của rolling, blue-green và canary <br>&emsp; + Cấu hình triển khai blue-green bằng CodeDeploy trên ECS <br>&emsp; + Chuyển lưu lượng sang phiên bản mới và quan sát thay đổi trên listener <br>&emsp; + Kích hoạt rollback tự động dựa trên một alarm | 11/02/2027 | 11/02/2027 | [Tự động hoá triển khai ứng dụng với CodePipeline](https://000023.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh ba chiến lược triển khai về rủi ro và chi phí <br>&emsp; + Ghi lại pipeline dưới dạng mã, đặt cạnh các template của tuần 13 <br>&emsp; + Xoá pipeline, build project và artefact bucket <br>&emsp; + Xác nhận không còn target group dư thừa nào | 12/02/2027 | 12/02/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS CodePipeline | Một pipeline gồm stage source, build, test, approval và deploy | ap-southeast-1 | Tính phí theo mỗi pipeline hoạt động mỗi tháng |
| AWS CodeBuild | Một project với buildspec build và push image container | ap-southeast-1 | Tính phí theo phút build theo loại compute |
| AWS CodeDeploy | Deployment group blue-green trên ECS service, có chuyển lưu lượng và alarm rollback | ap-southeast-1 | Triển khai trên ECS không phát sinh phí |
| Amazon S3 | Artefact bucket cho pipeline, đã bật versioning | ap-southeast-1 | Có phí lưu trữ; đã làm trống cuối tuần |
| Application Load Balancer | Hai target group và một test listener cho lần chuyển blue-green | ap-southeast-1 | Tính phí theo giờ; đã xoá cuối tuần |
| Amazon CloudWatch | Alarm trên số lỗi của target group, dùng làm điều kiện rollback | ap-southeast-1 | Theo giá alarm thông thường |

### Kiến thức và kỹ năng đạt được

#### Stage và artefact của pipeline

Đã nắm được pipeline là một chuỗi stage, mỗi stage chứa các action, và artefact đầu ra chuyển giữa các stage thông qua một bucket S3 chứ không truyền trực tiếp. Giải thích được vì sao điều này quan trọng trong thực tế: một stage thất bại vì thiếu tệp thường là vấn đề khai báo artefact chứ không phải vấn đề của bước build.

Đã viết buildspec với các phase tách biệt và nắm được môi trường build là tạm thời, nên mọi thứ cần dùng đều phải được cài hoặc cache một cách tường minh. Đã đọc yêu cầu về service role và nắm được CodeBuild cần quyền riêng để push lên ECR, tách khỏi quyền của pipeline, đây là mô hình lặp lại ở nhiều dịch vụ trong nhóm này.

#### Tự động hoá phần vốn làm thủ công

Đã thay các bước build, gắn tag, push và cập nhật service làm thủ công ở tuần 20 bằng một pipeline chạy khi có commit. Nêu được thay đổi vượt ra ngoài sự tiện lợi: phiên bản đang chạy giờ truy được về một commit cụ thể, và các bước không thể bị làm sai thứ tự hay bị bỏ qua, hai điều vốn đều có thể xảy ra khi làm tay.

Đã nắm được artefact image definitions là thứ nối đầu ra của build với action deploy, nhờ đó stage deploy biết chạy đúng image tag nào thay vì phỏng đoán là bản mới nhất.

#### Phê duyệt và thất bại sớm

Đã thêm bước phê duyệt thủ công trước khi triển khai và một action kiểm thử sau build, rồi chủ động làm phép kiểm thử thất bại và xác nhận pipeline dừng trước khi triển khai. Giải thích được nguyên tắc về thứ tự: các phép kiểm tra nên đặt sớm nhất mà thông tin cho phép, vì một lỗi bắt được trước khi triển khai chỉ tốn một lần chạy pipeline, còn bắt được sau đó thì tốn một lần rollback.

Đã đọc execution history và nắm được mỗi lần chạy đều ghi lại commit nào và artefact nào được mang theo, đây là điều làm cho câu hỏi hệ thống đang chạy phiên bản nào trở nên trả lời được.

#### Chiến lược triển khai và rollback

Đã so sánh ba hình dạng: rolling thay dần instance hoặc task mà không cần môi trường thứ hai, blue-green chạy phiên bản mới song song với phiên bản cũ rồi chuyển lưu lượng, còn canary chuyển một phần nhỏ trước rồi mới chuyển phần còn lại. Nêu được đánh đổi trực tiếp: blue-green và canary tốn gấp đôi năng lực trong lúc chuyển nhưng cho phép rollback tức thời, còn rolling rẻ hơn nhưng rollback phải bằng cách triển khai lại.

Đã cấu hình blue-green trên ECS, quan sát listener chuyển lưu lượng giữa hai target group, và kích hoạt rollback tự động từ một alarm. Nắm được chính alarm là thứ làm rollback trở nên tự động, nên một lần triển khai không có tín hiệu sức khoẻ thì không thể tự rollback bất kể chọn chiến lược nào.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Stage build thất bại khi push lên ECR | Service role của CodeBuild không có quyền push lên ECR | Thêm quyền push vào role của build project |
| Stage deploy thất bại vì thiếu artefact | Buildspec chưa khai báo tệp image definitions là artefact đầu ra | Thêm mục artefacts vào buildspec |
| Pipeline không tự chạy khi có commit | Source action được cấu hình chỉ phát hành thủ công | Bật change detection cho source action |
| Lần triển khai blue-green không bao giờ hoàn tất | Task set thay thế không bao giờ chuyển sang healthy trên test listener | Sửa lại cổng của test listener và health check path |
| Rollback tự động không kích hoạt dù lần triển khai bị lỗi | Chưa gắn alarm nào vào deployment group | Gắn alarm về số lỗi của target group vào deployment group |

### Dọn tài nguyên

- [x] Đã xoá pipeline và CodeBuild project
- [x] Đã xoá CodeDeploy application và deployment group
- [x] Đã xoá target group thứ hai và test listener
- [x] Đã làm trống và xoá artefact bucket, gồm cả các version cũ
- [x] Đã xoá alarm dùng cho rollback
- [x] Đã xác nhận ECS service và load balancer của tuần 20 đã được xoá từ trước

### Tài liệu bổ sung

* [CodePipeline — Stage và action](https://docs.aws.amazon.com/codepipeline/latest/userguide/concepts.html): tra cứu luồng artefact giữa các stage.
* [CodeBuild — Tham chiếu buildspec](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html): tra cứu các phase và phần artefacts.
* [CodeDeploy — Blue-Green trên ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html): tra cứu cách chuyển lưu lượng và task set.
* [CodeDeploy — Rollback tự động](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html): tra cứu rollback dựa trên alarm.
