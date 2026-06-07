# Đặc tả yêu cầu hệ thống

Tài liệu đặc tả yêu cầu cho hệ thống Fluxion, được rút ra từ đề cương và đối chiếu trực tiếp với mã nguồn đã hiện thực để bảo đảm đặc tả khớp với sản phẩm. Nội dung này phục vụ mục Phân tích yêu cầu của báo cáo (mục 2.2.1) và làm cơ sở cho phần xác định phạm vi.

## 1. Tác nhân và phạm vi

Hệ thống có hai tác nhân chính. Tác nhân Operator là người quản trị, thao tác qua Web Admin Console và thực hiện các hành động vận hành. Tác nhân System là các thành phần tự động của hệ thống cùng với ứng dụng DPC trên thiết bị, thực thi các bước không cần con người can thiệp như enroll và áp dụng lệnh.

Hệ thống quản lý vòng đời thiết bị theo hai nghiệp vụ là quản lý kho (INVENTORY) và cho thuê hoặc trả góp (DEVICE_FINANCING), mỗi nghiệp vụ có máy trạng thái riêng. Vòng đời gồm sáu trạng thái: IDLE, REGISTERED, ENROLLED, ACTIVE, LOCKED, RELEASED. Việc chuyển trạng thái được điều khiển bởi mười loại hành động: UPLOAD, REGISTER, ENROLL, ACTIVATE, LOCK, UNLOCK, NOTIFY_FROM_ACTIVE, NOTIFY_FROM_LOCKED, RELEASE_FROM_ACTIVE, RELEASE_FROM_LOCKED.

## 2. Yêu cầu chức năng

### 2.1 Quản trị thiết bị qua Web Admin Console

| Mã | Yêu cầu | Hiện thực |
|---|---|---|
| FR-A1 | Đăng nhập quản trị bằng tài khoản Cognito (email và mật khẩu) | LoginPage, Cognito user pool |
| FR-A2 | Xem danh sách thiết bị, lọc theo nghiệp vụ và trạng thái, tìm theo IMEI, phân trang | query listDevices |
| FR-A3 | Xem chi tiết một thiết bị kèm dòng thời gian milestones | query device, listMilestones |
| FR-A4 | Nạp IMEI đơn lẻ hoặc theo lô | mutation uploadImei |
| FR-A5 | Xem lịch sử nạp IMEI | query listDeviceUploads |
| FR-A6 | Phát một hành động vận hành lên thiết bị (activate, lock, unlock, notify, release) | mutation dispatchAction |
| FR-A7 | Quản lý mẫu thông báo (tạo, sửa, xóa), phân theo nghiệp vụ | createMessageTemplate, updateMessageTemplate, deleteMessageTemplate |
| FR-A8 | Quản lý cơ sở dữ liệu TAC (tạo, sửa, xóa, tìm kiếm) | createTac, updateTac, deleteTac |
| FR-A9 | Xem cấu hình trạng thái và hành động của hệ thống | query configMetadata |
| FR-A10 | Cập nhật dữ liệu thiết bị tự động theo chu kỳ 10 giây trên các trang dữ liệu | Apollo polling 10 giây |

### 2.2 Vòng đời thiết bị và máy trạng thái

| Mã | Yêu cầu | Hiện thực |
|---|---|---|
| FR-L1 | Nạp thiết bị mới vào kho, chuyển sang IDLE, ghi milestone đồng bộ không qua hàng đợi | hành động UPLOAD, xử lý inline |
| FR-L2 | Đăng ký thiết bị vào nghiệp vụ tài chính, IDLE chuyển REGISTERED | hành động REGISTER, actor SYSTEM |
| FR-L3 | Enroll thiết bị, REGISTERED chuyển ENROLLED, cấp api_key cho thiết bị | endpoint POST /v1/enroll |
| FR-L4 | Kích hoạt thiết bị, ENROLLED chuyển ACTIVE, có hỗ trợ mẫu thông báo | hành động ACTIVATE |
| FR-L5 | Khóa và mở khóa thiết bị, ACTIVE và LOCKED chuyển đổi qua lại | hành động LOCK, UNLOCK |
| FR-L6 | Gửi thông báo tới thiết bị mà không đổi trạng thái | NOTIFY_FROM_ACTIVE, NOTIFY_FROM_LOCKED |
| FR-L7 | Gỡ thiết bị khỏi chương trình, ACTIVE hoặc LOCKED chuyển RELEASED (trạng thái kết thúc) | RELEASE_FROM_ACTIVE, RELEASE_FROM_LOCKED |
| FR-L8 | Ghi nhận mỗi lần chuyển trạng thái thành một milestone với các trạng thái REQUESTED, APPLIED, FAILED | bảng milestones |
| FR-L9 | Bảo đảm tại một thời điểm chỉ một hành động được xử lý trên một thiết bị | khóa assigned_action_id với điều kiện IS NULL và FOR UPDATE |

