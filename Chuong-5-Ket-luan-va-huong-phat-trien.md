# Chương 5. Kết luận và hướng phát triển

Chương cuối nhìn lại toàn bộ chặng đường của đề tài: đối chiếu những gì làm được với mục tiêu đặt ra ở Chương 1, nhận diện thẳng thắn các giới hạn của bản hiện thực cùng bài học rút ra từ chúng, và phác ra những hướng đi tiếp nếu hệ thống được phát triển xa hơn.

## 5.1 Kết quả đạt được

Năm mục tiêu cụ thể nêu ở mục 1.2.1 đều đã hoàn thành. Sản phẩm cuối là một hệ thống MDM hoàn chỉnh, chạy được trọn vòng đời thiết bị trên hạ tầng đã triển khai thật, từ lúc nạp máy vào kho cho tới khi tất toán hợp đồng và thu hồi.

Ở mục tiêu khảo sát, đề tài đã đối chiếu ba nền tảng MDM thương mại (Scalefusion, Hexnode, Esper) cùng bộ dịch vụ serverless của AWS, từ đó rút ra khoảng trống mà các giải pháp đóng gói để lại cho bài toán khóa thiết bị theo hợp đồng trả góp: không nền tảng nào công khai chức năng này, và tất cả đều buộc người dùng vào chi phí theo đầu thiết bị mỗi tháng. Chính kết luận đó định hướng cho quyết định tự xây một DPC riêng trên nền serverless thay vì mua giải pháp có sẵn.

Phần phân tích nghiệp vụ đã trừu tượng hóa vòng đời thiết bị của hai nghiệp vụ quản lý kho và trả góp thành một máy trạng thái gồm sáu trạng thái và mười hành động, toàn bộ được khai báo bằng dữ liệu seed qua các migration Alembic chứ không gắn cứng trong mã. Cách làm này cho phép sửa hay mở rộng quy tắc chuyển trạng thái mà không phải đụng tới logic của các Lambda.

Thiết kế backend đạt đúng kiến trúc đặt ra: năm dịch vụ Lambda độc lập liên lạc qua hai hàng đợi SQS, với hai bất biến cốt lõi được giữ ở tầng có thẩm quyền. Cơ chế khóa đơn luồng qua trường `assigned_action_id` bảo đảm mỗi thiết bị tại một thời điểm chỉ nhận đúng một hành động, và việc dồn toàn bộ thao tác ghi chuyển trạng thái về một mình dịch vụ applier loại bỏ nguy cơ nhiều nơi cùng sửa trạng thái. Bài kiểm thử tranh chấp ở Chương 4 đã xác nhận điều này: hai lệnh khóa bắn đồng thời đều lọt qua cửa kiểm tra ở resolver, nhưng dưới khóa hàng của processor chỉ đúng một milestone được ghi. Trạng thái không bị ghi đè sai.

Cả ba thành phần phần mềm đã được hiện thực trọn vẹn và ghép nối thành công: Web Admin Console trên React và Apollo, backend serverless trên Lambda, AppSync và RDS PostgreSQL, cùng ứng dụng Android DPC viết bằng Kotlin với Jetpack Compose và tích hợp Firebase Cloud Messaging. Mô hình truyền lệnh push kết hợp pull hoạt động đúng như thiết kế: máy chủ chỉ gửi một thông điệp đánh thức nhẹ qua FCM, còn thiết bị chủ động gọi về để nhận và xác nhận lệnh.

Sau cùng, công tác kiểm thử đầu cuối đã chứng thực hệ thống vận hành đúng trên môi trường thật. Script kiểm thử vòng đời chạy với stack đã triển khai cho kết quả toàn bộ kịch bản đạt trong 24,1 giây, phủ cả luồng chính diện mười milestone, năm kịch bản phản diện kiểm tra mã lỗi, lẫn kịch bản tranh chấp khóa; bộ unit test phía console gồm hai mươi test case cũng đạt toàn bộ. Số liệu độ trễ đo được cho thấy khi hệ thống đã ấm, một chu trình lệnh trọn vẹn từ lúc quản trị viên phát đến lúc trạng thái đổi xong chỉ mất dưới một giây, phù hợp với mục tiêu truyền lệnh trong vài giây đặt ra ở Chương 1. Ngoài lần chạy tự động, vòng đời còn được điều khiển tay từ console trên một máy ảo Android thật, nơi mỗi lệnh đi qua trọn đường ống FCM và đổi màn hình tương ứng, cho thấy hệ thống chạy được đầu cuối chứ không chỉ ở mức mô phỏng HTTP.

## 5.2 Hạn chế và bài học kinh nghiệm

Đề tài dừng ở mức một bản MVP. Đi kèm với nó là một số giới hạn cần nói rõ, để tránh đánh giá quá lời về phạm vi thực sự đã làm được.

