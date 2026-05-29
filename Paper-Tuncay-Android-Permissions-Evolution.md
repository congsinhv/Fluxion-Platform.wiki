# Android Permissions: Evolution, Attacks, and Best Practices

## Trích dẫn (IEEE)

G. S. Tuncay, "Android permissions: Evolution, attacks, and best practices," *IEEE Security & Privacy*, vol. 22, no. 6, pp. 40-49, Nov. 2024, doi: 10.1109/MSEC.2024.3461629.

Metadata đã được kiểm chứng qua Crossref, và nội dung dưới đây được đối chiếu với bản toàn văn do tác giả tự lưu trữ theo giấy phép Creative Commons Attribution 4.0, truy cập ngày 29/05/2026. Tác giả công tác tại Google.

Cần lưu ý rằng nơi công bố là tạp chí *IEEE Security & Privacy* (một ấn phẩm định kỳ của IEEE Computer Society), không phải hội nghị IEEE Symposium on Security and Privacy. Hai nơi công bố này khác nhau và cần ghi đúng trong danh mục tài liệu tham khảo.

## Tóm tắt nội dung

Bài báo nghiên cứu quá trình tiến hóa của mô hình cấp quyền (permission model) trên Android, giải thích lý do đằng sau các thay đổi quan trọng và công bố hai lỗ hổng an toàn liên quan đến quyền, đồng thời đưa ra khuyến nghị thực hành cho lập trình viên. Tác giả mô tả mô hình cấp quyền như một giao thức an toàn nền tảng đang vận hành trên hàng tỷ thiết bị Android.

Theo bài báo, quyền của Android điều tiết việc truy cập tới dữ liệu nhạy cảm của người dùng như danh bạ và vị trí, tới tài nguyên thiết bị như camera và micro, và tới các hành động quan trọng như cài đặt ứng dụng mới hay phủ giao diện lên ứng dụng khác. Quyền được phân loại theo mức rủi ro và được cấp theo nhiều cách: một số được cấp tự động khi cài đặt, một số yêu cầu sự đồng ý của người dùng, và một số chỉ dành cho ứng dụng hệ thống hoặc ứng dụng cài sẵn nên không thể cấp cho ứng dụng bên thứ ba.

Về tiến hóa, bài báo dẫn nhiều mốc cụ thể. Quyền READ_LOGS bị hạn chế đối với ứng dụng bên thứ ba từ Android 4.1 vì lý do quyền riêng tư. Android 6.0 giới thiệu mô hình cấp quyền tại thời điểm chạy (runtime permission), tạo ra một bước chuyển lớn khi sự đồng ý của người dùng được lấy lúc chạy thay vì lúc cài đặt, buộc lập trình viên phải tái cấu trúc ứng dụng. Android 10 và 11 tiếp tục siết truy cập tài nguyên dựa trên ngữ cảnh của ứng dụng, khiến quyền trở nên có trạng thái không nhị phân, cho phép người dùng cấp quyền theo điều kiện như chỉ khi đang dùng ứng dụng hoặc chỉ một lần; các hạn chế theo ngữ cảnh này áp dụng cho vị trí, micro, camera và cảm biến cơ thể. Về số lượng nhóm quyền, Android 4.2 chứng kiến sự gia tăng do tái tổ chức, và con số này giảm mạnh ở Android 6.0 cùng với runtime permission nhằm giảm hiện tượng mệt mỏi cảnh báo.

Về lỗ hổng, bài báo trình bày một tấn công hạ cấp SDK nhằm vượt cơ chế Scoped Storage: sau khi đã có quyền truy cập theo phạm vi, ứng dụng độc hại có thể hạ cấp mức SDK mục tiêu để giành quyền truy cập bộ nhớ theo kiểu cũ mà không cần xin thêm sự đồng ý của người dùng. Đây là một trong hai lỗ hổng liên quan đến quyền được tác giả công bố, bên cạnh các phân tích về cách xử lý quyền có thể bị lạm dụng.

## Liên hệ với đề tài

Tài liệu có giá trị trực tiếp đối với phần thiết kế ứng dụng Device Policy Controller (DPC) của hệ thống. Ứng dụng DPC hoạt động ở chế độ Device Owner với đặc quyền cao, nhưng vẫn phải tuân thủ mô hình cấp quyền mà Google định hình qua từng phiên bản Android. Việc hiểu rõ quá trình tiến hóa này giúp lý giải các ràng buộc mà ứng dụng quản lý phải tuân theo.

Do hệ thống hỗ trợ thiết bị từ Android 9 (API 28) trở lên, một số hệ quả cần được tính đến. Thứ nhất, mô hình runtime permission từ Android 6.0 và các hạn chế theo ngữ cảnh từ Android 10 và 11 cho thấy ngay cả ứng dụng được quản lý cũng phải xử lý quyền nhạy cảm một cách tường minh; điều này liên quan đến cách DPC dùng các API như setPermissionGrantState và setPermissionPolicy để cấp hoặc từ chối quyền cho ứng dụng được quản lý. Thứ hai, khái niệm quyền chỉ dành cho ứng dụng hệ thống hoặc cài sẵn giải thích vì sao việc thiết lập Device Owner và cấp quyền ở mức cao cần được thực hiện qua kênh provisioning hợp lệ. Thứ ba, lỗ hổng hạ cấp SDK đối với Scoped Storage cho thấy việc kiểm soát phiên bản SDK mục tiêu và cấu hình lưu trữ là một điểm cần lưu ý khi DPC xử lý dữ liệu trên thiết bị được quản lý. Cuối cùng, vì mô hình quyền thay đổi nhiều lần, ứng dụng cần được kiểm thử trên các mức API 28, 29, 30 trở lên để tránh xung đột quyền trên các thiết bị cũ vẫn đang hoạt động.

## Vị trí trong báo cáo

Tài liệu phù hợp cho chương Cơ sở lý thuyết, ở các mục trình bày về Android DPC và chế độ Device Owner cũng như về mô hình cấp quyền của Android. Có thể tham chiếu khi mô tả ràng buộc kỹ thuật mà thiết kế DPC phải tuân theo, và khi cần dẫn chứng về xu hướng siết quyền theo ngữ cảnh của Android.

## BibTeX

```bibtex
@article{Tuncay2024AndroidPermissions,
  author  = {Tuncay, G\"{u}l\"{i}z Seray},
  title   = {{Android} Permissions: Evolution, Attacks, and Best Practices},
  journal = {IEEE Security \& Privacy},
  year    = {2024},
  volume  = {22},
  number  = {6},
  pages   = {40--49},
  month   = {nov},
  doi     = {10.1109/MSEC.2024.3461629}
}
```

## Ghi chú kiểm chứng

Nội dung trên được đối chiếu với bản toàn văn công khai theo giấy phép CC BY 4.0 trên ResearchGate, bao gồm phần tóm tắt và phần mở đầu trình bày các mốc tiến hóa của mô hình quyền cùng lỗ hổng Scoped Storage. Bản toàn văn hiển thị dưới dạng trình xem PDF, nên một số phần ở giữa và cuối bài (chi tiết kỹ thuật đầy đủ của lỗ hổng thứ hai và toàn bộ danh mục khuyến nghị) nếu cần trích dẫn cụ thể nên được kiểm tra lại trên bản PDF đầy đủ. Trang ResearchGate hiển thị phân trang sớm là pp. 2-11, trong khi bản chính thức theo Crossref là vol. 22, no. 6, pp. 40-49; danh mục tài liệu tham khảo nên dùng bản chính thức.