### 2.3 Ứng dụng DPC trên thiết bị

| Mã | Yêu cầu | Hiện thực |
|---|---|---|
| FR-D1 | Thiết bị hoạt động ở chế độ Device Owner để có quyền quản trị mức hệ điều hành | DeviceOwnerReceiver, cấu hình qua adb trong demo |
| FR-D2 | Thiết bị enroll, lưu api_key an toàn trên thiết bị | EncryptedSharedPreferences |
| FR-D3 | Thiết bị checkin theo chu kỳ do máy chủ quyết định (60 giây khi có lệnh chờ, 3600 giây khi nhàn rỗi) | CheckinWorker |
| FR-D4 | Thiết bị nhận tín hiệu đánh thức qua FCM và chủ động checkin để lấy lệnh | FluxionFcmService, mô hình push kết hợp pull |
| FR-D5 | Thiết bị thực thi lệnh theo action_type và phản hồi kết quả thành công hoặc thất bại | CommandExecutor, endpoint POST /v1/checkin |
| FR-D6 | Thiết bị thực hiện khóa, mở khóa, hiển thị thông báo, hiển thị màn hình released theo lệnh | CommandExecutor, startLockTask |

### 2.4 Cấu hình và định danh

| Mã | Yêu cầu | Hiện thực |
|---|---|---|
| FR-C1 | Định danh thiết bị theo IMEI gồm 15 chữ số | kiểm tra độ dài 15 và toàn chữ số khi upload, enroll, checkin |
| FR-C2 | Quản lý mã TAC dùng để đối chiếu thông tin nhà sản xuất | bảng tac, các mutation TAC |
| FR-C3 | Định nghĩa trạng thái, hành động và mẫu thông báo qua dữ liệu seed của migration | migration 0003, 0004, 0005 |

## 3. Yêu cầu phi chức năng

### 3.1 Hiệu năng
NFR-P1: Độ trễ truyền lệnh đầu cuối qua FCM đặt mục tiêu không quá ba giây. NFR-P2: Chu kỳ checkin do máy chủ điều khiển, 60 giây khi có lệnh chờ và 3600 giây khi nhàn rỗi, nhằm cân bằng giữa độ trễ và tiêu thụ pin. NFR-P3: Truy vấn danh sách dùng phân trang con trỏ với giới hạn mặc định 50 và tối đa 200 bản ghi mỗi trang.

### 3.2 Bảo mật
NFR-S1: Tài khoản quản trị do quản trị viên tạo, tính năng tự đăng ký bị tắt. NFR-S2: Khóa API của từng thiết bị chỉ lưu dưới dạng băm SHA-256, bản rõ chỉ trả về một lần khi enroll. NFR-S3: Truy cập API quản trị được xác thực bằng Cognito JWT, thời hạn access token một giờ và refresh token ba mươi ngày. NFR-S4: Thông tin nhạy cảm như credential cơ sở dữ liệu, khóa Firebase và khóa DPC dùng chung được quản lý qua Secrets Manager. NFR-S5: Web Admin Console áp dụng Content Security Policy chặt nhằm giảm rủi ro XSS đối với JWT lưu trong localStorage. NFR-S6 (sau MVP): Giới hạn tần suất checkin theo từng thiết bị được xác định là một yêu cầu bảo mật cần thiết nhưng được hoãn sang sau MVP. Một bản thử nghiệm dùng giới hạn khoảng cách tối thiểu đã bị loại bỏ vì nó từ chối nhầm các checkin hợp lệ đến liên tiếp, do thiết bị thường pull lệnh rồi ack ngay sau khi thực thi. Phương án đúng cần cho phép các burst ngắn nhưng chặn flood kéo dài, dự kiến dùng bộ đếm theo cửa sổ thời gian lưu ở cơ sở dữ liệu hoặc throttling ở tầng API Gateway.

