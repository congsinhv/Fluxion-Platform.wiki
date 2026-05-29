# Khảo sát nền tảng MDM thương mại: Scalefusion, Hexnode và Esper

## Mục đích

Tài liệu so sánh ba nền tảng quản lý thiết bị di động (Mobile Device Management) phổ biến nhằm phục vụ mục Khảo sát giải pháp MDM hiện có trong chương 1 của báo cáo. Mục tiêu là xác định vị trí của hệ thống Fluxion, một nền tảng MDM xây dựng trên dịch vụ serverless của AWS cho thiết bị Android ở chế độ Device Owner, trong tương quan với các giải pháp thương mại đang có trên thị trường. Trọng tâm so sánh là khả năng provisioning, hỗ trợ chế độ Device Owner và kiosk, thao tác khóa và mở khóa từ xa, mô hình chi phí, khả năng tự vận hành tại chỗ và mức độ phụ thuộc nhà cung cấp.

## Bảng so sánh

| Tiêu chí | Scalefusion | Hexnode | Esper |
|---|---|---|---|
| Kiểu triển khai | Cloud và tại chỗ | Cloud; tại chỗ đang phát triển | Cloud; private cloud bổ sung |
| Provisioning QR Code | Có | Có | Có |
| Provisioning NFC | Chưa rõ | Có | Chưa rõ |
| Provisioning Zero-touch | Có | Có (qua Android Enterprise) | Có (tính phí nếu dưới gói Architect) |
| Provisioning ADB hoặc DPC ID | Có | Có | Chưa rõ |
| Chế độ Device Owner | Có, đầy đủ | Có, đầy đủ | Có (cho AOSP fleet) |
| Kiosk (Lock Task) | Có, đơn và đa ứng dụng | Có, đơn và đa ứng dụng | Có, thay đổi từ xa |
| Khóa và mở khóa từ xa | Có | Có | Có, mức độ tùy theo gói |
| Xóa thiết bị từ xa | Có | Có | Có |
| Hỗ trợ khóa theo trả góp (EMI) | Không công khai | Không công khai | Không công khai |
| Chi phí mỗi thiết bị mỗi tháng | Khoảng 2 đến 6 USD | Khoảng 1 đến 5 USD | Khoảng 2 đến 6 USD |
| Công khai bảng giá | Không, cần liên hệ | Có | Có, tối thiểu 25 thiết bị |
| Tự vận hành tại chỗ | Có sẵn | Đang phát triển, chưa phát hành chính thức | Chỉ qua private cloud trả phí |
| Cơ chế đẩy thông báo | Chưa rõ | Chưa rõ | FCM kết hợp cơ chế riêng |
| Mức phụ thuộc nhà cung cấp | Cao | Cao | Cao |

## Nhận xét từng nền tảng

### Scalefusion

Scalefusion có mức giá khởi điểm thấp, hỗ trợ triển khai tại chỗ và cung cấp chế độ Device Owner đầy đủ kèm Zero-touch. Nền tảng hỗ trợ nhiều phương thức provisioning và chế độ kiosk linh hoạt. Hạn chế chính là bảng giá chi tiết không công khai đầy đủ và cần liên hệ bộ phận kinh doanh để xác định chi phí cho quy mô lớn. Nền tảng không có tài liệu công khai về khả năng khóa thiết bị theo hợp đồng trả góp, và mô hình vận hành vẫn chủ yếu là dịch vụ đám mây.

### Hexnode

Hexnode công khai bảng giá rõ ràng theo từng gói và không yêu cầu liên hệ để biết mức giá. Nền tảng hỗ trợ Device Owner và kiosk đầy đủ cùng nhiều phương thức provisioning. Khả năng triển khai tại chỗ đang được phát triển nhưng chưa phát hành chính thức, do đó chưa phù hợp cho môi trường vận hành thực tế ở thời điểm hiện tại. Nền tảng cũng không công khai chức năng khóa thiết bị theo trả góp và có mức phụ thuộc nhà cung cấp cao theo mô hình dịch vụ đám mây.

### Esper

Esper định hướng theo phong cách tự động hóa kiểu DevOps cho các đội thiết bị AOSP chuyên dụng, với bảng giá công khai và phân tầng tính năng rõ ràng. Yêu cầu tối thiểu hai mươi lăm thiết bị khiến nền tảng ít phù hợp cho các nguyên mẫu nhỏ. Khả năng tự vận hành tại chỗ không được công bố chi tiết ngoài tùy chọn private cloud trả phí, và kiến trúc thuần đám mây khó tùy biến cho các kịch bản chuyên biệt như khóa thiết bị theo trả góp.

## Định vị đề tài

Fluxion không đặt mục tiêu cạnh tranh trực tiếp với ba nền tảng trên về độ phủ tính năng hay quy mô thị trường. Hệ thống được định vị như một mô hình tham chiếu chi phí thấp và có khả năng tùy biến cao cho một nhóm bài toán hẹp là quản lý vòng đời thiết bị Android trong mô hình trả góp và quản lý kho.

