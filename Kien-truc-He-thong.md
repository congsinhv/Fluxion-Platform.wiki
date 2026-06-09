# Kiến trúc hệ thống và sơ đồ thiết kế

Trang này mô tả kiến trúc tổng thể của hệ thống Fluxion và tập hợp chín sơ đồ thiết kế phục vụ Chương 3 của báo cáo, gồm kiến trúc tổng thể, use case, máy trạng thái và sáu sơ đồ tuần tự (thêm TAC, nạp thiết bị, register, enroll, lock/unlock, checkin). Các sơ đồ được viết bằng Mermaid và hiển thị trực tiếp trên GitHub wiki. Bản xuất PNG và SVG độ phân giải cao cho báo cáo được lưu trong thư mục `figures/` của wiki repo.

## 1. Kiến trúc tổng thể

Hệ thống được tổ chức theo hướng serverless trên AWS, gồm ba lớp chính là lớp người dùng, lớp API và lớp xử lý cùng các dịch vụ dữ liệu và hạ tầng đi kèm.

Ở lớp người dùng có hai loại client. Web Admin Console là ứng dụng React kết hợp Apollo và Cognito, phục vụ thao tác quản trị. Ứng dụng Android Device Policy Controller viết bằng Kotlin và Jetpack Compose, hoạt động ở chế độ Device Owner trên thiết bị.

Ở lớp API, AWS AppSync cung cấp một điểm cuối GraphQL cho Admin Console, trong khi API Gateway cung cấp các endpoint REST dạng `/v1/*` cho thiết bị. Cognito đảm nhiệm xác thực cho AppSync.

Lớp xử lý gồm năm hàm Lambda độc lập viết bằng Python. Dịch vụ resolver là direct Lambda resolver của AppSync, phục vụ truy vấn và mutation từ phía quản trị; với mutation phát hành hành động, resolver chỉ kiểm tra nhanh trạng thái bận của thiết bị rồi đẩy vào hàng đợi. Dịch vụ processor là consumer của hàng đợi processor: dưới khóa hàng FOR UPDATE, nó đặt khóa đồng thời `assigned_action_id`, ghi milestone REQUESTED, rồi hoặc gửi thông báo đẩy qua FCM (hành động hướng thiết bị) hoặc chuyển tiếp sang hàng đợi checkin (hành động hệ thống). Dịch vụ enroll là một ứng dụng FastAPI qua Mangum chỉ phục vụ HTTP, đảm nhiệm endpoint `/v1/enroll`: xác thực khóa nội bộ, cấp khóa API cho thiết bị và đẩy hành động ENROLL vào hàng đợi (không tự ghi milestone hay đổi trạng thái). Dịch vụ checkin cũng là một ứng dụng FastAPI qua Mangum chỉ phục vụ HTTP, đảm nhiệm endpoint `/v1/checkin`: trả lệnh đang chờ cho thiết bị (PULL) và nhận kết quả thực thi (ACK) rồi đẩy sang hàng đợi checkin; checkin không còn là consumer của SQS. Dịch vụ applier là consumer của hàng đợi checkin và là bộ ghi chuyển trạng thái duy nhất: chỉ riêng applier ghi milestone APPLIED hoặc FAILED, đổi trạng thái thiết bị, giải phóng khóa đồng thời và tự nối tiếp ACTIVATE sau ENROLL.

Về ranh giới giữa các dịch vụ, mỗi Lambda là một đơn vị triển khai tự chứa và sở hữu bản sao riêng của các tệp hạ tầng dùng chung. Việc giao tiếp giữa các dịch vụ đi qua hàng đợi tin nhắn thay vì gọi trực tiếp, nhằm giảm phụ thuộc. Hệ thống dùng hai hàng đợi SQS riêng biệt: hàng đợi `fluxion-action-processor` nhận hành động cần khởi tạo từ resolver, enroll và applier (nối tiếp ACTIVATE) để processor xử lý, còn hàng đợi `fluxion-action-checkin` nhận hành động đã sẵn sàng áp dụng — gồm hành động hệ thống do processor chuyển tiếp và kết quả thực thi (ACK) do checkin đẩy lên — để applier xử lý. Việc tách hai hàng đợi là cần thiết vì nếu dùng một hàng đợi với lọc theo nội dung thì một Event Source Mapping không khớp có thể xóa mất message trước khi Event Source Mapping khớp kịp xử lý.

