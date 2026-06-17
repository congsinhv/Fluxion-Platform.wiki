# CHƯƠNG 1. TỔNG QUAN

*Đề tài: Thiết kế và xây dựng hệ thống quản lý thiết bị di động hướng sự kiện trên nền tảng đám mây.*
*Các trích dẫn dạng [x] tham chiếu tới Tài liệu tham khảo.*

## 1.1 Giới thiệu đề tài

### 1.1.1 Bối cảnh và thực trạng quản lý thiết bị di động

Vài năm trở lại đây, mua điện thoại trả góp đã trở thành một hình thức quen thuộc ở Việt Nam. Các công ty tài chính và chuỗi bán lẻ liên tục mở rộng những gói trả góp thủ tục gọn nhẹ để với tới nhóm khách hàng trẻ hoặc chưa đủ khả năng chi trả trọn gói ngay từ đầu. Số hợp đồng vì thế tăng nhanh, nhưng đi kèm là một bài toán vận hành không nhỏ: làm sao kiểm soát được hàng nghìn thiết bị đã nằm trong tay khách hàng.

Vấn đề lộ rõ nhất khi khách hàng ngừng trả góp giữa chừng. Thiết bị vẫn chạy bình thường, còn doanh nghiệp gần như không có cách nào can thiệp từ xa, và việc thu hồi thủ công vừa chậm vừa tốn kém. Phần lớn doanh nghiệp hiện vẫn theo dõi thiết bị một cách rời rạc, mỗi nơi một bảng tính và một quy trình riêng, mà thiếu một hệ thống tập trung nắm được thiết bị đang ở giai đoạn nào, từ lúc nhập kho, bàn giao cho khách, cho đến khi tất toán hợp đồng. Chính khoảng trống này đặt ra nhu cầu về một nền tảng quản lý vòng đời thiết bị có khả năng khóa, mở và thu hồi từ xa.

Hướng giải quyết cho lớp bài toán đó là quản lý thiết bị di động (Mobile Device Management, viết tắt MDM): doanh nghiệp điều khiển thiết bị từ xa qua một hệ thống trung tâm. Ngoài các nền tảng thương mại, giới nghiên cứu cũng đề xuất nhiều khung kiểm soát an toàn cho thiết bị do người dùng quản lý [3]. Thị trường hiện không thiếu lựa chọn thương mại như Scalefusion, Hexnode hay Esper, bên cạnh Android Management API mà Google dùng làm chuẩn tham chiếu cho cơ chế Device Policy Controller [11]. Những nền tảng này ổn định và giàu tính năng, song giá thường tính theo đầu thiết bị mỗi tháng, một mức chi phí khó kham với mô hình trả góp, nơi lợi nhuận trên mỗi máy vốn đã mỏng.

Trong khi đó, các dịch vụ điện toán đám mây theo hướng serverless trên AWS lại ngày càng dễ tiếp cận với đội ngũ phát triển trong nước. Lambda, AppSync hay SQS cho phép dựng một hệ thống co giãn theo tải mà không phải bỏ vốn cho máy chủ cố định ngay từ đầu, trả phí gần như đúng theo lượng dùng. Đây là điều kiện thuận lợi để tự xây một nền tảng MDM gọn, rẻ và đủ dùng cho bài toán trả góp, thay vì mua giải pháp đóng gói.

Về mặt nền tảng Android, lựa chọn kỹ thuật của đề tài còn dựa trên một thực tế: mô hình cấp quyền của Android thay đổi liên tục qua từng phiên bản để cân giữa nhu cầu quản trị và quyền riêng tư người dùng [2], trong khi nhiều mối đe dọa ở mức thời gian chạy nằm ngoài tầm với của một ứng dụng quyền thường [1]. Muốn khóa hay thu hồi thiết bị một cách đáng tin cậy, ứng dụng buộc phải nắm quyền ở mức hệ điều hành, tức chạy dưới chế độ Device Owner [12], chứ không thể trông vào các quyền thông thường.

### 1.1.2 Vấn đề và thách thức đặt ra

Từ bối cảnh trên, đề tài khoanh lại những thách thức cốt lõi mà một hệ thống như vậy phải vượt qua.

