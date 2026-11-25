---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

Bắt đầu chương Di chuyển lên AWS với việc di chuyển máy chủ bằng AWS VM Import/Export: xuất ảnh đĩa của máy ảo, đưa lên Amazon S3 làm nơi trung chuyển, import thành AMI và khởi chạy instance từ kết quả đó. Tuần này giới thiệu di chuyển như một quy trình có điều kiện tiên quyết và các bước kiểm tra, không phải một hành động đơn lẻ.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Tìm hiểu chiến lược và điều kiện tiên quyết: <br>&emsp; + Đọc các hướng tiếp cận rehost, replatform và refactor <br>&emsp; + Liệt kê các định dạng ảnh đĩa và hệ điều hành được hỗ trợ <br>&emsp; + Đọc các giới hạn làm cho việc import bị chặn <br>&emsp; + Xác định loại workload phù hợp với VM Import/Export | 16/11/2026 | 16/11/2026 | [Di chuyển máy chủ ảo với VM Import/Export](https://000014.awsfcaj.com/) |
| 2 | Chuẩn bị nguồn và quyền: <br>&emsp; + Xuất máy nguồn ra ảnh đĩa thuộc định dạng được hỗ trợ <br>&emsp; + Tạo bucket S3 và tải ảnh đĩa lên <br>&emsp; + Tạo service role vmimport cùng trust policy của role <br>&emsp; + Cấp cho role quyền đọc bucket và quyền tạo snapshot | 17/11/2026 | 17/11/2026 | [Di chuyển máy chủ ảo với VM Import/Export](https://000014.awsfcaj.com/) |
| 3 | Thực hiện import: <br>&emsp; + Khởi tạo import task bằng CLI với tệp container JSON <br>&emsp; + Theo dõi task qua từng giai đoạn chuyển đổi <br>&emsp; + Đọc định danh snapshot và AMI được tạo ra <br>&emsp; + Kiểm tra block device mapping của AMI | 18/11/2026 | 18/11/2026 | [Di chuyển máy chủ ảo với VM Import/Export](https://000014.awsfcaj.com/) |
| 4 | Kiểm tra máy chủ sau di chuyển: <br>&emsp; + Khởi chạy instance từ AMI vừa import <br>&emsp; + Kết nối và xác nhận hệ điều hành, các service và dữ liệu <br>&emsp; + So sánh driver và cấu hình mạng với máy nguồn <br>&emsp; + Ghi lại những phần phải sửa thủ công sau khi import | 19/11/2026 | 19/11/2026 | [Di chuyển máy chủ ảo với VM Import/Export](https://000014.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Viết lại quy trình di chuyển thành runbook có thứ tự và điểm kiểm tra <br>&emsp; + Liệt kê những gì phương pháp này không di chuyển được <br>&emsp; + Xoá AMI, snapshot và bucket trung chuyển <br>&emsp; + Xác nhận không còn snapshot nào phát sinh phí | 20/11/2026 | 20/11/2026 | [Di chuyển lên AWS](https://cloudjourney.awsfcaj.com/2-migrate/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon S3 | Một bucket trung chuyển chứa ảnh đĩa đã xuất; bật mã hoá mặc định | ap-southeast-1 | Phí lưu trữ theo dung lượng ảnh đĩa; bucket đã làm trống sau khi import |
| AWS IAM | Role vmimport với trust policy cho service VM Import và policy đọc bucket | Global | Không phát sinh phí |
| VM Import/Export | Một task import-image từ tệp VMDK; theo dõi chuyển đổi tới khi hoàn tất | ap-southeast-1 | Bản thân task miễn phí; snapshot do task tạo ra có phát sinh phí |
| Amazon EC2 | Một EBS snapshot và AMI do import tạo ra; một instance t3.medium để kiểm tra | ap-southeast-1 | Snapshot tính phí tới khi xoá; instance đã terminate sau khi kiểm tra |

### Kiến thức và kỹ năng đạt được

#### Các chiến lược di chuyển

Đã phân biệt được rehost là chuyển nguyên máy, replatform là thay một thành phần như database engine, còn refactor là viết lại ứng dụng theo các dịch vụ cloud. Giải thích được VM Import/Export phục vụ trường hợp rehost và không làm giảm công việc mà replatform hay refactor sẽ cần về sau.

Hiểu được đánh đổi của cách làm này: rehost là đường nhanh nhất và giữ nguyên cấu hình hiện có, nhưng đồng thời mang theo cả phiên bản hệ điều hành, các agent đã cài và mọi sai lệch cấu hình mà máy nguồn đã tích tụ.

#### Điều kiện tiên quyết và service role

Đã nắm được việc import phụ thuộc vào một service role tên vmimport, với trust policy chỉ định service VM Import làm principal và permissions policy cấp quyền đọc bucket trung chuyển cùng quyền tạo snapshot. Giải thích được vì sao role thường là điểm thất bại: task chạy dưới danh tính của service chứ không phải của người gọi, nên quyền của chính người gọi là không đủ.

Đã đọc các định dạng được hỗ trợ và các giới hạn làm việc import bị chặn, rút ra rằng phải kiểm tra trước khi xuất ảnh đĩa thay vì sau, vì một nguồn không được hỗ trợ chỉ bị phát hiện khi task thất bại giữa quá trình chuyển đổi.

#### Chạy và theo dõi import

Đã khởi tạo task bằng CLI với tệp container JSON mô tả vị trí và định dạng ảnh đĩa, rồi theo dõi task qua từng giai đoạn. Nắm được task chạy không đồng bộ trong thời gian dài, phải tự kiểm tra tiến độ theo định danh task, và thông báo lỗi có nêu rõ giai đoạn thất bại, đây là điều giúp tìm ra nguyên nhân.

Đã kiểm tra snapshot và AMI được tạo ra, đọc block device mapping để xác nhận đĩa được gắn đúng như mong đợi. Nắm được quá trình import tạo snapshot trước rồi mới đăng ký AMI từ snapshot đó, nên khi dọn tài nguyên phải xoá cả hai.

#### Kiểm tra máy chủ sau di chuyển

Đã khởi chạy instance từ AMI vừa import rồi xác nhận hệ điều hành, các service đang chạy và dữ liệu. Nắm được một lần import hoàn tất thành công không đồng nghĩa với một máy chủ hoạt động được: cấu hình mạng gắn chặt với môi trường nguồn, thiếu driver và các địa chỉ ghi cứng là những phần thường phải sửa sau đó.

Nêu được những gì phương pháp này không mang theo: các phụ thuộc bên ngoài mà máy nguồn dựa vào, danh tính mà máy dùng trên mạng nguồn, và mọi thứ nằm ngoài ổ đĩa được import. Ghi lại những điểm này trong runbook là điều biến một bài lab thành công thành một quy trình lặp lại được.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Task import thất bại ngay với lỗi phân quyền | Trust policy của role vmimport không chỉ định service VM Import làm principal | Sửa lại trust policy rồi khởi tạo task mới |
| Task import thất bại giữa quá trình chuyển đổi | Ảnh đĩa đã xuất thuộc định dạng không được hỗ trợ | Xuất lại máy nguồn theo định dạng được hỗ trợ rồi thử lại |
| Task trông như bị treo, tiến độ không đổi | Quá trình chuyển đổi chạy không đồng bộ, tiến độ cập nhật thưa | Kiểm tra task theo định danh ở từng khoảng thời gian thay vì khởi tạo lại |
| Instance khởi chạy từ AMI không có kết nối mạng | Cấu hình mạng của máy nguồn gắn chặt với môi trường ban đầu | Sửa lại cấu hình network interface sau lần khởi động đầu |
| Phí snapshot vẫn phát sinh sau khi đã deregister AMI | Deregister AMI không xoá snapshot nằm bên dưới | Xoá snapshot một cách tường minh và xác nhận lại trên console |

### Dọn tài nguyên

- [x] Đã terminate instance dùng để kiểm tra, khởi chạy từ AMI đã import
- [x] Đã deregister AMI vừa import
- [x] Đã xoá các snapshot do task import tạo ra
- [x] Đã làm trống và xoá bucket S3 trung chuyển
- [x] Giữ lại role vmimport để dùng lại và ghi lại nội dung policy của role
- [x] Đã xác nhận không còn snapshot hay AMI nào trên console

### Tài liệu bổ sung

* [VM Import/Export — Quyền cần thiết](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html): tra cứu role vmimport và trust policy.
* [VM Import/Export — Import một ảnh đĩa](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html): tra cứu tệp container JSON và cách theo dõi task.
* [Các chiến lược di chuyển của AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html): tra cứu rehost, replatform và refactor.
* [EC2 — Xoá snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-snapshot.html): tra cứu lý do deregister AMI vẫn để lại snapshot.
