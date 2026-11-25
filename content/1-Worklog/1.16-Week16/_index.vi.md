---
title: "Worklog Tuần 16"
date: 2027-01-04
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Mục tiêu tuần 16

Tìm hiểu cách đo lường trạng thái bảo mật bằng AWS Security Hub: bật các standard, đọc finding của từng control, tổng hợp trên nhiều account và chuyển finding thành hành động. Tuần này chuyển từ việc cấu hình từng kiểm soát riêng lẻ sang đo xem cả account có đạt một bộ tiêu chuẩn hay không.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Bật dịch vụ và các điều kiện tiên quyết: <br>&emsp; + Bật AWS Config vì các control của Security Hub dựa vào nó <br>&emsp; + Bật Security Hub và chọn các standard cần áp dụng <br>&emsp; + Chờ lần đánh giá đầu tiên và đọc điểm khởi đầu <br>&emsp; + Đọc cách điểm được tính từ số control đạt và không đạt | 04/01/2027 | 04/01/2027 | [Kiểm tra tiêu chuẩn bảo mật với AWS Security Hub](https://000018.awsfcaj.com/) |
| 2 | Xử lý các finding: <br>&emsp; + Sắp xếp các control không đạt theo mức severity <br>&emsp; + Đọc hướng dẫn khắc phục của một số control <br>&emsp; + Khắc phục một nhóm finding và xác nhận chúng chuyển sang trạng thái đạt <br>&emsp; + Suppress một finding kèm lý do được ghi lại | 05/01/2027 | 05/01/2027 | [Kiểm tra tiêu chuẩn bảo mật với AWS Security Hub](https://000018.awsfcaj.com/) |
| 3 | Tổng hợp trên nhiều account và Region: <br>&emsp; + Chỉ định delegated administrator cho organisation <br>&emsp; + Bật Security Hub cho các member account <br>&emsp; + Đặt aggregation Region và đọc chế độ xem tổng hợp <br>&emsp; + So sánh finding giữa các account | 06/01/2027 | 06/01/2027 | [Kiểm tra tiêu chuẩn bảo mật với AWS Security Hub](https://000018.awsfcaj.com/) |
| 4 | Chuyển finding thành hành động: <br>&emsp; + Đọc định dạng finding và cách các dịch vụ khác góp finding vào đó <br>&emsp; + Tạo rule trên EventBridge bắt các finding được nạp vào <br>&emsp; + Gửi finding mức cao tới một đích thông báo <br>&emsp; + Đọc cách automation rule thay đổi finding ngay khi nạp | 07/01/2027 | 07/01/2027 | [Kiểm tra tiêu chuẩn bảo mật với AWS Security Hub](https://000018.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Ghi lại điểm trước và sau phần khắc phục trong tuần <br>&emsp; + Liệt kê các control chủ ý để không đạt và lý do <br>&emsp; + Cân nhắc giữ bật những gì so với chi phí phát sinh <br>&emsp; + Tắt standard ở member account và giữ lại ở account chính | 08/01/2027 | 08/01/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Config | Bật recorder cho toàn bộ loại tài nguyên được hỗ trợ trong một Region | ap-southeast-1 | Tính phí theo số configuration item được ghi; là chi phí chính của tuần |
| AWS Security Hub | Bật standard Foundational Security Best Practices và CIS | ap-southeast-1 | Tính phí theo số lần kiểm tra và số finding được nạp |
| Security Hub delegated administrator | Đã chỉ định account quản trị; bật cho member account; đặt aggregation Region | ap-southeast-1 | Chi phí tính riêng cho từng member account được bật |
| Amazon EventBridge | Rule bắt các finding được nạp, lọc theo severity cao và nghiêm trọng | ap-southeast-1 | Việc đánh giá rule không phát sinh phí |
| Amazon SNS | Một topic có subscription email cho finding mức cao | ap-southeast-1 | Nằm trong free tier |

### Kiến thức và kỹ năng đạt được

#### Security Hub và sự phụ thuộc vào Config

Đã nắm được phần lớn control của Security Hub đánh giá dựa trên cấu hình do AWS Config ghi lại, nên Config phải được bật và đang ghi thì control mới cho ra kết quả. Giải thích được vì sao finding trống hoặc cũ khi Config không ghi đúng loại tài nguyên liên quan, đây là lý do thường gặp khiến một standard vừa bật lại không hiển thị gì.

Đã đọc cách điểm tổng hợp từ số control đạt và không đạt, hiểu rằng đó là thước đo về control chứ không phải về rủi ro: một control mức thấp không đạt nhiều lần sẽ ảnh hưởng tới con số mà chưa chắc là việc cần làm gấp nhất. Đọc severity song song với điểm mới là điều làm dashboard trở nên dùng được.

#### Xử lý các finding

Đã sắp xếp control không đạt theo severity và đọc hướng dẫn khắc phục, nắm được mỗi control đều nêu cả phép kiểm tra nó thực hiện và các bước để đáp ứng. Đã khắc phục một nhóm finding và xác nhận chúng chỉ chuyển sang trạng thái đạt sau lần đánh giá tiếp theo, nên dashboard luôn trễ hơn so với thời điểm sửa.

Đã suppress một finding kèm lý do được ghi lại và nắm được khác biệt quan trọng: suppress chỉ che finding mà điều kiện gây ra nó vẫn còn đó, nên đây là quyết định chấp nhận rủi ro và phải được ghi lại như vậy, không phải cách để làm sạch dashboard.

#### Tổng hợp trên nhiều account

Đã chỉ định delegated administrator và bật cho các member account, nắm được đây là điều làm cho trạng thái bảo mật của cả organisation hiển thị tại một nơi thay vì phải đăng nhập từng account. Đã đặt aggregation Region và đọc chế độ xem tổng hợp.

Nêu được vấn đề chi phí đi kèm: Security Hub và Config tính phí theo từng account và từng Region, nên bật tất cả ở mọi nơi là rất tốn, và thực hành thông thường là chỉ bật ở các Region đang thực sự dùng cộng với Region nhà cho các tài nguyên global.

#### Chuyển finding thành hành động

Đã đọc định dạng finding và nắm được Security Hub là một điểm tổng hợp: các dịch vụ khác góp finding theo cùng một định dạng, nhờ đó một rule có thể hành động trên finding bất kể dịch vụ nào đã phát hiện ra điều kiện đó.

Đã tạo rule trên EventBridge lọc theo severity cao và nghiêm trọng rồi gửi tới một topic thông báo, nắm được việc lọc ngay tại rule là cần thiết vì tổng lượng finding quá lớn để thông báo trực tiếp. Đã đọc cách automation rule thay đổi finding ngay khi nạp, ví dụ hạ severity cho một tài nguyên đã được chấp nhận, và giải thích được vì sao cách đó tốt hơn việc suppress từng lần một cách thủ công.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Security Hub không có finding nào sau khi bật | AWS Config chưa ghi các loại tài nguyên liên quan | Bật Config recorder cho toàn bộ loại được hỗ trợ rồi chờ đánh giá |
| Một control đã khắc phục nhưng vẫn hiển thị không đạt | Control chưa được đánh giá lại sau khi sửa | Chờ chu kỳ đánh giá tiếp theo thay vì áp dụng lại cách sửa |
| Member account không có finding nào trong chế độ xem tổng hợp | Account chưa được bật làm member dưới delegated administrator | Bật member account, sau đó finding của nó xuất hiện |
| Đích thông báo nhận lượng tin nhắn không thể xử lý nổi | Rule trên EventBridge bắt mọi mức severity | Lọc rule chỉ còn severity cao và nghiêm trọng |
| Chi phí Config tăng nhanh hơn chi phí Security Hub | Config tính phí theo configuration item được ghi mà đang bật toàn bộ loại tài nguyên | Ghi nhận nguyên nhân và đưa vào diện cần rà soát theo từng Region |

### Dọn tài nguyên

- [x] Đã tắt các standard của Security Hub ở member account
- [x] Giữ Security Hub và Config bật ở account chính và Region chính
- [x] Đã xoá rule trên EventBridge và topic SNS dùng để thử nghiệm
- [x] Đã ghi lại finding được suppress cùng lý do
- [x] Đã ghi lại điểm trước và sau khắc phục để đưa vào báo cáo

### Tài liệu bổ sung

* [Security Hub — Điều kiện tiên quyết](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-prereq-config.html): tra cứu sự phụ thuộc vào AWS Config.
* [Security Hub — Điểm bảo mật](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-standards-security-score.html): tra cứu cách điểm được tính.
* [Security Hub — Định dạng finding](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings-format.html): tra cứu cấu trúc finding dùng chung.
* [AWS Config — Yếu tố phát sinh chi phí](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html): tra cứu configuration item và phạm vi ghi nhận.
