# Cold Start Latency trong Serverless: Tổng quan hệ thống, phân loại và hướng phát triển

## Trích dẫn (IEEE)

M. Golec, G. K. Walia, M. Kumar, F. Cuadrado, S. S. Gill, and S. Uhlig, "Cold start latency in serverless computing: A systematic review, taxonomy, and future directions," ACM Computing Surveys, vol. 57, no. 3, pp. 65:1-65:36, Mar. 2025, doi: 10.1145/3700875.

**Kiểm chứng Crossref:** 29 tháng 5 năm 2026. Bản open-access tại https://oa.upm.es/87314/1/87314.pdf và arXiv:2310.08437v2.


## Tóm tắt nội dung

Bài báo trình bày một bộ chỉ phân loại (taxonomy) toàn diện cho các kỹ thuật giảm thiểu cold start latency trong hệ thống Function-as-a-Service (FaaS). Tác giả nhận định cold start latency là hiện tượng tăng độ trễ khi hàm được gọi lần đầu trên một thực thể container mới, do quá trình khởi tạo runtime, tải thư viện phụ thuộc, và cấp phát tài nguyên. Bộ chỉ phân loại chia các chiến lược thành hai nhóm chính: (1) kỹ thuật giảm độ dài thời gian cold start và (2) kỹ thuật giảm tần suất phát sinh cold start. Nhóm thứ nhất bao gồm các phương pháp tối ưu cache (prewarming, container pooling, in-memory caching), thiết kế lại runtime (WebAssembly, unikernels, micro-VMs), và khôi phục trạng thái hàm qua snapshot/checkpoint. Nhóm thứ hai tập trung vào scheduling thông minh, fusion hàm, và cấu hình đồng thời (Provisioned Concurrency). Báo cáo cũng xác định các yếu tố ảnh hưởng chính: loại ngôn ngữ lập trình (Java, C# có cold start lâu hơn Python), kích thước gói triển khai, cấp phát RAM/CPU, và mật độ đồng thời của yêu cầu. Tác động đến chất lượng dịch vụ (QoS) bao gồm gia tăng độ trễ, giảm throughput, chi phí tính toán cao hơn, và tự động xấu hơn.


## Liên hệ với đề tài Fluxion

Hệ thống MDM Fluxion sử dụng năm Lambda (resolver, processor, enroll, checkin, applier) để xử lý hành động trên thiết bị DPC. Yêu cầu phi chức năng quan trọng là độ trễ gửi lệnh via FCM và nhận ack từ thiết bị phải không quá 3 giây (ví dụ: activate, lock, unlock). Cold start latency trực tiếp ảnh hưởng đến SLA này. Báo cáo Golec et al. cung cấp khung phân loại để đánh giá tác động cold start trên pipeline Fluxion. Cụ thể, hệ thống áp dụng các kỹ thuật giảm thiểu: (a) Provisioned Concurrency trên resolver Lambda để đảm bảo luôn sẵn sàng xử lý yêu cầu GraphQL từ frontend, (b) tối ưu code khởi tạo toàn cục trong handler.py mỗi Lambda (tránh tải thư viện nặng như boto3 ngay lúc import), và (c) cấp phát đủ memory (>512 MB) để giảm thời gian khởi tạo. Bộ chỉ phân loại từ Golec et al. cho phép định lượng tác động của từng kỹ thuật này trên độ trễ end-to-end khi bàn luận hiệu năng (Chương 4) và so sánh với các kiến trúc thay thế (serverful, container-based).


## Vị trí trong báo cáo

Bài báo này được trích dẫn ở hai vị trí chính trong đồ án:

1. **Chương 2: Cơ sở lý thuyết, mục Serverless Computing.** Dùng để giải thích khái niệm cold start, phân loại các kỹ thuật giảm thiểu, và luận giải tại sao lựa chọn Provisioned Concurrency và tối ưu code là cần thiết cho Fluxion.

2. **Chương 4: Đánh giá hiệu năng và QoS.** Áp dụng bộ chỉ phân loại để phân tích kết quả đo lường độ trễ P99 của resolver Lambda dưới tải, so sánh trường hợp có/không Provisioned Concurrency, và lập luận tác động đối với SLA gửi lệnh <= 3 giây.


## BibTeX

```bibtex
@article{Golec2025ColdStart,
  author    = {Golec, Muhammed and Walia, Guneet Kaur and Kumar, Mohit and Cuadrado, Felix and Gill, Sukhpal Singh and Uhlig, Steve},
  journal   = {ACM Computing Surveys},
  title     = {Cold start latency in serverless computing: {A} systematic review, taxonomy, and future directions},
  volume    = {57},
  number    = {3},
  pages     = {65:1--65:36},
  month     = mar,
  year      = {2025},
  doi       = {10.1145/3700875}
}
```


## Ghi chú kiểm chứng

- **Xác nhận metadata:** ACM Computing Surveys vol. 57, no. 3, tháng 3 năm 2025, DOI 10.1145/3700875.
- **Bản mở:** Open-access PDF tại UPM repository (oa.upm.es/87314/1/87314.pdf) và preprint arXiv:2310.08437v2 (phiên bản HTML ngày 2 tháng 10 năm 2023, phiên bản v2).
- **Nội dung:** Bộ chỉ phân loại hai nhóm (latency reduction / frequency reduction); bốn chiến lược chính (cache, design-based, state-based, function fusion); các yếu tố ảnh hưởng (ngôn ngữ, kích thước gói, memory, concurrency); tác động QoS định lượng.
- **Giấy phép:** Phù hợp sử dụng cho báo cáo học thuật (open-access, citation chuẩn IEEE).
