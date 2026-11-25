---
title: "Worklog Tuần 19"
date: 2027-01-25
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

### Mục tiêu tuần 19

Tìm hiểu kết nối mạng giữa các môi trường tách biệt: liên kết các VPC bằng peering và tập trung kết nối bằng AWS Transit Gateway. Tuần này mở rộng phần làm việc trong một VPC ở các tuần trước sang một topology nơi nhiều mạng phải đi tới được nhau trong tầm kiểm soát.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Dựng peering connection: <br>&emsp; + Lên kế hoạch dải địa chỉ không trùng nhau cho ba VPC <br>&emsp; + Tạo và chấp nhận một peering connection <br>&emsp; + Thêm route ở cả hai phía và điều chỉnh security group <br>&emsp; + Kiểm tra khả năng tiếp cận giữa các instance trong từng VPC | 25/01/2027 | 25/01/2027 | [Liên kết các VPC với VPC Peering](https://000019.awsfcaj.com/) |
| 2 | Tìm hiểu giới hạn của peering: <br>&emsp; + Xác nhận peering không có tính chuyển tiếp qua ba VPC <br>&emsp; + Đếm số kết nối cần có nếu dựng full mesh <br>&emsp; + Đọc các tuỳ chọn phân giải DNS qua một peering connection <br>&emsp; + Đọc những gì peering không mang theo được | 26/01/2027 | 26/01/2027 | [Liên kết các VPC với VPC Peering](https://000019.awsfcaj.com/) |
| 3 | Dựng transit gateway: <br>&emsp; + Tạo transit gateway và attach từng VPC vào <br>&emsp; + Đọc route table mặc định và các thiết lập propagation <br>&emsp; + Thêm route trong route table của các VPC trỏ về gateway <br>&emsp; + Kiểm tra khả năng tiếp cận giữa cả ba VPC | 27/01/2027 | 27/01/2027 | [Quản lý kết nối tập trung với AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 4 | Phân vùng bằng route table: <br>&emsp; + Tạo các transit gateway route table riêng cho hai phân vùng <br>&emsp; + Association các attachment và kiểm soát propagation theo từng phân vùng <br>&emsp; + Xác nhận một phân vùng đi được tới VPC dùng chung nhưng không tới phân vùng kia <br>&emsp; + Đọc cách mô hình shared services được dựng theo cách này | 28/01/2027 | 28/01/2027 | [Quản lý kết nối tập trung với AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh peering với transit gateway về quy mô, khả năng kiểm soát và chi phí <br>&emsp; + Ghi lại kế hoạch địa chỉ như điều kiện tiên quyết cho mọi topology <br>&emsp; + Xoá attachment, gateway và các peering connection <br>&emsp; + Xác nhận phí theo giờ của attachment đã dừng | 29/01/2027 | 29/01/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon VPC | Ba VPC với dải địa chỉ không trùng nhau, mỗi VPC một subnet và một instance thử nghiệm | ap-southeast-1 | Chỉ phát sinh giờ chạy instance |
| VPC peering | Hai peering connection kèm route ở cả hai phía | ap-southeast-1 | Không tính phí theo giờ; phát sinh phí truyền dữ liệu trong cùng Region |
| AWS Transit Gateway | Một gateway với ba VPC attachment | ap-southeast-1 | Tính phí theo giờ của từng attachment cộng dữ liệu xử lý; là chi phí chính của tuần |
| Transit gateway route table | Hai route table phân vùng các attachment, kiểm soát propagation | ap-southeast-1 | Không phát sinh phí riêng |
| Security group | Rule tham chiếu dải địa chỉ phía đối diện, vì tham chiếu group không đi qua transit gateway | ap-southeast-1 | Không phát sinh phí |

### Kiến thức và kỹ năng đạt được

#### Kế hoạch địa chỉ là điều kiện tiên quyết

Đã nắm được dải địa chỉ trùng nhau làm việc kết nối trở thành bất khả thi bất kể chọn phương pháp nào, vì định tuyến không phân biệt được hai dải giống hệt nhau. Giải thích được vì sao kế hoạch địa chỉ là quyết định đầu tiên trong một thiết kế nhiều VPC chứ không phải thứ xử lý sau, vì đổi dải địa chỉ của một VPC sau khi đã triển khai đồng nghĩa với dựng lại VPC đó.

#### Peering và giới hạn của nó

Đã dựng một peering connection, thêm route ở cả hai phía và nắm được route phải được thêm trong từng VPC riêng biệt, đây là lý do thường gặp khiến một peering connection hiển thị active mà lưu lượng vẫn không đi được.

Đã xác nhận peering không có tính chuyển tiếp: với ba VPC, lưu lượng không đi xuyên qua một VPC trung gian, nên mỗi cặp cần một kết nối riêng. Đã đếm số kết nối cần cho full mesh và giải thích được vì sao peering mất tính thực tế khi số VPC tăng lên, đây đúng là vấn đề mà transit gateway giải quyết.

Đã nắm được những gì peering không mang theo được và việc phân giải DNS qua peering connection phải được bật tường minh, nếu không các tên private chỉ phân giải trong phạm vi VPC của chính nó.

#### Transit gateway như một hub

Đã attach ba VPC vào một gateway và nắm được mô hình định tuyến hai cấp: route table của VPC gửi lưu lượng tới gateway, còn route table của chính gateway quyết định lưu lượng đi tiếp đâu. Giải thích được vì sao cả hai cấp đều phải đúng, vì thiếu route ở cấp nào cũng cho ra cùng một triệu chứng.

Đã nắm được khác biệt giữa association, quyết định một attachment dùng route table nào để ra quyết định đi ra, và propagation, quyết định route của một attachment có xuất hiện trong một table hay không. Việc tách được hai khái niệm này là điều làm bài phân vùng chạy đúng.

#### Phân vùng và mô hình shared services

Đã tạo hai route table và kiểm soát propagation sao cho hai phân vùng đều đi được tới một VPC dùng chung nhưng không đi được tới nhau. Nắm được đây là cách diễn đạt sự cô lập trên một hub dùng chung, và nó thay cho việc phải dựng hub riêng cho từng môi trường.

Đã so sánh trực tiếp hai cách: peering không tính phí theo giờ và đơn giản khi số VPC nhỏ và cố định, còn transit gateway tính phí theo attachment và theo gigabyte nhưng mở rộng tuyến tính và biến việc phân vùng thành một thao tác cấu hình thay vì đổi topology. Nắm được tham chiếu security group không hoạt động qua transit gateway, nên rule phải quay về dùng dải địa chỉ, đây là một mất mát thực sự so với cách làm tiện lợi ở tuần 8.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Peering connection ở trạng thái active nhưng lưu lượng không đi được | Route chỉ được thêm ở một phía | Thêm route chiều về trong route table của VPC thứ hai |
| Instance ở VPC thứ ba không tiếp cận được qua VPC trung gian | Peering không có tính chuyển tiếp | Tạo peering trực tiếp, sau đó thay cả mesh bằng transit gateway |
| Tên DNS private không phân giải được qua peering connection | Chưa bật phân giải DNS cho peering connection | Bật tuỳ chọn này ở cả hai phía của kết nối |
| Lưu lượng tới được transit gateway nhưng không đi tiếp | Route table của gateway không có route tới đích | Bật propagation cho attachment của đích |
| Một security group rule tham chiếu group khác ngừng hoạt động | Tham chiếu group không đi qua transit gateway | Thay tham chiếu bằng dải địa chỉ phía đối diện |

### Dọn tài nguyên

- [x] Đã xoá ba VPC attachment của transit gateway
- [x] Đã xoá các transit gateway route table tự tạo và xoá gateway
- [x] Đã xoá cả hai peering connection cùng các route tham chiếu tới chúng
- [x] Đã terminate ba instance thử nghiệm và xoá ba VPC
- [x] Đã xác nhận phí theo giờ của attachment đã dừng trên Cost Explorer
- [x] Đã ghi lại kế hoạch địa chỉ để dùng lại cho các thiết kế sau

### Tài liệu bổ sung

* [VPC Peering — Giới hạn](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html): tra cứu tính không chuyển tiếp và vấn đề dải địa chỉ trùng nhau.
* [VPC Peering — Phân giải DNS](https://docs.aws.amazon.com/vpc/latest/peering/modify-peering-connections.html): tra cứu cách bật phân giải tên private.
* [Transit Gateway — Route Table](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html): tra cứu association và propagation.
* [Transit Gateway — Thực hành thiết kế tốt](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html): tra cứu các mô hình phân vùng.
