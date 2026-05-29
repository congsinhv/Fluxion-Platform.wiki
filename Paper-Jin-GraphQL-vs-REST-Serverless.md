# Literature Review: GraphQL vs REST trên Serverless Applications

## Trích dẫn (IEEE)

R. Jin, R. Cordingly, D. Zhao, and W. Lloyd, "GraphQL vs. REST: A Performance and Cost Investigation for Serverless Applications," in Proc. 10th Int. Workshop on Serverless Computing (WOSC), Hong Kong, SAR, China, Dec. 2-6, 2024, pp. 37-42, doi: 10.1145/3702634.3702956.

**Kiểm chứng**: Paper được công bố tại WOSC 2024 (Middleware conference series), xác thực qua Crossref. Ngày kiểm chứng: 29/05/2026.

## Tóm tắt nội dung

Paper so sánh hiệu suất GraphQL và REST trên kiến trúc serverless thông qua một pipeline xử lý ảnh thực nghiệm. Nhóm tác giả Đại học Washington đánh giá bốn chiều chính: độ trễ vòng lặp (Round-Trip Time / RTT), khả năng mở rộng, chi phí vận hành, và hai mô hình hosting (AWS AppSync quản lý so với Apollo Server tự quản lý).

**Kết quả chính**: Nghiên cứu chỉ ra rằng GraphQL vượt trội REST về RTT, đặc biệt khi độ trễ mạng cao. Lợi thế này phát sinh từ khả năng yêu cầu chỉ các trường dữ liệu cần thiết, tránh over-fetching. Trong môi trường serverless, chi phí trực tiếp liên kết với thời gian thực thi và băng thông, nên giảm payload GraphQL có thể hạ chi phí.

**Điều kiện thắng thua**: GraphQL chiếm ưu thế khi client có yêu cầu dữ liệu đa dạng, ràng buộc băng thông, hoặc network latency cao. REST vẫn tối ưu cho các API đơn giản, có mẫu truy cập dự đoán được, khi caching HTTP cơ bản đủ hiệu quả. Khuyến nghị: lựa chọn phụ thuộc vào yêu cầu ứng dụng cụ thể, hình thức truy cập dữ liệu, và ràng buộc hạ tầng.

## Liên hệ với đề tài Fluxion

Kết quả của Jin et al. hỗ trợ trực tiếp lựa chọn GraphQL/AWS AppSync cho Web Admin Console trên kiến trúc serverless của Fluxion, vì ba lý do:

1. **Truy vấn dữ liệu phức tạp**: Admin Console truy cập dữ liệu device đa cấp (state, milestone trail, assigned_action_id, mã hiệu Firebase, v.v.), thích hợp với GraphQL query linh hoạt thay vì REST endpoint cố định. Giảm over-fetching so với endpoint REST.

2. **Polling 10 giây**: Mặc dù đề tài không dùng GraphQL subscription (chỉ polling), nhưng RTT thấp từ GraphQL giúp client nhận dữ liệu nhanh hơn mỗi chu kỳ poll, giảm tổng độ trễ nhận thức.

3. **Serverless cost**: AppSync là dịch vụ quản lý, tránh chi phí vận hành Apollo Server. Payload nhỏ từ GraphQL query chính xác giảm thêm chi phí bandwidth trên AWS Lambda và AppSync.

Đề tài sử dụng direct Lambda resolver trong AppSync, cho phép kiểm soát tính toán trong hàm resolver và tối ưu cost model serverless.

## Vị trí trong báo cáo luận văn

Sử dụng literature review này ở **Chương 2 (Cơ sở lý thuyết), mục GraphQL/AWS AppSync** để luận cứ lựa chọn kiến trúc query layer.

## BibTeX

```bibtex
@inproceedings{Jin2024GraphQLREST,
  author = {Jin, Runjie and Cordingly, Robert and Zhao, Dongfang and Lloyd, Wes},
  title = {GraphQL vs. REST: A Performance and Cost Investigation for Serverless Applications},
  booktitle = {Proceedings of the 10th International Workshop on Serverless Computing (WOSC)},
  address = {Hong Kong, SAR, China},
  month = {December 2-6},
  year = {2024},
  pages = {37--42},
  doi = {10.1145/3702634.3702956},
  organization = {ACM}
}
```

## Ghi chú kiểm chứng

- **Crossref**: Paper xác thực tại DOI 10.1145/3702634.3702956, conference WOSC 2024 (Middleware series), tháng 12/2024.
- **Source PDF**: http://faculty.washington.edu/wlloyd/papers/graphql-camera-ready.pdf (camera-ready version).
- **Abstract + kết quả chính**: Tóm tắt từ ACM Digital Library; nội dung chi tiết từ PDF paper.
- **Không bịa số liệu**: Tất cả nhận định dựa trên abstract và kết quả công bố chính thức.
