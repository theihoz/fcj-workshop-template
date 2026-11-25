---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

Hoàn thành chương Di chuyển lên AWS với việc di chuyển cơ sở dữ liệu bằng AWS Database Migration Service và Schema Conversion Tool: chuyển đổi schema giữa hai database engine, chạy full load rồi tiếp tục bắt thay đổi, và kiểm tra dữ liệu sau khi di chuyển. Tuần này làm việc với trường hợp engine đích khác engine nguồn, tức hướng replatform đã tìm hiểu ở tuần 9.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Chuẩn bị nguồn và đích: <br>&emsp; + Triển khai cơ sở dữ liệu nguồn và nạp dữ liệu mẫu <br>&emsp; + Tạo RDS instance đích trên một engine khác <br>&emsp; + Mở đường mạng và rule security group giữa hai bên <br>&emsp; + Bật phần logging mà nguồn cần để bắt thay đổi | 23/11/2026 | 23/11/2026 | [Di chuyển cơ sở dữ liệu với DMS và SCT](https://000043.awsfcaj.com/) |
| 2 | Chuyển đổi schema: <br>&emsp; + Kết nối SCT tới nguồn và đích <br>&emsp; + Tạo assessment report và đọc mức độ phức tạp chuyển đổi <br>&emsp; + Xem lại các đối tượng không thể chuyển đổi tự động <br>&emsp; + Áp dụng schema đã chuyển đổi lên đích | 24/11/2026 | 24/11/2026 | [Di chuyển cơ sở dữ liệu với DMS và SCT](https://000043.awsfcaj.com/) |
| 3 | Dựng các thành phần DMS: <br>&emsp; + Tạo replication instance trong đúng subnet group <br>&emsp; + Tạo endpoint nguồn và đích, kiểm tra kết nối cả hai <br>&emsp; + Viết table mapping với selection rule và transformation rule <br>&emsp; + Đọc các tuỳ chọn migration type | 25/11/2026 | 25/11/2026 | [Di chuyển cơ sở dữ liệu với DMS và SCT](https://000043.awsfcaj.com/) |
| 4 | Chạy và kiểm tra di chuyển: <br>&emsp; + Khởi chạy full load kèm replication liên tục <br>&emsp; + Theo dõi table statistics qua giai đoạn load và CDC <br>&emsp; + Ghi dữ liệu vào nguồn và xác nhận thay đổi tới được đích <br>&emsp; + Bật data validation và đọc báo cáo sai khác | 26/11/2026 | 26/11/2026 | [Di chuyển cơ sở dữ liệu với DMS và SCT](https://000043.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Viết trình tự cutover và điểm rollback <br>&emsp; + Tổng hợp những gì SCT không chuyển đổi được và lý do <br>&emsp; + Xoá task, endpoint, replication instance và cả hai cơ sở dữ liệu <br>&emsp; + Xác nhận không còn replication instance nào phát sinh phí | 27/11/2026 | 27/11/2026 | [Di chuyển lên AWS](https://cloudjourney.awsfcaj.com/2-migrate/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Cơ sở dữ liệu nguồn | Schema và dữ liệu mẫu; đã bật logging để bắt thay đổi | ap-southeast-1 | Phát sinh giờ chạy instance; đã xoá cuối tuần |
| Amazon RDS (đích) | Instance đích trên engine khác; DB subnet group tiếp cận được từ replication instance | ap-southeast-1 | Phát sinh giờ chạy và dung lượng; đã xoá cuối tuần |
| AWS SCT | Kết nối tới nguồn và đích; đã tạo assessment report; đã áp dụng schema chuyển đổi | Chạy cục bộ | Công cụ miễn phí; không phát sinh phí AWS |
| AWS DMS | Một replication instance; endpoint nguồn và đích; một task full load kèm CDC có bật validation | ap-southeast-1 | Replication instance tính phí theo giờ khi còn tồn tại; là chi phí chính của tuần |

### Kiến thức và kỹ năng đạt được

#### Di chuyển khác engine và vai trò của SCT

Đã nắm được phân chia công việc giữa hai công cụ: SCT chuyển đổi schema và các đối tượng mã khi engine khác nhau, còn DMS vận chuyển dữ liệu. Giải thích được di chuyển cùng engine chỉ cần DMS, còn đổi engine thì cần cả hai, vì kiểu dữ liệu, function và stored procedure không chuyển sang nguyên dạng.

Đã đọc assessment report và nắm được báo cáo này đánh giá mức độ phức tạp chuyển đổi theo từng đối tượng, tách phần chuyển đổi tự động khỏi phần phải làm thủ công. Nắm được stored procedure và các function riêng của engine thường thuộc nhóm thủ công, nên báo cáo là thứ cho phép ước lượng công việc trước khi di chuyển bất kỳ dữ liệu nào.

#### Các thành phần DMS và trình tự dựng

Đã nắm được trình tự thành phần: replication instance cung cấp năng lực tính toán, endpoint mô tả nguồn và đích kèm thông tin đăng nhập và khả năng tiếp cận mạng, còn task gắn hai bên lại với table mapping. Giải thích được vì sao nên kiểm tra kết nối từng endpoint trước khi tạo task: một task khởi chạy tới endpoint không tiếp cận được sẽ thất bại sau khi đã thiết lập xong thay vì ngay trong lúc thiết lập.

Đã viết table mapping dùng selection rule để chọn schema và bảng, transformation rule để đổi tên hoặc loại trừ đối tượng. Nắm được mapping là nơi thu hẹp phạm vi di chuyển, và việc di chuyển toàn bộ theo mặc định sẽ mang theo cả những đối tượng mà đích không cần.

#### Full load và change data capture

Đã phân biệt các migration type: full load chỉ sao chép dữ liệu hiện có một lần, full load kèm replication liên tục thì sau khi sao chép sẽ bắt thay đổi liên tục, còn CDC-only áp dụng thay đổi lên một đích đã nạp dữ liệu sẵn. Nắm được replication liên tục là điều kiện để cutover với thời gian ngừng ngắn, vì đích luôn cập nhật trong khi nguồn vẫn đang phục vụ.

Đã theo dõi table statistics qua giai đoạn load và CDC, rồi ghi dữ liệu vào nguồn và xác nhận thay đổi xuất hiện trên đích. Nắm được việc bắt thay đổi phụ thuộc vào logging phía nguồn đã bật từ trước, và bật sau khi task đã chạy thì không lấy lại được những thay đổi đã bỏ sót.

#### Kiểm tra và cutover

Đã bật data validation và đọc báo cáo của nó, nắm được validation so sánh dữ liệu theo từng dòng sau khi di chuyển thay vì tin vào trạng thái của task, và một task báo thành công vẫn có thể còn sai khác do các kiểu dữ liệu không được hỗ trợ.

Đã viết trình tự cutover thành danh sách có thứ tự kèm điểm rollback: ngừng ghi vào nguồn, chờ replication xử lý hết, kiểm tra dữ liệu, trỏ ứng dụng sang đích, rồi giữ nguồn còn dùng được tới khi đích được xác nhận. Giải thích được vì sao điểm rollback phải được xác định trước khi cutover thay vì ứng biến trong lúc làm.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Kiểm tra kết nối endpoint nguồn thất bại | Subnet của replication instance không có đường tới cơ sở dữ liệu nguồn | Sửa route và security group rồi kiểm tra lại endpoint |
| Task hoàn tất full load nhưng không bắt được thay đổi nào | Logging phía nguồn chưa được bật trước khi task khởi chạy | Bật logging rồi chạy lại task từ một lần full load mới |
| Một số bảng nạp xong nhưng không có dòng nào | Mẫu trong selection rule không khớp tên schema | Sửa mẫu trong table mapping rồi khởi chạy lại task |
| Stored procedure không có trên đích | SCT đã đánh dấu chúng thuộc nhóm chuyển đổi thủ công và chưa được áp dụng | Chuyển đổi thủ công theo đúng assessment report |
| Validation báo sai khác ở các cột số | Engine đích dùng độ chính xác khác cho kiểu dữ liệu được map | Điều chỉnh kiểu cột trong schema đã chuyển đổi rồi nạp lại các bảng đó |

### Dọn tài nguyên

- [x] Đã dừng và xoá migration task
- [x] Đã xoá endpoint nguồn và endpoint đích
- [x] Đã xoá replication instance và xác nhận chi phí đã dừng
- [x] Đã xoá RDS instance đích và cơ sở dữ liệu nguồn
- [x] Đã xoá project SCT cục bộ cùng thông tin đăng nhập đã lưu
- [x] Đã xác nhận không còn DMS subnet group hay replication instance nào

### Tài liệu bổ sung

* [AWS DMS — Các migration type](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html): tra cứu full load, CDC và task kết hợp.
* [AWS DMS — Table Mapping](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TableMapping.html): tra cứu selection rule và transformation rule.
* [AWS DMS — Data Validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html): tra cứu cách so sánh dữ liệu theo dòng.
* [AWS SCT — Assessment Report](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_AssessmentReport.html): tra cứu cách đánh giá mức độ phức tạp chuyển đổi.
