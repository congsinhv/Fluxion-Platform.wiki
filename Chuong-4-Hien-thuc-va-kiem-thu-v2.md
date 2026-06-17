# Chương 4. Hiện thực và kiểm thử

Chương này mô tả quá trình đưa thiết kế ở Chương 3 thành sản phẩm chạy được, theo bốn giai đoạn: hạ tầng, backend, ứng dụng Android DPC và Web Admin Console. Phần cuối trình bày công tác kiểm thử, gồm bộ kiểm thử đầu cuối chạy trên stack đã triển khai, các unit test phía giao diện, và số liệu độ trễ đo được từ lần chạy kiểm thử thực tế.

## 4.1 Môi trường và công cụ phát triển

Toàn bộ mã nguồn được tổ chức trong một monorepo dùng npm workspaces, gom ba ứng dụng (backend, frontend, client Android) cùng phần hạ tầng vào một kho duy nhất. Cách tổ chức này cho phép một lệnh `npm install` chuẩn bị đồng thời workspace hạ tầng và frontend, còn các script chung như lint, format, migration đặt ở gốc kho.

Mỗi tầng dùng bộ công cụ riêng phù hợp với ngôn ngữ của nó. Backend viết bằng Python 3.12, kiểm tra chất lượng mã bằng ruff (cả lint lẫn format). Frontend dùng Node.js 20 trở lên với Vite làm công cụ build, vitest cho unit test, ESLint ở chế độ không chấp nhận cảnh báo, và TypeScript ở chế độ kiểm tra kiểu nghiêm ngặt. Ứng dụng Android build bằng Gradle trên JVM 17, viết bằng Kotlin với minSdk 28 và targetSdk 34. Hạ tầng định nghĩa bằng AWS CDK trên TypeScript.

Môi trường phát triển cục bộ dựa vào Docker: một container PostgreSQL 15 (image `postgres:15-alpine`) được khởi động bằng `npm run db:up`, sau đó `npm run db:migrate` chạy chuỗi migration Alembic để dựng lược đồ và nạp toàn bộ dữ liệu seed của máy trạng thái. Bước migrate là điều kiện tiên quyết: thiếu nó, hệ thống không có trạng thái hay hành động nào để vận hành. Phía thiết bị, môi trường thử nghiệm là máy ảo Pixel 6 chạy image Google APIs ở API 33; loại image này là bắt buộc vì bản Google Play chặn thiết lập Device Owner do có sẵn tài khoản, còn bản AOSP thiếu Firebase Cloud Messaging. Trong giai đoạn dựng backend, Postman được dùng để gọi thử các endpoint trước khi ghép với ứng dụng Android.

## 4.2 Hiện thực hạ tầng

Hạ tầng được mô tả trọn vẹn trong một stack CDK tên `FluxionStack`, chia thành sáu construct theo từng nhóm tài nguyên: `auth` (Cognito user pool, tắt tự đăng ký), `secrets` (hai secret trong Secrets Manager cho tài khoản dịch vụ Firebase và khóa nội bộ dùng chung của DPC), `messaging` (hai hàng đợi SQS cùng Dead Letter Queue), `database` (RDS PostgreSQL 15), `lambdas` (năm hàm) và `api` (AppSync cùng API Gateway). Việc tách construct giúp mỗi nhóm tài nguyên có thể đọc và sửa độc lập, còn stack chính chỉ làm nhiệm vụ nối chúng lại theo đúng quan hệ phụ thuộc.

Cả năm hàm Lambda dùng chung một cấu hình nền: runtime Python 3.12, bộ nhớ 512 MB, timeout 30 giây. Mã của mỗi hàm được đóng gói bằng Docker bundling, trong đó mỗi thư mục Lambda là một asset tự chứa. Một chi tiết kết nối đáng chú ý: dịch vụ enroll cần trả về cho thiết bị địa chỉ endpoint checkin để thiết bị biết gọi về đâu, nên sau khi construct `api` được tạo, stack gán biến môi trường `CHECKIN_PUBLIC_URL` ngược lại cho hai hàm enroll và checkin.

