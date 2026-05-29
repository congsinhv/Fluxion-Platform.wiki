# An Improved Smart Contract-Based BYOD Security Control Framework

## Trích dẫn (IEEE)

K. A. Almarhabi, "An improved smart contract-based bring your own device (BYOD) security control framework," *Alexandria Engineering Journal*, vol. 105, pp. 598-612, 2024, doi: 10.1016/j.aej.2024.08.024.

Metadata đã được kiểm chứng qua Crossref ngày 29/05/2026.

Cần lưu ý hai điểm. Thứ nhất, đề cương và phiếu công việc tuần 2 ghi tác giả là "Tijani và cộng sự", nhưng dữ liệu Crossref xác nhận tác giả duy nhất là Khalid A. Almarhabi; danh mục tài liệu tham khảo trong báo cáo cần được sửa lại cho đúng. Thứ hai, toàn văn nằm sau cơ chế truy cập của nhà xuất bản, nên phần tóm tắt dưới đây được tổng hợp từ abstract và mô tả công khai.

## Tóm tắt nội dung

Bài báo đề xuất một khung kiểm soát an toàn theo hướng phi tập trung cho môi trường BYOD (Bring Your Own Device), tức môi trường mà nhân viên sử dụng thiết bị cá nhân để truy cập tài nguyên của tổ chức. Khung đề xuất sử dụng hợp đồng thông minh (smart contract) trên nền tảng chuỗi khối nhằm tự động hóa việc tuân thủ chính sách và thực thi kiểm soát truy cập theo cách khó can thiệp và có thể truy vết. Mỗi hành động được ghi nhận như một giao dịch, qua đó hình thành một bản ghi kiểm toán có tính bất biến và không thể chối bỏ.

Theo tác giả, khung này hướng tới giảm thiểu ba nhóm rủi ro chính trong môi trường BYOD là truy cập trái phép, rò rỉ dữ liệu và mối đe dọa từ nội bộ. Việc mã hóa quy tắc của tổ chức thành logic thực thi tự động được kỳ vọng làm giảm sai sót do thao tác thủ công và nâng cao mức độ tuân thủ chính sách so với mô hình kiểm soát tập trung truyền thống.

## Liên hệ với đề tài

Cần nêu rõ sự khác biệt về mô hình quản trị. Bài báo hướng tới BYOD, nơi thiết bị thuộc sở hữu cá nhân và chỉ được quản lý một phần với kỳ vọng cao về quyền riêng tư. Trong khi đó, đề tài hướng tới mô hình thiết bị thuộc sở hữu tổ chức và được quản lý toàn phần qua chế độ Device Owner. Đây là hai mô hình quản trị trái ngược nhau, vì vậy bài báo chỉ mang tính tham chiếu đối sánh, không phải nguồn phương pháp trực tiếp.

Mặc dù vậy, một số nguyên lý an toàn trong bài báo có thể chuyển hóa sang thiết kế của hệ thống. Nguyên lý về bản ghi kiểm toán bất biến tương ứng với bảng milestones của hệ thống, nơi mỗi chuyển trạng thái được ghi lại với các trạng thái REQUESTED, APPLIED hoặc FAILED phục vụ truy vết. Nguyên lý thực thi chính sách tự động tương ứng với máy trạng thái dựa trên hành động, trong đó điều kiện chuyển trạng thái được mã hóa trong định nghĩa state và action thay vì xử lý rời rạc. Nguyên lý kiểm soát truy cập theo từng thiết bị tương ứng với cơ chế khóa đồng thời qua trường assigned_action_id và khóa API theo từng thiết bị trong luồng checkin.

Đối với câu hỏi có thể được Hội đồng đặt ra về việc vì sao trích dẫn tài liệu BYOD trong một đề tài về thiết bị thuộc sở hữu tổ chức, có thể trả lời như sau. Tài liệu BYOD thiết lập các nguyên lý nền tảng về tự động hóa tuân thủ chính sách, tính bất biến của bản ghi kiểm toán và kiểm soát truy cập theo từng thiết bị; các nguyên lý này có thể áp dụng xuyên suốt nhiều mô hình quản lý thiết bị khác nhau. Hệ thống áp dụng kiểm soát toàn phần qua Device Owner, nhưng các mẫu thiết kế an toàn vẫn là cơ sở để biện minh cho các lựa chọn kiến trúc. Vì vậy tài liệu được dùng như một trường hợp đối sánh và nguồn nguyên lý kiểm soát, không phải phương pháp được kế thừa trực tiếp.

## Vị trí trong báo cáo

Tài liệu phù hợp cho chương Cơ sở lý thuyết ở mục về các khung bảo mật cho quản lý thiết bị di động, và có thể được nhắc lại ở phần thiết kế khi lý giải bảng kiểm toán milestones. Khi trích dẫn, cần kèm lưu ý rằng tài liệu thuộc mô hình BYOD và được sử dụng như tham chiếu đối sánh.

## BibTeX

```bibtex
@article{Almarhabi2024BYOD,
  author  = {Almarhabi, Khalid A.},
  title   = {An improved smart contract-based bring your own device ({BYOD}) security control framework},
  journal = {Alexandria Engineering Journal},
  year    = {2024},
  volume  = {105},
  pages   = {598--612},
  doi     = {10.1016/j.aej.2024.08.024}
}
```

## Ghi chú kiểm chứng

Tác giả và metadata thư mục đã được xác nhận qua Crossref. Phần phương pháp chi tiết, bao gồm nền tảng chuỗi khối, ngôn ngữ hợp đồng thông minh, mô hình mối đe dọa và số liệu thực nghiệm, chưa được kiểm chứng do giới hạn truy cập toàn văn. Cần lấy toàn văn để đánh giá độ chặt chẽ của phần kiểm chứng trước khi trích dẫn làm nguồn chính.
