---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

Tìm hiểu Amazon S3 và Amazon CloudFront: lưu tệp dưới dạng object, và phân phối tệp tới người dùng từ edge location thay vì từ chính bucket. Kết quả thực hành là một đường phân phối hoạt động được — nội dung nằm trong bucket, truy cập qua một distribution — kèm giải thích mỗi thành phần đóng góp gì vào đường đó.

* Tạo bucket và làm việc với object, key và prefix.
* Tạo CloudFront distribution với bucket làm origin.
* Giới hạn bucket để nội dung chỉ truy cập được qua distribution.
* Đọc cơ chế cache: cache hit, cache miss, TTL và invalidation.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Làm việc với lưu trữ S3: <br>&emsp; + Tạo bucket và đọc các ràng buộc về tên cùng Region <br>&emsp; + Tải object lên và đọc về key, prefix, metadata <br>&emsp; + So sánh các storage class và đặc điểm khi lấy dữ liệu <br>&emsp; + Bật versioning và quan sát kết quả khi ghi đè một object | 28/09/2026 | 28/09/2026 | [Bắt đầu với Amazon S3](https://000057.awsfcaj.com/) |
| 2 | Tạo CloudFront distribution: <br>&emsp; + Đọc về CDN, edge location và vai trò của origin <br>&emsp; + Tạo distribution với bucket làm origin <br>&emsp; + Chờ trạng thái deployed và truy cập nội dung qua tên miền của distribution <br>&emsp; + So sánh phản hồi với một request gửi trực tiếp tới bucket | 29/09/2026 | 29/09/2026 | [CloudFront với origin là S3 bucket](https://000094.awsfcaj.com/) |
| 3 | Giới hạn truy cập tới origin: <br>&emsp; + Đọc cách origin access control thay cho việc mở công khai bucket <br>&emsp; + Áp dụng bucket policy chỉ cấp quyền cho distribution <br>&emsp; + Xác nhận URL trực tiếp của bucket bị từ chối còn distribution vẫn phục vụ <br>&emsp; + Phân biệt lỗi 403 từ S3 với lỗi 403 từ CloudFront | 30/09/2026 | 30/09/2026 | [CloudFront với origin là S3 bucket](https://000094.awsfcaj.com/) |
| 4 | Kiểm thử cơ chế cache: <br>&emsp; + Đọc các response header cho biết cache hit hay cache miss <br>&emsp; + Gọi cùng một object hai lần và so sánh hai phản hồi <br>&emsp; + Sửa object và quan sát nội dung cũ vẫn được trả về cho tới khi hết TTL <br>&emsp; + Tạo invalidation và xác nhận nội dung mới được phục vụ | 01/10/2026 | 01/10/2026 | [CloudFront với origin là S3 bucket](https://000094.awsfcaj.com/) |
| 5 | Rà soát và dọn tài nguyên: <br>&emsp; + Vẽ đường đi user → CloudFront → S3 và gọi tên từng thành phần <br>&emsp; + Ghi lại lỗi nào thuộc về bucket và lỗi nào thuộc về distribution <br>&emsp; + Tắt rồi xoá distribution, sau đó làm trống và xoá bucket <br>&emsp; + Xác nhận không còn version object nào bị tính phí | 02/10/2026 | 02/10/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/1-explore/) |

### Cấu hình đã thực hiện

| Dịch vụ | Cấu hình chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon S3 | Một bucket bật versioning; các object HTML, CSS và ảnh dưới một prefix; vẫn bật Block Public Access | ap-southeast-1 | Dung lượng và số request nằm trong free tier |
| Amazon CloudFront | Một distribution với origin là bucket; origin access control; cache policy mặc định | Global | Nằm trong free tier với lượng request của bài lab; dùng một invalidation |
| Bucket policy | Chỉ cấp quyền cho service principal của distribution, kèm điều kiện theo ARN của distribution | ap-southeast-1 | Không phát sinh chi phí |

### Kiến thức đã học và kết quả thực hành

#### Lưu trữ với Amazon S3

Bucket chứa các object, và một object là dữ liệu tệp kèm metadata, được xác định bằng object key. Học được rằng key là một chuỗi phẳng và prefix chỉ là quy ước bên trong chuỗi đó chứ không phải thư mục thật, nên liệt kê theo prefix mới là cách duyệt một bucket.

So sánh các storage class và hiểu lựa chọn là sự đánh đổi giữa giá lưu trữ với chi phí hoặc độ trễ khi lấy dữ liệu, nên nó phụ thuộc vào tần suất đọc chứ không phụ thuộc kích thước tệp. Bật versioning và quan sát được việc ghi đè tạo ra một version mới trong khi version cũ vẫn được lưu và vẫn bị tính phí — chi tiết khiến một bucket có versioning tốn hơn vẻ ngoài của nó.

#### Amazon CloudFront và origin

CloudFront phục vụ nội dung từ edge location gần người dùng và chỉ lấy từ origin khi không có bản cache phù hợp. Đã tạo distribution với bucket làm origin và so sánh hai đường request: URL của bucket đi thẳng tới nơi lưu trữ, còn tên miền của distribution đi tới edge location gần nhất trước.

Hiểu distribution còn mang lại gì ngoài độ trễ: nó cung cấp HTTPS trên tên miền của chính nó, điều mà S3 static hosting không có, và đây cũng là lớp cấu hình cache, giới hạn truy cập và trang lỗi tuỳ biến.

#### Giới hạn truy cập tới origin

Đã áp dụng origin access control để bucket chỉ cấp quyền cho distribution, vẫn giữ Block Public Access ở trạng thái bật. Xác nhận URL trực tiếp của bucket bị từ chối còn distribution vẫn phục vụ bình thường. Hiểu vì sao thứ tự này quan trọng: mở công khai bucket là cách dễ nhất để distribution chạy được và là thứ khó thu hồi nhất về sau.

Đã học cách đọc xem lớp nào từ chối request. Lỗi 403 kèm nội dung XML của S3 là do bucket, nghĩa là policy chưa đúng; lỗi 403 do CloudFront hiển thị nghĩa là request bị từ chối trước khi tới origin.

#### Cache và đường đi của request

Cache hit là request được trả lời ngay tại edge location; cache miss là request mà CloudFront phải lấy từ origin. Đã đọc các response header cho biết trường hợp nào xảy ra và xác nhận request thứ nhất khác request thứ hai cho cùng một object.

Đã sửa một object trong bucket và quan sát edge tiếp tục trả về bản cũ cho tới khi hết TTL, sau đó tạo invalidation và thấy nội dung mới được phục vụ ngay. Rút ra hệ quả thực tế: thời gian cache quyết định bao lâu thì bản cập nhật hiển thị, còn invalidation là cách can thiệp thủ công chứ không phải cơ chế thường dùng. Với nội dung đổi thường xuyên, đặt tên tệp theo phiên bản mới là cách phù hợp.

Đã lần được toàn bộ đường đi: người dùng gọi tên miền của distribution, edge location trả lời từ cache hoặc lấy từ bucket, và bucket chỉ trả lời những request được distribution đó ký.

### Vấn đề gặp phải và cách xử lý

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Distribution trả về AccessDenied kèm nội dung lỗi của S3 | Bucket policy chưa cấp quyền cho distribution | Áp dụng policy của origin access control rồi thử lại |
| Tên miền của distribution chưa phản hồi lúc đầu | Distribution vẫn đang ở trạng thái deploying | Chờ tới trạng thái deployed thay vì sửa cấu hình |
| Object đã sửa nhưng vẫn trả về nội dung cũ | Bản cache chưa hết TTL | Tạo invalidation, và ghi lại cách đặt tên tệp theo phiên bản là giải pháp tốt hơn |
| Không xoá được bucket | Versioning còn giữ các version trước của object | Xoá các version của object rồi mới xoá bucket |

### Dọn dẹp tài nguyên

- [x] Đã tắt distribution, chờ deploy xong rồi xoá
- [x] Đã xoá toàn bộ version và delete marker của object trong bucket
- [x] Đã xoá bucket và xác nhận tên bucket được giải phóng
- [x] Đã xác nhận không còn chi phí invalidation hay request nào tồn đọng

### Tài liệu bổ sung

* [Amazon S3 — Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html): tra cứu bucket, object và key.
* [Amazon S3 — Using Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html): tra cứu những gì còn lại sau khi ghi đè.
* [CloudFront — How It Works](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html): tra cứu origin, edge location và cache.
* [CloudFront — Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html): tra cứu cách giới hạn bucket chỉ cho một distribution.
