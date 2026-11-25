---
title: "Worklog Tuần 17"
date: 2027-01-11
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Mục tiêu tuần 17

Khép lại phần Bảo mật với việc bảo vệ ứng dụng và mã hoá dữ liệu: lọc request bằng AWS WAF và quản lý khoá mã hoá bằng AWS KMS. Tuần này bao phủ hai tầng còn lại sau phần danh tính, đó là những gì đi tới được ứng dụng và những gì bảo vệ dữ liệu khi lưu trữ.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Dựng web ACL: <br>&emsp; + Tạo web ACL và gắn vào load balancer <br>&emsp; + Thêm các managed rule group và đọc phạm vi của từng nhóm <br>&emsp; + Đặt rule ở chế độ count trước và đọc các lần khớp <br>&emsp; + Chuyển sang chế độ block sau khi soát các trường hợp dương tính giả | 11/01/2027 | 11/01/2027 | [Bảo vệ ứng dụng và API với AWS WAF](https://000026.awsfcaj.com/) |
| 2 | Viết rule tự định nghĩa: <br>&emsp; + Thêm rate-based rule giới hạn số request theo từng địa chỉ <br>&emsp; + Viết rule khớp theo vị trí địa lý và rule theo IP set <br>&emsp; + Kết hợp nhiều điều kiện trong một rule statement <br>&emsp; + Kiểm tra từng rule và đọc các sampled request | 12/01/2027 | 12/01/2027 | [Bảo vệ ứng dụng và API với AWS WAF](https://000026.awsfcaj.com/) |
| 3 | Quan sát và tinh chỉnh: <br>&emsp; + Bật ghi log WAF ra một đích nhận log <br>&emsp; + Đọc các request bị chặn và tìm ra một request hợp lệ trong số đó <br>&emsp; + Thêm exclusion thu hẹp phạm vi cho trường hợp dương tính giả <br>&emsp; + Đọc cách rule priority quyết định thứ tự đánh giá | 13/01/2027 | 13/01/2027 | [Bảo vệ ứng dụng và API với AWS WAF](https://000026.awsfcaj.com/) |
| 4 | Quản lý khoá với KMS: <br>&emsp; + Tạo customer managed key và đọc key policy của nó <br>&emsp; + Mã hoá một bucket S3 và một EBS volume bằng khoá đó <br>&emsp; + Cấp quyền giải mã cho một role và thử truy cập khi không có quyền <br>&emsp; + Đọc cơ chế tự động luân phiên khoá và tác động khi vô hiệu hoá khoá | 14/01/2027 | 14/01/2027 | [Quản lý khoá với AWS KMS](https://000033.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Tổng hợp những loại tấn công WAF xử lý được và những loại không <br>&emsp; + Ghi lại key policy thành mẫu dùng lại được <br>&emsp; + Xoá web ACL và hẹn xoá khoá <br>&emsp; + Xác nhận các tài nguyên đã mã hoá được xoá trước khi xoá khoá | 15/01/2027 | 15/01/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS WAF | Một web ACL cấp regional gắn trên load balancer; hai managed rule group; ba rule tự định nghĩa | ap-southeast-1 | Tính phí theo web ACL, theo rule và theo mỗi triệu request |
| Ghi log WAF | Gửi log tới một đích nhận, có cấu hình che bớt một số trường | ap-southeast-1 | Lưu trữ log có phát sinh phí |
| AWS KMS | Một customer managed key đối xứng đã bật tự động luân phiên | ap-southeast-1 | Tính phí theo tháng cho mỗi khoá cộng theo số request; đã hẹn xoá cuối tuần |
| Amazon S3 | Bucket bật mã hoá mặc định bằng customer managed key | ap-southeast-1 | Request tới KMS tính phí theo từng thao tác trên object |
| Amazon EBS | Một volume được mã hoá bằng customer managed key | ap-southeast-1 | Bản thân việc mã hoá không phát sinh thêm phí |

### Kiến thức và kỹ năng đạt được

#### Web ACL và managed rule

Đã nắm được web ACL gắn vào cửa trước của hệ thống như load balancer, API endpoint hay distribution, và đánh giá request trước khi chúng tới được ứng dụng. Managed rule group bao phủ các nhóm tấn công phổ biến, và việc đọc phạm vi từng nhóm là cần thiết vì bật tất cả sẽ chặn cả lưu lượng hợp lệ với phần lớn ứng dụng.

Đã hiểu vì sao phải dùng chế độ count trước: nó ghi lại điều rule sẽ làm mà chưa thực sự chặn, nhờ đó các trường hợp dương tính giả hiện ra trước khi ảnh hưởng tới người dùng. Giải thích được đây là cách tiếp cận chung với mọi kiểm soát dạng lọc, vì cái giá của một lần chặn sai do người dùng thật gánh.

#### Rule tự định nghĩa và thứ tự ưu tiên

Đã thêm rate-based rule và nắm được nó đếm số request theo từng địa chỉ nguồn trong một khoảng thời gian, tức xử lý tình trạng lạm dụng theo khối lượng chứ không theo nội dung độc hại. Đã viết rule theo vị trí địa lý và theo IP set, kết hợp nhiều điều kiện trong một statement.

Đã nắm được rule priority quyết định thứ tự đánh giá và hành động kết thúc đầu tiên sẽ thắng, nên một rule allow đặt trên một rule block sẽ làm rule block không bao giờ được xét tới. Giải thích được vì sao thứ tự là một phần của cấu hình chứ không phải chi tiết nhỏ: cùng một tập rule sẽ hành xử khác nhau tuỳ trình tự.

#### Ghi log và tinh chỉnh

Đã bật ghi log và đọc các request bị chặn, tìm ra một request hợp lệ bị một managed rule bắt. Đã thêm exclusion thu hẹp phạm vi thay vì tắt cả rule group, và giải thích được vì sao thay đổi hẹp hơn mới là cách đúng: tắt cả nhóm để sửa một request là bỏ luôn phần bảo vệ cho mọi thứ còn lại mà nhóm đó bao phủ.

Đã cấu hình che bớt một số trường trong log và hiểu vì sao việc này quan trọng: nếu không, log request sẽ lưu cả header và tham số có thể chứa thông tin đăng nhập hoặc dữ liệu cá nhân, khiến bản thân log trở thành dữ liệu nhạy cảm.

#### Khoá KMS và key policy

Đã nắm được khoá KMS không bao giờ ra khỏi dịch vụ: data key được mã hoá và giải mã bằng cách gọi tới KMS, nên quyền truy cập dữ liệu phụ thuộc vào quyền sử dụng khoá chứ không phải việc nắm giữ khoá. Giải thích được vì sao đây là điểm kiểm soát, vì thu hồi quyền dùng khoá là làm dữ liệu không đọc được mà không cần tác động vào dữ liệu.

Đã đọc key policy và nắm được đây là thẩm quyền chính trên một khoá, các IAM policy có thể được uỷ quyền nhưng không ghi đè được nó. Đã thử một role không có quyền giải mã và xác nhận object không đọc được dù role có đầy đủ quyền S3, qua đó thấy rõ hai tập quyền này độc lập với nhau.

Đã đọc cơ chế tự động luân phiên và hiểu rằng luân phiên tạo ra vật liệu khoá mới nhưng vẫn giữ vật liệu cũ để giải mã dữ liệu hiện có, nên luân phiên không đòi hỏi mã hoá lại bất cứ thứ gì. Nắm được việc vô hiệu hoá hoặc hẹn xoá một khoá sẽ làm mọi dữ liệu mã hoá dưới khoá đó không đọc được, đó là lý do phải xoá tài nguyên đã mã hoá trước khi xoá khoá.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Request hợp lệ của ứng dụng bị chặn sau khi bật managed rule | Một managed rule khớp với mẫu request bình thường của ứng dụng | Thêm exclusion thu hẹp cho đúng rule đó thay vì tắt cả nhóm |
| Một rule block không bao giờ được kích hoạt dù có lưu lượng khớp | Một rule allow có priority cao hơn đã kết thúc quá trình đánh giá trước | Sắp xếp lại thứ tự ưu tiên của các rule |
| Rate-based rule không kích hoạt khi kiểm tra | Lưu lượng thử nghiệm không vượt ngưỡng trong khoảng đánh giá | Hạ ngưỡng để kiểm tra rồi đặt lại giá trị mong muốn |
| Một role có đầy đủ quyền S3 nhưng không đọc được object đã mã hoá | Role không có quyền sử dụng KMS key | Cấp quyền giải mã trên khoá cho role đó |
| Không xoá được khoá ngay vì có thời gian chờ bắt buộc | KMS chỉ hẹn xoá khoá chứ không xoá tức thời | Hẹn xoá và xác nhận các tài nguyên đã mã hoá được xoá trước |

### Dọn tài nguyên

- [x] Đã gỡ liên kết và xoá web ACL cùng các rule tự định nghĩa
- [x] Đã xoá cấu hình gửi log của WAF
- [x] Đã xoá các object S3 đã mã hoá và EBS volume đã mã hoá
- [x] Đã hẹn xoá customer managed key sau khi các tài nguyên được xoá
- [x] Đã ghi lại key policy và cấu hình exclusion vào repository

### Tài liệu bổ sung

* [WAF — Managed Rule Group](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups.html): tra cứu phạm vi của từng nhóm rule.
* [WAF — Rule Priority](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-rule-evaluation.html): tra cứu thứ tự đánh giá và hành động kết thúc.
* [KMS — Key Policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html): tra cứu thẩm quyền chính trên một khoá.
* [KMS — Luân phiên khoá](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html): tra cứu tự động luân phiên và vật liệu khoá được giữ lại.
