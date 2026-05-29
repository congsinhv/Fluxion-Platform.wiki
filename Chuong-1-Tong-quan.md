# Chương 1: Tổng quan

Bản thảo Chương 1 của báo cáo đồ án tốt nghiệp, được biên soạn từ đề cương và kết quả nghiên cứu tài liệu, khảo sát thị trường cùng đặc tả yêu cầu đã thực hiện. Các trích dẫn theo số trong dấu ngoặc vuông tham chiếu tới trang [Danh mục tài liệu tham khảo](References).

## 1.1 Giới thiệu đề tài

### 1.1.1 Bối cảnh và thực trạng quản lý thiết bị di động

Trong những năm gần đây, thị trường cho thuê và trả góp thiết bị điện tử tại Việt Nam phát triển nhanh, đặc biệt với điện thoại thông minh. Nhiều công ty tài chính và hệ thống bán lẻ triển khai các gói trả góp với thủ tục đơn giản nhằm tiếp cận nhóm khách hàng trẻ hoặc nhóm chưa đủ khả năng thanh toán toàn bộ chi phí thiết bị ngay từ đầu. Xu hướng này làm số lượng hợp đồng tăng đáng kể qua từng năm, nhưng đồng thời kéo theo nhiều vấn đề trong công tác quản lý thiết bị và kiểm soát rủi ro.

Trên thực tế, không ít trường hợp khách hàng ngừng thanh toán nhưng thiết bị vẫn tiếp tục được sử dụng bình thường. Việc thu hồi thiết bị theo cách thủ công thường mất nhiều thời gian và phát sinh chi phí vận hành. Nhiều doanh nghiệp hiện vẫn quản lý thiết bị theo cách rời rạc, thiếu một hệ thống tập trung để theo dõi trạng thái thiết bị từ lúc nhập kho, bàn giao cho khách hàng, cho đến khi hợp đồng được tất toán. Khoảng trống này tạo ra nhu cầu thực tế về một nền tảng quản lý vòng đời thiết bị có khả năng kiểm soát thiết bị từ xa.

Quản lý thiết bị di động, gọi tắt là MDM (Mobile Device Management), là mô hình cho phép doanh nghiệp quản lý và điều khiển thiết bị di động từ xa thông qua một hệ thống tập trung. Mô hình này xuất hiện từ sớm trong môi trường doanh nghiệp và ngày càng phổ biến khi số lượng thiết bị Android và iOS tăng nhanh. Trên thị trường hiện nay đã có nhiều nền tảng MDM thương mại như Scalefusion, Hexnode và Esper, cùng với Android Management API do Google cung cấp đóng vai trò mô hình tham chiếu cho cơ chế Device Policy Controller trên Android. Các giải pháp này có độ ổn định cao và hỗ trợ nhiều tính năng quản trị thiết bị, tuy nhiên chi phí triển khai thường khá lớn nếu áp dụng cho mô hình trả góp, nơi chi phí trên mỗi thiết bị cần được tối ưu để bảo đảm hiệu quả kinh doanh.

Song song với sự phát triển của MDM, các dịch vụ điện toán đám mây theo hướng serverless trên nền tảng AWS đã trở nên phổ biến và dễ tiếp cận hơn đối với các nhóm phát triển trong nước. Những dịch vụ như AWS Lambda, AWS AppSync và Amazon SQS cho phép xây dựng hệ thống có khả năng mở rộng linh hoạt mà không cần đầu tư hạ tầng máy chủ cố định ngay từ đầu. Điều này tạo điều kiện phù hợp để nghiên cứu và xây dựng một nền tảng MDM với chi phí thấp hơn nhưng vẫn đáp ứng các yêu cầu quản lý thiết bị từ xa.

Về khía cạnh kỹ thuật của nền tảng Android, các nghiên cứu gần đây cho thấy mô hình cấp quyền của Android liên tục thay đổi nhằm cân bằng giữa khả năng quản trị và quyền riêng tư của người dùng [2], trong khi các kỹ thuật phân tích động cũng chỉ ra nhiều mối đe dọa ở mức thời gian chạy mà một ứng dụng thông thường khó kiểm soát [1]. Bối cảnh này củng cố lựa chọn xây dựng một ứng dụng quản trị hoạt động ở chế độ Device Owner, tức nắm quyền điều khiển ở mức hệ điều hành, thay vì chỉ dựa vào các quyền hạn thông thường.

### 1.1.2 Vấn đề và thách thức đặt ra

Từ bối cảnh trên, đề tài xác định một số vấn đề và thách thức chính cần giải quyết.

