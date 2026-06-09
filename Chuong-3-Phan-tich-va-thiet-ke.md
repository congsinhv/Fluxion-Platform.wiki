# Chương 3. Phân tích và thiết kế hệ thống

Chương này trình bày quá trình đi từ yêu cầu nghiệp vụ đến thiết kế kỹ thuật của Fluxion. Phần đầu phân tích tác nhân, yêu cầu chức năng và phi chức năng, sau đó ưu tiên hóa phạm vi. Các phần tiếp theo lần lượt thiết kế kiến trúc tổng thể, cơ sở dữ liệu, máy trạng thái thiết bị, lớp API và các luồng xử lý chính. Mọi sơ đồ trong chương đều do nhóm thực hiện tự dựng từ mã nguồn và lược đồ thực tế của hệ thống.

## 3.1 Phân tích yêu cầu

### 3.1.1 Tác nhân và phạm vi nghiệp vụ

Hệ thống phục vụ hai tác nhân. Operator là quản trị viên, đăng nhập vào Web Admin Console và ra lệnh vận hành cho từng thiết bị. Tác nhân thứ hai là System, gồm các thành phần tự động của nền tảng và ứng dụng DPC chạy trên thiết bị; tác nhân này thực thi những bước không cần con người can thiệp, chẳng hạn enroll và áp dụng lệnh đã nhận.

Phạm vi nghiệp vụ chia làm hai mảng. Mảng quản lý kho (INVENTORY) lo việc nạp thiết bị mới và đưa chúng vào trạng thái sẵn sàng. Mảng cho thuê hoặc trả góp (DEVICE_FINANCING) quản lý toàn bộ vòng đời còn lại, từ lúc thiết bị được đăng ký cho tới khi bị thu hồi. Mỗi mảng có một máy trạng thái riêng, và cấu hình của hai máy trạng thái này không nằm trong mã nguồn mà được nạp vào cơ sở dữ liệu qua các migration.

### 3.1.2 Yêu cầu chức năng

Yêu cầu chức năng được nhóm theo ba khu vực: quản trị qua console, vòng đời thiết bị, và hành vi của ứng dụng DPC. Bảng 3.1 liệt kê các yêu cầu chính kèm thành phần hiện thực tương ứng, qua đó cho thấy mỗi yêu cầu đều ánh xạ tới một query, mutation hoặc endpoint cụ thể trong sản phẩm.

**Bảng 3.1. Yêu cầu chức năng và thành phần hiện thực**

| Mã | Yêu cầu | Hiện thực |
|---|---|---|
| FR-A1 | Đăng nhập quản trị bằng tài khoản Cognito | LoginPage, Cognito user pool |
| FR-A2 | Liệt kê thiết bị, lọc theo nghiệp vụ và trạng thái, tìm theo IMEI, phân trang | query `listDevices` |
| FR-A3 | Xem chi tiết thiết bị kèm dòng thời gian milestones | query `device`, `listMilestones` |
| FR-A4 | Nạp IMEI đơn lẻ hoặc theo lô | mutation `uploadImei` |
| FR-A5 | Xem lịch sử nạp IMEI | query `listDeviceUploads` |
| FR-A6 | Phát hành hành động vận hành (activate, lock, unlock, notify, release) | mutation `dispatchAction` |
| FR-A7 | Quản lý mẫu thông báo theo nghiệp vụ | `createMessageTemplate`, `updateMessageTemplate`, `deleteMessageTemplate` |
| FR-A8 | Quản lý cơ sở dữ liệu TAC | `createTac`, `updateTac`, `deleteTac` |
| FR-A9 | Xem cấu hình trạng thái và hành động | query `configMetadata` |
| FR-L1 | Nạp thiết bị vào kho, đưa về IDLE, ghi milestone đồng bộ | hành động UPLOAD, xử lý inline |
| FR-L3 | Enroll thiết bị, cấp api_key, REGISTERED sang ENROLLED | endpoint `POST /v1/enroll` |
| FR-L5 | Khóa và mở khóa, ACTIVE và LOCKED chuyển đổi qua lại | hành động LOCK, UNLOCK |
| FR-L8 | Ghi mỗi lần chuyển trạng thái thành milestone REQUESTED, APPLIED, FAILED | bảng `milestones` |
| FR-L9 | Một thời điểm chỉ một hành động trên một thiết bị | khóa `assigned_action_id` với điều kiện IS NULL, FOR UPDATE |
| FR-D2 | Lưu api_key an toàn trên thiết bị | EncryptedSharedPreferences |
| FR-D4 | Nhận tín hiệu đánh thức qua FCM rồi chủ động checkin | FluxionFcmService, mô hình push kết hợp pull |
| FR-D5 | Thực thi lệnh theo action_type, phản hồi thành công hay thất bại | CommandExecutor, `POST /v1/checkin` |

