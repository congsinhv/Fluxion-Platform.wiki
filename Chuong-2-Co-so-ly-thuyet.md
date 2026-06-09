# CHƯƠNG 2. CƠ SỞ LÝ THUYẾT VÀ CÔNG NGHỆ

*Chương này giới thiệu nền tảng công nghệ mà hệ thống Fluxion dựa vào, kèm lý do lựa chọn từng thành phần. Các trích dẫn dạng [x] tham chiếu tới Tài liệu tham khảo.*

## 2.1 Android Device Policy Controller và chế độ Device Owner

Android cho phép một ứng dụng đảm nhận vai trò quản trị thiết bị ở vài cấp độ khác nhau, và cao nhất là chế độ Device Owner. Ở chế độ này, ứng dụng nắm gần như toàn quyền trên thiết bị thông qua lớp `DevicePolicyManager` [12]: khóa màn hình tức thời, chặn gỡ cài đặt, vô hiệu hóa khôi phục cài đặt gốc, áp đặt các hạn chế người dùng, hay ghim thiết bị vào một ứng dụng duy nhất bằng chế độ kiosk (Lock Task). Với bài toán khóa thiết bị trả góp, đây là yêu cầu bắt buộc, bởi các quyền ứng dụng thông thường không đủ mạnh để chống lại việc người dùng tự gỡ phần mềm quản trị.

Lựa chọn đi theo hướng Device Owner còn được củng cố bởi đặc thù bảo mật của nền tảng. Mô hình cấp quyền của Android được siết và thay đổi liên tục qua từng phiên bản nhằm bảo vệ quyền riêng tư [2], khiến một ứng dụng chỉ dựa vào quyền thường ngày càng khó duy trì khả năng kiểm soát ổn định. Nhiều mối đe dọa khác lại chỉ bộc lộ ở mức thời gian chạy, vượt khỏi tầm kiểm soát của một ứng dụng quyền hạn hẹp [1]. Quyền ở mức hệ điều hành của Device Owner cho phép ứng dụng đứng vững trước những rủi ro này.

Google cũng cung cấp Android Management API như một mô hình EMM hoàn chỉnh để quản trị thiết bị doanh nghiệp [11]. Fluxion dùng API này làm mô hình tham chiếu cho cơ chế Device Policy Controller, nhưng không tích hợp trực tiếp mà tự xây một ứng dụng DPC riêng, đổi lại toàn quyền tùy biến logic khóa theo hợp đồng và không phụ thuộc vào hạ tầng quản lý của bên thứ ba. Trong môi trường demo, thiết bị được đặt làm Device Owner bằng lệnh `adb shell dpm set-device-owner`; ở môi trường thực tế, hướng provisioning bằng QR-code là lựa chọn thay thế sau MVP.

## 2.2 Kiến trúc serverless với AWS Lambda

Serverless là mô hình thực thi mã theo sự kiện, trong đó nhà cung cấp đám mây tự cấp phát, co giãn và thu hồi tài nguyên, còn người phát triển chỉ trả tiền cho thời gian hàm thực sự chạy. Không có máy chủ nào nằm chờ không tải. AWS Lambda là dịch vụ tiêu biểu cho mô hình này. Toàn bộ backend của Fluxion được tổ chức thành năm hàm Lambda độc lập, nhờ đó hệ thống tự mở rộng theo tải mà không cần duy trì máy chủ thường trực, phù hợp với mục tiêu chi phí thấp của một nền tảng MDM phục vụ trả góp.