Quy trình triển khai lần đầu gồm bốn bước thủ công sau `cdk deploy`: nạp nội dung tài khoản dịch vụ Firebase vào secret tương ứng, chạy script tạo tài khoản quản trị trên Cognito, sao chép các output của stack (URL AppSync, ID user pool, endpoint API) vào file `.env` của frontend và `local.properties` của client Android. Cơ sở dữ liệu trên RDS được dựng lược đồ bằng đúng chuỗi migration Alembic dùng cho môi trường cục bộ, bảo đảm hai môi trường luôn đồng nhất về cấu trúc.

## 4.3 Hiện thực backend

Backend gồm năm thư mục Lambda đặt cạnh nhau, mỗi thư mục là một đơn vị triển khai hoàn chỉnh. Có một quyết định tổ chức mã đáng bàn ở đây: các tệp hạ tầng dùng chung (`config.py`, `constants.py`, `db.py`, `errors.py`, `sqs_client.py`) không được tách thành một package chung mà mỗi Lambda giữ một bản sao đầy đủ. Trùng lặp này là có chủ đích. Cơ chế đóng gói Docker của CDK coi mỗi thư mục là một asset độc lập; khi thử tách package chung, việc băm asset bị phá vỡ và các hàm không còn triển khai độc lập được nữa. Đổi lại, khi sửa một tệp dùng chung, thay đổi phải được nhân bản sang cả năm thư mục, một chi phí chấp nhận được với quy mô đề tài.

Mỗi Lambda hiện thực vai trò đã thiết kế ở mục 3.2.1 theo một trong ba khuôn dạng. Dịch vụ resolver nhận sự kiện trực tiếp từ AppSync: tệp `handler.py` đọc tên field GraphQL rồi tra trong các bảng định tuyến `QUERY_HANDLERS` và `MUTATION_HANDLERS`, mỗi thực thể (device, milestone, tac, message template, device upload, metadata) có một module riêng trong thư mục `resolvers/`. Hai dịch vụ enroll và checkin là ứng dụng FastAPI chạy qua adapter Mangum, định nghĩa route trong thư mục `routes/`; khuôn dạng này cho phép tận dụng validation và mô hình xử lý lỗi của FastAPI trong môi trường Lambda. Hai dịch vụ processor và applier là consumer SQS thuần túy với một tệp `sqs_consumer.py` xử lý từng message theo lô.

Tầng truy cập dữ liệu theo một mẫu thống nhất ở cả năm hàm. Mỗi hàm giữ một kết nối psycopg duy nhất ở phạm vi module, khởi tạo một lần khi container Lambda nóng lên và tái dùng cho các lần gọi sau, giúp giảm đáng kể chi phí mở kết nối. Kết nối chạy ở chế độ autocommit; những thao tác ghi nhiều câu lệnh được bọc trong transaction tường minh. Toàn bộ giá trị truyền vào câu SQL đều đi qua tham số bind dạng `%(name)s`, không bao giờ nội suy chuỗi, loại trừ nguy cơ SQL injection ngay từ quy ước viết mã. Lỗi nghiệp vụ được biểu diễn bằng một lớp `AppError` mang mã lỗi và thông điệp; phía GraphQL, handler chuyển nó thành phản hồi lỗi có cấu trúc để frontend phân nhánh theo mã thay vì so khớp chuỗi.

Thông tin kết nối cơ sở dữ liệu được phân giải theo môi trường: biến `DATABASE_URL` khi chạy cục bộ, hoặc tra Secrets Manager qua ARN khi chạy trên AWS. Nhờ vậy cùng một mã nguồn chạy được ở cả hai nơi mà không đổi một dòng nào.

## 4.4 Hiện thực ứng dụng Android DPC

Ứng dụng phía thiết bị là một module Gradle duy nhất, gói `com.fluxion.client`, với khoảng hai mươi tệp Kotlin chia theo bốn nhóm trách nhiệm.

Nhóm nền tảng quản trị gồm `FluxionDeviceAdminReceiver`, điểm neo để hệ điều hành công nhận ứng dụng là Device Admin, và `CommandExecutor`, nơi mọi lệnh từ máy chủ được ánh xạ thành lời gọi `DevicePolicyManager` theo `action_type`: khóa máy bằng chế độ Lock Task, mở khóa, hiển thị thông báo, hay chuyển sang màn hình thu hồi. Trong môi trường demo, quyền Device Owner được cấp qua lệnh `adb shell dpm set-device-owner` ngay sau khi cài đặt.

