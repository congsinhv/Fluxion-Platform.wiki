# AWS Lambda: Nền tảng tính toán không máy chủ cho Fluxion

## Giới thiệu

AWS Lambda là dịch vụ tính toán thuộc hệ sinh thái AWS cho phép chạy code mà không cần quản lý cơ sở hạ tầng máy chủ. Nó thực hiện mô hình Function as a Service (FaaS), trong đó đơn vị triển khai là một hàm xử lý thay vì một máy chủ thường trực. Lambda tự động mở rộng hay thu hẹp dung lượng khi nhu cầu thay đổi, áp dụng mô hình trả tiền theo lượng dùng (pay-per-use): người dùng chỉ chi trả cho thời gian thực thi code cộng với số lần gọi hàm. Kiến trúc này loại bỏ chi phí vận hành máy chủ vật lý hoặc ảo, giúp doanh nghiệp tập trung vào logic kinh doanh thay vì quản trị cơ sở hạ tầng.

## Năng lực chính

### Mô hình gọi hàm (Invocation Models)

Lambda hỗ trợ ba mô hình gọi hàm chính: đồng bộ (synchronous), không đồng bộ (asynchronous) và ánh xạ nguồn sự kiện (event source mapping). Gọi hàm đồng bộ lợi thế với các ứng dụng tương tác, khi người gọi chờ kết quả trả về ngay lập tức, điển hình như các yêu cầu API Gateway hay AppSync. Gọi hàm không đồng bộ phù hợp với công việc xử lý nền (background job), khi yêu cầu được tiếp nhận nhưng kết quả không cần phải trả về tức thì. Ánh xạ nguồn sự kiện cho phép Lambda tiêu thụ tin nhắn từ các dịch vụ hàng đợi (SQS, Amazon MSK) hoặc stream (Kinesis, DynamoDB), tự động đọc và gọi hàm với từng lô sự kiện theo cấu hình batch size và batching window.

### Môi trường thực thi và quản lý vòng đời

Mỗi lần hàm được gọi, Lambda khởi tạo một "execution environment" chứa runtime ngôn ngữ (Python, Node.js, Java, v.v.), các layer code đính kèm, extensions giám sát, cùng code người dùng. Vòng đời bao gồm pha "Init" (khởi tạo môi trường, chạy code toàn cục) và pha "Invoke" (chạy handler hàm). Các môi trường execution có thể được tái sử dụng cho lệnh gọi tiếp theo nếu có, cơ chế giúp giảm độ trễ startup.

### Cold start và Provisioned Concurrency

Cold start xảy ra khi Lambda phải khởi tạo một môi trường thực thi mới do không có môi trường rảnh rỗi sẵn. Quá trình này (khoảng 100 đến 1000 millisecond tùy runtime) gây độ trễ bổ sung so với lệnh gọi tiếp theo dùng môi trường đã sẵn có (warm start). Để giảm thiểu ảnh hưởng, Lambda cung cấp Provisioned Concurrency, cho phép người dùng cấp trước một số lượng môi trường thực thi sẵn và khởi tạo sẵn, chúng luôn sẵn sàng xử lý request mà không phải chờ khởi tạo. Tính năng này phù hợp với ứng dụng yêu cầu độ trễ thấp ổn định, nhưng phát sinh chi phí bổ sung vì môi trường này duy trì liên tục dù có hay không được dùng.

### Layers và tái sử dụng mã

Layers cho phép gói thư viện chung, dependencies hay hàm hỗ trợ và chia sẻ chúng giữa nhiều Lambda function mà không cần copy code. Mỗi layer là một tệp ZIP tách biệt, được Lambda ghép vào môi trường thực thi. Điều này thuận tiện cho bảo trì vì khi cập nhật một dependency dùng chung chỉ cần đổi layer một lần.

### Tích hợp IAM và bảo mật

Lambda sử dụng execution role (vai trò IAM) để xác định quyền hạn. Mỗi hàm gắn với một role, role này định nghĩa những dịch vụ AWS nào hàm được phép gọi (RDS, DynamoDB, SQS, v.v.) qua policy. Tách biệt quyền này từ code cho phép kiểm soát truy cập đúng tại cấp độ cơ sở hạ tầng mà không cần mã hóa secret vào code.

## Vai trò trong đề tài Fluxion

### Lý do chọn Lambda

Ba service Fluxion (resolver, processor, checkin) đều chạy trên Lambda vì các lý do kinh tế và kiến trúc: thứ nhất, chi phí vận hành giảm đáng kể vì không phải cấp phát hoặc quản lý server cố định; khi tải cao, Lambda tự động thêm instance; khi tải thấp, chi phí gần như bằng không. Thứ hai, kiến trúc event-driven tự nhiên phù hợp với mô hình SQS consumer (processor, checkin) và direct Lambda resolver (resolver). Thứ ba, độ sẵn sàng cao đạt được bởi AWS quản lý toàn bộ infrastructure, failover, scaling tự động.

### Tác động của Cold start

Cold start ảnh hưởng quan trọng đến độ trễ lệnh điều khiển, đặc biệt là các action yêu cầu đáp ứng tức thì (ACTIVATE, LOCK, UNLOCK gửi FCM). Khi dùng on-demand concurrency mặc định, nếu không có môi trường sẵn, ba service phải chờ khoảng vài trăm millisecond để khởi tạo. Có một số hướng giảm thiểu. Trước hết, cần đánh giá thời gian nhàn rỗi giữa các yêu cầu để quyết định có nên cấp Provisioned Concurrency cho resolver, vốn xử lý yêu cầu từ phía quản trị, hay không. Tiếp theo, nên tối ưu hóa phần code khởi tạo toàn cục bằng cách đưa các import nặng và việc tạo client ra ngoài handler để tái sử dụng giữa các lần gọi warm. Cuối cùng, nên giám sát các chỉ số CloudWatch như ConcurrentExecutions và Duration nhằm nhận biết hành vi cold start trong vận hành.

### Mô hình tự chứa từng service

Mỗi Lambda function (resolver, processor, checkin) sở hữu bản sao riêng của code chung: config.py, constants.py, models.py, db.py, errors.py, sqs_client.py. Mặc dù có vẻ trùng lặp, thiết kế này cho phép mỗi service deploy độc lập mà không phải quản lý shared volume hoặc package chung, giảm độ phức tạp bundling CDK Docker. Khi cập nhật logic chung (ví dụ database connection string), phải cập nhật trong mọi bản sao.

## Nguồn

- [AWS Lambda Documentation - Welcome](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) (truy cập 29/05/2026)
- [AWS Lambda - How Lambda processes records from stream and queue-based event sources](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html) (truy cập 29/05/2026)
- [AWS Lambda - Configuring provisioned concurrency for a function](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) (truy cập 29/05/2026)