Điểm yếu cố hữu của serverless là độ trễ khởi động nguội (cold start): lần đầu một hàm được gọi trên một thực thể container mới, hệ thống phải khởi tạo runtime, nạp các thư viện phụ thuộc và cấp phát tài nguyên trước khi xử lý. Độ trễ này chỉ phát sinh ở lần gọi đầu. Golec và cộng sự khảo sát có hệ thống hiện tượng này và phân loại các kỹ thuật giảm thiểu thành hai nhóm: giảm thời lượng và giảm tần suất cold start [6]. Trên hướng giảm thời lượng, Tariq và cộng sự đề xuất tối ưu dựa trên hồ sơ để cắt bớt chi phí nạp thư viện [7]. Vì Fluxion đặt mục tiêu truyền lệnh đầu cuối trong khoảng ba giây, cold start ảnh hưởng trực tiếp tới ngưỡng này. Hệ thống giảm nhẹ tác động bằng cách tái dùng kết nối cơ sở dữ liệu khởi tạo ở phạm vi toàn cục của mỗi handler (lần gọi sau dùng lại kết nối đã mở) và cấp phát bộ nhớ phù hợp cho từng hàm. Provisioned concurrency là một hướng tối ưu có thể cân nhắc thêm cho hàm resolver khi cần độ trễ ổn định hơn, nằm ngoài phạm vi bản MVP.

## 2.3 GraphQL và AWS AppSync

GraphQL là ngôn ngữ truy vấn cho API, cho phép client mô tả chính xác những trường dữ liệu cần lấy trong một lần gọi, qua đó tránh tình trạng nhận dư (over-fetching) hay thiếu (under-fetching) thường gặp ở REST. AWS AppSync là dịch vụ GraphQL được quản lý của AWS: nó xử lý điểm cuối GraphQL, tích hợp xác thực qua Amazon Cognito và cho phép gắn trực tiếp các hàm Lambda làm resolver.

Jin và cộng sự so sánh GraphQL với REST trên kiến trúc serverless và ghi nhận GraphQL cho độ trễ vòng lặp thấp hơn, đặc biệt khi độ trễ mạng cao, nhờ khả năng giảm kích thước payload; trong môi trường serverless nơi chi phí gắn với thời gian thực thi và băng thông, payload nhỏ còn kéo theo chi phí thấp hơn [4]. Đặc điểm này phù hợp với Admin Console của Fluxion, nơi mỗi màn hình thường cần dữ liệu thiết bị ở nhiều cấp như trạng thái hiện tại, dòng thời gian milestones hay khóa hành động đang giữ. Hệ thống dùng direct Lambda resolver trong AppSync để vừa kiểm soát phần tính toán trong hàm, vừa tránh chi phí tự vận hành một máy chủ GraphQL riêng.

## 2.4 Hàng đợi tin nhắn Amazon SQS

Amazon SQS là dịch vụ hàng đợi tin nhắn được quản lý, dùng để tách rời thành phần gửi và thành phần xử lý. Khi một hành động được phát ra, nó được đưa vào hàng đợi và xử lý bất đồng bộ, giúp hệ thống chịu được tải đột biến và không mất việc khi một thành phần tạm thời gặp sự cố. Fluxion dùng hai hàng đợi riêng (`fluxion-action-processor` và `fluxion-action-checkin`) cùng một hàng đợi thư chết (Dead-Letter Queue) dùng chung.

Việc tách hai hàng đợi thay vì dùng một hàng đợi với bộ lọc theo nội dung là một quyết định thiết kế có chủ đích. Nếu hai Event Source Mapping cùng đọc một hàng đợi và lọc theo trường trong thân tin nhắn, consumer không khớp có thể nhận rồi xóa tin nhắn trước khi consumer khớp kịp xử lý, gây mất lệnh. Mất một lệnh khóa như vậy là không thể chấp nhận. Hai hàng đợi tách biệt loại bỏ hoàn toàn tình huống tranh chấp này. Mỗi tin nhắn thất bại quá ba lần sẽ được chuyển sang Dead-Letter Queue để điều tra thay vì lặp vô hạn.

## 2.5 Firebase Cloud Messaging và mô hình truyền lệnh push kết hợp pull