Danh sách đầy đủ từ FR-A1 đến FR-C3 được trình bày trong phần phụ lục đặc tả yêu cầu. Điểm đáng chú ý là yêu cầu FR-L1 cố tình tách khỏi phần còn lại: nạp thiết bị là thao tác đồng bộ, ghi thẳng hai milestone UPLOAD mà không đi qua hàng đợi, trong khi mọi hành động vòng đời khác đều bất đồng bộ.

### 3.1.3 Yêu cầu phi chức năng

Nhóm yêu cầu phi chức năng định hình phần lớn các quyết định kiến trúc ở mục 3.2. Về hiệu năng, độ trễ truyền lệnh đầu cuối qua FCM đặt mục tiêu không quá ba giây, chu kỳ checkin do máy chủ quy định (60 giây khi có lệnh chờ, 3600 giây khi nhàn rỗi) để cân bằng độ trễ với mức tiêu thụ pin, và truy vấn danh sách dùng phân trang con trỏ với giới hạn mặc định 50, tối đa 200 bản ghi mỗi trang.

Về bảo mật, tài khoản quản trị do quản trị viên tạo và tính năng tự đăng ký bị tắt hoàn toàn. Khóa API của mỗi thiết bị chỉ lưu dưới dạng băm SHA-256; bản rõ trả về đúng một lần khi enroll. API quản trị được bảo vệ bằng Cognito JWT với access token thời hạn một giờ. Thông tin nhạy cảm như credential cơ sở dữ liệu, khóa Firebase và khóa DPC dùng chung được quản lý qua Secrets Manager.

Về độ tin cậy, mỗi thiết bị chỉ cho phép một hành động trong tiến trình tại một thời điểm nhờ khóa ở tầng cơ sở dữ liệu. Việc xác nhận lệnh tại checkin là idempotent nhờ theo dõi `command_id`. Hệ thống dùng hai hàng đợi SQS tách biệt thay vì một hàng đợi lọc theo nội dung, và message thất bại quá ba lần được chuyển sang Dead Letter Queue lưu mười bốn ngày. Về khả năng truy vết, mọi lần chuyển trạng thái sinh ra một milestone bất biến ghi đủ thiết bị, hành động, trạng thái nguồn và đích, người yêu cầu, payload và thời điểm; một vòng đời chuẩn tạo ra đúng mười milestone.

### 3.1.4 Ưu tiên hóa phạm vi theo MoSCoW

Phạm vi bản MVP được chốt theo bốn nhóm ưu tiên. Nhóm Must have đã hiện thực đầy đủ: quản lý vòng đời sáu trạng thái và mười hành động, nạp IMEI, enroll và cấp khóa API, truyền lệnh push kết hợp pull, các thao tác activate, lock, unlock, notify, release, ghi milestones, khóa đồng thời một hành động trên một thiết bị, console quản trị và xác thực Cognito.

Nhóm Should have đã được thiết kế nhưng chưa đưa vào bản demo, gồm provisioning không chạm qua QR Code và chứng thực toàn vẹn ứng dụng qua Play Integrity. Nhóm Could have để lại sau MVP: cập nhật thời gian thực bằng GraphQL subscription thay cho polling, chế độ tối, thao tác hàng loạt, và giới hạn tần suất checkin theo từng thiết bị. Nhóm Won't have nằm ngoài phạm vi đề tài: đa tổ chức, hỗ trợ iOS, quản lý hồ sơ VPN hay Wi-Fi, pipeline CI/CD tự động, và bộ kiểm thử end-to-end tự động.