Điểm khác biệt thứ nhất nằm ở kiến trúc serverless kết hợp khả năng tự vận hành. Hệ thống xây dựng trên AWS Lambda và RDS, không yêu cầu hạ tầng tại chỗ phức tạp, đồng thời cho phép toàn quyền với mã nguồn để tùy biến logic khóa theo trả góp mà không phụ thuộc vào phê duyệt của nhà cung cấp.

Điểm khác biệt thứ hai nằm ở mô hình chi phí. Do hệ thống vận hành theo hướng serverless, chi phí chủ yếu phát sinh từ compute và lưu trữ theo lưu lượng thực tế, thay vì theo giấy phép tính trên từng thiết bị như các nền tảng thương mại. Với quy mô đội thiết bị lớn, chênh lệch chi phí giữa hai mô hình là đáng kể.

Điểm khác biệt thứ ba là tính chuyên biệt. Fluxion tối ưu cho chế độ Device Owner và không hướng tới hỗ trợ BYOD, Profile Owner, iOS hay Windows. Việc thu hẹp phạm vi giúp giảm độ phức tạp và tăng tính ổn định cho bài toán trả góp.

Tóm lại, hệ thống không thay thế các nền tảng thương mại cho tổ chức cần giải pháp MDM toàn diện, mà là một giải pháp chuyên biệt, chi phí thấp, phù hợp với hệ sinh thái doanh nghiệp tài chính và viễn thông trong nước có nhu cầu khóa thiết bị theo trả góp với chi phí trên mỗi thiết bị ở mức chấp nhận được.

## Nguồn tham khảo

Các nguồn dưới đây được truy cập ngày 29/05/2026.

| URL | Chú thích |
|---|---|
| [scalefusion.com/pricing](https://scalefusion.com/pricing/) | Trang giá chính, một số chi tiết yêu cầu liên hệ |
| [blog.scalefusion.com/mdm-pricing](https://blog.scalefusion.com/mdm-pricing/) | Bài viết về mô hình giá MDM |
| [help.scalefusion.com/docs/zero-touch-enrollment](https://help.scalefusion.com/docs/zero-touch-enrollment-for-android-devices) | Zero-touch enrollment với Device Owner |
| [blog.scalefusion.com/android-device-owner-mode](https://blog.scalefusion.com/android-device-owner-mode/) | Năng lực của chế độ Device Owner |
| [help.scalefusion.com/docs/device-level-actions](https://help.scalefusion.com/docs/device-level-actions-on-android-devices) | Thao tác khóa và mở khóa từ xa |
| [hexnode.com/pricing](https://www.hexnode.com/mobile-device-management/pricing/) | Bảng giá công khai theo gói |
| [hexnode.com/mdm-kiosk-mode](https://www.hexnode.com/mobile-device-management/mdm-kiosk-mode/) | Kiosk mode và hỗ trợ Device Owner |
| [hexnode on-premises preview](https://www.hexnode.com/forums/topic/a-sneak-peek-at-hexnode-uem-on-premises/) | Triển khai tại chỗ, trạng thái xem trước |
| [hexnode Device Owner enrollment](https://www.hexnode.com/mobile-device-management/help/how-to-enroll-a-device-in-android-in-the-enterprise-as-device-owner-using-hexnode-mdm/) | Các phương thức provisioning Device Owner |
| [esper.io/pricing](https://www.esper.io/pricing) | Bảng giá, tối thiểu 25 thiết bị, phân tầng tính năng |
| [esper.io/android-device-management](https://www.esper.io/android-device-management) | Năng lực quản lý thiết bị Android |
| [g2.com Scalefusion](https://www.g2.com/products/scalefusion/pricing) | Đối chiếu khoảng giá |
| [saasworthy.com Hexnode](https://www.saasworthy.com/product/hexnode-mdm/pricing) | Đối chiếu giá Hexnode |

## Ghi chú kiểm chứng

Một số thông tin chưa kiểm chứng được do giới hạn truy cập hoặc do nhà cung cấp không công bố, sắp xếp theo mức độ ảnh hưởng tới kết luận của báo cáo.

Thứ nhất, không nền tảng nào trong ba nền tảng công khai chức năng khóa thiết bị theo hợp đồng trả góp. Đây là khoảng trống quan trọng và cũng là cơ sở để khẳng định tính khác biệt của đề tài, tuy nhiên cần lưu ý rằng việc không công khai không đồng nghĩa với không hỗ trợ.

Thứ hai, khả năng triển khai tại chỗ của Scalefusion được xác nhận là có nhưng thiếu thông tin về quy trình cài đặt, khả năng mở rộng và chi phí.

Thứ ba, lộ trình phát hành chính thức của bản tại chỗ của Hexnode chưa được công bố.

Thứ tư, chi phí của tùy chọn private cloud của Esper chưa được công bố chi tiết.

Thứ năm, cơ chế đẩy thông báo của Scalefusion và Hexnode không được công khai là dựa trên FCM hay cơ chế riêng. Mức ảnh hưởng của điểm này tới kết luận so sánh là thấp.