Firebase Cloud Messaging (FCM) là dịch vụ đẩy thông báo của Google tới thiết bị Android thông qua một kết nối thường trực do hệ điều hành duy trì. Kết nối này vượt qua được NAT và cơ chế tiết kiệm pin (Doze) của Android, nên đáng tin cậy hơn nhiều so với việc ứng dụng tự giữ một kết nối riêng. Tuy nhiên, FCM giới hạn kích thước thông điệp và không đảm bảo thời điểm giao chính xác, vì vậy không phù hợp để mang trực tiếp các lệnh quan trọng như khóa hay thu hồi.

Fluxion giải quyết bằng mô hình push kết hợp pull. FCM chỉ đóng vai trò đánh thức: khi có lệnh cần gửi, máy chủ đẩy một thông điệp `wake` để báo cho thiết bị, sau đó thiết bị chủ động gọi endpoint check-in để lấy lệnh thực sự và thực thi. Cách này vừa giữ độ trễ truyền lệnh ở mức vài giây, vừa tránh việc thiết bị phải thăm dò máy chủ liên tục vốn hao pin. Thiết bị chỉ thức dậy khi thực sự có việc. Phía thiết bị, việc check-in được kích hoạt theo sự kiện (nhận tín hiệu FCM, sau khi thực thi xong một lệnh, khi có mạng trở lại, hoặc khi ứng dụng khởi động) thay vì theo chu kỳ cố định.

## 2.6 Cơ sở dữ liệu PostgreSQL và công cụ Alembic

PostgreSQL là hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở, hỗ trợ giao dịch ACID và khóa ở mức hàng. Dữ liệu nghiệp vụ của Fluxion mang tính quan hệ rõ rệt: thiết bị gắn với mã TAC, hành động gắn với thiết bị, và mỗi lần chuyển trạng thái sinh ra một bản ghi milestone, tất cả ràng buộc với nhau bằng khóa ngoại. Quan hệ là bản chất của dữ liệu này.

Có hai lý do để chọn PostgreSQL thay vì một cơ sở dữ liệu NoSQL. Lý do đầu tiên là hiệu năng truy vấn. Nghiên cứu thực nghiệm của Urnikienė và cộng sự cho thấy PostgreSQL thực thi truy vấn phân tích nhanh hơn MongoDB từ 1,6 đến 15,1 lần và rút ngắn 65 đến 80 phần trăm thời gian cho truy vấn lọc đa tiêu chí, dù MongoDB tiết kiệm khoảng một phần ba dung lượng đĩa [5]. Với một hệ thống thường xuyên lọc thiết bị theo trạng thái và tổng hợp milestone, lợi thế tốc độ đó đáng giá hơn phần dung lượng tiết kiệm được. Lý do quan trọng hơn nằm ở nhu cầu nhất quán. Fluxion dựa vào khóa `FOR UPDATE` cùng điều kiện `WHERE assigned_action_id IS NULL` để bảo đảm mỗi thiết bị chỉ có một hành động trong tiến trình tại một thời điểm, một cơ chế đòi hỏi giao dịch ACID và khóa hàng mà MongoDB không hỗ trợ tương đương. Toàn bộ lược đồ và dữ liệu khởi tạo (các trạng thái, hành động, mẫu thông báo) được quản lý bằng Alembic, công cụ tạo và phiên bản hóa migration, giúp tái lập cơ sở dữ liệu một cách nhất quán.

## 2.7 React, Apollo Client và TypeScript

Web Admin Console được xây bằng React 18, thư viện giao diện tổ chức màn hình thành các component tái sử dụng. Apollo Client đảm nhận lớp giao tiếp GraphQL: gửi truy vấn, lưu cache và làm mới dữ liệu theo chu kỳ mười giây trên các trang cần cập nhật. TypeScript bổ sung kiểm tra kiểu tĩnh; nhờ sinh mã tự động từ lược đồ GraphQL, các kiểu dữ liệu ở frontend luôn khớp với hợp đồng API, giảm lỗi khi tích hợp. Giao diện được dựng bằng Tailwind CSS tùy biến thay vì một bộ component dựng sẵn, nhằm giữ toàn quyền kiểm soát hình thức và tính nhất quán; người dùng đăng nhập qua Amazon Cognito.