Trước hết là chi phí. Vì phí của các nền tảng thương mại nhân theo số thiết bị mỗi tháng, tổng chi phí phình lên rất nhanh khi đội thiết bị mở rộng; với biên lợi nhuận mỏng của trả góp, đây là rào cản thực sự. Hệ thống do đó cần rẻ khi vận hành và có thể tự triển khai, không phụ thuộc giấy phép bên thứ ba.

Tiếp đến là tính nhất quán của vòng đời thiết bị. Một chiếc máy đi qua nhiều giai đoạn: nhập kho, đăng ký vào hợp đồng, kích hoạt, khóa khi trễ hạn, mở lại sau khi thanh toán, rồi gỡ khỏi chương trình. Mỗi bước chuyển cần được định nghĩa rạch ròi và lưu vết đầy đủ, nếu không trạng thái thiết bị sẽ sớm rối loạn.

Khó hơn cả là truyền lệnh tới thiết bị qua mạng di động. Máy có thể nằm sau NAT hoặc bị Android giới hạn vì cơ chế tiết kiệm pin, nên duy trì một kết nối thường trực là không khả thi. Hệ thống cần một cách đánh thức và gửi lệnh vừa nhẹ về tài nguyên, vừa đủ ổn định để lệnh tới nơi trong vài giây.

Ba ràng buộc còn lại gắn với độ tin cậy ở phía sau. Mọi thao tác khóa hay gỡ đều đòi quyền Device Owner, kèm theo nghĩa vụ tuân thủ các giới hạn quyền mà Android siết dần qua từng API level. Khi nhiều lệnh cùng dồn về một thiết bị, hệ thống phải tránh tranh chấp để trạng thái không bị ghi đè sai. Và sau cùng, mọi hành động quản trị quan trọng đều cần được ghi lại, vừa để đối soát với khách hàng, vừa để truy vết khi có sự cố.

### 1.1.3 Khảo sát giải pháp MDM hiện có

Để định vị chỗ đứng cho đề tài, ba nền tảng MDM phổ biến đã được khảo sát, với câu hỏi trọng tâm: chúng có phục vụ được kịch bản khóa thiết bị theo hợp đồng trả góp với chi phí hợp lý hay không.

Scalefusion có giá khởi điểm thấp, hỗ trợ Device Owner đầy đủ và cho phép triển khai tại chỗ, nhưng bảng giá chi tiết lại không công khai trọn vẹn và không có tài liệu về chức năng khóa theo trả góp [8]. Hexnode minh bạch hơn về giá và hỗ trợ nhiều cách provisioning, song khả năng triển khai tại chỗ vẫn đang hoàn thiện và cũng bỏ ngỏ tính năng khóa theo hợp đồng [9]. Esper đi theo hướng tự động hóa kiểu DevOps cho các đội thiết bị AOSP chuyên dụng; giá công khai nhưng đòi số lượng thiết bị tối thiểu và kiến trúc thuần đám mây của nó khó uốn theo những kịch bản riêng [10]. Android Management API của Google không nằm trong nhóm so sánh trực tiếp mà chỉ được dùng làm mô hình tham chiếu cho cơ chế DPC [11], bởi đề tài chọn tự xây ứng dụng DPC thay vì phụ thuộc dịch vụ này.

Điểm chung rút ra khá rõ: không nền tảng nào trong số được khảo sát công khai chức năng khóa thiết bị theo hợp đồng trả góp, và tất cả đều buộc người dùng vào mức phụ thuộc nhà cung cấp cao cùng chi phí theo đầu thiết bị. Khoảng trống đó chính là lý do đề tài hướng tới một giải pháp chuyên biệt, chi phí thấp và dễ tùy biến cho riêng bài toán quản lý kho và trả góp. Bảng 1.1 tổng hợp so sánh ba nền tảng theo các tiêu chí cốt lõi của bài toán.

**Bảng 1.1. So sánh ba nền tảng MDM thương mại theo các tiêu chí cốt lõi**