Dữ liệu nghiệp vụ lưu trong RDS PostgreSQL 15. Thông tin nhạy cảm như credential cơ sở dữ liệu, khóa Firebase và khóa DPC dùng chung được quản lý qua Secrets Manager. Toàn bộ hạ tầng triển khai tại vùng ap-southeast-1.

![So do kien truc tong the Fluxion](https://raw.githubusercontent.com/wiki/congsinhv/Fluxion-Platform/figures/architecture-overview.png)

Sơ đồ này được dựng từ tệp HTML tự chứa `docs/architecture-diagram.html` trong repo, với các icon dịch vụ AWS nhúng sẵn dạng data-URI. Bản sao lưu của tệp HTML đặt tại `figures/architecture-overview.html`, và bản xuất PNG độ phân giải cao (3824x3100) tại `figures/architecture-overview.png`. Sơ đồ thể hiện đầy đủ năm Lambda (resolver, processor, enroll, checkin, applier): enroll và checkin là hai endpoint HTTP riêng biệt, processor đặt khóa đồng thời và ghi REQUESTED, còn applier là consumer của hàng đợi checkin và là bộ ghi chuyển trạng thái duy nhất. Sơ đồ dùng đúng bộ icon AWS Architecture Icons, phù hợp đưa vào báo cáo.

## 2. Sơ đồ Use Case

Hệ thống có hai tác nhân. Operator là quản trị viên thao tác qua Admin Console, thực hiện các chức năng đăng nhập, nạp IMEI, xem và quản lý thiết bị, phát hành hành động, quản lý mẫu thông báo và mã TAC, cùng xem cấu hình. Thiết bị DPC đóng vai trò tác nhân hệ thống, thực hiện enroll, checkin theo sự kiện (đánh thức qua FCM, sau khi thực thi lệnh, khi có mạng trở lại, khi khởi động ứng dụng) chứ không thăm dò định kỳ, và thực thi lệnh rồi báo kết quả.

```mermaid
flowchart LR
    Operator(["Operator<br/>(admin user)"])
    Device(["DPC device<br/>(SYSTEM actor)"])

    subgraph System["Fluxion MDM System"]
        UC1(["Log in"])
        UC2(["Upload IMEI (single and batch)"])
        UC3(["View device list"])
        UC4(["View detail and milestones"])
        UC5(["Dispatch action:<br/>Activate, Lock, Unlock,<br/>Notify, Release"])
        UC6(["Manage message templates"])
        UC7(["Manage TACs"])
        UC8(["View states and actions config"])
        UC9(["Enroll device"])
        UC10(["Check in (event-driven:<br/>FCM wake, post-execute,<br/>back-online, app boot)"])
        UC11(["Execute command and report result"])
    end

    Operator --- UC1
    Operator --- UC2
    Operator --- UC3
    Operator --- UC4
    Operator --- UC5
    Operator --- UC6
    Operator --- UC7
    Operator --- UC8
    Device --- UC9
    Device --- UC10
    Device --- UC11
```

Bản xuất: `figures/use-case.png`, `figures/use-case.svg`.

## 3. Sơ đồ máy trạng thái

Toàn bộ vòng đời thiết bị được mô hình hóa thành một máy trạng thái với sáu trạng thái và mười hành động. Mỗi lần chuyển trạng thái được ghi lại thành một milestone. Định nghĩa trạng thái và hành động được seed qua các migration 0003 và 0005.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> IDLE: UPLOAD
    IDLE --> REGISTERED: REGISTER
    REGISTERED --> ENROLLED: ENROLL
    ENROLLED --> ACTIVE: ACTIVATE
    ACTIVE --> LOCKED: LOCK
    LOCKED --> ACTIVE: UNLOCK
    ACTIVE --> ACTIVE: NOTIFY_FROM_ACTIVE
    LOCKED --> LOCKED: NOTIFY_FROM_LOCKED
    ACTIVE --> RELEASED: RELEASE_FROM_ACTIVE
    LOCKED --> RELEASED: RELEASE_FROM_LOCKED
    RELEASED --> [*]
```

Chi tiết từng hành động (nghiệp vụ, trạng thái nguồn và đích, tác nhân, yêu cầu mẫu thông báo) được liệt kê trong bảng dưới đây. UPLOAD thuộc nghiệp vụ quản lý kho, các hành động còn lại thuộc nghiệp vụ tài chính trả góp. Hai hành động NOTIFY gửi thông báo mà không đổi trạng thái. RELEASED là trạng thái kết thúc; sau khi vào RELEASED, các lần checkin tiếp theo bị từ chối.

| Hành động | Nghiệp vụ | Trạng thái nguồn | Trạng thái đích | Tác nhân | Cần template |
|---|---|---|---|---|---|
| UPLOAD | INVENTORY | (khởi tạo) | IDLE | OPERATOR | Không |
| REGISTER | INVENTORY | IDLE | REGISTERED | OPERATOR | Không |
| ENROLL | DEVICE_FINANCING | REGISTERED | ENROLLED | SYSTEM | Không |
| ACTIVATE | DEVICE_FINANCING | ENROLLED | ACTIVE | SYSTEM | Có |
| LOCK | DEVICE_FINANCING | ACTIVE | LOCKED | OPERATOR | Có |
| UNLOCK | DEVICE_FINANCING | LOCKED | ACTIVE | OPERATOR | Có |
| NOTIFY_FROM_ACTIVE | DEVICE_FINANCING | ACTIVE | ACTIVE (không đổi) | OPERATOR | Có |
| NOTIFY_FROM_LOCKED | DEVICE_FINANCING | LOCKED | LOCKED (không đổi) | OPERATOR | Có |
| RELEASE_FROM_ACTIVE | DEVICE_FINANCING | ACTIVE | RELEASED | OPERATOR | Không |
| RELEASE_FROM_LOCKED | DEVICE_FINANCING | LOCKED | RELEASED | OPERATOR | Không |

Bản xuất: `figures/state-machine.png`, `figures/state-machine.svg`.

## 4. Sơ đồ tuần tự

### 4.1 Luồng thêm TAC

Trước khi nạp một thiết bị, mã TAC tương ứng (tám chữ số đầu của IMEI) phải tồn tại trong cơ sở dữ liệu. Quản trị viên thêm TAC qua trang quản lý TAC; resolver kiểm tra mã TAC gồm tám chữ số rồi ghi vào bảng tac. Đây là bước tiền đề, độc lập với việc nạp thiết bị.

```mermaid
sequenceDiagram
    actor Op as Operator
    participant Con as Admin Console
    participant AS as AppSync + resolver
    participant DB as RDS PostgreSQL

    Op->>Con: Open TACs page and fill the form
    Con->>AS: createTac (tac, provider, manufacturer, model)
    AS->>AS: validate TAC is 8 digits
    AS->>DB: insert into tac table
    AS-->>Con: created Tac
    Note over Op,DB: A TAC must exist before an IMEI with that 8-digit prefix can be uploaded
```

Bản xuất: `figures/sequence-add-tac.png`, `figures/sequence-add-tac.svg`.

### 4.2 Luồng nạp thiết bị lên nền tảng

Quản trị viên nạp IMEI đơn lẻ hoặc theo lô. Resolver kiểm tra định dạng IMEI gồm mười lăm chữ số, lấy tám chữ số đầu làm mã TAC và tra trong bảng tac. Nếu không tìm thấy TAC, bản ghi nạp được đánh dấu lỗi TAC_NOT_FOUND và không tạo thiết bị. Nếu IMEI đã tồn tại, bản ghi được đánh dấu trùng. Ngược lại, hệ thống tạo thiết bị mới gắn với TAC trong nghiệp vụ quản lý kho ở trạng thái IDLE và ghi hai milestone UPLOAD REQUESTED cùng APPLIED.

```mermaid
sequenceDiagram
    actor Op as Operator
    participant Con as Admin Console
    participant AS as AppSync + resolver
    participant DB as RDS PostgreSQL

    Op->>Con: Upload IMEI (single or batch)
    Con->>AS: uploadImei (IMEI)
    AS->>AS: validate IMEI is 15 digits, TAC = first 8 digits
    AS->>DB: look up TAC by code
    alt TAC not found
        AS->>DB: record DeviceUpload (error TAC_NOT_FOUND)
        AS-->>Con: DeviceUpload (0 created)
    else IMEI already exists
        AS->>DB: record DeviceUpload (duplicate)
        AS-->>Con: DeviceUpload (duplicate)
    else new device
        AS->>DB: create device (tac_id, INVENTORY, state IDLE)
        AS->>DB: milestones UPLOAD REQUESTED and APPLIED
        AS->>DB: record DeviceUpload (1 created)
        AS-->>Con: DeviceUpload + device (IDLE)
    end
```

Bản xuất: `figures/sequence-upload-device.png`, `figures/sequence-upload-device.svg`.

### 4.3 Luồng Register

Sau khi thiết bị đã ở trong kho, quản trị viên đăng ký thiết bị vào nghiệp vụ tài chính bằng hành động REGISTER, đưa thiết bị từ IDLE sang REGISTERED. Resolver chỉ kiểm tra nhanh trạng thái bận rồi đẩy hành động vào hàng đợi processor. Processor, dưới khóa hàng FOR UPDATE, đặt khóa đồng thời và ghi milestone REQUESTED; vì REGISTER là hành động hệ thống, processor không gửi FCM mà chuyển tiếp hành động sang hàng đợi checkin. Dịch vụ applier tiêu thụ hàng đợi checkin, ghi milestone APPLIED, chuyển trạng thái sang REGISTERED và giải phóng khóa đồng thời. Luồng này minh họa rõ topology hai hàng đợi cho các hành động hệ thống.

```mermaid
sequenceDiagram
    actor Op as Operator
    participant Con as Admin Console
    participant AS as AppSync + resolver
    participant DB as RDS PostgreSQL
    participant Q as SQS processor
    participant Pr as processor
    participant Qc as SQS checkin
    participant Ap as applier

    Op->>Con: Register device into Device Financing
    Con->>AS: dispatchAction (REGISTER)
    AS->>DB: busy-read (reject if assigned_action_id set)
    AS->>Q: enqueue REGISTER
    AS-->>Con: accepted (REQUESTED pending)
    Q->>Pr: receive REGISTER
    Pr->>DB: FOR UPDATE, set assigned_action_id, milestone REQUESTED
    Pr->>Qc: re-enqueue (SYSTEM action, no FCM)
    Qc->>Ap: receive REGISTER
    Ap->>DB: state IDLE to REGISTERED, milestone APPLIED, clear assigned_action_id
```

Bản xuất: `figures/sequence-register.png`, `figures/sequence-register.svg`.

### 4.4 Luồng Enroll

Sau khi thiết bị ở trạng thái REGISTERED, ứng dụng DPC tự gọi endpoint enroll qua API Gateway, kèm IMEI, FCM token và khóa nội bộ dùng chung. Dịch vụ enroll xác thực khóa nội bộ, kiểm tra thiết bị đang ở REGISTERED, sinh khóa API riêng cho thiết bị (lưu dưới dạng băm SHA-256) và trả khóa API về thiết bị; khóa API bản rõ chỉ được trả về một lần tại bước này. Bản thân enroll không ghi milestone hay đổi trạng thái mà đẩy hành động ENROLL vào hàng đợi processor: processor đặt khóa đồng thời và ghi milestone REQUESTED, rồi chuyển tiếp sang hàng đợi checkin để applier ghi milestone APPLIED và chuyển trạng thái sang ENROLLED. Sau khi ENROLL được áp dụng, applier tự động nối tiếp hành động ACTIVATE theo cơ chế hành động hướng thiết bị qua FCM.

```mermaid
sequenceDiagram
    participant DPC as Android DPC
    participant Gw as API Gateway
    participant En as enroll
    participant DB as RDS PostgreSQL
    participant Q as SQS processor
    participant Pr as processor
    participant Qc as SQS checkin
    participant Ap as applier

    DPC->>Gw: POST /v1/enroll (IMEI, FCM token, X-Internal-API-Key)
    Gw->>En: invoke
    En->>En: validate internal API key
    En->>DB: verify device is REGISTERED
    En->>DB: store api_key (SHA-256 hash) — no state flip, no milestone
    En->>Q: enqueue ENROLL
    En-->>DPC: api_key + device_id
    Q->>Pr: receive ENROLL
    Pr->>DB: FOR UPDATE, set assigned_action_id, milestone REQUESTED
    Pr->>Qc: re-enqueue (SYSTEM action, no FCM)
    Qc->>Ap: receive ENROLL
    Ap->>DB: state REGISTERED to ENROLLED, milestone APPLIED, clear assigned_action_id
    Note over Ap,DB: Auto-chain ACTIVATE after ENROLL APPLIED (device-bound, via FCM)
```

Bản xuất: `figures/sequence-enroll.png`, `figures/sequence-enroll.svg`.

### 4.5 Luồng Lock và Unlock

Operator phát hành hành động LOCK qua Admin Console. Resolver chỉ kiểm tra nhanh trạng thái bận rồi đẩy hành động vào hàng đợi processor. Processor, dưới khóa hàng FOR UPDATE, đặt khóa đồng thời bằng cách gán `assigned_action_id` với điều kiện trường này đang rỗng, ghi milestone REQUESTED rồi gửi tín hiệu đánh thức qua FCM. Thiết bị gọi checkin để lấy lệnh, thực thi khóa màn hình, rồi gọi checkin lần nữa để báo kết quả; checkin đẩy kết quả sang hàng đợi checkin để applier ghi milestone APPLIED, chuyển trạng thái sang LOCKED và giải phóng khóa đồng thời. Luồng UNLOCK đối xứng, đưa thiết bị từ LOCKED trở lại ACTIVE.

```mermaid
sequenceDiagram
    actor Op as Operator
    participant Con as Admin Console
    participant AS as AppSync + resolver
    participant DB as RDS PostgreSQL
    participant Q as SQS processor
    participant Pr as processor
    participant FCM as FCM
    participant DPC as Android DPC
    participant Ck as checkin
    participant Qc as SQS checkin
    participant Ap as applier

    Op->>Con: Choose Lock
    Con->>AS: dispatchAction (LOCK)
    AS->>DB: busy-read (reject if assigned_action_id set)
    AS->>Q: enqueue LOCK
    AS-->>Con: accepted (REQUESTED pending)
    Q->>Pr: receive LOCK
    Pr->>DB: FOR UPDATE, set assigned_action_id (WHERE IS NULL), milestone REQUESTED
    Note over Pr,DB: Single-Writer: one action per device
    Pr->>FCM: send wake
    FCM->>DPC: push
    DPC->>Ck: POST /v1/checkin (pull)
    Ck-->>DPC: command LOCK
    DPC->>DPC: startLockTask (lock screen)
    DPC->>Ck: POST /v1/checkin (command_result SUCCESS)
    Ck->>Qc: enqueue ack
    Qc->>Ap: receive ack
    Ap->>DB: milestone APPLIED, state LOCKED, clear assigned_action_id
    Note over Op,Ap: UNLOCK is symmetric: LOCKED back to ACTIVE
```

Bản xuất: `figures/sequence-lock-unlock.png`, `figures/sequence-lock-unlock.svg`.

### 4.6 Luồng Checkin theo mô hình Push kết hợp Pull

Hệ thống truyền lệnh theo mô hình push kết hợp pull. Khi có lệnh cần gửi, processor gửi một data message qua FCM để đánh thức thiết bị; thiết bị nhận tín hiệu và chủ động gọi checkin để lấy lệnh. Ở nhánh pull, thiết bị cập nhật thời điểm checkin, nhận lệnh kèm chu kỳ checkin kế tiếp, thực thi lệnh và báo kết quả. Khi nhàn rỗi, thiết bị tự gọi checkin theo chu kỳ dài, còn khi có lệnh thì chu kỳ ngắn lại.

```mermaid
sequenceDiagram
    participant Pr as processor
    participant FCM as FCM
    participant Svc as FluxionFcmService (DPC)
    participant Wk as CheckinWorker (DPC)
    participant Ex as CommandExecutor (DPC)
    participant Ck as checkin
    participant Qc as SQS checkin
    participant Ap as applier
    participant DB as RDS PostgreSQL

    rect rgb(235, 244, 255)
    Note over Pr,Wk: Push path - a command is ready to send
    Pr->>FCM: data message (wake)
    FCM->>Svc: onMessageReceived
    Svc->>Wk: enqueue immediate check-in
    end

    rect rgb(238, 248, 238)
    Note over Wk,Ap: Pull path - device initiates the call
    Wk->>Ck: POST /v1/checkin (heartbeat)
    Ck->>DB: update last_checkin_at, read pending command
    Ck-->>Wk: command + next_checkin_in
    Wk->>Ex: pass command
    Ex->>Ex: execute by action_type
    Ex->>Ck: POST /v1/checkin (command_result)
    Ck->>Qc: enqueue ack (checkin no longer writes transitions)
    Qc->>Ap: receive ack
    Ap->>DB: milestone APPLIED or FAILED, flip state, clear lock
    end

    Note over Wk: Idle interval 3600s, pending interval 60s
```

Bản xuất: `figures/sequence-checkin-push-pull.png`, `figures/sequence-checkin-push-pull.svg`.

## Ghi chú

Chín sơ đồ trên phản ánh đúng kiến trúc và hành vi đã hiện thực, bao gồm mô hình năm dịch vụ (resolver, processor, enroll, checkin, applier), topology hai hàng đợi SQS, mẫu Single-Writer trong đó processor đặt khóa `assigned_action_id` còn applier là bộ ghi chuyển trạng thái duy nhất, máy trạng thái sáu trạng thái và mười hành động, sự phụ thuộc của việc nạp thiết bị vào TAC, và mô hình truyền lệnh push kết hợp pull. Sơ đồ kiến trúc tổng thể được dựng từ tệp HTML tự chứa (nguồn tại `docs/architecture-diagram.html`, bản sao tại `figures/architecture-overview.html`). Tám sơ đồ còn lại dùng Mermaid, nguồn lưu dưới dạng tệp `.mmd` trong thư mục `figures/` để tái tạo bản xuất khi cần.

> Lưu ý: các tệp xuất PNG/SVG trong `figures/` cho bốn sơ đồ tuần tự register, enroll, lock-unlock và checkin được tạo từ phiên bản kiến trúc ba dịch vụ trước đây. Sau khi cập nhật khối Mermaid ở trên (và các tệp `.mmd` tương ứng), cần render lại bốn tệp xuất này để bản đưa vào báo cáo khớp với kiến trúc năm dịch vụ.
