# Amazon Simple Queue Service

## Giới thiệu

Amazon Simple Queue Service (SQS) là dịch vụ hàng đợi tin nhắn được quản lý bởi AWS, cho phép tách riêng các thành phần của hệ thống phân tán. Thay vì gọi trực tiếp từ service này sang service khác, các thành phần gửi tin nhắn vào hàng đợi và những thành phần khác lấy tin nhắn từ đó để xử lý. Cách tiếp cận này giảm sự phụ thuộc chặt chẽ giữa các dịch vụ, cho phép hệ thống mở rộng quy mô một cách độc lập.

SQS cung cấp hai loại hàng đợi chính. Standard queue đảm bảo at-least-once delivery, có nghĩa một tin nhắn có thể được gửi nhiều lần, nhưng không bị mất. FIFO queue (First-In-First-Out) đảm bảo xử lý chính xác một lần và duy trì thứ tự tin nhắn, tuy nhiên hiệu năng thấp hơn Standard queue. Đề tài sử dụng Standard queue vì tôpô hai hàng đợi không yêu cầu đảm bảo thứ tự toàn cục.

## Năng lực chính

Visibility timeout là cơ chế giúp ngăn chặn xử lý tin nhắn trùng lặp. Khi consumer nhận tin nhắn từ hàng đợi, tin nhắn đó vẫn nằm trong hàng đợi nhưng trở nên vô hình với các consumer khác trong khoảng thời gian được chỉ định (mặc định 30 giây). Consumer có thời gian này để xử lý và xóa tin nhắn. Nếu không xóa trước khi timeout hết hạn, tin nhắn trở nên hiển thị lại và consumer khác có thể nhận được nó.

Event Source Mapping (ESM) kết nối SQS trực tiếp với AWS Lambda. ESM tự động lấy tin nhắn từ hàng đợi theo lô (batch) và gọi hàm Lambda. Tuy nhiên, ESM chỉ xử lý tin nhắn khớp với điều kiện lọc. Nếu tin nhắn không khớp, ESM sẽ xóa nó mà không để consumer khác có cơ hội xử lý. Tính chất này quan trọng trong thiết kế tôpô Fluxion.

Dead Letter Queue (DLQ) là hàng đợi đích cho những tin nhắn không được xử lý thành công. Khi consumer nhận tin nhắn và xử lý thất bại, SQS sẽ đặt lại tin nhắn vào hàng đợi gốc. Nếu tin nhắn được nhận lại thất bại nhiều lần vượt quá ngưỡng maxReceiveCount, SQS sẽ tự động chuyển tin nhắn đó sang DLQ để phân tích và gỡ lỗi. maxReceiveCount chỉ định số lần tối đa consumer có thể nhận tin nhắn trước khi nó được gửi đến DLQ. Đặt giá trị này quá thấp có thể loại bỏ message do lỗi tạm thời, còn đặt quá cao làm tăng độ trễ phát hiện lỗi dai dẳng.

SQS đảm bảo at-least-once delivery cho Standard queue, nhưng không đảm bảo chỉ một lần. Tin nhắn có thể được gửi lại nếu consumer gặp sự cố trước khi xóa. Batch processing cho phép nhận và xử lý nhiều tin nhắn cùng lúc, giảm số lần gọi API và cải thiện hiệu năng.

## Vai trò trong đề tài

Fluxion sử dụng kiến trúc hướng sự kiện với hai hàng đợi SQS riêng biệt thay vì một hàng đợi duy nhất. Hàng đợi `fluxion-action-processor` nhận action từ GraphQL resolver và DPC HTTP checkin endpoint, được xử lý bởi dịch vụ processor Lambda. Hàng đợi `fluxion-action-checkin` nhận các action SYSTEM từ processor (ví dụ REGISTER) để được xử lý bởi dịch vụ checkin Lambda.

Lý do tách thành hai hàng đợi: sử dụng một hàng đợi với Event Source Mapping lọc theo nội dung tin nhắn không hoạt động độc lập. Khi dùng lọc ESM, nếu tin nhắn không khớp điều kiện của một ESM, nó sẽ bị xóa trước khi ESM khác có cơ hội lấy và xử lý. Tách thành hai hàng đợi đảm bảo mỗi loại action được định tuyến tới đúng consumer mà không phải lo ngại về xung đột lọc.

Cả hai hàng đợi chia sẻ một Dead Letter Queue chung với maxReceiveCount=3. Nếu một tin nhắn thất bại ba lần liên tiếp, nó sẽ được chuyển sang DLQ để phân tích. Giá trị ba này cân bằng giữa khả năng chịu lỗi tạm thời (như gián đoạn mạng ngắn) và phát hiện nhanh những lỗi cố định không thể khắc phục tự động.

Kiến trúc hai hàng đợi này cho phép Fluxion hỗ trợ xử lý không đồng bộ, giảm coupling giữa resolver, checkin, và processor service. Mỗi service có thể được mở rộng quy mô hoặc cập nhật độc lập mà không ảnh hưởng đến các service khác.

## Nguồn

- AWS Simple Queue Service Developer Guide. Truy cập 29/05/2026. https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
- Using dead-letter queues in Amazon SQS. Truy cập 29/05/2026. https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon SQS visibility timeout. Truy cập 29/05/2026. https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html
