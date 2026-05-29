# Comparative Read Performance Analysis of PostgreSQL and MongoDB in E-Commerce

## Trích dẫn (IEEE)

J. Urnikienė, V. Steponavičienė, and S. Atanasov, "Comparative read performance analysis of PostgreSQL and MongoDB in e-commerce: An empirical study of filtering and analytical queries," Big Data and Cognitive Computing, vol. 10, no. 2, art. 66, 2026, doi: 10.3390/bdcc10020066.

*Verified via Crossref DOI lookup: 29/05/2026*

## Tóm tắt nội dung

Bài nghiên cứu thực nghiệm so sánh hiệu suất đọc dữ liệu giữa PostgreSQL (v17.5) và MongoDB (v7.0.14) trong môi trường e-commerce. Nghiên cứu sử dụng bộ dữ liệu hợp thành (tối đa 300.000 sản phẩm) và thực hiện 6 loại truy vấn khác nhau (mỗi loại chạy 15 lần) trên dữ liệu không được đánh chỉ mục trong môi trường localhost với cấu hình mặc định.

**Kết quả chính:**

- PostgreSQL thực thi truy vấn phân tích phức tạp nhanh hơn 1,6 đến 15,1 lần so với MongoDB, tùy loại truy vấn và khối lượng dữ liệu.
- PostgreSQL giảm thời gian thực thi 65-80% cho các truy vấn đa tiêu chí (multi-criteria filtering).
- MongoDB sử dụng ít không gian đĩa hơn khoảng 33% so với PostgreSQL.

Kết luận: schema quan hệ chuẩn hóa phù hợp với các hệ thống e-commerce giao dịch nơi truy vấn phân tích là khối lượng công việc chủ đạo.

## Liên hệ với đề tài Fluxion

Mặc dù bài báo tập trung vào miền e-commerce và khối lượng công việc đọc chính, những kết quả về hiệu suất PostgreSQL có giá trị cho hệ thống MDM (Mobile Device Management) AWS-native của đề tài vì các lý do:

**1. Workload có tính chất tương tự:** Fluxion lưu trữ thiết bị (devices), hợp đồng (templates), trạng thái máy (state machine), và bảng milestones. Khối lượng công việc chủ yếu gồm:
- Truy vấn quan hệ (lookup templates, join milestones với devices).
- Lọc theo trạng thái thiết bị (state filtering) và các tiêu chí khác (multi-criteria).
- Truy vấn phân tích (kiểm kê milestone trail, thống kê trạng thái toàn hệ thống).
- Ràng buộc khóa ngoại (FK constraints giữa devices/actions/milestones).

Các hoạt động này có các đặc tính giống e-commerce: phụ thuộc quan hệ, yêu cầu tính toàn vẹn dữ liệu, và truy vấn phân tích với nhiều bộ lọc, nơi PostgreSQL cho thấy lợi thế rõ rệt (1,6-15,1x nhanh hơn).

**2. Giao dịch và khóa tuần tự:** Fluxion sử dụng khóa `FOR UPDATE` và điều kiện `WHERE assigned_action_id IS NULL` để tuần tự hóa các hành động trên cùng thiết bị. PostgreSQL cung cấp sự hỗ trợ hạng nhất cho giao dịch ACID và khóa hàng (row-level locking), nơi MongoDB không có hỗ trợ tương đương ở quy mô giao dịch đa tài liệu như vậy.

**3. Cân bằng storage vs performance:** Mặc dù MongoDB tiết kiệm ~33% không gian đĩa, chi phí này (tăng thời gian phản hồi 1,6-15x cho các truy vấn phân tích) không chấp nhận được trong hệ thống MDM nơi hiệu suất phản hồi API và độ chính xác kiểm kê trạng thái thiết bị là ưu tiên hàng đầu.

**Lưu ý quan trọng:** Bài báo đo lường read performance trong ngữ cảnh e-commerce (online retail, product catalog). Workload của Fluxion khác biệt nhất định (quản lý thiết bị di động, trạng thái máy, hàng đợi SQS). Tuy nhiên, các nguyên tắc cơ bản về hiệu suất schema quan hệ chuẩn hóa và ứng dụng của chúng vẫn áp dụng được cho loại hình hệ thống này.

## Vị trí trong báo cáo

Chương 2 (Cơ sở lý thuyết), mục PostgreSQL: Dùng kết quả này để chứng minh lựa chọn PostgreSQL RDS cho lớp dữ liệu kinh doanh của Fluxion, so sánh với các lựa chọn NoSQL khác (MongoDB) dựa trên dữ liệu thực nghiệm.

## BibTeX

```bibtex
@article{Urnikiene2026PostgresMongo,
  title={Comparative read performance analysis of {PostgreSQL} and {MongoDB} in e-commerce: An empirical study of filtering and analytical queries},
  author={Urnikienė, J. and Steponavičienė, V. and Atanasov, S.},
  journal={Big Data and Cognitive Computing},
  volume={10},
  number={2},
  pages={66},
  year={2026},
  doi={10.3390/bdcc10020066}
}
```

## Ghi chú kiểm chứng

- Metadata bài báo xác nhận qua Crossref: DOI 10.3390/bdcc10020066 hợp lệ, tác giả đầu tiên chính xác là Urnikienė (không phải Atanasov).
- Dữ liệu số liệu (1,6-15,1x tốc độ, 65-80% giảm thời gian, 33% tiết kiệm storage) được trích từ tóm tắt bài báo công bố trên MDPI BDCC.
- Bài báo thuộc open-access publication (MDPI), không yêu cầu đăng nhập.
- Ngày xác minh: 29/05/2026.