Việc loại bỏ rate limit khỏi MVP là một quyết định có cân nhắc, không phải thiếu sót bị bỏ quên. Một bản thử nghiệm dùng giới hạn khoảng cách tối thiểu giữa hai lần checkin đã bị gỡ bỏ vì nó từ chối nhầm các checkin hợp lệ liên tiếp, do thiết bị thường pull lệnh rồi ack ngay sau khi thực thi. Phương án đúng cần cho phép các burst ngắn nhưng chặn flood kéo dài, dự kiến dùng bộ đếm theo cửa sổ thời gian.

### 3.1.5 Sơ đồ Use Case

Hình 3.1 mô hình hóa tương tác giữa hai tác nhân với hệ thống. Operator gắn với các use case quản trị: đăng nhập, nạp IMEI, xem danh sách và chi tiết thiết bị, phát hành hành động, quản lý mẫu thông báo và TAC, xem cấu hình. Thiết bị DPC, với vai trò tác nhân hệ thống, gắn với ba use case: enroll, checkin theo sự kiện, và thực thi lệnh rồi báo kết quả. Điểm cần nhấn mạnh ở sơ đồ là use case checkin không phải thăm dò định kỳ mà được kích hoạt bởi sự kiện: tín hiệu đánh thức từ FCM, thời điểm sau khi thực thi lệnh, lúc có mạng trở lại, hoặc khi ứng dụng khởi động.

![Sơ đồ Use Case của hệ thống Fluxion](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/use-case.png)

**Hình 3.1.** Sơ đồ Use Case với hai tác nhân Operator và thiết bị DPC.

## 3.2 Thiết kế kiến trúc tổng thể

### 3.2.1 Kiến trúc serverless năm Lambda

Fluxion tổ chức theo hướng serverless trên AWS, chia làm ba lớp. Lớp người dùng có hai client: Web Admin Console viết bằng React, Apollo và Cognito; ứng dụng Android DPC viết bằng Kotlin và Jetpack Compose, chạy ở chế độ Device Owner. Lớp API gồm AWS AppSync cung cấp một endpoint GraphQL cho console và API Gateway cung cấp các endpoint REST dạng `/v1/*` cho thiết bị, với Cognito đảm nhiệm xác thực cho AppSync. Lớp xử lý là năm hàm Lambda Python độc lập. Phía dưới là RDS PostgreSQL 15 cho dữ liệu nghiệp vụ, hai hàng đợi SQS, và Secrets Manager. Toàn bộ triển khai tại vùng ap-southeast-1.

Vai trò của năm Lambda được phân chia rõ ràng theo nguyên tắc mỗi hàm một trách nhiệm:

- **resolver** là direct Lambda resolver của AppSync, phục vụ mọi query và mutation từ phía quản trị. Với mutation phát hành hành động, resolver chỉ kiểm tra nhanh xem thiết bị có đang bận hay không rồi đẩy hành động vào hàng đợi, chứ không tự ghi milestone.
- **processor** tiêu thụ hàng đợi `fluxion-action-processor`. Dưới khóa hàng FOR UPDATE, nó đặt khóa đồng thời, ghi milestone REQUESTED, rồi tùy loại hành động mà gửi tín hiệu đánh thức qua FCM (hành động hướng thiết bị) hoặc chuyển tiếp sang hàng đợi checkin (hành động hệ thống).
- **enroll** là ứng dụng FastAPI qua Mangum, chỉ phục vụ HTTP. Nó xử lý endpoint `/v1/enroll`: xác thực khóa nội bộ, cấp khóa API cho thiết bị, và đẩy hành động ENROLL vào hàng đợi. Bản thân enroll không ghi milestone và không đổi trạng thái.
- **checkin** cũng là ứng dụng FastAPI qua Mangum, phục vụ endpoint `/v1/checkin`: trả lệnh đang chờ cho thiết bị ở nhánh pull, nhận kết quả thực thi ở nhánh ack rồi đẩy sang hàng đợi checkin. Sau khi tái thiết kế, checkin không còn là consumer của SQS.
- **applier** tiêu thụ hàng đợi `fluxion-action-checkin` và là bộ ghi chuyển trạng thái duy nhất. Chỉ riêng applier ghi milestone APPLIED hoặc FAILED, đổi trạng thái thiết bị, giải phóng khóa đồng thời, và tự nối tiếp ACTIVATE sau khi ENROLL hoàn tất.

