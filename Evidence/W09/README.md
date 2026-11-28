# Evidence – Tuần 09

- **Milestone:** Week 9 (mỗi repo có milestone riêng, xem bảng dưới)
- **Tag cuối tuần:** `w09`
- **Thời gian:** 22/11/2026 - 28/11/2026

# Link các Repo-Github

| Repo | Vai trò | Link |
|---|---|---|
| pharmacy-management-system-backend | Backend  | https://github.com/ttl2004/pharmacy-management-system-backend |
| drugdb-core | ETL/CSDL dược | https://github.com/ttl2004/drugdb-core |
| pharmacy-management-admin-frontend | Frontend  | https://github.com/blueT52Hz/pharmacy-management-admin-frontend |
| pharmacy-rag | RAG | https://github.com/blueT52Hz/pharmacy-rag |
| drug-interaction-ddinter | Tương tác thuốc | https://github.com/blueT52Hz/drug-interaction-ddinter |
| pharmacy-ocr | OCR| https://github.com/ttl2004/pharmacy-ocr |



# Link các Milestone

| Repo | Milestone | Link |
|---|---|---|
| pharmacy-management-system-backend | Week 9 | https://github.com/ttl2004/pharmacy-management-system-backend/milestone/3 |
| pharmacy-management-admin-frontend | Week 9 | https://github.com/blueT52Hz/pharmacy-management-admin-frontend/milestone/2|
| pharmacy-ocr | Week 9 | https://github.com/ttl2004/pharmacy-ocr/milestone/2|


## Phân công & minh chứng

| Thành viên |Repo| Issue | Pull Request | Reviewer | Kết quả |
|---|---|---|---|---|---|
| Trần Tiểu Long | pharmacy-management-system-backend | #56 | #58 | Nguyễn Hoa Thanh Tùng | Done |
| Trần Tiểu Long | pharmacy-management-system-backend | #55| #57 | Nguyễn Hoa Thanh Tùng | Done |
| Trần Tiểu Long | pharmacy-management-system-backend | #61 | #53 | Nguyễn Hoa Thanh Tùng | Done |
| Nguyễn Hoa Thanh Tùng | pharmacy-management-system-backend | #59 | #54 | Trần Tiểu Long  | Done |
|Nguyễn Hoa Thanh Tùng & Trần Tiểu Long | pharmacy-management-admin-frontend | #18 | #21 | Trần Tiểu Long & Nguyễn Hoa Thanh Tùng | Done |
|Trần Tiểu Long | pharmacy-management-admin-frontend | #16 | #19 |Nguyễn Hoa Thanh Tùng | Done |
|Nguyễn Hoa Thanh Tùng | pharmacy-management-admin-frontend | #17 | #20 | Trần Tiểu Long | Done |
|Nguyễn Hoa Thanh Tùng | pharmacy-management-admin-frontend | #22 | #15 | Trần Tiểu Long | Done |
| Nguyễn Hoa Thanh Tùng | pharmacy-ocr | #4 | #3 | Trần Tiểu Long | Done |


## Số liệu & kiểm thử

- Số liệu tổng hợp: [metrics.csv](metrics.csv)
- Số liệu chi tiết từng phần ([metrics/](metrics/)):

  - [ocr-benchmark.csv](metrics/ocr-benchmark.csv): benchmark nghiệp vụ và an toàn AI của module OCR trên 79 HDSD 1 trang (16 trường): độ chính xác theo trường, phân loại lỗi Critical/Major/Minor, hiệu quả người duyệt, CER/WER, tốc độ
  - [rag-benchmark.csv](metrics/rag-benchmark.csv): benchmark nghiệp vụ và an toàn AI của trợ lý RAG trên 120 câu hỏi: Recall@6, độ đúng/trung thực, trích dẫn, 40 prompt injection + 25 lời khuyên y tế, NeMo Guardrails
  - [drug-interaction-testing.csv](metrics/drug-interaction-testing.csv): kiểm thử cảnh báo tương tác thuốc và chống chỉ định trên dữ liệu DDInter 2.0 thật và hiệu năng tra cứu

- Kết quả kiểm thử: [test-results.md](test-results.md) 

