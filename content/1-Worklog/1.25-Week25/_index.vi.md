---
title: "Worklog Tuần 25"
date: 2027-03-08
weight: 25
chapter: false
pre: " <b> 1.25. </b> "
---

### Mục tiêu tuần 25

Thực hiện chương Dữ liệu và Phân tích: dựng data lake trên S3, lập catalogue bằng AWS Glue, truy vấn bằng Amazon Athena và trình bày kết quả trên Amazon QuickSight. Tuần này biến phần lưu trữ đã dùng ở các tuần trước thành thứ có thể truy vấn được mà không cần đưa dữ liệu vào một cơ sở dữ liệu.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Bố trí data lake: <br>&emsp; + Tạo các prefix raw, processed và curated trong một bucket <br>&emsp; + Nạp một tập dữ liệu mẫu vào vùng raw <br>&emsp; + Chọn cách phân vùng theo ngày <br>&emsp; + Đọc mô hình các vùng và vì sao dữ liệu raw được giữ nguyên | 08/03/2027 | 08/03/2027 | [Dựng Data Lake trên AWS](https://000035.awsfcaj.com/) |
| 2 | Lập catalogue và chuyển đổi: <br>&emsp; + Chạy Glue crawler và đọc schema bảng được suy ra <br>&emsp; + Sửa một cột bị suy ra sai kiểu dữ liệu <br>&emsp; + Viết Glue job chuyển CSV sang Parquet trong vùng processed <br>&emsp; + So sánh kích thước tệp và lượng dữ liệu quét trước và sau | 09/03/2027 | 09/03/2027 | [Dựng Data Lake với dữ liệu của bạn](https://000070.awsfcaj.com/) |
| 3 | Truy vấn bằng Athena: <br>&emsp; + Đặt nơi lưu kết quả truy vấn và chạy các truy vấn đầu tiên <br>&emsp; + So sánh cùng một truy vấn trên CSV và trên Parquet <br>&emsp; + Thêm partition và xác nhận partition pruning trong thống kê quét <br>&emsp; + Tạo một view cho vùng curated | 10/03/2027 | 10/03/2027 | [Các dịch vụ phân tích dữ liệu trên AWS](https://000072.awsfcaj.com/) |
| 4 | Dựng dashboard: <br>&emsp; + Kết nối QuickSight tới Athena và nhập một dataset <br>&emsp; + Dựng các biểu đồ trả lời ba câu hỏi đã nêu <br>&emsp; + So sánh chế độ direct query với bộ lưu trong bộ nhớ <br>&emsp; + Đọc phân quyền dataset và row-level security | 11/03/2027 | 11/03/2027 | [Bắt đầu với Amazon QuickSight](https://000073.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + Ghi lại khác biệt chi phí giữa truy vấn trên CSV và trên Parquet <br>&emsp; + Ghi lại cách bố trí thành quy ước dùng lại được <br>&emsp; + Xoá dataset QuickSight, các Glue job và crawler <br>&emsp; + Làm trống nơi lưu kết quả truy vấn và bucket của data lake | 12/03/2027 | 12/03/2027 | [Dữ liệu và Phân tích](https://cloudjourney.awsfcaj.com/6-dataandanalytic/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Amazon S3 | Một bucket với prefix raw, processed, curated; phân vùng theo ngày; Parquet ở vùng processed | ap-southeast-1 | Tính phí theo lớp lưu trữ; Parquet giảm đáng kể dung lượng lưu |
| AWS Glue | Một crawler tắt lịch sau lần chạy đầu; một ETL job chuyển sang Parquet | ap-southeast-1 | Crawler và job tính phí theo giờ của data processing unit |
| Amazon Athena | Workgroup có nơi lưu kết quả và giới hạn dung lượng quét cho mỗi truy vấn | ap-southeast-1 | Tính phí theo terabyte quét; giới hạn quét giúp chặn một truy vấn vượt tầm |
| Amazon QuickSight | Một author user; một dataset trên Athena; một dashboard với ba biểu đồ | ap-southeast-1 | Tính phí theo người dùng mỗi tháng; đã huỷ cuối tuần |
| AWS Glue Data Catalog | Một database với các bảng cho vùng raw và processed | ap-southeast-1 | Miễn phí dưới ngưỡng số object được lưu |

### Kiến thức và kỹ năng đạt được

#### Bố trí data lake và mô hình các vùng

Đã nắm được mô hình các vùng: raw giữ dữ liệu đúng như lúc nhận để có thể xử lý lại, processed giữ bản đã chuyển đổi và làm sạch, còn curated giữ phần mà người dùng truy vấn. Giải thích được vì sao vùng raw không bao giờ bị sửa, vì một lỗi trong bước chuyển đổi chỉ khắc phục được nếu bản gốc còn nguyên.

Đã chọn cách phân vùng theo ngày và nắm được chính cách bố trí làm cho truy vấn trở nên rẻ: một truy vấn lọc theo cột phân vùng chỉ đọc các prefix khớp, còn cùng truy vấn đó trên bố trí không phân vùng sẽ đọc toàn bộ.

#### Lập catalogue và chi phí của định dạng tệp

Đã chạy crawler và nắm được catalogue là phần metadata phủ trên các tệp, nên bảng là một mô tả về dữ liệu đang nằm tại chỗ chứ không phải một bản sao của dữ liệu, đây là khác biệt cốt lõi so với việc nạp vào một cơ sở dữ liệu. Đã sửa một cột bị suy ra sai kiểu và nắm được việc suy luận chỉ là điểm khởi đầu cần được soát lại, vì một cột số bị đọc thành văn bản sẽ âm thầm làm sai các phép tổng hợp.

Đã chuyển CSV sang Parquet và đo kết quả: định dạng dạng cột lưu từng cột riêng kèm nén, nên một truy vấn chỉ đọc vài cột sẽ quét một phần nhỏ dữ liệu. Nêu được hệ quả về chi phí một cách trực tiếp, vì Athena tính phí theo số byte quét, nên việc chọn định dạng thay đổi giá của mọi truy vấn sau này.

#### Truy vấn bằng Athena

Đã đặt nơi lưu kết quả và nắm được mọi truy vấn đều ghi output trở lại S3, nên vị trí đó tích tụ tệp và cần một lifecycle rule. Đã so sánh cùng một truy vấn trên CSV và Parquet, đọc thống kê quét để xác nhận khác biệt thay vì chỉ phỏng đoán.

Đã thêm partition và xác nhận pruning trong phần thống kê, nắm được một partition chỉ phát huy tác dụng khi truy vấn lọc theo cột phân vùng, nên cách bố trí phải khớp với các truy vấn dự kiến. Đã tạo một view và hiểu đó là một truy vấn được lưu lại chứ không phải dữ liệu được lưu lại.

#### Trình bày dữ liệu và kiểm soát truy cập

Đã kết nối QuickSight tới Athena và dựng biểu đồ cho ba câu hỏi đã nêu, rút ra cần xác định câu hỏi trước khi dựng biểu đồ để hình ảnh trả lời được điều gì đó thay vì trưng ra mọi thứ có sẵn.

Đã so sánh direct query, đọc qua Athena ở mỗi lần làm mới, với bộ lưu trong bộ nhớ, nạp một bản sao để tương tác nhanh hơn nhưng đổi lại độ mới của dữ liệu. Đã đọc row-level security và giải thích được vì sao nó thuộc về dataset chứ không thuộc về biểu đồ, vì giới hạn ở một hình ảnh vẫn để lộ dữ liệu bên dưới.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| Crawler tạo một bảng cho mỗi tệp thay vì một bảng cho cả tập dữ liệu | Các tệp nằm trực tiếp ở gốc bucket thay vì trong một prefix chung | Sắp lại các tệp dưới một prefix duy nhất rồi chạy lại crawler |
| Phép tổng hợp trên một cột số thất bại | Crawler đã suy ra cột đó là kiểu chuỗi | Sửa lại kiểu dữ liệu của cột trong bảng catalogue |
| Truy vấn Athena đầu tiên bị từ chối | Workgroup chưa cấu hình nơi lưu kết quả truy vấn | Đặt nơi lưu kết quả rồi chạy lại truy vấn |
| Một truy vấn đã phân vùng vẫn quét toàn bộ tập dữ liệu | Truy vấn lọc theo một cột không phải cột phân vùng | Viết lại truy vấn để lọc theo cột phân vùng |
| QuickSight không đọc được dataset | QuickSight thiếu quyền trên bucket và trên nơi lưu kết quả | Cấp quyền cho cả hai trong phần thiết lập bảo mật của QuickSight |

### Dọn tài nguyên

- [x] Đã xoá dashboard, dataset và huỷ đăng ký author của QuickSight
- [x] Đã xoá Glue job, crawler và database trong catalogue
- [x] Đã làm trống nơi lưu kết quả truy vấn của Athena
- [x] Đã làm trống và xoá bucket của data lake
- [x] Đã ghi lại khác biệt dung lượng quét đo được giữa CSV và Parquet
- [x] Đã xác nhận không còn lần chạy Glue job nào được hẹn lịch

### Tài liệu bổ sung

* [Data Lake trên AWS — Các vùng](https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/data-lake-zones.html): tra cứu mô hình raw, processed và curated.
* [Athena — Định dạng dạng cột](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html): tra cứu Parquet và việc giảm dung lượng quét.
* [Athena — Phân vùng](https://docs.aws.amazon.com/athena/latest/ug/partitions.html): tra cứu partition pruning.
* [QuickSight — Row-Level Security](https://docs.aws.amazon.com/quicksight/latest/user/restrict-access-to-a-data-set-using-row-level-security.html): tra cứu cách giới hạn ở mức dataset.