Nhóm giao tiếp mạng gồm `ApiClient` dựng trên Retrofit để gọi hai endpoint REST, các DTO ánh xạ đúng hợp đồng JSON của backend, và `SecureStorage` bọc EncryptedSharedPreferences để cất khóa API mà thiết bị nhận được lúc enroll. Việc xác định danh tính thiết bị dựa vào số IMEI: vì ứng dụng giữ quyền Device Owner nên nó có đặc quyền đọc IMEI qua `TelephonyManager`, và quản trị viên nạp trước số này lên hệ thống để bước enroll khớp được thiết bị. Trên máy ảo Google APIs dùng để thử nghiệm, giá trị đọc được là một IMEI hợp lệ cố định của image. Khi ứng dụng không có quyền đọc IMEI, nó suy ra một dãy mười lăm chữ số từ `ANDROID_ID` làm phương án dự phòng.

Nhóm xử lý nền là trái tim của mô hình hướng sự kiện. `FluxionFcmService` nhận data message đánh thức từ FCM và lập tức xếp một lượt checkin. `CheckinWorker`, dựng trên WorkManager, thực hiện lượt gọi checkin thực sự: gửi heartbeat, nhận lệnh nếu có, giao cho `CommandExecutor` thực thi, rồi gọi lại checkin để báo kết quả. Nhờ WorkManager, các lượt checkin sống sót qua việc ứng dụng bị đóng hay thiết bị khởi động lại, và chu kỳ checkin tuân theo giá trị máy chủ trả về trong mỗi phản hồi.

Nhóm giao diện dùng Jetpack Compose với các màn hình phản chiếu đúng trạng thái thiết bị trong máy trạng thái: màn hình điều khoản khi mới cài, màn hình đang enroll, màn hình hoạt động bình thường, màn hình bị khóa (một Activity riêng chạy ở chế độ Lock Task, người dùng không thoát ra được), và màn hình đã thu hồi. Trạng thái nội bộ được phát qua `DeviceStateEvents` để giao diện chuyển màn hình ngay khi một lệnh được thực thi.

Các hình từ 4.1 đến 4.5 là ảnh chụp ứng dụng DPC chạy thật trên máy ảo Android (image Google APIs, API 34) trong một phiên kiểm thử đầu cuối với hệ thống đã triển khai. Thiết bị được điều khiển từ Web Admin Console; mỗi lệnh đi qua trọn đường ống FCM rồi đổi màn hình tương ứng. Khi mới cài và mở lần đầu, ứng dụng hiển thị màn hình điều khoản (Hình 4.1); sau khi enroll và được kích hoạt, thiết bị chuyển sang màn hình hoạt động kèm thông báo chào mừng (Hình 4.2). Khi quản trị viên phát lệnh khóa, thiết bị nhận tín hiệu đánh thức và chuyển sang màn hình khóa toàn phần ở chế độ Lock Task (Hình 4.3); lệnh mở khóa đưa thiết bị trở lại hoạt động (Hình 4.4). Cuối cùng, lệnh thu hồi đưa thiết bị về màn hình đã thu hồi, đồng thời ứng dụng tự giải phóng quyền Device Owner (Hình 4.5).

![Màn hình điều khoản EULA của ứng dụng DPC](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-dpc-eula.png)

**Hình 4.1.** Màn hình điều khoản EULA khi cài đặt ứng dụng DPC lần đầu.

![Màn hình hoạt động sau khi kích hoạt](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-dpc-active.png)

**Hình 4.2.** Thiết bị ở trạng thái ACTIVE kèm thông báo chào mừng (mẫu FULLSCREEN của hành động ACTIVATE).

![Màn hình khóa toàn phần ở chế độ Lock Task](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-dpc-locked.png)

**Hình 4.3.** Thiết bị bị khóa từ xa, hiển thị màn hình kiosk toàn phần (Lock Task) sau lệnh LOCK.

![Màn hình hoạt động sau khi mở khóa](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-dpc-unlocked.png)