Thứ nhất là chi phí. Các nền tảng MDM thương mại thường tính phí theo từng thiết bị mỗi tháng, dẫn đến tổng chi phí lớn khi quy mô đội thiết bị tăng. Với biên lợi nhuận mỏng của mô hình trả góp, chi phí này có thể vượt ngưỡng chấp nhận được. Do đó cần một giải pháp có chi phí vận hành thấp và có thể tự triển khai.

Thứ hai là khả năng quản lý vòng đời thiết bị một cách nhất quán. Hệ thống cần theo dõi thiết bị qua đầy đủ các giai đoạn từ nhập kho, đăng ký, kích hoạt, khóa, mở khóa cho đến khi gỡ khỏi chương trình. Mỗi giai đoạn cần được mô hình hóa rõ ràng và ghi nhận để phục vụ truy vết.

Thứ ba là truyền lệnh thời gian thực tới thiết bị qua mạng di động. Thiết bị có thể nằm sau NAT hoặc bị giới hạn bởi cơ chế tiết kiệm pin của Android, nên việc duy trì một kết nối liên tục là không thực tế. Hệ thống cần một cơ chế truyền lệnh vừa tiết kiệm tài nguyên vừa hoạt động ổn định.

Thứ tư là quyền điều khiển ở mức hệ điều hành. Để thực hiện các thao tác như khóa thiết bị hay gỡ thiết bị, ứng dụng quản trị cần quyền Device Owner, đồng thời phải tuân thủ các ràng buộc về quyền mà nền tảng Android áp đặt qua từng phiên bản.

Thứ năm là xử lý đồng thời. Khi nhiều yêu cầu vận hành được gửi tới cùng một thiết bị, hệ thống cần bảo đảm tính nhất quán và tránh tình trạng tranh chấp.

Thứ sáu là khả năng truy vết. Mọi thao tác quản trị quan trọng cần được ghi lại để hỗ trợ kiểm tra và gỡ lỗi khi cần thiết.

### 1.1.3 Khảo sát giải pháp MDM hiện có

Để định vị đề tài, một khảo sát ba nền tảng MDM thương mại phổ biến đã được thực hiện, chi tiết được trình bày trong trang [Khảo sát MDM thương mại](MDM-Commercial-Comparison). Phần này tóm tắt các kết quả chính.

Scalefusion có mức giá khởi điểm thấp, hỗ trợ chế độ Device Owner đầy đủ và cho phép triển khai tại chỗ. Hạn chế chính là bảng giá chi tiết không công khai đầy đủ và không có tài liệu công khai về khả năng khóa thiết bị theo hợp đồng trả góp. Hexnode công khai bảng giá rõ ràng và hỗ trợ nhiều phương thức provisioning, nhưng khả năng triển khai tại chỗ còn ở giai đoạn phát triển và cũng không công bố chức năng khóa theo trả góp. Esper định hướng tự động hóa kiểu DevOps cho các đội thiết bị AOSP chuyên dụng, có bảng giá công khai nhưng yêu cầu số lượng thiết bị tối thiểu và kiến trúc thuần đám mây khó tùy biến cho các kịch bản chuyên biệt.

Bên cạnh ba nền tảng thương mại, Android Management API của Google được dùng làm mô hình tham chiếu cho cơ chế Device Policy Controller, mặc dù đề tài không sử dụng trực tiếp dịch vụ này mà tự xây dựng một ứng dụng DPC riêng.

Kết quả khảo sát cho thấy một khoảng trống chung: không nền tảng nào trong số được khảo sát công khai chức năng khóa thiết bị theo hợp đồng trả góp, và tất cả đều có mức phụ thuộc nhà cung cấp cao cùng chi phí theo giấy phép trên mỗi thiết bị. Đây chính là cơ sở để đề tài định vị một giải pháp chuyên biệt, chi phí thấp và có khả năng tùy biến cao cho bài toán quản lý thiết bị trong mô hình trả góp và quản lý kho.

## 1.2 Mục tiêu, phạm vi, đối tượng và phương pháp nghiên cứu

### 1.2.1 Mục tiêu nghiên cứu

Đề tài hướng đến việc xây dựng và thử nghiệm một hệ thống MDM phục vụ cho bài toán quản lý thiết bị trong mô hình tài chính trả góp. Cụ thể, đề tài đặt ra năm mục tiêu chính.

Mục tiêu thứ nhất là khảo sát các kiến trúc MDM thương mại hiện có và các dịch vụ serverless trên AWS gồm Lambda, AppSync, SQS, Cognito và RDS, nhằm lựa chọn hướng triển khai phù hợp với phạm vi và thời gian thực hiện của đồ án.

