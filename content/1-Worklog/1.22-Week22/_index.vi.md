---
title: "Worklog Tuần 22"
date: 2027-02-15
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

### Mục tiêu tuần 22

Khép lại phần Performance với lưu trữ dạng tệp: mở rộng dung lượng từ môi trường on-premises bằng AWS Storage Gateway ở chế độ file, và cung cấp file share cho Windows bằng Amazon FSx. Tuần này bao phủ những dạng lưu trữ mà block storage và object storage không phục vụ được.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Triển khai file gateway: <br>&emsp; + So sánh các loại gateway và chọn chế độ file <br>&emsp; + Triển khai appliance của gateway và cấp đĩa cache <br>&emsp; + Activate gateway và gắn vào tài khoản <br>&emsp; + Đọc role mà gateway cần để ghi lên S3 | 15/02/2027 | 15/02/2027 | [Lưu trữ không giới hạn với File Storage Gateway](https://000024.awsfcaj.com/) |
| 2 | Sử dụng file share: <br>&emsp; + Tạo NFS file share lấy một bucket S3 làm nơi lưu <br>&emsp; + Mount share từ máy client và ghi tệp lên <br>&emsp; + Xác nhận mỗi tệp xuất hiện thành một object trên S3 <br>&emsp; + Đọc ảnh hưởng của kích thước cache tới hiệu năng đọc | 16/02/2027 | 16/02/2027 | [Lưu trữ không giới hạn với File Storage Gateway](https://000024.awsfcaj.com/) |
| 3 | Tìm hiểu lifecycle và các giới hạn: <br>&emsp; + Áp dụng lifecycle rule của S3 cho các object ghi qua share <br>&emsp; + Đọc điều gì xảy ra khi đọc lại một object đã chuyển lớp lưu trữ <br>&emsp; + Refresh cache sau khi thay đổi bucket trực tiếp <br>&emsp; + Đọc các lưu ý về tính nhất quán khi ghi vào bucket ngoài gateway | 17/02/2027 | 17/02/2027 | [Lưu trữ không giới hạn với File Storage Gateway](https://000024.awsfcaj.com/) |
| 4 | Dựng file share cho Windows bằng FSx: <br>&emsp; + Tạo file system và chọn kiểu triển khai <br>&emsp; + Join vào directory và đọc đường xác thực <br>&emsp; + Map share từ một instance Windows và kiểm tra phân quyền <br>&emsp; + Đọc các tuỳ chọn backup, throughput capacity và multi-AZ | 18/02/2027 | 18/02/2027 | [Kho lưu trữ dùng chung cho Windows với FSx](https://000025.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Lập bảng quyết định giữa S3, EBS, EFS, FSx và gateway <br>&emsp; + Ghi lại loại workload phù hợp với từng lựa chọn và lý do <br>&emsp; + Xoá file system, gateway, các share và nội dung bucket <br>&emsp; + Xác nhận appliance của gateway và đĩa cache đã được thu hồi | 19/02/2027 | 19/02/2027 | [Tối ưu hệ thống](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| AWS Storage Gateway | File gateway kèm đĩa cache; một NFS file share lấy bucket làm nơi lưu | ap-southeast-1 | Tính phí theo gateway cộng dung lượng ghi lên S3 |
| Amazon S3 | Bucket đứng sau file share, có lifecycle rule chuyển các object cũ sang lớp khác | ap-southeast-1 | Tính phí theo lớp lưu trữ; lấy dữ liệu từ lớp archive tính phí riêng |
| Amazon FSx for Windows File Server | Triển khai single-AZ; đã join directory; throughput capacity ở mức nhỏ nhất | ap-southeast-1 | Tính phí theo GB lưu trữ và theo đơn vị throughput capacity; là chi phí chính của tuần |
| Amazon EC2 | Một client Linux để mount NFS và một client Windows để map SMB | ap-southeast-1 | Phát sinh giờ chạy; đã terminate cuối tuần |

### Kiến thức và kỹ năng đạt được

#### File gateway và phép ánh xạ sang object

Đã nắm được file gateway trình bày một giao diện dạng tệp ở phía cục bộ trong khi lưu mỗi tệp thành một object trên S3, nhờ đó cùng một dữ liệu vừa tiếp cận được như tệp từ phía client, vừa tiếp cận được như object từ các dịch vụ AWS khác. Giải thích được đây chính là trường hợp hybrid mà nó phục vụ: một ứng dụng buộc phải nói NFS hoặc SMB vẫn tiếp tục làm vậy trong khi dữ liệu của nó nằm trên object storage.

Đã nắm được đĩa cache giữ dữ liệu vừa dùng ở phía cục bộ, nên hiệu năng đọc phụ thuộc vào việc request được phục vụ từ cache hay phải lấy về từ S3. Giải thích được vì sao việc chọn kích thước cache là quyết định hiệu năng chính của loại gateway này.

#### Tương tác với lifecycle và tính nhất quán của cache

Đã áp dụng lifecycle rule và nắm được hệ quả với giao diện tệp: một object đã chuyển sang lớp archive không còn đọc được ngay, nên một tệp vẫn hiện trong danh sách thư mục lại có thể mở lỗi hoặc mở rất lâu. Nêu được quy tắc kéo theo: lifecycle policy trên bucket của gateway phải khớp với cách các tệp thực sự được truy cập.

Đã ghi trực tiếp vào bucket và nắm được gateway không thấy thay đổi đó cho tới khi cache được refresh, nên giao diện tệp và bucket có thể lệch nhau. Giải thích được vì sao ghi theo một đường duy nhất mới là thực hành đúng, còn ghi trực tiếp vào bucket phải coi là ngoại lệ và cần refresh.

#### FSx for Windows File Server

Đã nắm được FSx cung cấp một file system SMB được quản lý với ngữ nghĩa Windows, gồm phân quyền NTFS và xác thực dựa trên directory, đây là điều phân biệt nó với EFS và với một share dựa trên S3. Đã join vào directory và kiểm tra phân quyền từ một client Windows.

Đã đọc các tuỳ chọn triển khai và nắm được throughput capacity là phần được cấp trước chứ không tự mở rộng, nên đây là một quyết định về kích thước kèm hệ quả chi phí, còn multi-AZ cung cấp một bản standby ở zone thứ hai theo cách của cơ sở dữ liệu ở tuần 8.

#### Chọn giữa các dịch vụ lưu trữ

Đã lập bảng quyết định và xếp được từng dịch vụ theo mô hình truy cập thay vì theo dung lượng: S3 cho object được ứng dụng truy cập, EBS cho thiết bị block của một instance, EFS cho file system POSIX dùng chung giữa các instance Linux, FSx cho ngữ nghĩa tệp của Windows, và file gateway cho các client on-premises cần object storage phía sau một giao diện tệp.

Nêu được thứ tự chi phí rút ra từ các khoản phí trong tuần: object storage rẻ nhất trên mỗi gigabyte, file system đắt hơn vì ngữ nghĩa dùng chung mà nó cung cấp, còn throughput được cấp trước làm tăng chi phí độc lập với lượng dữ liệu đang lưu.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Activate gateway thất bại | Appliance không tiếp cận được endpoint activation từ mạng của nó | Sửa đường mạng đi ra rồi activate thành công |
| Tệp ghi lên share không xuất hiện thành object | Role của gateway thiếu quyền ghi vào bucket | Sửa policy của role, sau đó object xuất hiện |
| Một tệp có trong danh sách thư mục nhưng không mở được | Object đã chuyển sang lớp lưu trữ archive | Restore object và thu hẹp phạm vi lifecycle rule |
| Object thêm trực tiếp vào bucket không hiện trên share | Cache của gateway chưa được refresh | Chạy refresh cache và ghi nhận việc ghi trực tiếp là ngoại lệ |
| Phân quyền trên share của FSx không hoạt động như mong đợi | File system chưa join vào directory đúng cách | Join lại file system và kiểm tra lại bằng một user của directory |

### Dọn tài nguyên

- [x] Đã xoá NFS file share và file gateway
- [x] Đã thu hồi đĩa cache và xoá appliance của gateway
- [x] Đã xoá FSx file system và chọn không giữ bản backup cuối
- [x] Đã terminate hai client Linux và Windows
- [x] Đã làm trống và xoá bucket đứng sau file share
- [x] Đã xác nhận không còn khoản phí throughput được cấp trước nào

### Tài liệu bổ sung

* [Storage Gateway — File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html): tra cứu phép ánh xạ từ tệp sang object.
* [Storage Gateway — Refresh cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html): tra cứu trường hợp ghi trực tiếp vào bucket.
* [FSx for Windows — Tuỳ chọn triển khai](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html): tra cứu single-AZ và multi-AZ.
* [Chọn dịch vụ lưu trữ AWS](https://docs.aws.amazon.com/decision-guides/latest/storage-on-aws-how-to-choose/choosing-aws-storage-service.html): tra cứu cách chọn theo mô hình truy cập.