**Hình 4.4.** Thiết bị trở lại ACTIVE sau lệnh UNLOCK.

![Màn hình đã thu hồi](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-dpc-released.png)

**Hình 4.5.** Thiết bị ở trạng thái RELEASED; ứng dụng đã tự giải phóng quyền Device Owner.

## 4.5 Hiện thực Web Admin Console

Web Admin Console gồm chín trang, mỗi trang là một component React đặt trong `src/pages/`: đăng nhập, danh sách thiết bị theo trạng thái, chi tiết thiết bị, nạp IMEI, lịch sử nạp, quản lý mẫu thông báo, quản lý TAC, và hai trang cấu hình hiển thị danh mục trạng thái cùng hành động của hệ thống. Bộ khung điều hướng (`Shell`) dựng thanh bên trái với các nhóm thu gọn theo nghiệp vụ; mỗi mục trạng thái là một liên kết sâu dạng `/devices?service=X&state=Y`, cho phép đánh dấu trang hoặc chia sẻ trực tiếp một bộ lọc.

Lớp dữ liệu dùng Apollo Client với kiểu TypeScript sinh tự động từ lược đồ GraphQL: sau mỗi lần lược đồ thay đổi, lệnh codegen tái sinh toàn bộ kiểu và hook truy vấn, nên sai lệch giữa frontend và hợp đồng API bị bắt ngay lúc biên dịch thay vì lúc chạy. Các trang dữ liệu poll mỗi mười giây như đã nêu ở mục 3.7. Trang chi tiết thiết bị hiển thị dòng thời gian milestones, trong đó mỗi cặp REQUESTED và APPLIED của cùng một hành động được ghép lại thành một mục có trạng thái hoàn thành, còn REQUESTED chưa có hồi kết hiển thị là đang chờ; logic ghép cặp này cùng logic lọc hành động khả dụng theo trạng thái là hai phần được phủ unit test kỹ nhất (mục 4.6.2).

Các hình từ 4.6 đến 4.14 là ảnh chụp console chạy thật trên bản đã triển khai. Quản trị viên đăng nhập qua màn hình Cognito (Hình 4.6) rồi vào danh sách thiết bị với bộ lọc và ô tìm theo IMEI (Hình 4.7). Trang chi tiết một thiết bị hiển thị thông tin cùng dòng thời gian milestones; Hình 4.8 cho thấy đầy đủ dấu vết của một thiết bị đã đi trọn vòng đời, từ nạp kho qua đăng ký, enroll, kích hoạt, khóa, mở khóa đến thu hồi. Việc nạp IMEI thực hiện qua một hộp thoại đơn giản (Hình 4.9), và toàn bộ lịch sử nạp được liệt kê kèm trạng thái (Hình 4.10). Hình 4.11 là trang quản lý TAC. Ba trang cấu hình chỉ đọc phản ánh trực tiếp dữ liệu seed của máy trạng thái: danh mục trạng thái (Hình 4.12), bảng chuyển trạng thái với tác nhân cùng trạng thái nguồn và đích (Hình 4.13), và danh mục mẫu thông báo (Hình 4.14).

![Màn hình đăng nhập Cognito của Web Admin Console](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-login.png)

**Hình 4.6.** Màn hình đăng nhập của Web Admin Console (xác thực qua Amazon Cognito).

![Danh sách thiết bị](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-devices.png)

**Hình 4.7.** Danh sách thiết bị toàn hệ thống với trạng thái và bộ lọc theo IMEI.

![Chi tiết thiết bị kèm dòng thời gian milestones](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-device-detail.png)

**Hình 4.8.** Trang chi tiết thiết bị với dòng thời gian milestones của trọn vòng đời.

![Hộp thoại nạp IMEI](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-upload-imei.png)

**Hình 4.9.** Hộp thoại nạp IMEI đơn lẻ; máy chủ tự tra TAC từ tám chữ số đầu.

![Lịch sử nạp IMEI](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-upload-history.png)

**Hình 4.10.** Lịch sử nạp IMEI kèm nguồn, trạng thái và người thực hiện.

![Trang quản lý TAC](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-tacs.png)

