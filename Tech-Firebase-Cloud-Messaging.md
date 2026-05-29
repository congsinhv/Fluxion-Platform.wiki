# Firebase Cloud Messaging: Kiến trúc gửi thông báo đẩy cho Android DPC

## Giới thiệu

Firebase Cloud Messaging (FCM) là dịch vụ gửi thông báo đẩy của Google, hỗ trợ các nền tảng di động, web và desktop. Trong ngữ cảnh Fluxion, FCM đóng vai trò là lớp truyền thông hiệu quả giữa máy chủ MDM và các thiết bị Android do công ty quản lý thông qua DPC. Dịch vụ này cung cấp cơ chế gửi tín hiệu đánh thức đến thiết bị ở trạng thái hoạt động hoặc tiết kiệm pin, cho phép máy chủ thông báo ngay tức thì rằng có lệnh chờ xử lý mà không cần duy trì kết nối TCP liên tục.

## Năng lực chính

FCM hỗ trợ hai loại thông báo có đặc tính khác nhau. Thông báo hiển thị (notification message) được hệ thống Android xử lý tự động, hiển thị dưới dạng biểu tượng và tiêu đề trong thanh thông báo, thích hợp cho thông tin gửi tới người dùng. Thông báo dữ liệu (data message) chuyển toàn bộ dữ liệu cho ứng dụng xử lý theo logic riêng, không có giao diện mặc định, thích hợp cho lệnh điều khiển thiết bị hoặc dữ liệu chuyên dụng.

Vòng đời token đăng ký (registration token) là khía cạnh quan trọng của quản lý định tuyến FCM. Mỗi thiết bị khi cài đặt ứng dụng hoặc khi xóa dữ liệu ứng dụng sẽ được cấp một token mới. Ứng dụng phải triển khai hàm onNewToken() để phát hiện khi token thay đổi và gửi token hiện tại về máy chủ. Thiết bị có thể gọi getToken() bất kỳ lúc nào để truy xuất token hiện tại.

Độ tin cậy gửi của FCM là best-effort (nỗ lực tối đa), không phải đảm bảo tuyệt đối. Google mục tiêu là gửi mọi thông báo nhưng có những tình huống không thể tránh như thiết bị ở chế độ Doze hoặc ứng dụng bị buộc dừng. Với thiết bị sử dụng hệ điều hành Android chuẩn (từ Google), FCM có tỷ lệ gửi cao, nhưng trên các thiết bị được tùy chỉnh hoặc khi ứng dụng buộc dừng, khả năng gửi giảm đáng kể.

Chế độ tiết kiệm pin (Doze mode) trên Android hạn chế hoạt động nền để tiết kiệm năng lượng. Thông báo ưu tiên bình thường bị hoãn đến cửa sổ bảo trì khi thiết bị ở Doze. Thông báo ưu tiên cao (high priority) cho phép FCM đánh thức thiết bị ngay lập tức, nhưng chỉ cấp cho ứng dụng một cửa sổ thời gian hạn chế để chạy mã nền. Trên thiết bị bật Extreme Battery Saver, ngay cả thông báo ưu tiên cao cũng có thể bị trì hoãn nếu ứng dụng không nằm trong danh sách được phép.

## Vai trò trong đề tài

Fluxion sử dụng kiến trúc push kết hợp pull: FCM gửi data message làm tín hiệu đánh thức (wake signal), sau đó thiết bị chủ động gọi API /v1/checkin để lấy danh sách lệnh thực tế. Cách tiếp cận này tránh được những hạn chế của MQTT trên hạ tầng di động và serverless. MQTT yêu cầu kết nối TCP liên tục, tiêu thụ pin đáng kể trên di động, và khó triển khai trên nền tảng serverless AWS (Lambda, SQS) vì MQTT là giao thức trạng thái. FCM, ngược lại, là stateless, tích hợp sẵn với Android, và phù hợp với thiết bị nằm sau NAT vì thiết bị không cần duy trì kết nối tới máy chủ mà chỉ chủ động gọi về khi cần. Processor Lambda gửi FCM đối với các action ACTIVATE, LOCK, UNLOCK, NOTIFY_*, RELEASE_*; checkin Lambda xử lý FCM nhận và truy cập danh sách lệnh từ cơ sở dữ liệu.

Khi token hết hạn hoặc ứng dụng gỡ cài đặt và cài lại, ứng dụng tạo token mới. Máy chủ phải phát hiện error "invalid registration token" trong phản hồi FCM và xóa token cũ khỏi cơ sở dữ liệu, buộc re-register thiết bị ở lần checkin tiếp theo. Cơ chế này đảm bảo routing luôn hướng đến token hợp lệ hiện tại.

## Nguồn

Tài liệu chính thức Firebase: https://firebase.google.com/docs/cloud-messaging (truy cập 29/05/2026)
Hướng dẫn ưu tiên thông báo Android: https://firebase.google.com/docs/cloud-messaging/android-message-priority (truy cập 29/05/2026)
Bài viết Firebase Blog về Doze: https://firebase.blog/posts/2025/04/fcm-on-android (truy cập 29/05/2026)
Hướng dẫn tối ưu Doze: https://developer.android.com/training/monitoring-device-state/doze-standby (truy cập 29/05/2026)
So sánh FCM và MQTT: https://stackshare.io/stackups/firebase-cloud-messaging-vs-mqtt (truy cập 29/05/2026)
