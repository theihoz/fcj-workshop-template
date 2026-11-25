---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

Tìm hiểu cách tổ chức tài nguyên và vận hành bằng dòng lệnh: chạy AWS CLI ngay trên EC2 instance, nhóm tài nguyên bằng tag và Resource Groups, kiểm soát quyền truy cập EC2 theo tag thông qua IAM. Tuần này chuyển từ việc tạo từng tài nguyên riêng lẻ sang quản lý một tập tài nguyên theo thuộc tính.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Chạy AWS CLI từ EC2 instance: <br>&emsp; + Cài CLI trên một instance Ubuntu và một instance Windows <br>&emsp; + So sánh profile dùng access key với instance profile <br>&emsp; + Gắn IAM role và xác nhận danh tính bằng sts get-caller-identity <br>&emsp; + Đọc cách instance metadata service cấp thông tin xác thực | 02/11/2026 | 02/11/2026 | [Sử dụng AWS CLI trên Amazon EC2](https://000011.awsfcaj.com/) |
| 2 | Thực hành output và filtering của CLI: <br>&emsp; + Dùng tuỳ chọn query để chọn trường trong kết quả trả về <br>&emsp; + So sánh ba định dạng output json, table và text <br>&emsp; + Lọc instance theo tag bằng tuỳ chọn filters <br>&emsp; + Viết một script ngắn liệt kê instance và trạng thái | 03/11/2026 | 03/11/2026 | [Sử dụng AWS CLI trên Amazon EC2](https://000011.awsfcaj.com/) |
| 3 | Áp dụng quy ước gắn tag: <br>&emsp; + Định nghĩa các tag key cho môi trường, người quản lý và dự án <br>&emsp; + Gắn tag cho các tài nguyên EC2, EBS và S3 đang có <br>&emsp; + Tạo Resource Group theo tag và liệt kê thành viên <br>&emsp; + Kích hoạt cost allocation tag trong trang Billing | 04/11/2026 | 04/11/2026 | [Quản lý tài nguyên theo nhóm với Tag và Resource Groups](https://000027.awsfcaj.com/) |
| 4 | Kiểm soát quyền truy cập theo tag: <br>&emsp; + Đọc condition key aws:ResourceTag <br>&emsp; + Viết policy chỉ cho phép stop và start khi tag khớp <br>&emsp; + Kiểm tra policy với một instance được phép và một instance bị từ chối <br>&emsp; + Đọc cách aws:RequestTag ràng buộc tag lúc tạo tài nguyên | 05/11/2026 | 05/11/2026 | [Quản lý quyền truy cập EC2 bằng Tag qua IAM](https://000028.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Ghi lại quy ước gắn tag thành chuẩn dùng lại được <br>&emsp; + Kiểm tra toàn bộ tài nguyên từ tuần 1 đến tuần 7 đã có tag <br>&emsp; + Xoá instance thử nghiệm, policy và resource group <br>&emsp; + Xem chi phí nhóm theo các allocation tag mới | 06/11/2026 | 06/11/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon EC2 | Một instance Ubuntu và một instance Windows t3.micro để thực hành CLI | ap-southeast-1 | Đã terminate cuối tuần; instance Windows có thêm chi phí license |
| AWS IAM | Một role dùng cho instance profile với quyền chỉ đọc EC2; một policy stop/start có điều kiện theo tag | Global | Role và policy không phát sinh phí |
| Resource Groups | Một group theo tag dựa trên Project và Environment | ap-southeast-1 | Dịch vụ không phát sinh phí |
| Tagging | Các key Environment, Owner và Project áp dụng cho EC2, EBS và S3 | ap-southeast-1 | Không phát sinh phí; đã kích hoạt cost allocation tag trong Billing |
| AWS Billing | Kích hoạt ba cost allocation tag để nhóm chi phí | Global | Dữ liệu tag chỉ xuất hiện trong báo cáo từ ngày kích hoạt trở đi |

### Kiến thức và kỹ năng đạt được

#### AWS CLI trên EC2 instance

Đã nắm được khác biệt giữa xác thực bằng access key lưu dài hạn trong profile và xác thực qua instance profile, nơi instance metadata service cấp thông tin xác thực ngắn hạn và tự động luân phiên. Giải thích được vì sao nên dùng instance profile: không có key nào được ghi xuống ổ đĩa, và thu hồi role là thu hồi quyền ngay lập tức.

Đã tạo thói quen xác nhận danh tính đang hoạt động bằng sts get-caller-identity trước khi chạy lệnh làm thay đổi tài nguyên, và nhận ra đây là cách nhanh nhất để biết CLI có đang chạy dưới role mong muốn hay không. Nắm được tệp credentials trên instance được ưu tiên hơn instance profile, đây là nguyên nhân phổ biến khiến việc đổi role trông như không có tác dụng.

#### Output và filtering của CLI

Đã dùng được tuỳ chọn query để chọn trường trong kết quả và tuỳ chọn filters để thu hẹp kết quả ngay từ phía server, đồng thời hiểu filters giảm lượng dữ liệu API trả về còn query giảm lượng dữ liệu được hiển thị. Đã so sánh ba định dạng json, table và text, nắm được text là dạng phù hợp khi viết script shell.

Đã viết một script ngắn liệt kê instance kèm trạng thái và tag. Rút ra rằng nên đọc tên trường từ tài liệu API thay vì phỏng đoán, vì CLI phản chiếu chính xác cấu trúc kết quả của API.

#### Tag và Resource Groups

Tag là một cặp key và value gắn trên tài nguyên, và một quy ước tag nhất quán là điều kiện để xem một tập tài nguyên như một nhóm. Đã định nghĩa các key cho môi trường, người quản lý và dự án, nắm được sự nhất quán của tên key quan trọng hơn giá trị, vì một key viết sai chính tả sẽ âm thầm loại tài nguyên đó khỏi mọi nhóm và báo cáo.

Đã tạo Resource Group theo tag, liệt kê thành viên rồi kích hoạt cùng các key đó làm cost allocation tag. Nắm được cost allocation tag chỉ áp dụng từ ngày kích hoạt trở đi và không gán nhãn hồi tố cho chi phí trước đó, nên quy ước phải được thiết lập trước khoản chi phí mà nó cần giải thích.

#### Kiểm soát quyền theo tag bằng IAM

Đã học condition key aws:ResourceTag đánh giá tag trên tài nguyên bị tác động, và aws:RequestTag đánh giá tag được truyền vào lúc tạo tài nguyên. Đã viết policy chỉ cho phép stop và start trên các instance có tag Project khớp, rồi kiểm tra với cả một instance được phép và một instance bị từ chối.

Giải thích được khoảng trống mà cơ chế này để lại: nếu người dùng cũng có quyền đổi tag, họ có thể tự cấp quyền cho mình bằng cách gắn lại tag, nên policy phải giới hạn luôn cả hành động gắn tag. Việc đọc policy theo câu hỏi đó đã trở thành một phần cách kiểm tra bài lab.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Lệnh CLI trên instance vẫn dùng danh tính cũ sau khi đã gắn role | Tệp credentials trên instance được ưu tiên hơn instance profile | Xoá tệp credentials cục bộ rồi xác nhận lại danh tính |
| CLI không trả về instance nào dù instance vẫn tồn tại | Lệnh chạy trên một Region mặc định khác | Chỉ định Region tường minh rồi chạy lại lệnh |
| Một tài nguyên không xuất hiện trong Resource Group | Tag key trên tài nguyên đó viết khác quy ước | Sửa lại tag key, sau đó group liệt kê được tài nguyên |
| Policy theo tag từ chối một hành động vốn phải được phép | Điều kiện trong policy phân biệt chữ hoa chữ thường còn giá trị tag khác về kiểu chữ | Chỉnh giá trị tag cho khớp policy và ghi nhận việc phân biệt kiểu chữ vào quy ước |
| Chi phí nhóm theo tag hiển thị phần chi phí trước đó là chưa gắn tag | Cost allocation tag chỉ áp dụng từ ngày kích hoạt | Chấp nhận khoảng trống và ghi nhận quy ước phải có trước khoản chi phí cần giải thích |

### Dọn tài nguyên

- [x] Đã terminate hai instance Ubuntu và Windows dùng để thực hành CLI
- [x] Đã xoá IAM policy theo tag và user thử nghiệm được gắn policy đó
- [x] Đã xoá Resource Group nhưng giữ lại tag trên các tài nguyên đang dùng
- [x] Giữ ba cost allocation tag ở trạng thái kích hoạt cho các tuần sau
- [x] Đã xác nhận không còn EBS volume mồ côi từ các instance đã terminate

### Tài liệu bổ sung

* [EC2 — Instance Profile](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html): tra cứu cách cấp thông tin xác thực theo role trên instance.
* [AWS CLI — Điều khiển output](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-output-format.html): tra cứu tuỳ chọn query và các định dạng output.
* [Thực hành tốt khi gắn tag](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html): tra cứu quy ước đặt tag key.
* [IAM — Phân quyền theo tag](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html): tra cứu aws:ResourceTag và aws:RequestTag.