**Hình 4.11.** Trang quản lý cơ sở dữ liệu TAC.

![Cấu hình trạng thái (chỉ đọc)](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-states.png)

**Hình 4.12.** Danh mục trạng thái của nghiệp vụ Device Financing (chỉ đọc, từ dữ liệu seed).

![Cấu hình hành động (chỉ đọc)](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-actions.png)

**Hình 4.13.** Bảng chuyển trạng thái: tác nhân, trạng thái nguồn và đích của từng hành động.

![Danh mục mẫu thông báo](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/ch4v2-console-templates.png)

**Hình 4.14.** Danh mục mẫu thông báo dùng cho các hành động cần thông báo.

## 4.6 Kiểm thử

Chiến lược kiểm thử của đề tài tập trung vào hai tầng có giá trị xác nhận cao nhất: một bộ kiểm thử đầu cuối chạy trên hệ thống đã triển khai thật để xác nhận hành vi của toàn bộ đường ống bất đồng bộ, và các unit test phía frontend cho những khối logic thuần túy. Backend không có bộ unit test Python riêng; tính đúng đắn của nó được xác nhận gián tiếp nhưng toàn diện qua kiểm thử đầu cuối, vốn đi xuyên qua cả năm Lambda, hai hàng đợi và cơ sở dữ liệu thật.

### 4.6.1 Kiểm thử đầu cuối trên stack đã triển khai

Script `lifecycle-test.py` chạy với stack thật trên AWS và mô phỏng vai trò thiết bị qua HTTP. Vì mọi thao tác ghi trong hệ thống đều bất đồng bộ, script không giả định kết quả tức thời mà poll trạng thái thiết bị cho tới khi chuyển đúng, phản ánh trung thực cách một client thật phải tương tác với hệ thống.

Bài kiểm thử đi qua ba nhóm kịch bản. Nhóm thứ nhất là vòng đời chính diện: đăng nhập Cognito, xác nhận cấu hình hệ thống trả về đúng hai nghiệp vụ, sáu trạng thái và mười hành động, rồi lần lượt nạp IMEI (thiết bị vào IDLE), phát REGISTER (sang REGISTERED), gọi enroll nhận khóa API có tiền tố `mdm_live_` (sang ENROLLED, hệ thống tự nối tiếp ACTIVATE), pull lệnh ACTIVATE qua checkin và ack (sang ACTIVE), thực hiện trọn chu trình LOCK rồi UNLOCK, và cuối cùng đối chiếu dòng milestones ghi đủ cặp REQUESTED cùng APPLIED cho cả sáu loại hành động đã đi qua.

Nhóm thứ hai gồm năm kịch bản phản diện, xác nhận hệ thống từ chối đúng và trả đúng mã lỗi: enroll với IMEI không tồn tại (404 DEVICE_NOT_FOUND), IMEI sai định dạng (400 INVALID_IMEI_FORMAT), checkin với khóa API giả (403 INVALID_CREDENTIALS), phát hành động sai trạng thái nguồn (INVALID_STATE), và ack với mã lệnh không tồn tại (400 UNKNOWN_COMMAND_ID).

Nhóm thứ ba nhắm thẳng vào cơ chế khóa đơn luồng: hai mutation LOCK giống hệt nhau được bắn đồng thời từ hai luồng vào cùng một thiết bị. Vì bước kiểm tra bận ở resolver chỉ là đọc thường (best-effort), cả hai có thể cùng được chấp nhận ở cửa vào; phép thử khẳng định rằng dưới khóa hàng FOR UPDATE của processor, chỉ đúng một milestone REQUESTED được ghi, message thua cuộc bị loại bỏ êm. Lần chạy thực tế ghi nhận cả hai dispatch được chấp nhận ở resolver nhưng delta REQUESTED bằng đúng 1, xác nhận bất biến một-hành-động-một-thiết-bị được giữ ở tầng có thẩm quyền.

Lần chạy ngày 11/06/2026 cho kết quả toàn bộ kịch bản đạt, tổng thời gian 24,1 giây.

### 4.6.2 Unit test phía frontend