### 3.3 Độ tin cậy và nhất quán
NFR-R1: Mỗi thiết bị chỉ cho phép một hành động trong tiến trình tại một thời điểm thông qua khóa ở tầng cơ sở dữ liệu. NFR-R2: Việc xác nhận lệnh tại checkin là idempotent nhờ theo dõi command_id. NFR-R3: Hệ thống dùng hai hàng đợi SQS tách biệt để tránh tình huống một Event Source Mapping không khớp xóa mất message trước khi ESM khớp xử lý. NFR-R4: Message thất bại quá ba lần được chuyển sang Dead Letter Queue, thời gian lưu trữ DLQ là mười bốn ngày.

### 3.4 Khả năng truy vết
NFR-A1: Mọi lần chuyển trạng thái được ghi lại thành milestone bất biến với đầy đủ thông tin thiết bị, hành động, trạng thái nguồn, trạng thái đích, người yêu cầu, payload và thời điểm. Vòng đời chuẩn tạo ra mười milestone.

### 3.5 Khả năng mở rộng và vận hành
NFR-O1: Phần backend triển khai theo mô hình serverless với năm hàm Lambda không trạng thái (resolver, processor, enroll, checkin, applier), tự mở rộng theo tải. NFR-O2: Toàn bộ hạ tầng triển khai tại vùng ap-southeast-1. NFR-O3: Cơ sở dữ liệu là PostgreSQL 15 trên RDS; môi trường phát triển dùng subnet công khai, môi trường production hướng tới subnet riêng tư truy cập qua bastion.

## 4. Ưu tiên hóa phạm vi theo MoSCoW

Phần này chốt phạm vi MVP, đối chiếu với mục Phạm vi của đề cương.

**Must have (bắt buộc, đã hiện thực):** quản lý vòng đời sáu trạng thái và mười hành động; nạp IMEI đơn và theo lô; enroll thiết bị và cấp khóa API; mô hình truyền lệnh push kết hợp pull qua FCM và checkin; các thao tác activate, lock, unlock, notify, release; ghi nhận milestones; khóa đồng thời một hành động trên một thiết bị; Web Admin Console với các chức năng quản trị; xác thực Cognito.

**Should have (nên có, đã thiết kế nhưng chưa đưa vào bản demo):** provisioning không chạm qua QR Code; chứng thực tính toàn vẹn ứng dụng qua Play Integrity.

**Could have (có thể có, để lại sau MVP):** cập nhật thời gian thực qua GraphQL subscription thay cho polling; chế độ tối cho giao diện; thao tác hàng loạt và nhóm thiết bị; giới hạn tần suất checkin theo từng thiết bị bằng bộ đếm theo cửa sổ thời gian.

**Won't have (không nằm trong phạm vi):** đa tổ chức (multi-tenant); hỗ trợ iOS; quản lý hồ sơ VPN hoặc Wi-Fi; pipeline CI/CD tự động; bộ kiểm thử end-to-end tự động (chỉ có script lifecycle-test chạy với stack đã triển khai); mỗi tổ chức một dự án Firebase riêng.

## 5. Các điểm đã thống nhất giữa đặc tả và hiện trạng

Trong quá trình đối chiếu đặc tả với mã nguồn, ba điểm chênh lệch đã được phát hiện và xử lý như sau:

1. Về phiên bản Android tối thiểu: đề cương nêu hệ thống hỗ trợ thiết bị từ Android 9 (API 28) trở lên, trong khi cấu hình build trước đây đặt minSdk là 24. Đã thống nhất bằng cách nâng minSdk lên 28 cho khớp đề cương.

2. Về vị trí cơ sở dữ liệu: cấu hình hiện tại đặt RDS ở subnet công khai cho môi trường phát triển, còn thiết kế mục tiêu là subnet riêng tư. Báo cáo sẽ nêu rõ đây là chênh lệch có chủ đích giữa thiết kế production (subnet riêng tư, truy cập qua bastion) và cấu hình demo (subnet công khai cho thuận tiện phát triển).

3. Về giới hạn tần suất: dịch vụ checkin chưa có rate limit tường minh. Một bản thử nghiệm dùng giới hạn khoảng cách tối thiểu đã bị loại bỏ vì nó từ chối nhầm các checkin hợp lệ liên tiếp khi thiết bị pull lệnh rồi ack ngay. Rate limit được hoãn sang sau MVP và sẽ làm lại bằng bộ đếm theo cửa sổ thời gian cho phép burst (xem NFR-S6).
