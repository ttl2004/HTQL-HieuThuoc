# Kết quả kiểm thử – Tuần 09

Kiểm thử repo **drug-interaction-ddinter** (dịch vụ TTT-BE) trên dữ liệu DDInter 2.0 thật, chạy ngày 28/11/2026 (`2026-11-28T14:28:09Z`); kèm 13 ca kiểm thử quan sát giao diện POS với BE thật.

| Test case | Mô tả | Số test | Kết quả (Pass/Fail) | Ghi chú |
|---|---|---|---|---|
| TC01 | Tương tác thuốc-thuốc: Major/Moderate/Minor/Unknown, không có tương tác, độc lập thứ tự, giỏ nhiều thuốc, số đăng ký lặp | 18 | Pass | DDI-01..DDI-18 |
| TC02 | Trùng hoạt chất, không báo nhầm thành tương tác | 5 | Pass | DUP-01..DUP-05 |
| TC03 | Thuốc không kiểm tra được đầy đủ: `notFound`, `incomplete`, không map được hoạt chất | 9 | Pass | UNC-01..UNC-09 |
| TC04 | Lưu ý thuốc-bệnh lý và thuốc-thức ăn | 7 | Pass | WRN-01..WRN-07 |
| TC05 | Chống chỉ định theo bệnh nền (bộ mô phỏng quy tắc BE NestJS; nhãn rõ là mô phỏng) | 21 | Pass | CI-01..CI-21 |
| TC06 | API FastAPI: health, khoá nội bộ, validation | 8 | Pass | API-01..API-08 |
| TC07 | Hiệu năng tra cứu và nạp dữ liệu | 5 | Pass | PRF-01..PRF-05 |
| TC08 | Kiểm tra bộ ID case không trùng | 1 | Pass | |
| TC09 | Kiểm thử quan sát giao diện POS (13 ảnh, BE thật) | 13 | Pass | UI-01..UI-13; đánh giá quan sát, không assert tự động |

**Tổng:** 74/74 test tự động pass; 13/13 ca giao diện đạt

Ảnh minh hoạ: [figures/](figures/) — `ui-01`..`ui-13` tương ứng UI-01..UI-13 (13 ảnh 1440x900, chụp với BE thật).

Bổ sung (trích `Progress.md`, không chạy lại trong đợt kiểm thử 28/11):

- Toàn bộ test TTT-BE: **88/88 pass** khi `INTERACTION_INTERNAL_KEY` rỗng (14 test cũ + 74 test mới); nếu biến có giá trị thì 84 pass + 4 lỗi 401 do cấu hình môi trường (test cũ không gửi header khoá), không phải lỗi logic.
- BE NestJS: jest **1335 đạt**, db-spec safety **11/11 đạt**.
- FE: vitest **100 file / 453 test** (theo `Progress.md`).