Bộ test vitest gồm 20 test case trong bốn tệp, tất cả đạt, tập trung vào ba khối logic thuần túy nhiều nhánh rẽ nhất của console. Khối khả dụng hành động (`availableActions`, `isDispatchDisabled`) xác nhận trang chi tiết chỉ đưa ra những hành động OPERATOR khớp đồng thời nghiệp vụ và trạng thái hiện tại của thiết bị, loại các hành động SYSTEM khỏi giao diện kể cả khi trạng thái khớp, vẫn hiện REGISTER cho thiết bị kho ở IDLE (trường hợp vắt ngang hai nghiệp vụ), và vô hiệu nút phát lệnh khi thiết bị đang giữ một hành động chưa xong. Khối dòng thời gian (`groupMilestones`) xác nhận từng cặp REQUESTED và APPLIED được ghép theo đúng hành động, REQUESTED đơn lẻ hiển thị là đang chờ, và nút nạp ban đầu được dựng thành một mốc khởi đầu riêng. Khối điều hướng xác nhận hợp đồng liên kết sâu của thanh bên: đủ liên kết cho mọi tổ hợp nghiệp vụ và trạng thái, đánh dấu đúng mục đang mở theo URL.

### 4.6.3 Số liệu độ trễ từ lần chạy kiểm thử

Bảng 4.1 trích số liệu thời gian từ lần chạy kiểm thử đầu cuối nói trên, đo tại máy phát triển ở Việt Nam gọi tới vùng ap-southeast-1. Khi đọc các con số này cần giữ vài lưu ý. Đây là một lần chạy đơn chứ không phải trung bình thống kê, và vì script poll với bước 0,6 giây, mỗi số đo độ trễ chuyển trạng thái mang sai số cộng tối đa chừng ấy. Các bước đầu của lần chạy còn gánh cả chi phí khởi động nguội của những Lambda chưa nóng, trong khi các bước sau hưởng lợi từ container đã ấm; khoảng cách giữa chu trình LOCK (3,1 giây, đường ống vừa nóng dần) và chu trình UNLOCK (0,9 giây, toàn bộ đã ấm) minh họa rõ ảnh hưởng của cold start đã bàn ở mục 2.2.

**Bảng 4.1. Thời gian đo được trong lần chạy kiểm thử đầu cuối (11/06/2026)**

| Bước | Đường đi qua hệ thống | Thời gian |
|---|---|---|
| Đăng nhập Cognito | Cognito USER_PASSWORD_AUTH | 0,7 s |
| Nạp IMEI (đồng bộ) | AppSync → resolver → ghi DB trực tiếp | 0,3 s |
| REGISTER: phát lệnh đến khi áp dụng | resolver → SQS → processor → SQS → applier | 5,5 s |
| Enroll trả khóa API | API Gateway → enroll (cấp khóa, xếp hàng) | 3,5 s |
| ENROLLED + sẵn lệnh ACTIVATE để pull | processor xử lý ENROLL, applier áp, tự nối ACTIVATE | 3,5 s |
| Ack ACTIVATE đến khi sang ACTIVE | checkin → SQS → applier (đã ấm) | 0,4 s |
| Chu trình LOCK trọn vẹn (phát, pull, ack, áp) | toàn đường ống | 3,1 s |
| Chu trình UNLOCK trọn vẹn | toàn đường ống (đã ấm) | 0,9 s |
| Toàn bộ bài kiểm thử (kể cả kịch bản phản diện) | | 24,1 s |

Hai con số đáng chú ý nhất nằm ở cuối: khi hệ thống đã ấm, một chu trình lệnh trọn vẹn từ lúc quản trị viên phát cho tới lúc trạng thái đổi xong chỉ mất dưới một giây, còn ở điều kiện nguội nhất cũng nằm trong khoảng vài giây, phù hợp với mục tiêu độ trễ truyền lệnh đặt ra ở Chương 1. Lưu ý rằng bài kiểm thử mô phỏng phía thiết bị qua HTTP nên các số trên chưa bao gồm độ trễ giao thông điệp đánh thức của FCM; thành phần đó phụ thuộc hạ tầng Google và được quan sát riêng trong các phiên demo với máy ảo, nơi thông điệp đánh thức thường tới trong vòng vài giây sau khi processor gửi.
