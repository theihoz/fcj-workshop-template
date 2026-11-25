---
title: "Worklog Tuần 23"
date: 2027-02-22
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

### Mục tiêu tuần 23

Tìm hiểu chương Container Services: triển khai container bằng Amazon Lightsail Containers ở đầu đơn giản của thang độ phức tạp, và chạy workload trên Amazon EKS ở đầu còn lại. Tuần này đặt phần ECS của tuần 20 vào giữa hai lựa chọn và làm rõ căn cứ để chọn giữa chúng.

### Công việc trong tuần

| Buổi | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu chính |
| --- | --- | --- | --- | --- |
| 1 | Triển khai bằng Lightsail Containers: <br>&emsp; + Tạo container service và chọn mức capacity <br>&emsp; + Triển khai image của tuần 20 kèm endpoint công khai <br>&emsp; + Đặt biến môi trường và đọc các version của bản triển khai <br>&emsp; + Đọc những gì service cung cấp sẵn mà không cần cấu hình | 22/02/2027 | 22/02/2027 | [Bắt đầu với Amazon Lightsail Containers](https://000046.awsfcaj.com/) |
| 2 | Tạo cluster EKS: <br>&emsp; + Đọc sự phân tách giữa control plane và data plane <br>&emsp; + Tạo cluster và một managed node group <br>&emsp; + Cấu hình quyền truy cập cho kubectl và đọc đường xác thực <br>&emsp; + Kiểm tra các system pod và các node của cluster | 23/02/2027 | 23/02/2027 | [Bắt đầu với Amazon EKS](https://000126.awsfcaj.com/) |
| 3 | Triển khai workload trên Kubernetes: <br>&emsp; + Viết manifest cho Deployment và Service <br>&emsp; + Apply manifest và đọc các pod cùng endpoint tạo ra <br>&emsp; + Phơi ứng dụng qua một service kiểu load balancer <br>&emsp; + Scale deployment và quan sát pod được xếp lịch | 24/02/2027 | 24/02/2027 | [Bắt đầu với Amazon EKS](https://000126.awsfcaj.com/) |
| 4 | Nối Kubernetes với danh tính AWS: <br>&emsp; + Đọc cách một service account được map tới một IAM role <br>&emsp; + Cấp cho một pod quyền đọc một bucket S3 <br>&emsp; + Xác nhận pod không dùng service account đó bị từ chối <br>&emsp; + Đọc các tuỳ chọn autoscaling của cluster | 25/02/2027 | 25/02/2027 | [Bắt đầu với Amazon EKS](https://000126.awsfcaj.com/) |
| 5 | Tổng hợp và dọn tài nguyên: <br>&emsp; + So sánh Lightsail Containers, ECS và EKS về khả năng kiểm soát, công sức và chi phí <br>&emsp; + Ghi lại tình huống nào biện minh cho từng lựa chọn <br>&emsp; + Xoá các service Kubernetes, node group và cluster <br>&emsp; + Xác nhận các load balancer do Kubernetes tạo đã được xoá | 26/02/2027 | 26/02/2027 | [Container Services](https://cloudjourney.awsfcaj.com/5-container/) |

### Cấu hình đã thực hiện

| Dịch vụ | Thiết lập chính | Region | Ghi chú chi phí |
| --- | --- | --- | --- |
| Lightsail Containers | Một container service ở mức capacity nhỏ nhất; endpoint công khai có health check | ap-southeast-1 | Giá cố định theo tháng theo mức capacity; đã xoá cuối tuần |
| Amazon EKS | Một cluster với managed node group gồm hai instance t3.medium | ap-southeast-1 | Tính phí theo giờ cho control plane cộng phí các node; là chi phí chính của tuần |
| Workload Kubernetes | Một Deployment, một Service kiểu ClusterIP, một Service kiểu LoadBalancer | ap-southeast-1 | Service kiểu LoadBalancer tạo ra một load balancer có phát sinh phí |
| IAM roles for service accounts | Đã gắn OIDC provider; một role được service account tin cậy | Global | Không phát sinh phí |
| Amazon S3 | Một bucket dùng để kiểm chứng phân quyền ở mức pod | ap-southeast-1 | Nằm trong free tier |

### Kiến thức và kỹ năng đạt được

#### Lightsail Containers ở đầu đơn giản

Đã nắm được container service của Lightsail che hoàn toàn phần cluster: capacity được chọn theo một mức, endpoint và chứng chỉ đều có sẵn, và một lần triển khai là một version của service chứ không phải một tập tài nguyên. Giải thích được vì sao mô hình giá đi theo thiết kế đó, là một khoản cố định hằng tháng theo mức capacity thay vì tính phí tài nguyên theo giây.

Nêu được những gì phải đánh đổi: không kiểm soát được việc xếp chỗ, không có cluster để dùng chung với workload khác, và không diễn đạt được các chi tiết về mạng và scaling mà ECS hay EKS cho phép. Với một container nhỏ đơn lẻ thì đây là ưu điểm chứ không phải hạn chế.

#### Kiến trúc EKS và quyền truy cập

Đã nắm được sự phân tách giữa control plane do AWS quản lý và tính phí theo giờ, và data plane gồm các node chạy workload và được tính phí như instance. Giải thích được vì sao một cluster EKS luôn có mức chi phí sàn bất kể workload, đây là lý do chính khiến nó không phải lựa chọn mặc định cho một ứng dụng nhỏ.

Đã cấu hình quyền truy cập cho kubectl và nắm được việc xác thực đi qua danh tính AWS còn việc phân quyền được quyết định bên trong cluster, nên truy cập đòi hỏi cả một danh tính AWS và một phần map bên trong Kubernetes. Việc tách được hai phần này là điều giúp chẩn đoán lần truy cập thất bại đầu tiên.

#### Các đối tượng Kubernetes cho một workload

Đã viết manifest Deployment và Service, nắm được sự phân chia trách nhiệm: Deployment duy trì số lượng pod replica, còn Service cung cấp một địa chỉ ổn định phía trước các pod đó. Liên hệ được trực tiếp với tuần 20, vì một ECS service gộp cả hai vai trò trong một đối tượng duy nhất.

Đã phơi ứng dụng bằng service kiểu LoadBalancer và nắm được điều này khiến Kubernetes tạo ra một load balancer thật trong tài khoản, đó là lý do xoá tài nguyên cluster sai thứ tự sẽ để lại một load balancer vẫn đang tính phí.

#### Phân quyền AWS ở mức pod

Đã nắm được IAM roles for service accounts cấp cho mỗi pod một danh tính AWS riêng thông qua OIDC provider của cluster, thay vì mọi pod đều thừa hưởng role của node. Đã cấp cho một pod quyền đọc một bucket và xác nhận pod không dùng service account đó bị từ chối.

Giải thích được vì sao điều này quan trọng trên một cluster dùng chung: nếu không có nó, mọi pod trên node đều dùng được quyền của role gắn trên node, nên role của node trở thành mức trần phân quyền cho mọi workload được xếp lên node đó.

#### Chọn giữa ba lựa chọn

Đã ghi lại phần so sánh: Lightsail Containers cho một container nhỏ đơn lẻ nơi tính đơn giản và chi phí dự đoán được là yếu tố chính, ECS cho workload container theo hướng AWS-native nơi nền tảng nên đứng ngoài đường, và EKS khi bản thân Kubernetes là yêu cầu, dù vì tính di động, vì công cụ sẵn có hay vì các thành phần trong hệ sinh thái. Nắm được mức chi phí sàn và diện vận hành của EKS chỉ đáng khi có một lý do cụ thể cần tới Kubernetes.

### Vấn đề gặp phải và cách xử lý

| Triệu chứng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| kubectl trả về lỗi phân quyền sau khi tạo cluster | Danh tính AWS đã xác thực nhưng chưa được map bên trong cluster | Thêm danh tính vào cấu hình truy cập của cluster |
| Các pod nằm mãi ở trạng thái pending | Node group không đủ năng lực cho lượng tài nguyên pod yêu cầu | Giảm resource request của pod và xác nhận pod được xếp lịch |
| Service kiểu LoadBalancer nằm mãi ở pending, không có địa chỉ | Các subnet thiếu tag mà controller yêu cầu | Thêm tag cần thiết cho subnet, sau đó load balancer được tạo |
| Một pod không đọc được bucket dù role đã tồn tại | Pod không dùng service account được annotate với role đó | Đặt service account trong phần spec của pod |
| Một load balancer vẫn tính phí sau khi cluster đã bị xoá | Cluster bị xoá trước service kiểu LoadBalancer | Xoá load balancer mồ côi và ghi lại đúng thứ tự xoá |

### Dọn tài nguyên

- [x] Đã xoá service kiểu LoadBalancer của Kubernetes trước khi xoá cluster
- [x] Đã xoá Deployment và các service Kubernetes còn lại
- [x] Đã xoá managed node group rồi xoá EKS cluster
- [x] Đã xoá IAM role và phần gắn OIDC provider
- [x] Đã xoá container service của Lightsail
- [x] Đã xác nhận không còn load balancer nào trong tài khoản

### Tài liệu bổ sung

* [EKS — Kiến trúc cluster](https://docs.aws.amazon.com/eks/latest/userguide/clusters.html): tra cứu sự phân tách control plane và node.
* [EKS — Quyền truy cập cluster](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html): tra cứu xác thực so với phân quyền.
* [EKS — IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html): tra cứu danh tính ở mức pod.
* [Lightsail — Container Service](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services.html): tra cứu các mức capacity và cách triển khai.
