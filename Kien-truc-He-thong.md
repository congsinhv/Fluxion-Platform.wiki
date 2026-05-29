# Kiến trúc hệ thống và sơ đồ thiết kế

Trang này mô tả kiến trúc tổng thể của hệ thống Fluxion và tập hợp năm sơ đồ thiết kế phục vụ Chương 2 của báo cáo. Các sơ đồ được viết bằng Mermaid và hiển thị trực tiếp trên GitHub wiki. Bản xuất PNG và SVG độ phân giải cao cho báo cáo được lưu trong thư mục `figures/` của wiki repo.

## 1. Kiến trúc tổng thể

Hệ thống được tổ chức theo hướng serverless trên AWS, gồm ba lớp chính là lớp người dùng, lớp API và lớp xử lý cùng các dịch vụ dữ liệu và hạ tầng đi kèm.

Ở lớp người dùng có hai loại client. Web Admin Console là ứng dụng React kết hợp Apollo và Cognito, phục vụ thao tác quản trị. Ứng dụng Android Device Policy Controller viết bằng Kotlin và Jetpack Compose, hoạt động ở chế độ Device Owner trên thiết bị.

Ở lớp API, AWS AppSync cung cấp một điểm cuối GraphQL cho Admin Console, trong khi API Gateway cung cấp các endpoint REST dạng `/v1/*` cho thiết bị. Cognito đảm nhiệm xác thực cho AppSync.

Lớp xử lý gồm ba hàm Lambda độc lập viết bằng Python. Dịch vụ resolver là direct Lambda resolver của AppSync, phục vụ truy vấn và mutation từ phía quản trị. Dịch vụ processor là consumer của SQS, đảm nhiệm gửi thông báo đẩy qua FCM. Dịch vụ checkin là một Lambda lưỡng chế: vừa là ứng dụng FastAPI thông qua Mangum để phục vụ HTTP cho thiết bị, vừa là consumer của SQS để ghi nhận các hành động hệ thống.

Về ranh giới giữa các dịch vụ, mỗi Lambda là một đơn vị triển khai tự chứa và sở hữu bản sao riêng của các tệp hạ tầng dùng chung. Việc giao tiếp giữa các dịch vụ đi qua hàng đợi tin nhắn thay vì gọi trực tiếp, nhằm giảm phụ thuộc. Hệ thống dùng hai hàng đợi SQS riêng biệt: hàng đợi `fluxion-action-processor` nhận hành động từ resolver và checkin để processor xử lý, còn hàng đợi `fluxion-action-checkin` nhận các hành động hệ thống từ processor để checkin xử lý. Việc tách hai hàng đợi là cần thiết vì nếu dùng một hàng đợi với lọc theo nội dung thì một Event Source Mapping không khớp có thể xóa mất message trước khi Event Source Mapping khớp kịp xử lý.

Dữ liệu nghiệp vụ lưu trong RDS PostgreSQL 15. Thông tin nhạy cảm như credential cơ sở dữ liệu, khóa Firebase và khóa DPC dùng chung được quản lý qua Secrets Manager. Toàn bộ hạ tầng triển khai tại vùng ap-southeast-1.

```mermaid
flowchart TB
    subgraph Clients["Nguoi dung"]
        Admin["Web Admin Console<br/>React 18 + Apollo + Cognito"]
        DPC["Android DPC<br/>Kotlin + Compose<br/>che do Device Owner"]
    end

    subgraph AWS["AWS ap-southeast-1"]
        subgraph ApiLayer["Tang API"]
            AppSync["AppSync<br/>GraphQL"]
            ApiGw["API Gateway<br/>HTTP REST /v1/*"]
        end
        subgraph Compute["Tang xu ly - 3 Lambda Python 3.12"]
            Resolver["resolver<br/>direct Lambda resolver"]
            Processor["processor<br/>SQS consumer + FCM"]
            Checkin["checkin<br/>FastAPI + Mangum<br/>va SQS consumer"]
        end
        subgraph Messaging["Hang doi"]
            QProc["SQS fluxion-action-processor"]
            QCheck["SQS fluxion-action-checkin"]
            DLQ["Shared DLQ<br/>maxReceiveCount=3"]
        end
        RDS["RDS PostgreSQL 15<br/>devices, actions, milestones, ..."]
        Cognito["Cognito User Pool"]
        Secrets["Secrets Manager"]
    end

    FCM["Firebase Cloud Messaging"]

    Admin -->|JWT| AppSync
    DPC -->|api_key| ApiGw
    Cognito -.xac thuc.-> AppSync
    AppSync --> Resolver
    ApiGw --> Checkin
    Resolver --> RDS
    Checkin --> RDS
    Processor --> RDS
    Resolver -->|enqueue| QProc
    Checkin -->|enqueue| QProc
    QProc --> Processor
    Processor -->|SYSTEM action| QCheck
    QCheck --> Checkin
    Processor -->|wake| FCM
    FCM -->|push| DPC
    QProc -.that bai.-> DLQ
    QCheck -.that bai.-> DLQ
    Secrets -.cap secret.-> Compute
```

