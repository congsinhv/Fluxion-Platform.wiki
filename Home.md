# Fluxion Platform: Knowledge Base

Wiki tổng hợp kết quả nghiên cứu tài liệu và danh mục tham khảo cho đồ án tốt nghiệp "Thiết kế và xây dựng hệ thống quản lý vòng đời thiết bị di động trên nền tảng đám mây sử dụng kiến trúc hướng sự kiện" (Design and Implementation of a Cloud-Native Event-Driven Mobile Device Management System).

Mục tiêu của wiki là lưu trữ tập trung các ghi chú nghiên cứu kèm nguồn trích dẫn theo chuẩn IEEE, phục vụ cho quá trình viết báo cáo mà không phải tra cứu lại từ đầu.

## Nghiên cứu tài liệu

| Trang | Nội dung | Phục vụ mục báo cáo |
|---|---|---|
| [Sutter: Dynamic Security Analysis on Android](Paper-Sutter-Dynamic-Security-Analysis-Android) | Tổng quan hệ thống về phân tích động trên Android, làm nền tảng cho bối cảnh an toàn ở mức thời gian chạy | Cơ sở lý thuyết, an toàn Android |
| [Tuncay: Android Permissions Evolution](Paper-Tuncay-Android-Permissions-Evolution) | Quá trình tiến hóa mô hình cấp quyền Android, các tấn công và khuyến nghị | Cơ sở lý thuyết, Android DPC và Device Owner |
| [Almarhabi: Smart Contract BYOD Framework](Paper-Almarhabi-BYOD-Smart-Contract-Security) | Khung bảo mật BYOD dựa trên hợp đồng thông minh, dùng làm tham chiếu đối sánh | Cơ sở lý thuyết, các khung bảo mật MDM |
| [Jin: GraphQL vs REST trên Serverless](Paper-Jin-GraphQL-vs-REST-Serverless) | So sánh hiệu năng và chi phí GraphQL với REST trên serverless | Cơ sở lý thuyết, GraphQL và AppSync |
| [Urnikienė: PostgreSQL vs MongoDB](Paper-Urnikiene-PostgreSQL-vs-MongoDB) | So sánh hiệu năng đọc PostgreSQL với MongoDB | Cơ sở lý thuyết, PostgreSQL |
| [Golec: Cold start serverless](Paper-Golec-Cold-Start-Serverless) | Tổng quan hệ thống và phân loại kỹ thuật giảm cold start | Cơ sở lý thuyết Serverless, hiệu năng |
| [Tariq: Profile-guided cold start](Paper-Tariq-Profile-Guided-Cold-Start) | Tối ưu cold start bằng giảm overhead nạp thư viện (SLIMSTART) | Cơ sở lý thuyết Serverless, hiệu năng |
| [Khảo sát MDM thương mại](MDM-Commercial-Comparison) | So sánh Scalefusion, Hexnode và Esper kèm định vị đề tài | Khảo sát giải pháp MDM hiện có |
| [Danh mục tài liệu tham khảo](References) | Danh mục IEEE và BibTeX | Toàn báo cáo |

## Tổng quan công nghệ

Các trang dưới đây tóm tắt nền tảng công nghệ mà hệ thống sử dụng, làm cơ sở cho chương Tổng quan công nghệ của báo cáo.

| Trang | Nội dung |
|---|---|
| [Android Management API](Tech-Android-Management-API) | Mô hình EMM của Google, dùng làm tham chiếu (đề tài không sử dụng trực tiếp) |
| [Android DevicePolicyManager](Tech-Android-DevicePolicyManager) | API quản trị mức hệ điều hành và chế độ Device Owner |
| [AWS Lambda](Tech-AWS-Lambda) | Nền tảng tính toán không máy chủ cho năm service |
| [AWS AppSync](Tech-AWS-AppSync) | Dịch vụ GraphQL quản lý cho Admin Console |
| [Amazon SQS](Tech-Amazon-SQS) | Hàng đợi tin nhắn và topology hai hàng đợi |
| [Firebase Cloud Messaging](Tech-Firebase-Cloud-Messaging) | Đẩy thông báo theo mô hình push kết hợp pull |

## Đặc tả và phân tích (Tuần 3)

| Trang | Nội dung | Phục vụ mục báo cáo |
|---|---|---|
| [Đặc tả yêu cầu hệ thống](Requirements-Specification) | Yêu cầu chức năng, phi chức năng, MoSCoW, rút từ codebase đã build | Phân tích yêu cầu (2.2.1) và Phạm vi |

## Bản thảo báo cáo

| Trang | Nội dung |
|---|---|
| [Chương 1: Tổng quan](Chuong-1-Tong-quan) | Bối cảnh, vấn đề, khảo sát MDM, mục tiêu, phạm vi, đối tượng, phương pháp, cấu trúc báo cáo |

## Thiết kế kiến trúc (Tuần 4)

| Trang | Nội dung |
|---|---|
| [Kiến trúc hệ thống và sơ đồ](Kien-truc-He-thong) | Kiến trúc tổng thể (render từ docs/architecture-diagram.html) + 8 sơ đồ Mermaid (use-case, máy trạng thái, sequence add-tac/upload-device/register/enroll/lock-unlock/checkin), bản xuất PNG/SVG trong figures/ |

## Trạng thái nguồn

Cập nhật ngày 29/05/2026.

Metadata thư mục của ba bài báo học thuật đã được kiểm chứng qua Crossref, bao gồm tác giả, nơi công bố, tập, số trang và DOI. Cả ba note đều đã được nâng lên mức toàn văn: Sutter từ bản open access của IEEE Access, Almarhabi từ toàn văn ScienceDirect, và Tuncay từ bản tự lưu trữ theo giấy phép CC BY 4.0 trên ResearchGate. Mỗi trang đều có mục ghi chú kiểm chứng nêu rõ phần nào đã đối chiếu trực tiếp và phần nào cần kiểm tra lại trên bản PDF đầy đủ.

Trong quá trình kiểm chứng đã phát hiện một sai sót về trích dẫn. Bài báo về BYOD được đề cương ghi tác giả là "Tijani và cộng sự", nhưng tác giả thực tế là Khalid A. Almarhabi. Danh mục tài liệu tham khảo trong báo cáo cần được sửa lại cho đúng.

## Liên kết kế hoạch

Phiếu công việc tuần 2: [Research và Đọc tài liệu](https://github.com/congsinhv/Fluxion-Platform/issues/2)