Mục tiêu thứ hai là phân tích bài toán quản lý vòng đời thiết bị trong hai nghiệp vụ là quản lý kho và cho thuê hoặc trả góp, từ đó mô hình hóa thành sáu trạng thái và mười hành động vận hành tương ứng.

Mục tiêu thứ ba là thiết kế kiến trúc backend tách thành ba dịch vụ độc lập gồm resolver, processor và checkin, giao tiếp qua hàng đợi tin nhắn Amazon SQS. Hệ thống áp dụng mẫu Single-Writer ở tầng cơ sở dữ liệu, trong đó tại một thời điểm chỉ một hành động được gán quyền xử lý cho một thiết bị thông qua trường assigned_action_id, nhằm giảm nguy cơ tranh chấp khi nhiều yêu cầu được gửi đồng thời.

Mục tiêu thứ tư là xây dựng đầy đủ ba thành phần phần mềm gồm Web Admin Console phát triển bằng React và Apollo, backend serverless trên AWS Lambda, AppSync và RDS PostgreSQL, cùng ứng dụng Android Device Policy Controller phát triển bằng Kotlin và Jetpack Compose có tích hợp Firebase Cloud Messaging.

Mục tiêu thứ năm là kiểm thử đầu cuối toàn bộ vòng đời thiết bị trên môi trường giả lập, đánh giá khả năng hoạt động và chỉ ra các hạn chế còn tồn tại cùng định hướng phát triển trong tương lai.

### 1.2.2 Phạm vi nghiên cứu

Đề tài tập trung vào các vấn đề kỹ thuật liên quan đến việc xây dựng một hệ thống MDM phục vụ doanh nghiệp. Nội dung chủ yếu xoay quanh cơ chế quản lý thiết bị ở mức hệ điều hành trên Android, cách triển khai kiến trúc serverless trên AWS và phương thức giao tiếp giữa máy chủ với thiết bị di động.

Về phía thiết bị, hệ thống được xây dựng cho thiết bị Android từ phiên bản API 28 trở lên, tương ứng Android 9. Thiết bị hoạt động dưới chế độ Device Owner để cho phép ứng dụng có quyền quản trị ở mức hệ thống. Việc cấu hình Device Owner trong môi trường phát triển và demo được thực hiện thông qua lệnh ADB nhằm thuận tiện cho thử nghiệm. Trong quá trình kiểm thử, hệ thống được chạy trên môi trường Android giả lập sử dụng thiết bị Pixel 6 với phiên bản AOSP API 33.

Về vòng đời thiết bị, hệ thống hỗ trợ sáu trạng thái gồm IDLE, REGISTERED, ENROLLED, ACTIVE, LOCKED và RELEASED, cùng mười hành động vận hành tương ứng. Các hành động bao gồm nạp thiết bị, đăng ký, enroll, kích hoạt, khóa, mở khóa, gửi thông báo và gỡ thiết bị khỏi quy trình quản lý.

Về hạ tầng, phần backend được triển khai trên các dịch vụ của AWS gồm Lambda, AppSync, SQS, RDS, Cognito, S3 và API Gateway, tại vùng ap-southeast-1. Cơ sở dữ liệu là PostgreSQL 15 trên RDS. Cần lưu ý một chênh lệch có chủ đích giữa thiết kế mục tiêu và cấu hình demo: thiết kế mục tiêu đặt cơ sở dữ liệu trong subnet riêng tư và truy cập qua bastion, trong khi cấu hình demo để cơ sở dữ liệu ở subnet công khai nhằm thuận tiện cho phát triển.

Bên cạnh những nội dung đã triển khai, đề tài giới hạn một số tính năng nâng cao để phù hợp với thời gian và phạm vi của đồ án. Cụ thể, hệ thống hiện chưa hỗ trợ mô hình đa tổ chức cho nhiều doanh nghiệp cùng lúc, chưa tích hợp quy trình CI/CD tự động và chưa xây dựng bộ kiểm thử đầu cuối tự động, mà chỉ có một script kiểm thử vòng đời chạy với hệ thống đã triển khai. Đề tài cũng chưa mở rộng sang nền tảng iOS và chưa hỗ trợ các chức năng quản trị nâng cao như cấu hình VPN hay Wi-Fi profile. Giới hạn tần suất cho dịch vụ checkin được xác định là một yêu cầu bảo mật cần thiết nhưng được hoãn sang sau MVP. Các giới hạn này được trình bày chi tiết hơn trong phần đặc tả yêu cầu tại trang [Đặc tả yêu cầu hệ thống](Requirements-Specification).

