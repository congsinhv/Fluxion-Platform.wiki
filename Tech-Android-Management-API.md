# Android Management API (công nghệ tham chiếu)

## Giới thiệu

Android Management API (AMAPI) là giải pháp quản lý thiết bị di động doanh nghiệp (Enterprise Mobility Management, EMM) do Google cung cấp, tạo ra một nền tảng tập trung cho các nhà cung cấp EMM để quản lý hạ tầng Android quy mô lớn. API này hoạt động theo mô hình doanh nghiệp: một bên EMM tạo ra "doanh nghiệp" (enterprise), từ đó quản lý hàng trăm hay hàng nghìn thiết bị thông qua các chính sách được định nghĩa từ máy chủ. Để điều phối các chính sách này trên thiết bị, Google cung cấp ứng dụng đồng hành là Android Device Policy, giải pháp Device Policy Controller (DPC) được phát triển bởi Google và được cài đặt tự động trong quá trình đăng ký thiết bị (enrollment). Mô hình này loại bỏ nhu cầu phát triển DPC tùy chỉnh, vì tất cả logic quản lý chính sách đều được xử lý bởi ứng dụng được cung cấp sẵn này.

## Năng lực chính

AMAPI hỗ trợ hơn 80 cài đặt thiết bị và ứng dụng thông qua một mô hình điều khiển bởi chính sách (policy-driven model). Quản trị viên doanh nghiệp tạo ra các "chính sách" (policies) chứa các quy tắc quản lý như hạn chế ứng dụng, cài đặt bảo mật, cấu hình mạng, và các tiêu chí cho các bản cập nhật hệ thống. Những chính sách này được liên kết với thiết bị riêng lẻ hoặc nhóm thiết bị, và Android Device Policy tự động thực thi chúng mà không cần can thiệp của lập trình viên trên thiết bị. AMAPI cũng cung cấp khả năng gửi các lệnh (commands) từ máy chủ trung tâm tới thiết bị, chẳng hạn như khóa thiết bị, xóa dữ liệu, hoặc buộc cập nhật chính sách. Quá trình đăng ký thiết bị được quản lý thông qua các mã thông báo đăng ký (enrollment tokens), cho phép thiết bị kích hoạt mà không cần tương tác trực tiếp với người dùng cuối. AMAPI hỗ trợ nhiều kịch bản triển khai: thiết bị do công ty sở hữu hoàn toàn (fully managed), hồ sơ công việc trên thiết bị cá nhân (work profile), và các thiết bị chuyên dụng (dedicated devices), tất cả tuân thủ các tiêu chuẩn của Android Enterprise.

## Vai trò tham chiếu trong đề tài Fluxion

Fluxion là hệ thống quản lý thiết bị MDM do tự xây dựng, và quan trọng cần nhấn mạnh rằng hệ thống này KHÔNG sử dụng Android Management API hoặc Android Device Policy do Google cung cấp. Thay vào đó, Fluxion tự phát triển một Device Policy Controller tùy chỉnh bằng Kotlin, cùng các Lambda service AWS serverless để tổ chức vòng đời thiết bị, phát hành chính sách, và xử lý các lệnh từ máy chủ. Quyết định này được thúc đẩy bởi nhiều yếu tố: chi phí dịch vụ của AMAPI có thể cao đối với doanh nghiệp vừa và nhỏ; yêu cầu kiểm soát toàn bộ luồng xác thực và phân quyền trong hệ thống; và phạm vi học thuật của đề tài yêu cầu hiểu sâu sắc về kiến trúc DPC và quản lý trạng thái thiết bị. Tuy nhiên, mô hình khái niệm của AMAPI đóng vai trò tham chiếu giá trị cho thiết kế của Fluxion ở nhiều khía cạnh. Thứ nhất, vòng đời đăng ký thiết bị (enrollment lifecycle) trong Fluxion bắt chước mô hình của AMAPI, với các giai đoạn rõ ràng từ yêu cầu đăng ký ban đầu đến trạng thái hoạt động (IDLE, REGISTERED, ENROLLED, ACTIVE, LOCKED, RELEASED). Thứ hai, mô hình policy-driven được AMAPI áp dụng, trong đó các chính sách được định nghĩa trên máy chủ và được thiết bị thực thi, cũng được áp dụng trong Fluxion thông qua hệ thống Action và Milestone. Thứ ba, khái niệm gửi các lệnh từ máy chủ tới thiết bị thông qua một kênh thông báo (FCM trong trường hợp của Fluxion), tương tự như mô hình lệnh (command) của AMAPI, được sử dụng để điều khiển hành vi thiết bị một cách thời gian thực. Do đó, AMAPI cung cấp một tham chiếu kiến trúc vững chắc về cách tổ chức hệ thống quản lý thiết bị doanh nghiệp, ngay cả khi Fluxion tự xây dựng toàn bộ các thành phần của nó.

## Nguồn

Tài liệu tham chiếu được truy cập ngày 29 tháng 5 năm 2026:

- [Android Management API Overview](https://developers.google.com/android/management) - Google Developers
- [Android Management API Quickstart](https://developers.google.com/android/management/quickstart) - Google Developers
- [REST Resource: enterprises.policies](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies) - Google Developers
- [Management types](https://developers.google.com/android/work/play/emm-api/management-types) - Google Play EMM API
