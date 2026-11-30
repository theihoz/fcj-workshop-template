---
title: "Worklog Tuần 13"
date: 2026-12-14
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

{{% notice info %}}
Tuần 13 chưa bắt đầu. Trang này ghi lại kế hoạch của tuần cuối kỳ thực tập: mục tiêu, các buổi dự kiến, sản phẩm cần hoàn thiện và các nội dung cần rà soát. Nội dung sẽ được viết lại thành ghi chép công việc sau khi tuần kết thúc.
{{% /notice %}}

### Mục tiêu tuần 13

Kết thúc kỳ thực tập 13 tuần bằng việc biến công việc của mười hai tuần trước thành sản phẩm hoàn chỉnh: kiến trúc của tuần 8 được tạo lại từ một template CloudFormation duy nhất, workshop về truy cập riêng tư tới Amazon S3 được hoàn thiện từ đầu đến cuối, một bản rà soát chi phí toàn kỳ, một bản rà soát bảo mật cho những gì còn lại, và buổi bàn giao.

* Tạo lại kiến trúc sẵn sàng cao từ một template và xoá toàn bộ trong một thao tác.
* Hoàn thiện và kiểm chứng workshop: truy cập S3 từ VPC, từ on-premises và endpoint policy.
* Rà soát chi phí của toàn kỳ và chỉ ra chi phí thực sự nằm ở đâu.
* Rà soát trạng thái bảo mật của tài khoản và đóng lại những gì không nên để mở.
* Hoàn thiện tài liệu, bản tự đánh giá và buổi bàn giao.

### Kế hoạch học tập và thực hành

