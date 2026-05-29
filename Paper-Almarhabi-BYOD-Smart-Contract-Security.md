# An Improved Smart Contract-Based BYOD Security Control Framework

## Trích dẫn (IEEE)

K. A. Almarhabi, "An improved smart contract-based bring your own device (BYOD) security control framework," *Alexandria Engineering Journal*, vol. 105, pp. 598-612, 2024, doi: 10.1016/j.aej.2024.08.024.

Metadata đã được kiểm chứng qua Crossref, và nội dung dưới đây được đối chiếu với toàn văn trên ScienceDirect, truy cập ngày 29/05/2026.

Cần lưu ý một điểm về attribution. Đề cương và phiếu công việc tuần 2 ghi tác giả là "Tijani và cộng sự", nhưng dữ liệu Crossref và trang bài xác nhận tác giả duy nhất là Khalid A. Almarhabi. Danh mục tài liệu tham khảo trong báo cáo cần được sửa lại cho đúng.

## Tóm tắt nội dung

Bài báo đề xuất một khung kiểm soát truy cập (access control) cho môi trường BYOD (Bring Your Own Device) dựa trên hợp đồng thông minh (smart contract) trên nền tảng chuỗi khối. Quy trình nghiên cứu gồm bốn bước chính: xác định và phân tích các thách thức an toàn của BYOD, rà soát các cơ chế kiểm soát truy cập hiện có, phát triển một khung dựa trên smart contract, và đánh giá so sánh khung này với các mô hình truyền thống.

Phần rà soát phân tích hạn chế của các mô hình kiểm soát truy cập phổ biến gồm Discretionary Access Control (DAC), Mandatory Access Control (MAC), Role-Based Access Control (RBAC), Attribute-Based Access Control (ABAC) và Policy-Based Access Control, và lập luận rằng các mô hình này không phù hợp với đặc thù phi tập trung của môi trường BYOD. Trên cơ sở đó, tác giả khai thác ba đặc tính của smart contract: tự động hóa thực thi chính sách, tính minh bạch và tin cậy nhờ loại bỏ bên trung gian, và thực thi chính sách phi tập trung.

Về hiện thực, khung được triển khai bằng ngôn ngữ Solidity trên nền tảng Ethereum, gồm các hợp đồng thông minh tách vai trò như SCAC, EAC và RCC để xử lý ủy quyền, kiểm soát truy cập và ghi log. Bài báo tiến hành thử nghiệm trên mạng thử nghiệm Ropsten của Ethereum và triển khai trên một node Hardhat để mô phỏng môi trường BYOD. Đánh giá tập trung vào khả năng mở rộng, được đo bằng cách khung xử lý khi số lượng yêu cầu truy cập và số vai trò mới tăng lên, cùng với độ phản hồi của thành phần kiểm soát truy cập khi chính sách thay đổi. Kết quả cho thấy khung dựa trên smart contract có thể nâng cao tính an toàn và linh hoạt so với các mô hình truyền thống, và phần hướng phát triển đề xuất cải thiện khả năng mở rộng thông qua giảm độ trễ và tăng tốc độ xác thực giao dịch.

## Liên hệ với đề tài

Cần nêu rõ sự khác biệt về mô hình quản trị. Bài báo hướng tới BYOD, nơi thiết bị thuộc sở hữu cá nhân và chỉ được quản lý một phần với kỳ vọng cao về quyền riêng tư. Trong khi đó, đề tài hướng tới mô hình thiết bị thuộc sở hữu tổ chức và được quản lý toàn phần qua chế độ Device Owner. Đây là hai mô hình quản trị trái ngược nhau. Ngoài ra, bài báo phụ thuộc vào nền tảng chuỗi khối Ethereum, trong khi đề tài sử dụng kiến trúc serverless trên AWS và không dùng blockchain. Vì vậy bài báo chỉ mang tính tham chiếu đối sánh, không phải nguồn phương pháp trực tiếp.

Mặc dù vậy, một số nguyên lý an toàn trong bài báo có thể chuyển hóa sang thiết kế của hệ thống. Nguyên lý ghi log bất biến trên chuỗi khối tương ứng với bảng milestones, nơi mỗi chuyển trạng thái được ghi lại với các trạng thái REQUESTED, APPLIED hoặc FAILED phục vụ truy vết. Nguyên lý thực thi chính sách tự động qua smart contract tương ứng với máy trạng thái dựa trên hành động, trong đó điều kiện chuyển trạng thái được mã hóa trong định nghĩa state và action. Nguyên lý tách vai trò thành các hợp đồng riêng cho ủy quyền và ghi log tương ứng với việc hệ thống tách ba service resolver, processor và checkin theo nguyên lý phân tách trách nhiệm, cùng cơ chế kiểm soát truy cập theo từng thiết bị qua trường assigned_action_id và khóa API trong luồng checkin.

Đối với câu hỏi có thể được Hội đồng đặt ra về việc vì sao trích dẫn tài liệu BYOD trong một đề tài về thiết bị thuộc sở hữu tổ chức, có thể trả lời như sau. Tài liệu BYOD thiết lập các nguyên lý nền tảng về tự động hóa tuân thủ chính sách, tính bất biến của bản ghi kiểm toán và kiểm soát truy cập theo từng thiết bị; các nguyên lý này có thể áp dụng xuyên suốt nhiều mô hình quản lý thiết bị khác nhau. Hệ thống áp dụng kiểm soát toàn phần qua Device Owner và không dùng blockchain, nhưng các mẫu thiết kế an toàn vẫn là cơ sở để biện minh cho các lựa chọn kiến trúc. Vì vậy tài liệu được dùng như một trường hợp đối sánh và nguồn nguyên lý kiểm soát, không phải phương pháp được kế thừa trực tiếp.

## Vị trí trong báo cáo

Tài liệu phù hợp cho chương Cơ sở lý thuyết ở mục về các khung bảo mật cho quản lý thiết bị di động, và có thể được nhắc lại ở phần thiết kế khi lý giải bảng kiểm toán milestones. Khi trích dẫn, cần kèm lưu ý rằng tài liệu thuộc mô hình BYOD dựa trên blockchain và được sử dụng như tham chiếu đối sánh.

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

Nội dung trên được đối chiếu với toàn văn trên ScienceDirect, bao gồm abstract, phần phương pháp, phần kiến trúc khung đề xuất và phần kiểm thử. Các chi tiết về nền tảng Ethereum, ngôn ngữ Solidity, các hợp đồng SCAC, EAC, RCC, mạng thử nghiệm Ropsten và node Hardhat đã được trích từ toàn văn. Một số số liệu định lượng cụ thể trong phần đánh giá nếu cần trích dẫn nên được kiểm tra lại tại bảng và mục tương ứng trong bài.
