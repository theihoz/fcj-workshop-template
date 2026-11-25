---
title: "Worklog Tuần 26"
date: 2027-03-15
weight: 26
chapter: false
pre: " <b> 1.26. </b> "
---

### Mục tiêu tuần 26

Khép lại chương trình sáu tháng với machine learning trên Amazon SageMaker và một màn hình theo dõi tổng hợp dùng Amazon CloudWatch kết hợp Grafana, sau đó rà soát lại toàn bộ giai đoạn và chốt chủ đề workshop cho báo cáo cuối.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Chuẩn bị dữ liệu và môi trường: <br>&emsp; + Tạo SageMaker domain và user profile cho Studio <br>&emsp; + Nạp tập dữ liệu vùng curated của tuần 25 từ S3 <br>&emsp; + Chia dữ liệu thành tập huấn luyện và tập kiểm định <br>&emsp; + Đọc cách tính phí notebook instance và dừng khi không dùng | 15/03/2027 | 15/03/2027 | [Bắt đầu với Amazon SageMaker](https://000200.awsfcaj.com/) |
| 2 | Huấn luyện và đánh giá mô hình: <br>&emsp; + Chạy training job với một thuật toán có sẵn <br>&emsp; + Đọc metrics huấn luyện và log của job <br>&emsp; + Đánh giá mô hình trên tập kiểm định <br>&emsp; + Điều chỉnh hyperparameter và so sánh các lần chạy | 16/03/2027 | 16/03/2027 | [Bắt đầu với Amazon SageMaker](https://000200.awsfcaj.com/) |
| 3 | Triển khai và kiểm tra inference: <br>&emsp; + Triển khai mô hình lên một real-time endpoint <br>&emsp; + Gọi endpoint và đọc kết quả trả về <br>&emsp; + So sánh real-time endpoint với batch transform về chi phí <br>&emsp; + Xoá endpoint và xác nhận chi phí đã dừng | 17/03/2027 | 17/03/2027 | [Bắt đầu với Amazon SageMaker](https://000200.awsfcaj.com/) |
| 4 | Dựng màn hình theo dõi tổng hợp: <br>&emsp; + Kết nối Grafana tới CloudWatch làm data source <br>&emsp; + Dựng dashboard bao phủ metrics của compute, cơ sở dữ liệu và ứng dụng <br>&emsp; + So sánh với dashboard gốc của CloudWatch dựng ở tuần 4 <br>&emsp; + Đọc khác biệt về cách định tuyến cảnh báo giữa hai bên | 18/03/2027 | 18/03/2027 | [Giám sát hệ thống với CloudWatch và Grafana](https://000029.awsfcaj.com/) |
| 5 | Rà soát sáu tháng: <br>&emsp; + Liệt kê các dịch vụ đã thực hành và các dịch vụ chỉ đọc tài liệu <br>&emsp; + Tổng hợp các nguồn phát sinh chi phí gặp phải trong cả giai đoạn <br>&emsp; + Chọn chủ đề workshop cho báo cáo cuối <br>&emsp; + Kiểm tra toàn bộ tài nguyên trong tài khoản đã được dọn | 19/03/2027 | 19/03/2027 | [Dịch vụ AI/ML trên AWS](https://cloudjourney.awsfcaj.com/7-aimlservice/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon SageMaker | Một domain và user profile cho Studio; notebook dừng khi không dùng | ap-southeast-1 | Notebook và instance huấn luyện tính phí theo giây khi đang chạy |
| SageMaker training | Hai training job với thuật toán có sẵn trên loại instance nhỏ | ap-southeast-1 | Chỉ tính phí theo thời lượng job; không phát sinh phí khi rảnh |
| SageMaker endpoint | Một real-time endpoint, đã xoá trong cùng ngày | ap-southeast-1 | Tính phí liên tục khi còn tồn tại; là rủi ro chi phí lớn nhất của tuần |
| Amazon Managed Grafana | Một workspace với CloudWatch làm data source | ap-southeast-1 | Tính phí theo người dùng hoạt động mỗi tháng; đã xoá cuối tuần |
| Amazon S3 | Dữ liệu huấn luyện, model artefact và output nằm dưới một prefix | ap-southeast-1 | Có phí lưu trữ; đã làm trống cuối tuần |

### Kiến thức và kỹ năng đạt được

#### Quy trình làm việc trên SageMaker

Đã nắm được các giai đoạn và mỗi giai đoạn mang theo phần compute riêng: chuẩn bị dữ liệu trong notebook, huấn luyện trên các instance tách biệt, và inference trên một endpoint hoặc qua một batch job. Giải thích được vì sao sự tách biệt này quan trọng về chi phí, vì mỗi giai đoạn được tính phí độc lập và chỉ có endpoint là chạy liên tục.

Đã nắm được notebook instance là nguồn phát sinh chi phí ngoài dự kiến phổ biến nhất, vì rất dễ để nó chạy tiếp sau khi đã làm xong việc. Việc dừng notebook khi không dùng đã trở thành một phần của thói quen hằng ngày.

#### Huấn luyện và đánh giá

Đã chạy training job với một thuật toán có sẵn, đọc metrics và log, nắm được job ghi model artefact lên S3 và chính các artefact đó, không phải notebook, là thứ mà một lần triển khai sử dụng.

Đã đánh giá trên một tập kiểm định được tách riêng và giải thích được vì sao việc chia tập quan trọng: một mô hình được đo trên chính dữ liệu nó học sẽ báo ra độ chính xác mà nó không tái lập được trên dữ liệu mới. Đã điều chỉnh hyperparameter và so sánh các lần chạy, rút ra việc so sánh đòi hỏi các lần chạy phải được ghi lại thay vì ghi nhớ.

#### Các lựa chọn inference và hình dạng chi phí

Đã triển khai một real-time endpoint, gọi thử, rồi so sánh với batch transform. Nêu được khác biệt một cách cụ thể: real-time endpoint tính phí khi còn tồn tại và cần thiết khi phản hồi phải tức thời, còn batch transform chỉ chạy trong thời lượng của một job và phù hợp với các dự đoán có thể tính trước.

Đã xoá endpoint trong cùng ngày và xác nhận chi phí đã dừng, đây là thực hành mà biểu đồ chi phí của tuần này cần nhất.

#### So sánh Grafana với dashboard của CloudWatch

Đã kết nối Grafana tới CloudWatch và dựng dashboard trải trên metrics của compute, cơ sở dữ liệu và ứng dụng. Giải thích được điều nó cộng thêm so với dashboard gốc dựng ở tuần 4: nhiều data source trong cùng một màn hình và khả năng trình bày phong phú hơn, đổi lại phải vận hành và trả phí cho một workspace riêng.

Đã đọc khác biệt về cảnh báo và kết luận CloudWatch alarm vẫn là nơi đúng cho các hành động gắn với dịch vụ AWS, vì nó tích hợp trực tiếp với Auto Scaling và rollback khi triển khai như đã thấy ở tuần 8 và tuần 21, còn Grafana phục vụ màn hình tổng hợp cho con người đọc.

#### Rà soát sáu tháng

Đã ghi lại mạch của cả chương trình: phần nền và một kiến trúc sẵn sàng cao ở tháng 1 và 2, di chuyển và tự động hoá vận hành ở tháng 3, bảo mật và danh tính ở tháng 4, reliability và performance cùng container ở tháng 5, và hiện đại hoá, dữ liệu, machine learning ở tháng 6. Cùng một ứng dụng được dựng ba lần, trên instance ở tuần 8, trên container ở tuần 20 và serverless ở tuần 24, chính điều này làm các đánh đổi trở nên so sánh được thay vì chỉ là lý thuyết.

Đã tổng hợp các nguồn chi phí lặp lại gặp phải: NAT gateway, load balancer, Resolver endpoint, replication instance, control plane của EKS và inference endpoint đều tính phí theo sự tồn tại chứ không theo mức sử dụng, và chúng chiếm gần như toàn bộ các khoản phí ngoài dự kiến trong sáu tháng. Checklist dọn tài nguyên hình thành từ tuần 6 và tuần 8 chính là kết quả thực tế của việc này.

Đã liệt kê phần đã thực hành so với phần chỉ đọc: bốn loạt bài của chương Modernize ngoài Serverless, OpenShift, cùng các chủ đề nâng cao về DynamoDB và Glue là phần đã đọc nhưng chưa dựng, và được ghi lại thành các mục còn mở thay vì tính là kinh nghiệm đã có.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Training job không khởi chạy được | Execution role thiếu quyền đọc prefix chứa dữ liệu huấn luyện | Sửa policy của role rồi khởi chạy lại job |
| Độ chính xác trên tập kiểm định thấp hơn nhiều so với tập huấn luyện | Mô hình đã khớp quá mức với tập huấn luyện | Điều chỉnh hyperparameter và huấn luyện lại trên cùng cách chia tập để so sánh |
| Chi phí vẫn phát sinh sau khi đã đóng notebook | Đóng trình duyệt không làm dừng notebook instance | Dừng instance một cách tường minh và thêm vào checklist hằng ngày |
| Dashboard Grafana không hiển thị dữ liệu | Workspace chưa có quyền đọc metrics của CloudWatch | Gắn quyền data source vào role của workspace |
| Một endpoint còn sót lại sau khi bài lab kết thúc | Xoá model không xoá endpoint | Xoá endpoint và endpoint configuration một cách riêng biệt |

### Dọn tài nguyên

- [x] Đã xoá SageMaker endpoint và endpoint configuration
- [x] Đã dừng và xoá notebook instance cùng Studio domain
- [x] Đã xoá Grafana workspace và data source của nó
- [x] Đã làm trống các prefix chứa dữ liệu huấn luyện, artefact và output
- [x] Đã xem lại Cost Explorer cho cả sáu tháng và xác nhận không còn khoản phí nào đang phát sinh
- [x] Đã chạy toàn bộ checklist dọn tài nguyên trên mọi Region đã dùng trong chương trình

### Tài liệu bổ sung

* [SageMaker — Training Job](https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-training.html): tra cứu đầu vào của job và model artefact.
* [SageMaker — Các lựa chọn inference](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html): tra cứu real-time, batch và asynchronous inference.
* [Amazon Managed Grafana — Data source CloudWatch](https://docs.aws.amazon.com/grafana/latest/userguide/using-amazon-cloudwatch-in-AMG.html): tra cứu cách kết nối metrics.
* [AWS Pricing — Tài nguyên tính phí khi nhàn rỗi](https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/welcome.html): tra cứu các khoản phí theo sự tồn tại.
