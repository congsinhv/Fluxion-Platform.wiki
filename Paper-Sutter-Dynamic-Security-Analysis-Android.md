# Dynamic Security Analysis on Android: A Systematic Literature Review

## Trích dẫn (IEEE)

T. Sutter, T. Kehrer, M. Rennhard, B. Tellenbach, and J. Klein, "Dynamic security analysis on Android: A systematic literature review," *IEEE Access*, vol. 12, pp. 57261-57287, 2024, doi: 10.1109/ACCESS.2024.3390612.

Metadata đã được kiểm chứng qua Crossref ngày 29/05/2026. Tạp chí *IEEE Access* là ấn phẩm bình duyệt, truy cập mở.

## Tóm tắt nội dung

Bài báo thực hiện một tổng quan hệ thống (systematic literature review) về các kỹ thuật phân tích động trên nền tảng Android. Phân tích động được hiểu là phương pháp quan sát và đánh giá hành vi của ứng dụng tại thời điểm chạy, thay vì kiểm tra mã nguồn ở trạng thái tĩnh. Các nhóm kỹ thuật được khảo sát bao gồm giám sát lưu lượng mạng (network monitoring), theo dõi lời gọi hệ thống (system call tracing), phân tích nhiễm bẩn dữ liệu (taint analysis) và kiểm thử mờ (fuzzing).

Nhóm tác giả tổng hợp mục tiêu, xu hướng và thách thức của hướng nghiên cứu này. Các mục tiêu phổ biến gồm đánh giá an toàn của ứng dụng, phát hiện vi phạm quyền riêng tư, nhận diện mã độc và tự động hóa kiểm thử. Bài báo cũng chỉ ra một số hạn chế mang tính cấu trúc của phân tích động, chẳng hạn độ bao phủ mã không đầy đủ, khó phát hiện hành vi bị làm rối (obfuscation), tính khó lặp lại của kết quả do hành vi ứng dụng không xác định, và giới hạn của công cụ trong tự động hóa.

## Liên hệ với đề tài

Hệ thống Fluxion không thực hiện phân tích động hay phát hiện mã độc, do đó bài báo không phải là nguồn phương pháp trực tiếp. Giá trị của tài liệu nằm ở phần luận cứ nền tảng: nó cho thấy môi trường Android tồn tại nhiều mối đe dọa ở mức thời gian chạy mà một ứng dụng thông thường khó kiểm soát. Đây là cơ sở để lập luận vì sao một hệ thống quản lý thiết bị cần áp đặt kiểm soát ở mức hệ điều hành thông qua cơ chế Device Owner.

Cụ thể, các phát hiện về giám sát mạng cho thấy ứng dụng có thể rò rỉ dữ liệu qua các kênh truyền thông, từ đó biện minh cho việc khóa các cấu hình mạng toàn cục trên thiết bị được quản lý. Các kết quả từ theo dõi lời gọi hệ thống và phân tích nhiễm bẩn cho thấy ứng dụng không được kiểm soát có khả năng lạm dụng quyền ở mức hệ thống, qua đó củng cố lựa chọn sử dụng các thao tác như khóa thiết bị, chế độ kiosk (Lock Task) và các hạn chế người dùng. Cuối cùng, khó khăn trong việc phát hiện hành vi bị che giấu cho thấy chiến lược dựa trên phát hiện từng vector tấn công là không đầy đủ, từ đó ủng hộ mô hình quản lý toàn phần (fully managed) như cách tiếp cận của đề tài.

Bài báo nên được sử dụng như tài liệu nền nhằm mô tả bối cảnh an toàn của Android, không sử dụng làm phương pháp kỹ thuật của hệ thống.

## Vị trí trong báo cáo

Tài liệu phù hợp cho chương Cơ sở lý thuyết, mục trình bày bối cảnh an toàn của nền tảng Android và động lực cho quản lý thiết bị tập trung. Có thể tham chiếu khi giới thiệu các mối đe dọa ở mức thời gian chạy làm tiền đề cho thiết kế kiểm soát thiết bị.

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

(Trong file BibTeX, ký hiệu `--` là quy ước LaTeX cho khoảng trang và sẽ được trình bày đúng khi biên dịch; phần văn bản trên trang dùng dấu nối thường theo yêu cầu định dạng.)

## Ghi chú kiểm chứng

Toàn văn bài báo phần lớn nằm sau cơ chế truy cập của nhà xuất bản; nội dung tóm tắt ở trên được tổng hợp từ phần abstract và metadata công khai. Trước khi sử dụng làm nguồn chính trong báo cáo, cần lấy toàn văn qua thư viện trường để kiểm chứng chi tiết về danh mục công cụ, phạm vi so sánh và số liệu cụ thể.