Hình 3.2 thể hiện đầy đủ năm Lambda cùng luồng dữ liệu giữa các lớp, dùng đúng bộ AWS Architecture Icons.

![Kiến trúc tổng thể năm Lambda của Fluxion](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/architecture-overview.png)

**Hình 3.2.** Kiến trúc tổng thể: hai client, lớp API AppSync và API Gateway, năm Lambda, hai hàng đợi SQS, RDS PostgreSQL và Secrets Manager.

### 3.2.2 Các quyết định thiết kế cốt lõi

Bốn quyết định dưới đây định hình hành vi của toàn hệ thống và xuất hiện lặp lại trong các luồng xử lý ở mục 3.6.

**Hai hàng đợi SQS thay vì một.** Hàng đợi `fluxion-action-processor` nhận hành động cần khởi tạo từ resolver, enroll và applier, để processor xử lý. Hàng đợi `fluxion-action-checkin` nhận hành động đã sẵn sàng áp dụng, gồm hành động hệ thống do processor chuyển tiếp và kết quả thực thi do checkin đẩy lên, để applier xử lý. Lý do tách đôi không phải vì gọn gàng về mặt khái niệm. Nếu dùng chung một hàng đợi với lọc theo nội dung, một Event Source Mapping không khớp điều kiện lọc vẫn có thể nhận và xóa mất message trước khi Event Source Mapping khớp kịp xử lý, gây mất lệnh. Hai hàng đợi riêng loại trừ hẳn tình huống tranh chấp này. Cả hai dùng chung một Dead Letter Queue.

**Applier là bộ ghi chuyển trạng thái duy nhất.** Trong toàn hệ thống chỉ duy nhất applier được phép ghi milestone APPLIED hoặc FAILED, đổi `current_state_id` của thiết bị và xóa khóa đồng thời. Việc tập trung quyền ghi trạng thái vào một nơi giúp lập luận về tính đúng đắn dễ hơn nhiều: không có hai thành phần nào cùng tranh nhau cập nhật trạng thái, và mọi đường đi của một hành động đều hội tụ về applier trước khi trạng thái thật sự thay đổi.

**processor đặt khóa đơn luồng.** Để bảo đảm mỗi thiết bị chỉ có một hành động trong tiến trình, processor gán `assigned_action_id` của thiết bị bằng câu lệnh có điều kiện `WHERE assigned_action_id IS NULL` dưới khóa hàng FOR UPDATE. Nếu trường này đã được gán, hành động mới bị từ chối ngay. Khóa được processor đặt và chỉ được applier giải phóng sau khi hành động hoàn tất, tạo thành một cặp đặt và mở khóa rõ ràng trải qua hai Lambda.

**checkin hướng sự kiện, không polling.** Thiết bị không thăm dò máy chủ theo nhịp cố định. Khi có lệnh, processor gửi một data message qua FCM đánh thức thiết bị; thiết bị nhận tín hiệu rồi mới chủ động gọi checkin để lấy lệnh. Mô hình push kết hợp pull này cho độ trễ thấp khi cần mà vẫn tiết kiệm pin lúc nhàn rỗi, vì giữa các lệnh thiết bị chỉ checkin theo chu kỳ dài 3600 giây.

## 3.3 Thiết kế cơ sở dữ liệu

### 3.3.1 Mô hình thực thể