Bản xuất: `figures/architecture-overview.png`, `figures/architecture-overview.svg`.

## 2. Sơ đồ Use Case

Hệ thống có hai tác nhân. Operator là quản trị viên thao tác qua Admin Console, thực hiện các chức năng đăng nhập, nạp IMEI, xem và quản lý thiết bị, phát hành hành động, quản lý mẫu thông báo và mã TAC, cùng xem cấu hình. Thiết bị DPC đóng vai trò tác nhân hệ thống, thực hiện enroll, checkin định kỳ và theo tín hiệu FCM, và thực thi lệnh rồi báo kết quả.

```mermaid
flowchart LR
    Operator(["Operator<br/>(quan tri vien)"])
    Device(["Thiet bi DPC<br/>(actor SYSTEM)"])

    subgraph System["He thong Fluxion MDM"]
        UC1(["Dang nhap"])
        UC2(["Nap IMEI don va theo lo"])
        UC3(["Xem danh sach thiet bi"])
        UC4(["Xem chi tiet va milestones"])
        UC5(["Phat hanh action:<br/>Activate, Lock, Unlock,<br/>Notify, Release"])
        UC6(["Quan ly Message Template"])
        UC7(["Quan ly TAC"])
        UC8(["Xem cau hinh states va actions"])
        UC9(["Enroll thiet bi"])
        UC10(["Checkin dinh ky va theo FCM"])
        UC11(["Thuc thi lenh va bao ket qua"])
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

## 3. Sơ đồ tuần tự

### 3.1 Luồng Enroll

Thiết bị được nạp vào hệ thống qua hành động UPLOAD và chuyển sang trạng thái IDLE. Hành động REGISTER do hệ thống thực hiện đưa thiết bị sang REGISTERED. Sau đó ứng dụng DPC gọi endpoint enroll kèm IMEI, FCM token và khóa nội bộ; dịch vụ checkin kiểm tra điều kiện, sinh khóa API lưu dưới dạng băm, chuyển thiết bị sang ENROLLED và trả khóa API về thiết bị. Hệ thống tự động nối tiếp hành động ACTIVATE sau khi ENROLL được áp dụng.

```mermaid
sequenceDiagram
    actor Op as Operator
    participant Con as Admin Console
    participant AS as AppSync + resolver
    participant Pr as processor
    participant Ck as checkin
    participant DB as RDS PostgreSQL
    participant DPC as Android DPC

    Op->>Con: Nap IMEI
    Con->>AS: uploadImei (UPLOAD)
    AS->>DB: tao device, state IDLE, milestone APPLIED
    Note over AS,Pr: REGISTER (SYSTEM) dua IDLE sang REGISTERED
    AS->>Pr: enqueue REGISTER
    Pr->>Ck: re-enqueue (khong FCM)
    Ck->>DB: state REGISTERED, milestone APPLIED

    DPC->>Ck: POST /v1/enroll (IMEI, FCM token, X-Internal-API-Key)
    Ck->>DB: kiem tra REGISTERED, sinh api_key (luu SHA-256)
    Ck->>DB: state ENROLLED, milestone APPLIED
    Ck-->>DPC: api_key + device_id
    Note over Ck,DPC: Auto-chain ACTIVATE sau khi ENROLL APPLIED