Giới hạn dễ thấy nhất nằm ở khâu cấp quyền Device Owner. Trong môi trường demo, quyền này được thiết lập bằng lệnh ADB ngay sau khi cài đặt, một cách làm tiện cho thử nghiệm nhưng không phản ánh quy trình provisioning thực tế trên thiết bị bán ra. Cũng trong môi trường máy ảo, việc xác định danh tính thiết bị qua IMEI phải nương theo đặc thù của máy ảo thay vì một thiết bị thật có SIM. Toàn bộ kiểm thử mới dừng ở máy ảo Pixel 6, chưa chạy trên một dải thiết bị thật đa dạng về nhà sản xuất và phiên bản Android.

Một số lựa chọn ở bản demo được giữ lại có chủ đích nhưng chưa đạt chuẩn vận hành thật. Cơ sở dữ liệu RDS được đặt ở subnet công khai cho thuận tiện phát triển, trong khi thiết kế mục tiêu hướng tới đặt nó trong subnet riêng tư truy cập qua bastion. Ứng dụng DPC dùng chung một khóa nội bộ tĩnh nhúng trong `BuildConfig` thay vì cấp khóa riêng cho từng thiết bị. Web Admin Console cập nhật dữ liệu bằng cách poll mỗi mười giây chứ chưa dùng cơ chế đẩy thời gian thực, và việc giới hạn tần suất cho dịch vụ checkin tuy được nhìn nhận là một yêu cầu bảo mật cần thiết nhưng đã được hoãn lại sau MVP.

Về kiểm thử, backend không có bộ unit test Python riêng; tính đúng đắn của nó được xác nhận gián tiếp qua kiểm thử đầu cuối. Số liệu độ trễ ở Chương 4 cũng cần đọc thận trọng. Đó là kết quả của một lần chạy đơn chứ không phải trung bình thống kê, nên chỉ nên xem như một chỉ dấu về độ lớn thay vì một con số chuẩn để so sánh.

Quá trình làm đề tài để lại vài bài học đáng giữ. Việc đưa máy trạng thái thành dữ liệu cấu hình thay vì gắn cứng trong mã đã chứng tỏ giá trị mỗi khi cần điều chỉnh quy tắc, vì thay đổi chỉ nằm ở một chỗ. Quyết định dồn mọi thao tác ghi chuyển trạng thái về một dịch vụ duy nhất, dù thoạt nhìn có vẻ kém song song, lại là điều giúp tránh được cả một lớp lỗi tranh chấp khó tái hiện. Và việc chấp nhận mô hình nhất quán cuối cùng buộc cả phía kiểm thử lẫn phía client phải poll thay vì giả định kết quả tức thời, một kỷ luật tuy phiền nhưng phản ánh đúng bản chất của một hệ phân tán bất đồng bộ.

## 5.3 Hướng phát triển

Từ những giới hạn trên, có thể vạch ra vài hướng phát triển tự nhiên cho hệ thống. Phần lớn trong số đó đã rõ ngay từ bây giờ.

Hướng cấp thiết nhất để tiến gần môi trường thật là thay quy trình cấp quyền bằng ADB bằng provisioning zero-touch qua mã QR hoặc NFC, cho phép thiết bị trở thành Device Owner ngay trong bước cài đặt ban đầu mà không cần thao tác thủ công. Đi cùng với nó là việc siết lại bảo mật: cấp khóa API riêng cho từng thiết bị thay cho khóa tĩnh dùng chung, bổ sung kiểm tra tính toàn vẹn qua Play Integrity, đưa cơ sở dữ liệu về subnet riêng tư và bật giới hạn tần suất cho dịch vụ checkin.

Về trải nghiệm vận hành, có thể thay cơ chế poll mười giây của console bằng GraphQL subscriptions của AppSync để giao diện phản ánh trạng thái thiết bị gần như tức thời. Ở tầng nghiệp vụ, hệ thống có thể mở rộng để hỗ trợ đa tổ chức, tách dữ liệu và phân quyền theo từng đơn vị, phục vụ kịch bản nhiều doanh nghiệp dùng chung một nền tảng.

Về quy trình phát triển, một pipeline CI/CD tự động cùng một bộ kiểm thử đầu cuối tự động hóa sẽ giúp việc triển khai an toàn và lặp lại được, thay cho các bước thủ công hiện tại. Xa hơn, hệ thống có thể mở rộng sang nền tảng iOS để quản lý đội thiết bị hỗn hợp, và bổ sung các cấu hình quản trị nâng cao như VPN hay Wi-Fi profile mà bản MVP đã chủ động gác lại.

Tựu trung, đề tài đã chứng minh được tính khả thi của một nền tảng MDM chi phí thấp, tự triển khai trên nền serverless cho bài toán quản lý thiết bị trả góp, và để ngỏ một lộ trình rõ ràng để đưa bản MVP này tiến tới một sản phẩm hoàn chỉnh.