Lược đồ gồm chín bảng trên PostgreSQL 15. Năm bảng cấu hình (`services`, `states`, `actions`, `message_templates`, và `tacs`) được nạp dữ liệu seed qua migration và thay đổi rất ít khi vận hành. Bốn bảng nghiệp vụ (`users`, `devices`, `milestones`, `device_uploads`) chứa dữ liệu phát sinh theo thời gian. Mọi khóa chính đều là `uuid` sinh bằng `gen_random_uuid()`, mọi bảng đều có cặp `created_at` và `updated_at` cập nhật tự động qua trigger, cùng cột `deleted_at` để xóa mềm. Hình 3.3 thể hiện chín bảng và quan hệ khóa ngoại giữa chúng.

![Sơ đồ quan hệ thực thể chín bảng](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/erd.png)

**Hình 3.3.** Mô hình quan hệ thực thể của cơ sở dữ liệu Fluxion.

Bảng `devices` là trung tâm của lược đồ. Mỗi thiết bị trỏ tới `tacs` qua `tac_id`, tới `services` qua `service_id`, tới `states` qua `current_state_id`, và tới `actions` qua `assigned_action_id` (chính là khóa đơn luồng, để rỗng khi thiết bị rảnh). IMEI lưu dạng `char(15)` với ràng buộc kiểm tra mười lăm chữ số, còn TAC là `char(8)` duy nhất với ràng buộc tám chữ số. Khóa API của thiết bị chỉ lưu ở cột `api_key_hash`, không bao giờ lưu bản rõ.

### 3.3.2 Bảng milestones và khóa đơn luồng

Bảng `milestones` hiện thực mô hình event sourcing cho vòng đời thiết bị. Mỗi bản ghi là một sự kiện bất biến gồm thiết bị, hành động, loại sự kiện (REQUESTED, APPLIED hoặc FAILED), trạng thái nguồn và đích, mẫu thông báo nếu có, người yêu cầu, và payload dạng `jsonb`. Trạng thái hiện thời của thiết bị nằm ở `devices.current_state_id`, còn `milestones` lưu toàn bộ lịch sử dẫn tới trạng thái đó. Nhờ vậy có thể tái dựng lại đường đi của bất kỳ thiết bị nào chỉ từ chuỗi milestone, phục vụ yêu cầu truy vết NFR-A1.

Khóa đơn luồng được hiện thực bằng cột `devices.assigned_action_id` tham chiếu tới `actions`. Khi rỗng, thiết bị sẵn sàng nhận lệnh mới. Khi đã gán, mọi hành động mới bị từ chối cho tới khi applier xóa khóa. Cặp `from_state_id` và `to_state_id` trên milestone cho phép kiểm tra rằng mỗi bước chuyển đúng theo định nghĩa trong bảng `actions`.

### 3.3.3 Chỉ mục và dữ liệu seed

Các chỉ mục được đặt theo đúng mẫu truy vấn thực tế. Bảng `devices` có chỉ mục theo `current_state_id` và chỉ mục ghép `(service_id, current_state_id)` phục vụ bộ lọc của `listDevices`, cùng chỉ mục GIN trên cột `info` kiểu `jsonb`. Bảng `milestones` có chỉ mục `(device_id, created_at DESC)` cho dòng thời gian, và một chỉ mục riêng phần chỉ trên các milestone REQUESTED đang chờ. Việc tìm TAC theo nhà sản xuất và model dùng chỉ mục GIN với `pg_trgm` để hỗ trợ tìm gần đúng.

Cấu hình máy trạng thái không nằm trong mã nguồn mà được nạp qua chuỗi migration. Migration 0002 seed hai service INVENTORY và DEVICE_FINANCING; 0003 seed sáu trạng thái; 0004 seed các mẫu thông báo mặc định; 0005 seed mười hành động cùng quan hệ from_state, target_state và actor; 0006 điều chỉnh actor của UPLOAD và service của REGISTER cho khớp nghiệp vụ. Cách tiếp cận này biến máy trạng thái thành dữ liệu cấu hình, cho phép sửa đổi vòng đời mà không phải đụng tới mã Lambda.

