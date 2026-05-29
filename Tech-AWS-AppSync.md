# AWS AppSync: Dịch vụ GraphQL quản lý cho hệ thống Fluxion

## Giới thiệu

AWS AppSync là dịch vụ GraphQL được quản lý (managed service) cung cấp các API GraphQL an toàn, không máy chủ và hiệu suất cao, cho phép ứng dụng kết nối tới nhiều nguồn dữ liệu thông qua một điểm cuối duy nhất. Trong kiến trúc serverless của Fluxion, AppSync đóng vai trò là tầng API trung gian giữa giao diện quản trị (Admin Console) và các dịch vụ backend. Thay vì viết REST endpoints riêng rẽ, kiến trúc GraphQL cho phép client chỉ định chính xác dữ liệu cần thiết, giảm dung lượng truyền và tối ưu hóa hiệu suất mạng.

## Năng lực chính

AppSync hỗ trợ việc xác định schema GraphQL thông qua SDL (Schema Definition Language), định nghĩa các query, mutation, và subscription. Resolver là thành phần cốt lõi: chúng kết nối các trường GraphQL tới các hành động cụ thể trên các nguồn dữ liệu. AppSync hỗ trợ nhiều loại data source bao gồm Lambda, RDS, DynamoDB, Elasticsearch, HTTP endpoints, và Cognito. 

Trước đây, developer phải viết các VTL (Velocity Template Language) mapping template để xử lý request/response. Tuy nhiên, Direct Lambda Resolver là cải tiến gần đây cho phép AppSync tự động chuyển tiếp toàn bộ context của GraphQL request trực tiếp tới Lambda function mà không cần mapping template, giúp đơn giản hóa logic và cho phép viết code bằng ngôn ngữ yêu thích (Python, Node.js, .NET) thay vì VTL.

Về xác thực và ủy quyền, AppSync cung cấp nhiều cơ chế: API key (cho môi trường phát triển), IAM role, OpenID Connect providers, Lambda authorizers tùy chỉnh, và quan trọng nhất là Cognito User Pools. Khi sử dụng Cognito User Pools, người dùng xác thực và nhận JWT token, token này được gửi trong header Authorization của mỗi request GraphQL. AppSync xác thực chữ ký của JWT, trích xuất thông tin nhận dạng người dùng, và thực thi các luật ủy quyền dựa trên nhóm Cognito hoặc claims trong token.

AppSync hỗ trợ Subscription thông qua WebSockets cho phép client nhận cập nhật dữ liệu thời gian thực từ máy chủ. Tuy nhiên, trong giai đoạn MVP của Fluxion, team sử dụng polling (client tự động gọi lại query định kỳ) thay vì subscription để giảm độ phức tạp.

## Vai trò trong đề tài Fluxion

Fluxion chọn GraphQL và AppSync vì lý do kiến trúc sau: Admin Console là ứng dụng web đơn lẻ với nhu cầu trích xuất dữ liệu device phức tạp (state, metadata, milestones, assigned actions), mà REST APIs sẽ yêu cầu nhiều endpoint. GraphQL cho phép Admin Console query chính xác các trường cần thiết từ một endpoint duy nhất, tối ưu hóa trải nghiệm người dùng.

Kiến trúc sử dụng Direct Lambda Resolver: resolver Lambda duy nhất tên fluxion-platform-resolver được cấu hình làm direct Lambda resolver. Handler của Lambda dispatch các request tới các hàm resolver lồng nhau dựa trên fieldName của GraphQL query/mutation. Cách tiếp cận này tập trung logic xác thực, phép cấp, và business logic vào một process duy nhất, tránh sự phân tán logic qua nhiều resolver và làm giảm cold start latency.

SDL tại infra/schema/appsync.graphql là nguồn chân lý duy nhất (single source of truth) cho cả AppSync và codegen frontend. Sau mỗi thay đổi schema, frontend team chạy npm run codegen để tạo lại các TypeScript type definitions, đảm bảo giao diện luôn đồng bộ với contract API.

Xác thực trong Fluxion được thực hiện qua Cognito User Pools: Admin Console lưu JWT token từ Cognito trong localStorage, gửi token này trong header Authorization của mỗi GraphQL request. AppSync xác thực JWT, resolver Lambda trích xuất identity từ context, kiểm tra quyền admin, và ủy quyền toàn bộ mutation. Cơ chế này kết hợp xác thực (ai đang gọi) và ủy quyền (người đó được phép làm gì), nằm gọn trong một luồng request duy nhất.

## Nguồn

Tài liệu chính thức AWS AppSync: https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html (truy cập ngày 29/05/2026)

Hướng dẫn Direct Lambda Resolver: https://docs.aws.amazon.com/appsync/latest/devguide/direct-lambda-reference.html

Cấu hình xác thực AppSync: https://docs.aws.amazon.com/appsync/latest/devguide/security-authz.html

Blog AWS về Direct Lambda Resolver: https://aws.amazon.com/blogs/mobile/appsync-direct-lambda/