## 2.8 Kotlin, Jetpack Compose và WorkManager

Ứng dụng DPC trên thiết bị được viết bằng Kotlin, ngôn ngữ chính thức cho phát triển Android. Giao diện dùng Jetpack Compose theo phong cách khai báo, giúp mô tả trạng thái màn hình ngắn gọn. Thành phần quan trọng nhất ở phía nền là WorkManager, thư viện lập lịch các tác vụ nền bền bỉ: công việc vẫn được giữ lại và thử lại ngay cả khi ứng dụng bị hệ thống đóng hoặc thiết bị khởi động lại. Fluxion dùng WorkManager cho tiến trình check-in hướng sự kiện, Retrofit để gọi các endpoint REST, một `FirebaseMessagingService` để nhận tín hiệu đánh thức, và một `CommandExecutor` để thực thi lệnh thông qua `DevicePolicyManager`.

## 2.9 Hạ tầng dưới dạng mã với AWS CDK

AWS Cloud Development Kit (CDK) cho phép định nghĩa hạ tầng đám mây bằng mã TypeScript, sau đó tổng hợp thành mẫu CloudFormation để triển khai. Toàn bộ hạ tầng của Fluxion, gồm Cognito, RDS, AppSync, API Gateway, năm hàm Lambda, hai hàng đợi SQS cùng Dead-Letter Queue và Secrets Manager, được mô tả trong một stack CDK duy nhất. Cách làm này giúp hạ tầng có thể tái lập và phiên bản hóa như mã nguồn; mỗi Lambda được đóng gói thành một asset tự chứa, nên khi sửa một hàm chỉ hàm đó cần dựng lại.

## 2.10 Khung bảo mật cho thiết bị do người dùng quản lý

Ngoài các nền tảng và công nghệ trên, đề tài tham khảo một hướng nghiên cứu liên quan về kiểm soát an toàn cho thiết bị nằm trong tay người dùng cuối. Almarhabi đề xuất một khung kiểm soát BYOD dựa trên hợp đồng thông minh, hướng tới việc thực thi chính sách truy cập một cách minh bạch và có thể kiểm toán [3]. Fluxion không sử dụng blockchain hay hợp đồng thông minh, nhưng chia sẻ cùng mục tiêu nền tảng: kiểm soát thiết bị từ xa kèm một dấu vết có thể truy vết được cho mọi thao tác. Bảng milestones bất biến của hệ thống chính là cách Fluxion hiện thực hóa yêu cầu kiểm toán đó theo một cách đơn giản và phù hợp với phạm vi đồ án.

## 2.11 Tổng hợp công nghệ

Bảng 2.1 tóm tắt các công nghệ chính và vai trò của chúng trong hệ thống.

| Lớp | Công nghệ | Vai trò trong Fluxion |
|---|---|---|
| Giao diện quản trị | React 18, Apollo Client, TypeScript, Tailwind | Web Admin Console, truy vấn GraphQL, làm mới định kỳ |
| Backend quản trị | Python Lambda (resolver) trên AppSync | Xử lý truy vấn và mutation GraphQL |
| Backend thiết bị | Python Lambda (processor, enroll, checkin, applier) | Điều phối hành động, enroll, check-in, ghi chuyển trạng thái |
| Nhắn tin | Amazon SQS (hai hàng đợi + DLQ), FCM | Tách rời xử lý, đánh thức thiết bị |
| Cơ sở dữ liệu | PostgreSQL 15 (RDS), Alembic | Lưu trạng thái, milestones; phiên bản hóa lược đồ |
| Ứng dụng thiết bị | Kotlin, Jetpack Compose, WorkManager, Retrofit | DPC ở chế độ Device Owner, check-in hướng sự kiện |
| Hạ tầng | AWS CDK, Cognito, API Gateway, Secrets Manager | Định nghĩa và triển khai hạ tầng dưới dạng mã |

*Nguồn: tổng hợp của tác giả.*