## 3.4 Thiết kế máy trạng thái thiết bị

Toàn bộ vòng đời thiết bị được mô hình hóa thành một máy trạng thái sáu trạng thái và mười hành động, trình bày ở Hình 3.4. Thiết bị bắt đầu ở IDLE sau khi UPLOAD, lần lượt qua REGISTERED, ENROLLED, rồi ACTIVE. Từ ACTIVE thiết bị có thể chuyển qua lại với LOCKED, và từ cả hai trạng thái này đều có thể đi tới trạng thái kết thúc RELEASED. Hai hành động NOTIFY gửi thông báo mà không đổi trạng thái, biểu diễn bằng vòng lặp tại chỗ.

![Máy trạng thái sáu trạng thái mười hành động](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/state-machine.png)

**Hình 3.4.** Máy trạng thái vòng đời thiết bị.

Bảng 3.2 đặc tả từng hành động kèm nghiệp vụ, trạng thái nguồn và đích, tác nhân khởi xướng, và việc có cần mẫu thông báo hay không. Phần lớn hành động thuộc nghiệp vụ tài chính trả góp; chỉ UPLOAD và REGISTER thuộc mảng quản lý kho. Hai hành động ENROLL và ACTIVATE do tác nhân hệ thống thực hiện, phản ánh chúng được kích hoạt tự động chứ không qua thao tác của quản trị viên.

**Bảng 3.2. Đặc tả mười hành động của máy trạng thái**

| Hành động | Nghiệp vụ | Nguồn | Đích | Tác nhân | Cần template |
|---|---|---|---|---|---|
| UPLOAD | INVENTORY | (khởi tạo) | IDLE | OPERATOR | Không |
| REGISTER | INVENTORY | IDLE | REGISTERED | OPERATOR | Không |
| ENROLL | DEVICE_FINANCING | REGISTERED | ENROLLED | SYSTEM | Không |
| ACTIVATE | DEVICE_FINANCING | ENROLLED | ACTIVE | SYSTEM | Có |
| LOCK | DEVICE_FINANCING | ACTIVE | LOCKED | OPERATOR | Có |
| UNLOCK | DEVICE_FINANCING | LOCKED | ACTIVE | OPERATOR | Có |
| NOTIFY_FROM_ACTIVE | DEVICE_FINANCING | ACTIVE | ACTIVE | OPERATOR | Có |
| NOTIFY_FROM_LOCKED | DEVICE_FINANCING | LOCKED | LOCKED | OPERATOR | Có |
| RELEASE_FROM_ACTIVE | DEVICE_FINANCING | ACTIVE | RELEASED | OPERATOR | Không |
| RELEASE_FROM_LOCKED | DEVICE_FINANCING | LOCKED | RELEASED | OPERATOR | Không |

RELEASED là trạng thái hấp thụ. Sau khi thiết bị vào RELEASED, các lần checkin tiếp theo bị từ chối, phản ánh việc thiết bị đã rời khỏi chương trình quản lý.

## 3.5 Thiết kế API

Hệ thống phơi bày hai mặt API khác nhau cho hai loại client. Console quản trị dùng GraphQL qua AppSync vì nhu cầu truy vấn dữ liệu đa dạng và lồng nhau. Thiết bị dùng REST qua API Gateway vì chỉ cần hai thao tác đơn giản, có khuôn dạng cố định.

### 3.5.1 GraphQL qua AWS AppSync

Lược đồ GraphQL là nguồn chân lý duy nhất, đặt tại `infra/schema/appsync.graphql`, vừa cấu hình AppSync qua CDK vừa sinh kiểu cho frontend qua codegen. Lược đồ định nghĩa bảy query và tám mutation.

Bảy query phục vụ đọc dữ liệu: `listDevices` (lọc và phân trang con trỏ), `device` (chi tiết theo IMEI hoặc id), `listMilestones` (dòng thời gian của một thiết bị), `listMessageTemplates`, `listTacs`, `listDeviceUploads`, và `configMetadata` (trả về toàn bộ cấu hình service, state, action). Các truy vấn danh sách đều trả về kiểu Connection theo phong cách phân trang con trỏ, gồm `edges`, `pageInfo` và `totalCount`.