```

Bản xuất: `figures/sequence-enroll.png`, `figures/sequence-enroll.svg`.

### 3.2 Luồng Lock và Unlock

Operator phát hành hành động LOCK qua Admin Console. Dịch vụ resolver đặt khóa đồng thời bằng cách gán `assigned_action_id` với điều kiện trường này đang rỗng, ghi milestone REQUESTED và đẩy hành động vào hàng đợi. Processor gửi tín hiệu đánh thức qua FCM. Thiết bị gọi checkin để lấy lệnh, thực thi khóa màn hình, rồi gọi checkin lần nữa để báo kết quả; dịch vụ checkin ghi milestone APPLIED, chuyển trạng thái sang LOCKED và giải phóng khóa đồng thời. Luồng UNLOCK đối xứng, đưa thiết bị từ LOCKED trở lại ACTIVE.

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

    Op->>Con: Chon Lock
    Con->>AS: dispatchAction (LOCK)
    AS->>DB: set assigned_action_id (WHERE IS NULL)
    Note over AS,DB: Single-Writer: chi mot action moi thiet bi
    AS->>DB: milestone REQUESTED
    AS->>Q: enqueue LOCK
    AS-->>Con: Milestone REQUESTED
    Q->>Pr: nhan LOCK
    Pr->>FCM: gui wake
    FCM->>DPC: push
    DPC->>Ck: POST /v1/checkin (pull)
    Ck-->>DPC: command LOCK
    DPC->>DPC: startLockTask (khoa man hinh)
    DPC->>Ck: POST /v1/checkin (command_result SUCCESS)
    Ck->>DB: milestone APPLIED, state LOCKED, xoa assigned_action_id
    Note over Op,Ck: UNLOCK doi xung: LOCKED tro lai ACTIVE
```

Bản xuất: `figures/sequence-lock-unlock.png`, `figures/sequence-lock-unlock.svg`.

### 3.3 Luồng Checkin theo mô hình Push kết hợp Pull

Hệ thống truyền lệnh theo mô hình push kết hợp pull. Khi có lệnh cần gửi, processor gửi một data message qua FCM để đánh thức thiết bị; thiết bị nhận tín hiệu và chủ động gọi checkin để lấy lệnh. Ở nhánh pull, thiết bị cập nhật thời điểm checkin, nhận lệnh kèm chu kỳ checkin kế tiếp, thực thi lệnh và báo kết quả. Khi nhàn rỗi, thiết bị tự gọi checkin theo chu kỳ dài, còn khi có lệnh thì chu kỳ ngắn lại.

```mermaid
sequenceDiagram
    participant Pr as processor
    participant FCM as FCM
    participant Svc as FluxionFcmService (DPC)
    participant Wk as CheckinWorker (DPC)
    participant Ck as checkin
    participant DB as RDS PostgreSQL
    participant Ex as CommandExecutor (DPC)

    rect rgb(235, 244, 255)
    Note over Pr,Wk: Nhanh Push - co lenh can gui ngay
    Pr->>FCM: data message (wake)
    FCM->>Svc: onMessageReceived
    Svc->>Wk: enqueue checkin ngay
    end

    rect rgb(238, 248, 238)
    Note over Wk,Ex: Nhanh Pull - thiet bi chu dong goi
    Wk->>Ck: POST /v1/checkin (heartbeat)
    Ck->>DB: cap nhat last_checkin_at, doc lenh cho
    Ck-->>Wk: command + next_checkin_in
    Wk->>Ex: chuyen lenh
    Ex->>Ex: thuc thi theo action_type
    Ex->>Ck: POST /v1/checkin (command_result)
    Ck->>DB: milestone APPLIED hoac FAILED
    end

    Note over Wk: Khi nhan roi: poll dinh ky 3600s, khi co lenh: 60s
```

Bản xuất: `figures/sequence-checkin-push-pull.png`, `figures/sequence-checkin-push-pull.svg`.

## Ghi chú

Năm sơ đồ trên phản ánh đúng kiến trúc đã hiện thực, bao gồm mô hình ba dịch vụ, topology hai hàng đợi SQS, mẫu Single-Writer qua `assigned_action_id`, và mô hình truyền lệnh push kết hợp pull. Nguồn Mermaid của từng sơ đồ được lưu dưới dạng tệp `.mmd` trong thư mục `figures/` để tái tạo bản xuất khi cần.
