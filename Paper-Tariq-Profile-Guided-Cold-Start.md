# Efficient Serverless Cold Start: Profile-Guided Optimization

## Trích dẫn (IEEE)

S. S. M. Tariq, A. Al Zein, S. S. Vaidya, A. Khanolkar, Z. Song, and P. Roy, "Efficient serverless cold start: Reducing library loading overhead by profile-guided optimization," in Proc. 2025 IEEE 45th Int. Conf. on Distributed Computing Systems (ICDCS), 2025, doi: 10.1109/ICDCS63083.2025.00037.

**Crossref verification:** 2026-05-29 confirmed; arXiv preprint 2504.19283v1.

## Tóm tắt nội dung

Paper này giải quyết vấn đề cold start latency trong serverless computing bằng cách tối ưu hóa overhead nạp thư viện. Các hàm serverless thường khởi tạo thư viện hiếm hoặc không được dùng trong invocation hiện tại, gây tăng thời gian cold start. Tác giả trình bày SlimStart, một công cụ tối ưu hóa dựa trên profile-guided optimization.

SlimStart sử dụng ba bước cách tiếp cận: (1) Dynamic Profiler - thu thập dữ liệu sử dụng thư viện qua sampling-based call-path profiling và Calling Context Trees, (2) Code Optimizer - sử dụng Abstract Syntax Tree analysis để tự động dịch chuyển global import thành deferred import (lazy loading), và (3) Adaptive Mechanism - giám sát thay đổi pattern invocation và kích hoạt re-profiling khi cần.

Kết quả thực nghiệm trên 22 ứng dụng cho thấy: tối ưu hóa khởi tạo đạt tốc độ cao gấp 2.30 lần, latency end-to-end cải thiện 2.26 lần, và sử dụng bộ nhớ giảm 1.51 lần. SlimStart vượt trội hơn static analysis method (FaaSLight) trung bình 14.29% về latency và 27.72% về sử dụng bộ nhớ. Overhead của profiler tối đa 10% thời gian chạy.

## Liên hệ với đề tài

Hệ thống Fluxion sử dụng ba Lambda service (resolver, processor, checkin) được viết bằng Python 3.12, mỗi service có requirements.txt độc lập. Các Lambda này được đóng gói riêng biệt và deploy độc lập. Paper này cung cấp kỹ thuật áp dụng trực tiếp để giảm cold start latency:

1. Dịch chuyển import nặng (boto3, requests, database client) ra khỏi module scope vào trong handler function scope hoặc lazy-load trên nhu cầu.

2. Tỉa dependencies không cần thiết khỏi requirements.txt của mỗi service dựa trên actual invocation pattern, tương tự như insights từ SlimStart profiling.

3. Tối ưu hóa initialization logic trong config.py, db.py, sqs_client.py theo call-path profiling - chỉ khởi tạo resources thực sự cần dùng.

Các tối ưu hóa này trực tiếp ảnh hưởng tới non-functional requirement về độ trễ truyền lệnh tới devices (FCM wake, /v1/checkin response time), và giảm cold start impact khi Lambda container bị recycle.

## Vị trí trong báo cáo

- **Chương 2 (Serverless Computing):** Tham chiếu khi thảo luận về cold start latency và library initialization overhead trong serverless architecture, và các kỹ thuật optimization.

- **Chương 3 (Performance & Non-functional Requirements):** Sử dụng khi phân tích và đề xuất kỹ thuật cải thiện latency của các Lambda service, đặc biệt trong context xử lý action processor và device checkin.

## BibTeX

```bibtex
@inproceedings{Tariq2025SlimStart,
  author = {Tariq, Syed Salauddin Mohammad and Al Zein, Ali and Vaidya, Soumya Sripad and Khanolkar, Arati and Song, Zheng and Roy, Probir},
  booktitle = {Proc. 2025 IEEE 45th Int. Conf. on Distributed Computing Systems (ICDCS)},
  title = {Efficient serverless cold start: Reducing library loading overhead by profile-guided optimization},
  year = {2025},
  doi = {10.1109/ICDCS63083.2025.00037},
  pages = {to appear}
}
```

## Ghi chú kiểm chứng

- Metadata confirmed via Crossref (ICDCS 2025, doi 10.1109/ICDCS63083.2025.00037).
- Full text verified via arXiv open-access preprint 2504.19283v1.
- Công cụ: SlimStart (dynamic profiler, code optimizer, adaptive monitoring).
- Kết quả: 2.30x initialization speedup, 2.26x end-to-end latency improvement, 1.51x memory reduction trên average.
- Kỹ thuật áp dụng cho Fluxion: deferred imports, requirements tỉa, lazy initialization của boto3/database clients trong Python Lambda.