Tám mutation phục vụ ghi: `uploadImei` (nạp thiết bị, đồng bộ), `dispatchAction` (phát hành mọi hành động vòng đời, bất đồng bộ), ba mutation quản lý mẫu thông báo, và ba mutation quản lý TAC. Điểm thiết kế quan trọng nằm ở `dispatchAction`: mutation này chỉ kiểm tra và xếp hàng, trả về ngay với trạng thái chờ, còn việc đổi trạng thái diễn ra bất đồng bộ phía sau. Hệ quả là client phải poll để thấy kết quả, đây là sự đánh đổi có chủ đích để giữ resolver nhẹ và đẩy mọi xử lý nặng ra khỏi đường phản hồi.

### 3.5.2 REST qua API Gateway

API Gateway phơi bày hai endpoint cho thiết bị. `POST /v1/enroll` nhận IMEI, FCM token và khóa nội bộ dùng chung; nó xác thực khóa, cấp api_key cho thiết bị và đẩy hành động ENROLL vào hàng đợi. `POST /v1/checkin` phục vụ cả hai chiều của mô hình pull: thiết bị gọi để lấy lệnh đang chờ, và gọi lại để báo kết quả thực thi. Hai endpoint này cố tình tách khỏi GraphQL vì chúng phục vụ tác nhân máy, không cần sự linh hoạt của GraphQL, và cần một bề mặt tấn công tối thiểu được bảo vệ bằng khóa API riêng của từng thiết bị.

## 3.6 Thiết kế các luồng xử lý

Mục này trình bày sáu luồng xử lý chính dưới dạng sơ đồ tuần tự. Các luồng cho thấy bốn quyết định thiết kế ở mục 3.2.2 phối hợp với nhau ra sao trong vận hành thực tế.

**Luồng thêm TAC (Hình 3.5).** Trước khi nạp một thiết bị, mã TAC tương ứng (tám chữ số đầu của IMEI) phải tồn tại. Quản trị viên thêm TAC qua console; resolver kiểm tra TAC gồm tám chữ số rồi ghi vào bảng `tacs`. Đây là bước tiền đề độc lập với việc nạp thiết bị.

![Sơ đồ tuần tự thêm TAC](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-add-tac.png)

**Hình 3.5.** Luồng thêm TAC.

**Luồng nạp thiết bị (Hình 3.6).** Resolver kiểm tra IMEI mười lăm chữ số, lấy tám số đầu làm TAC và tra trong bảng `tacs`. Nếu không tìm thấy TAC, bản ghi nạp bị đánh dấu lỗi và không tạo thiết bị. Nếu IMEI đã tồn tại thì đánh dấu trùng. Ngược lại, hệ thống tạo thiết bị mới trong nghiệp vụ kho ở trạng thái IDLE và ghi hai milestone UPLOAD REQUESTED cùng APPLIED. Đây là luồng đồng bộ duy nhất, không đi qua hàng đợi.

![Sơ đồ tuần tự nạp thiết bị](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-upload-device.png)

**Hình 3.6.** Luồng nạp thiết bị lên nền tảng.

**Luồng register (Hình 3.7).** Quản trị viên đăng ký thiết bị vào nghiệp vụ tài chính, đưa từ IDLE sang REGISTERED. Resolver kiểm tra nhanh trạng thái bận rồi đẩy vào hàng đợi processor. Processor đặt khóa đồng thời và ghi REQUESTED; vì REGISTER là hành động hệ thống, processor không gửi FCM mà chuyển tiếp sang hàng đợi checkin. Applier tiêu thụ hàng đợi này, ghi APPLIED, đổi trạng thái và giải phóng khóa. Luồng này minh họa rõ nhất topology hai hàng đợi cho hành động hệ thống.

![Sơ đồ tuần tự register](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-register.png)

**Hình 3.7.** Luồng register cho hành động hệ thống.