### 1.2.3 Đối tượng nghiên cứu

Đối tượng nghiên cứu của đề tài gồm ba nhóm. Nhóm thứ nhất là thiết bị Android hoạt động ở chế độ Device Owner trong vai trò đối tượng được quản lý, cùng ứng dụng Device Policy Controller chạy trên thiết bị đó. Nhóm thứ hai là hệ thống backend serverless và Web Admin Console đóng vai trò trung tâm điều phối và quản trị. Nhóm thứ ba là mô hình nghiệp vụ quản lý vòng đời thiết bị, được trừu tượng hóa thành một máy trạng thái với các trạng thái, hành động và quy tắc chuyển trạng thái, cùng cơ chế ghi nhận lịch sử qua bảng milestones.

### 1.2.4 Phương pháp nghiên cứu áp dụng

Đề tài kết hợp nhiều phương pháp nghiên cứu khác nhau trong từng giai đoạn triển khai hệ thống.

Trước hết, phương pháp nghiên cứu tài liệu được sử dụng để tìm hiểu các kiến trúc MDM hiện có, tài liệu chính thức từ AWS, Android Developers và Firebase, cùng một số công bố khoa học liên quan đến an toàn Android và kiến trúc serverless. Việc khảo sát các nền tảng MDM thương mại cũng giúp xác định những chức năng cốt lõi cần có trong hệ thống.

Tiếp theo, đề tài tiến hành phân tích và thiết kế hệ thống bằng các mô hình UML như sơ đồ use case, sơ đồ tuần tự và sơ đồ máy trạng thái, đồng thời dùng sơ đồ thực thể quan hệ để thiết kế cơ sở dữ liệu. Kỹ thuật MoSCoW được áp dụng để xác định phạm vi sản phẩm khả dụng tối thiểu và tránh mở rộng quá nhiều chức năng ngoài kế hoạch ban đầu.

Khi triển khai thực tế, phương pháp thực nghiệm được sử dụng để đánh giá hoạt động của hệ thống trên môi trường AWS. Nhiều kịch bản vòng đời thiết bị được chạy thử trên máy ảo Android nhằm kiểm tra độ ổn định của luồng xử lý, độ trễ gửi lệnh và khả năng phục hồi sau khi mất kết nối mạng. Trong giai đoạn phát triển backend, công cụ Postman được dùng để mô phỏng và kiểm thử API trước khi hoàn thiện ứng dụng Android.

Cuối cùng, đề tài tham khảo ý kiến của giảng viên hướng dẫn trong quá trình triển khai, đồng thời đối chiếu với các tài liệu kỹ thuật của cộng đồng phát triển Android, AWS và Firebase để điều chỉnh thiết kế khi cần thiết.

## 1.3 Cấu trúc báo cáo

Báo cáo được tổ chức thành ba chương cùng phần kết luận.

Chương 1 trình bày tổng quan về đề tài, bao gồm bối cảnh và thực trạng quản lý thiết bị di động, vấn đề và thách thức đặt ra, khảo sát các giải pháp MDM hiện có, cùng mục tiêu, phạm vi, đối tượng và phương pháp nghiên cứu.

Chương 2 trình bày cơ sở lý thuyết và nội dung xây dựng hệ thống. Phần cơ sở lý thuyết giới thiệu các nền tảng công nghệ được sử dụng gồm Android Device Policy Controller và chế độ Device Owner, kiến trúc serverless trên AWS, mô hình truyền lệnh push kết hợp pull với Firebase Cloud Messaging, GraphQL và AWS AppSync, PostgreSQL, cùng các công nghệ phía giao diện và phía thiết bị. Phần xây dựng hệ thống trình bày quá trình phân tích yêu cầu, thiết kế kiến trúc tổng thể, thiết kế cơ sở dữ liệu và máy trạng thái, thiết kế API và giao diện, quá trình triển khai theo bốn giai đoạn và công tác kiểm thử.

Chương 3 trình bày kết quả đạt được và đánh giá, gồm mô tả sản phẩm phần mềm hoàn chỉnh, kết quả kiểm thử và đánh giá hiệu năng, so sánh với mục tiêu ban đầu, các hạn chế và bài học kinh nghiệm, cùng định hướng phát triển trong tương lai.

Phần kết luận tóm tắt những kết quả chính của đề tài và nêu các hướng mở rộng tiếp theo.