| Tiêu chí | Scalefusion | Hexnode | Esper |
|---|---|---|---|
| Kiểu triển khai | Cloud và tại chỗ | Cloud; tại chỗ đang phát triển | Cloud; private cloud bổ sung |
| Chế độ Device Owner | Có, đầy đủ | Có, đầy đủ | Có (cho AOSP fleet) |
| Kiosk (Lock Task) | Có, đơn và đa ứng dụng | Có, đơn và đa ứng dụng | Có, thay đổi từ xa |
| Khóa và mở khóa từ xa | Có | Có | Có, mức độ tùy theo gói |
| Hỗ trợ khóa theo trả góp (EMI) | Không công khai | Không công khai | Không công khai |
| Chi phí mỗi thiết bị mỗi tháng | Khoảng 2 đến 6 USD | Khoảng 1 đến 5 USD | Khoảng 2 đến 6 USD |
| Công khai bảng giá | Không, cần liên hệ | Có | Có, tối thiểu 25 thiết bị |
| Tự vận hành tại chỗ | Có sẵn | Đang phát triển, chưa phát hành chính thức | Chỉ qua private cloud trả phí |
| Mức phụ thuộc nhà cung cấp | Cao | Cao | Cao |

## 1.2 Mục tiêu, phạm vi, đối tượng và phương pháp nghiên cứu

### 1.2.1 Mục tiêu nghiên cứu

Đích đến của đề tài là xây dựng và thử nghiệm một hệ thống MDM phục vụ bài toán quản lý thiết bị trong mô hình tài chính trả góp. Năm mục tiêu cụ thể được đặt ra như sau.

Một là khảo sát các kiến trúc MDM thương mại và bộ dịch vụ serverless của AWS (Lambda, AppSync, SQS, Cognito, RDS) để chọn hướng triển khai vừa sức với phạm vi và thời lượng của đồ án. Hai là phân tích bài toán quản lý vòng đời thiết bị trong hai nghiệp vụ quản lý kho và cho thuê/trả góp, rồi trừu tượng hóa thành sáu trạng thái cùng mười hành động vận hành. Ba là thiết kế phần backend thành năm dịch vụ Lambda độc lập (resolver, processor, enroll, checkin và applier) liên lạc qua hai hàng đợi Amazon SQS; điểm mấu chốt là cơ chế chống tranh chấp ở tầng cơ sở dữ liệu, trong đó mỗi thiết bị tại một thời điểm chỉ chấp nhận một hành động qua trường `assigned_action_id`, và toàn bộ việc ghi chuyển trạng thái được dồn về một dịch vụ duy nhất là applier. Bốn là hiện thực trọn vẹn ba thành phần phần mềm: Web Admin Console (React, Apollo), backend serverless (Lambda, AppSync, RDS PostgreSQL) và ứng dụng Android DPC (Kotlin, Jetpack Compose, tích hợp Firebase Cloud Messaging). Năm là kiểm thử đầu cuối toàn bộ vòng đời thiết bị trên môi trường giả lập, từ đó đánh giá khả năng vận hành và chỉ ra những hạn chế cùng hướng phát triển.

### 1.2.2 Phạm vi nghiên cứu

Đề tài tập trung vào ba mảng kỹ thuật: cơ chế quản trị thiết bị ở mức hệ điều hành trên Android, cách dựng kiến trúc serverless trên AWS, và phương thức giao tiếp giữa máy chủ với thiết bị.

Phía thiết bị, hệ thống nhắm tới Android từ API 28 (Android 9) trở lên, chạy dưới chế độ Device Owner để có quyền quản trị mức hệ thống. Trong môi trường phát triển và demo, Device Owner được thiết lập bằng lệnh ADB cho tiện thử nghiệm; toàn bộ kiểm thử thực hiện trên máy ảo Pixel 6 dùng image Google APIs (bắt buộc để có Firebase Cloud Messaging và cho phép thiết lập Device Owner), API 33. Về nghiệp vụ, vòng đời thiết bị được mô hình hóa thành sáu trạng thái (IDLE, REGISTERED, ENROLLED, ACTIVE, LOCKED, RELEASED) với mười hành động tương ứng, bao trùm các thao tác nạp máy, đăng ký, enroll, kích hoạt, khóa, mở khóa, gửi thông báo và thu hồi.

Phía hạ tầng, backend chạy trên Lambda, AppSync, SQS, RDS, Cognito và API Gateway tại vùng ap-southeast-1, với cơ sở dữ liệu PostgreSQL 15 trên RDS. Có một khác biệt được giữ lại một cách có chủ đích giữa thiết kế mục tiêu và cấu hình demo: thiết kế hướng tới đặt cơ sở dữ liệu trong subnet riêng tư truy cập qua bastion, còn bản demo để ở subnet công khai cho thuận tiện phát triển; chi tiết được làm rõ ở phần đặc tả yêu cầu.