**Luồng enroll (Hình 3.8).** Ứng dụng DPC tự gọi `/v1/enroll` kèm IMEI, FCM token và khóa nội bộ. Dịch vụ enroll xác thực khóa, kiểm tra thiết bị đang REGISTERED, sinh api_key (lưu dạng băm), trả bản rõ về đúng một lần, rồi đẩy ENROLL vào hàng đợi processor. Quá trình tiếp theo giống luồng register, kết thúc ở ENROLLED. Sau khi ENROLL được áp dụng, applier tự nối tiếp ACTIVATE theo cơ chế hành động hướng thiết bị qua FCM.

![Sơ đồ tuần tự enroll](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-enroll.png)

**Hình 3.8.** Luồng enroll và tự nối tiếp ACTIVATE.

**Luồng lock và unlock (Hình 3.9).** Operator phát hành LOCK qua console. Resolver kiểm tra bận rồi đẩy vào hàng đợi processor. Processor đặt khóa với điều kiện IS NULL, ghi REQUESTED rồi gửi tín hiệu đánh thức qua FCM. Thiết bị gọi checkin lấy lệnh, khóa màn hình, rồi gọi checkin lần nữa báo kết quả; checkin đẩy kết quả sang hàng đợi checkin để applier ghi APPLIED, đổi sang LOCKED và giải phóng khóa. UNLOCK đối xứng, đưa thiết bị từ LOCKED về ACTIVE.

![Sơ đồ tuần tự lock và unlock](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-lock-unlock.png)

**Hình 3.9.** Luồng lock và unlock cho hành động hướng thiết bị.

**Luồng checkin push kết hợp pull (Hình 3.10).** Sơ đồ này tách biệt hai nhánh. Nhánh push: khi có lệnh, processor gửi data message qua FCM, dịch vụ FCM trên thiết bị nhận và xếp một lượt checkin tức thì. Nhánh pull: CheckinWorker gọi `/v1/checkin`, checkin cập nhật `last_checkin_at` và đọc lệnh chờ, trả về lệnh kèm chu kỳ checkin kế tiếp; CommandExecutor thực thi theo action_type rồi gọi checkin báo kết quả, checkin đẩy ack sang hàng đợi để applier ghi milestone, đổi trạng thái và xóa khóa. Chu kỳ nhàn rỗi là 3600 giây, chu kỳ khi có lệnh chờ là 60 giây.

![Sơ đồ tuần tự checkin push kết hợp pull](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/sequence-checkin-push-pull.png)

**Hình 3.10.** Luồng checkin theo mô hình push kết hợp pull.

## 3.7 Thiết kế giao diện Admin Console

Web Admin Console được tổ chức quanh một bố cục có thanh điều hướng bên trái và vùng nội dung chính. Sau khi đăng nhập qua Cognito, quản trị viên truy cập các nhóm màn hình chính: danh sách thiết bị với bộ lọc theo nghiệp vụ, trạng thái và ô tìm theo IMEI; trang chi tiết thiết bị hiển thị thông tin cùng dòng thời gian milestones và các nút phát hành hành động phù hợp với trạng thái hiện tại; trang nạp IMEI và lịch sử nạp; trang quản lý mẫu thông báo; và trang quản lý cơ sở dữ liệu TAC.

Một nguyên tắc thiết kế giao diện đáng chú ý là tính khả dụng của hành động phụ thuộc trạng thái. Tại trang chi tiết, console chỉ hiển thị những hành động hợp lệ với trạng thái hiện tại của thiết bị, dựa trên đúng bảng `actions` đã seed. Một thiết bị ở trạng thái ACTIVE sẽ thấy các nút lock, notify và release, còn nút unlock chỉ xuất hiện khi thiết bị đang LOCKED. Logic này được kiểm chứng bằng unit test riêng ở phía frontend. Vì các trang dữ liệu poll mỗi mười giây, giao diện phản ánh trạng thái thiết bị gần như theo thời gian thực mà không cần GraphQL subscription. Ảnh chụp màn hình thực tế của các trang này được trình bày ở mục 4.5, sau khi hệ thống đã được triển khai.
