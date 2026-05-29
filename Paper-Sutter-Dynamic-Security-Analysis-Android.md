# Dynamic Security Analysis on Android: A Systematic Literature Review

## Trích dẫn (IEEE)

T. Sutter, T. Kehrer, M. Rennhard, B. Tellenbach, and J. Klein, "Dynamic security analysis on Android: A systematic literature review," *IEEE Access*, vol. 12, pp. 57261-57287, 2024, doi: 10.1109/ACCESS.2024.3390612.

Metadata đã được kiểm chứng qua Crossref, và nội dung dưới đây được tổng hợp từ toàn văn bản open access (giấy phép Creative Commons Attribution 4.0) truy cập ngày 29/05/2026. Nhóm tác giả thuộc Đại học Bern, ZHAW, Cyber-Defense Campus và Đại học Luxembourg.

## Tóm tắt nội dung

Bài báo là một tổng quan hệ thống (systematic literature review) về phân tích động trên nền tảng Android, thực hiện theo hướng dẫn của Kitchenham và Brereton. Phạm vi khảo sát giới hạn ở các công bố bình duyệt trong giai đoạn 2017 đến 2023. Quy trình tuyển chọn đi từ khoảng một nghìn kết quả ban đầu, thu hẹp còn ba trăm ba mươi công bố để khảo sát tổng quan, và cuối cùng phân tích sâu bốn mươi ba công bố tiêu biểu từ các hội nghị và tạp chí hàng đầu về kỹ nghệ phần mềm và an toàn.

Nghiên cứu được dẫn dắt bởi bốn câu hỏi nghiên cứu: những công cụ và kỹ thuật mới nào đã được công bố, mục tiêu và động cơ đằng sau việc sử dụng phân tích động là gì, các ràng buộc và hạn chế phổ biến của hướng tiếp cận này là gì, và những lĩnh vực nào thể hiện xu hướng nổi bật trong những năm gần đây. Đóng góp chính của bài báo là xây dựng một phân loại (taxonomy) các kỹ thuật phân tích động cho Android và xác định ba nhóm lĩnh vực nghiên cứu an toàn chính, đồng thời tổng hợp công cụ, mục tiêu và dữ liệu thử nghiệm tương ứng.

Phân loại của bài báo gồm tám nhóm kỹ thuật: fuzzing, phân tích lưu lượng mạng, phân tích nhiễm bẩn động (dynamic taint analysis), phân rã bộ nhớ (memory decomposition), theo dõi lời gọi hệ thống và tracing, dynamic binary instrumentation, phân tích dựa trên log, và hỗ trợ trực quan hóa. Ở mức công cụ, bài báo điểm lại các công cụ kiểm thử ứng dụng tự động như Monkey, Sapienz, Stoat, TimeMachine, Toller, Ares, Q-Testing và Chimp, cùng các công cụ instrumentation như Frida, Valgrind, DynamoRIO và QBDI, công cụ tracing như strace và ptrace, công cụ phân tích nhiễm bẩn như FlowDroid, và công cụ đọc log hệ thống như Logcat. Hai độ đo chất lượng được dùng phổ biến để so sánh công cụ kiểm thử là độ bao phủ mã (code coverage) và khả năng phát hiện lỗi (fault detection).

Về hạn chế, bài báo chỉ ra các trở ngại lặp lại của phân tích động: độ bao phủ mã không đầy đủ, các trở ngại đặc thù khi phân tích phục vụ mục tiêu an toàn, tính phù hợp của tập ứng dụng được chọn để thử nghiệm, và hành vi không xác định gây khó khăn cho khả năng lặp lại kết quả. Một điểm được nhấn mạnh là việc phân tích thường bị giới hạn bởi các thành phần phụ thuộc bên ngoài mà nhà nghiên cứu không thể bao quát hết.

## Liên hệ với đề tài

Hệ thống Fluxion không thực hiện phân tích động hay phát hiện mã độc, do đó bài báo không phải nguồn phương pháp trực tiếp. Giá trị của tài liệu nằm ở luận cứ nền tảng: nó cho thấy môi trường Android tồn tại nhiều mối đe dọa ở mức thời gian chạy mà một ứng dụng thông thường khó kiểm soát, qua đó biện minh cho việc một hệ thống quản lý thiết bị áp đặt kiểm soát ở mức hệ điều hành thông qua chế độ Device Owner.

Một số chi tiết trong bài có thể dùng làm dẫn chứng cụ thể. Phần phân tích lưu lượng mạng mô tả cách ứng dụng có thể bị giám sát hoặc can thiệp thông qua proxy, cũng như vai trò của certificate pinning và mã hóa TLS; điều này củng cố lựa chọn của hệ thống quản lý khi khóa cấu hình mạng và hạn chế các kênh truyền dữ liệu trên thiết bị được quản lý. Phần theo dõi lời gọi hệ thống cho thấy mô hình sandbox của Android dựa trên quyền, từ đó liên hệ với cách hệ thống kiểm soát quyền của ứng dụng được quản lý. Cuối cùng, việc bài báo nhấn mạnh khó khăn trong phát hiện hành vi bị che giấu cho thấy chiến lược chỉ dựa trên phát hiện từng vector tấn công là chưa đủ, qua đó ủng hộ mô hình quản lý toàn phần như cách tiếp cận của đề tài.

Bài báo nên được sử dụng như tài liệu nền nhằm mô tả bối cảnh an toàn của Android, không sử dụng làm phương pháp kỹ thuật của hệ thống.

## Vị trí trong báo cáo

Tài liệu phù hợp cho chương Cơ sở lý thuyết, mục trình bày bối cảnh an toàn của nền tảng Android và động lực cho quản lý thiết bị tập trung. Có thể tham chiếu khi giới thiệu các mối đe dọa ở mức thời gian chạy làm tiền đề cho thiết kế kiểm soát thiết bị, và khi cần một nguồn tổng quan có hệ thống để dẫn chứng về hiện trạng nghiên cứu.

## BibTeX

```bibtex
@article{Sutter2024DynamicSecurityAnalysis,
  author  = {Sutter, Thomas and Kehrer, Timo and Rennhard, Marc and Tellenbach, Bernhard and Klein, Jacques},
  title   = {Dynamic security analysis on {Android}: {A} systematic literature review},
  journal = {IEEE Access},
  year    = {2024},
  volume  = {12},
  pages   = {57261--57287},
  doi     = {10.1109/ACCESS.2024.3390612}
}
```

Trong file BibTeX, ký hiệu hai dấu nối là quy ước LaTeX cho khoảng trang.

## Ghi chú kiểm chứng

Nội dung trên được tổng hợp từ toàn văn bản open access, bao gồm phần abstract, giới thiệu, chương phương pháp và chương trình bày các kỹ thuật. Số liệu về quy mô khảo sát (một nghìn, ba trăm ba mươi, bốn mươi ba công bố), danh sách công cụ và phân loại kỹ thuật đã được đối chiếu trực tiếp với toàn văn. Các số liệu chi tiết trong từng bảng so sánh công cụ nếu cần trích dẫn cụ thể nên được kiểm tra lại tại bảng tương ứng trong bài.