| Buổi | Công việc | Ngày bắt đầu dự kiến | Ngày hoàn thành dự kiến | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tạo lại kiến trúc tuần 8 bằng template: <br>&emsp; + Khai báo VPC, subnet, load balancer, Auto Scaling Group và database <br>&emsp; + Chỉ dùng DependsOn ở nơi thứ tự không suy ra được từ tham chiếu <br>&emsp; + Tạo toàn bộ stack từ một template và kiểm tra ứng dụng <br>&emsp; + Xoá cả stack trong một thao tác và xác nhận không còn gì sót lại | 14/12/2026 | 14/12/2026 | [Infrastructure as Code với AWS CloudFormation](https://000037.awsfcaj.com/) |
| 2 | Hoàn thiện phần triển khai của workshop: <br>&emsp; + Triển khai hai VPC, Transit Gateway và instance VPN theo phần chuẩn bị <br>&emsp; + Tạo gateway endpoint và kiểm tra truy cập S3 từ VPC trên cloud <br>&emsp; + Tạo interface endpoint và kiểm tra truy cập từ phía mô phỏng on-premises <br>&emsp; + Kiểm chứng phân giải DNS trên cả hai đường | 15/12/2026 | 15/12/2026 | [Workshop — Truy cập S3 từ VPC](../../5-workshop/5.3-s3-vpc/) |
| 3 | Hoàn thiện nội dung workshop: <br>&emsp; + Viết và kiểm chứng phần endpoint policy <br>&emsp; + Chạy lại toàn bộ các bước trên một tài khoản sạch để soát hướng dẫn <br>&emsp; + Chụp ảnh minh hoạ và vẽ sơ đồ kiến trúc <br>&emsp; + Kiểm tra phần dọn tài nguyên có xoá hết tài nguyên tính phí | 16/12/2026 | 16/12/2026 | [Workshop — VPC Endpoint Policies](../../5-workshop/5.5-policy/) |
| 4 | Rà soát chi phí và bảo mật: <br>&emsp; + Đọc Cost Explorer cho toàn kỳ, nhóm theo dịch vụ và theo tag <br>&emsp; + Liệt kê năm tài nguyên chiếm phần lớn chi phí và lý do <br>&emsp; + Rà soát IAM user, access key, role và xoá những gì không dùng <br>&emsp; + Kiểm tra bucket công khai, security group mở và volume chưa mã hoá | 17/12/2026 | 17/12/2026 | [Trực quan hoá chi phí sử dụng trên AWS](https://000034.awsfcaj.com/) |
| 5 | Hoàn thiện tài liệu và bàn giao: <br>&emsp; + Hoàn thiện các trang worklog, proposal, blog và tự đánh giá <br>&emsp; + Viết rõ dịch vụ đã thực hành so với dịch vụ chỉ mới đọc <br>&emsp; + Trình bày workshop và kiến trúc với cả nhóm <br>&emsp; + Xác nhận mọi tài nguyên trong tài khoản đã được dọn | 18/12/2026 | 18/12/2026 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình dự kiến

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS CloudFormation | Một template cho toàn bộ kiến trúc tuần 8; parameter cho instance type và capacity; Outputs cho tên load balancer | ap-southeast-1 | Stack không tính phí; tài nguyên do stack tạo bị tính phí khi còn tồn tại |
| Amazon VPC | Hai VPC theo phần chuẩn bị của workshop; một Transit Gateway; một Site-to-Site VPN tới instance strongSwan | ap-southeast-1 | Transit Gateway, VPN connection và interface endpoint đều tính theo giờ; chi phí lớn nhất của tuần |
| VPC Endpoints | Một gateway endpoint cho S3 trong VPC cloud; một interface endpoint cho đường on-premises | ap-southeast-1 | Gateway endpoint miễn phí; interface endpoint tính theo giờ và theo GB |
| Amazon S3 | Một bucket thử nghiệm truy cập qua cả hai đường endpoint; endpoint policy giới hạn truy cập vào bucket đó | ap-southeast-1 | Dung lượng và số request nằm trong free tier |
| Cost Explorer | Toàn bộ thời gian thực tập, nhóm theo dịch vụ rồi theo cost allocation tag của tuần 7 | Global | Xem trên Console không tính phí |

### Sản phẩm và kết quả mong đợi

#### Kiến trúc dưới dạng một template

Tạo lại kiến trúc tuần 8 bằng template chính là phép thử xem kiến trúc đó có thực sự được hiểu: mọi liên kết subnet, tham chiếu security group, đường health check và DB subnet group từng được bấm trên Console giờ phải viết ra tường minh. Những gì ở tuần 8 được cấu hình mà không để ý sẽ lộ ra ở đây dưới dạng một stack không tạo được.

Kết quả cần ghi lại là một template tạo được ứng dụng chạy đúng và xoá sạch được, kèm ghi chú ngắn về những giá trị nào trở thành parameter và vì sao. Kết luận mong đợi: parameter giữ những gì khác nhau theo từng lần triển khai — instance type, capacity, AMI theo Region — còn phần cấu trúc nằm trong thân template.

#### Workshop được kiểm chứng từ tài khoản sạch

Workshop trình bày cách truy cập Amazon S3 riêng tư: gateway endpoint cho tài nguyên tính toán bên trong VPC, và interface endpoint cho lưu lượng đi từ mạng on-premises mô phỏng qua VPN. Kế hoạch là chạy lại toàn bộ các bước trên một tài khoản sạch, vì hướng dẫn chỉ chạy được trên tài khoản đã cấu hình dở là lỗi thường gặp nhất của một tài liệu viết sẵn.

Cần nêu được điểm khác biệt mà workshop tồn tại để chỉ ra: gateway endpoint là một bản ghi trong route table và không tốn phí, còn interface endpoint là một network interface có tên DNS, tính phí theo giờ, và là loại duy nhất trong hai loại có thể truy cập từ ngoài VPC. Phần endpoint policy sau đó cho thấy chính endpoint cũng có thể giới hạn những bucket nào đi qua được, độc lập với bucket policy.

#### Rà soát chi phí toàn kỳ

Đọc Cost Explorer cho toàn kỳ thực tập, nhóm trước theo dịch vụ rồi theo các cost allocation tag đã bật ở tuần 7. Theo ghi chép từng tuần, dự kiến các tài nguyên tính theo giờ sẽ chiếm phần lớn: NAT gateway và database multi-AZ ở tuần 8, Route 53 Resolver endpoint ở tuần 5, replication instance của DMS ở tuần 10, cùng Transit Gateway và interface endpoint của tuần này.

Sản phẩm là danh sách ngắn gồm năm nguồn chi phí lớn nhất kèm lý do từng khoản bị tính, và phát biểu lại quy tắc mà cả kỳ rút ra: tài nguyên tính theo giờ phải xoá ngay trong ngày kết thúc bài lab, vì chúng bị tính phí dù có ai dùng hay không.

#### Rà soát bảo mật phần còn lại

Rà soát ở mức tài khoản thay vì từng bài lab: IAM user và access key của họ, role không còn gắn với gì, bucket có public access, security group mở tới 0.0.0.0/0, volume và snapshot chưa mã hoá, và tài khoản root đã bật MFA hay chưa. Đầu ra là danh sách những gì đã đóng lại và những gì chủ ý giữ, kèm lý do.

#### Tài liệu, tự đánh giá và bàn giao

Hoàn thiện worklog, workshop và trang tự đánh giá, sau đó trình bày kiến trúc và workshop với cả nhóm. Bản tự đánh giá tách rõ ba phần một cách trung thực: những dịch vụ đã cấu hình và kiểm thử, những dịch vụ chỉ mới đọc mà chưa thực hành, và các chủ đề cần học tiếp — container, CI/CD và mô hình ứng dụng serverless là những khoảng trống hiển nhiên của một lịch 13 tuần.

### Rủi ro dự đoán và cách kiểm tra

| Rủi ro | Lý do dự đoán | Cách kiểm tra |
| --- | --- | --- |
| Stack tạo lại bị lỗi giữa quá trình | Một phụ thuộc hoặc thuộc tính mà Console trước đây tự điền | Đọc event bị lỗi, sửa đúng tài nguyên đó rồi tạo lại thay vì sửa trực tiếp stack đang chạy |
| Tunnel VPN trong workshop không lên | Cấu hình instance strongSwan hoặc attachment của Transit Gateway | Kiểm tra trạng thái tunnel trước khi thử truy cập S3, vì mọi bước sau đều phụ thuộc vào nó |
| Truy cập S3 từ on-premises vẫn phân giải về endpoint công khai | Private DNS trên interface endpoint, hoặc đường resolver từ phía on-premises | Phân giải tên bucket từ cả hai phía và so sánh địa chỉ trả về |
| Chi phí tuần này tăng nhanh hơn mọi tuần trước | Transit Gateway, VPN và interface endpoint đều tính theo giờ | Xoá chúng ngay trong ngày đã kiểm chứng xong các bước, không để tới cuối tuần |
| Chi phí nhóm theo tag có phần untagged lớn | Cost allocation tag chỉ áp dụng từ ngày bật ở tuần 7 | Báo cáo phần untagged như một khoảng trống đã biết thay vì cố dựng lại |

### Kế hoạch dọn tài nguyên

- [ ] Xoá toàn bộ stack CloudFormation và xác nhận không còn tài nguyên bị bỏ lại
- [ ] Xoá interface endpoint, gateway endpoint và bucket thử nghiệm
- [ ] Xoá VPN connection, các attachment và Transit Gateway
- [ ] Xoá hai VPC của workshop và instance strongSwan
- [ ] Xoá các IAM user, access key và role không dùng phát hiện trong rà soát bảo mật
- [ ] Giữ cost budget hoạt động và xác nhận dự báo của tháng cuối gần bằng không
- [ ] Xác nhận trên Cost Explorer không còn tài nguyên tính theo giờ nào đang chạy

### Tài liệu bổ sung

* [CloudFormation — Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): tra cứu parameter, resource và output.
* [VPC — Gateway Endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html): tra cứu đường đi dựa trên route table.
* [AWS PrivateLink — Interface Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html): tra cứu private DNS và cách tính phí.
* [VPC Endpoint Policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html): tra cứu cách giới hạn truy cập qua một endpoint.
* [IAM — Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html): tra cứu cho phần rà soát tài khoản.