Một số tính năng nâng cao được chủ động gác lại cho phù hợp thời lượng đồ án: hệ thống chưa hỗ trợ đa tổ chức, chưa có CI/CD tự động, chưa xây bộ kiểm thử đầu cuối tự động (chỉ có một script kiểm thử vòng đời chạy với hệ thống đã triển khai), chưa mở rộng sang iOS và chưa làm các cấu hình quản trị như VPN hay Wi-Fi profile. Giới hạn tần suất cho dịch vụ checkin được nhìn nhận là một yêu cầu bảo mật cần thiết nhưng được hoãn sang sau MVP.

### 1.2.3 Đối tượng nghiên cứu

Đối tượng nghiên cứu trải trên ba lớp. Lớp thiết bị gồm máy Android chạy chế độ Device Owner cùng ứng dụng DPC trên đó, chính là đối tượng được quản lý. Lớp điều phối là backend serverless và Web Admin Console, đóng vai trò trung tâm ra lệnh và giám sát. Lớp nghiệp vụ là mô hình quản lý vòng đời thiết bị, được trừu tượng hóa thành một máy trạng thái với các quy tắc chuyển trạng thái và một bảng `milestones` ghi lại toàn bộ lịch sử.

### 1.2.4 Phương pháp nghiên cứu áp dụng

Mỗi giai đoạn của đề tài gắn với một phương pháp phù hợp. Giai đoạn đầu thiên về nghiên cứu tài liệu: đọc tài liệu chính thức của AWS, Android Developers và Firebase, tham khảo một số công bố khoa học về an toàn Android và kiến trúc serverless, đồng thời khảo sát các nền tảng MDM thương mại để chốt những chức năng cốt lõi.

Sang giai đoạn phân tích và thiết kế, đề tài dùng các mô hình UML quen thuộc (sơ đồ use case, sơ đồ tuần tự, sơ đồ máy trạng thái) cùng sơ đồ thực thể quan hệ cho cơ sở dữ liệu, và áp dụng kỹ thuật MoSCoW để giữ phạm vi MVP khỏi phình ra ngoài kế hoạch.

Khi bước vào hiện thực, phương pháp thực nghiệm giữ vai trò chính. Hệ thống được chạy thử trên AWS qua nhiều kịch bản vòng đời khác nhau trên máy ảo Android, nhằm kiểm tra độ ổn định của luồng xử lý, độ trễ gửi lệnh và khả năng phục hồi sau khi mất mạng; ở giai đoạn dựng backend, Postman được dùng để mô phỏng và kiểm thử API trước khi ghép với ứng dụng Android. Xuyên suốt quá trình, đề tài bám sát góp ý của giảng viên hướng dẫn và tài liệu kỹ thuật của cộng đồng Android, AWS, Firebase để điều chỉnh thiết kế khi cần.

## 1.3 Cấu trúc báo cáo

Báo cáo gồm năm chương.

Chương 1 phác họa bức tranh chung: bối cảnh trả góp thiết bị, các thách thức kỹ thuật, kết quả khảo sát những giải pháp MDM hiện có, cùng mục tiêu, phạm vi, đối tượng và phương pháp nghiên cứu.

Chương 2 trình bày cơ sở lý thuyết và công nghệ nền tảng: Android Device Policy Controller và chế độ Device Owner, kiến trúc serverless trên AWS Lambda, GraphQL với AWS AppSync, hàng đợi Amazon SQS, mô hình truyền lệnh push kết hợp pull qua Firebase Cloud Messaging, cơ sở dữ liệu PostgreSQL, cùng các công nghệ phía giao diện (React) và phía thiết bị (Kotlin, Jetpack Compose).

Chương 3 đi vào phân tích và thiết kế: phân tích yêu cầu (use case, yêu cầu chức năng và phi chức năng, ưu tiên hóa MoSCoW), thiết kế kiến trúc tổng thể năm dịch vụ, thiết kế cơ sở dữ liệu và máy trạng thái, thiết kế API cùng các luồng xử lý, và thiết kế giao diện Web Admin Console.

Chương 4 mô tả quá trình hiện thực theo bốn giai đoạn (hạ tầng, backend, ứng dụng Android và Web Admin Console), kèm công tác kiểm thử đầu cuối và đo lường hiệu năng.

Chương 5 tổng kết kết quả đạt được so với mục tiêu ban đầu, nhìn lại các hạn chế cùng bài học rút ra, và đề xuất hướng phát triển tiếp theo.
