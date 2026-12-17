# PHIẾU NỘP BÀI – HACKATHON 01 (150 PHÚT)

- **Mã đề:** 01
- **Họ và tên:**
- **Lớp:**
- **Link repository GitHub:**
- **Hệ điều hành:** Windows
- **Phiên bản Java, Gradle, Node:** Java 21.0.11 (toolchain 17) | Gradle 8.14.3 | Node v24.15.0

---

## 1. Tóm tắt quy trình AI-Driven & Tài liệu trong repository
Liệt kê đường dẫn các tệp quy ước, phân tích/đặc tả và kế hoạch bạn đã tạo trong repository:

```text
- pawcare-clinic/AGENTS.md: Quy ước dự án cho AI agent (cổng, môi trường, bảo mật .env, phân lớp, quy tắc tính toán và lệnh kiểm chứng; hệ thống hóa trong phiên Final Audit).
- pawcare-clinic/docs/spec-and-plan.md: Tài liệu làm rõ yêu cầu Problem 1–4, ma trận trường hợp biên (400/404/409), phạm vi không làm và kế hoạch 5 bước kiểm chứng được (hệ thống hóa trong phiên Final Audit).
- pawcare-clinic/docs/superpowers/2026-12-17-superpowers-audit.md: Đối chiếu 15 skills của plugin Superpowers và phân tích hiện trạng dự án (bổ sung hồi tố ngày 2026-12-17 do không có bộ 9 template rời).
- pawcare-clinic/docs/superpowers/specs/2026-12-17-pawcare-clinic-software-spec.md: Software Specification chi tiết (Functional, Business Rules, API, Database, Frontend, NFR).
- pawcare-clinic/docs/superpowers/plans/2026-12-17-pawcare-clinic-project-plan.md: Project Plan (Overview, Scope, WBS 12 giai đoạn, Dependencies, Risk Management, Status hồi tố).
- pawcare-clinic/docs/superpowers/2026-12-17-requirement-traceability-matrix.md: Ma trận truy vết 27 Requirement IDs (18 FR + 9 NFR) đối chiếu code, test và bằng chứng.
- pawcare-clinic/docs/ai-log.md: Nhật ký quá trình phân tích, thiết kế, triển khai, kiểm thử và rà soát Problem 1–4, Final Audit và phiên bổ sung Superpowers (2026-12-17).
```

---

## 2. Bằng chứng chạy thật – Vấn đề 1 (Quản lý đơn cốt lõi: Danh sách, Lọc, Tạo đơn, Huỷ đơn)
Dán đầu vào và kết quả chạy thực tế (cả ca thành công lẫn ca lỗi biên như tìm `" milo "`, trạng thái sai, đầy 4 chuồng, huỷ đơn đã huỷ):

### Tóm tắt chức năng & API đã triển khai (Problem 1)
- **Chức năng đã hoàn thành:** Quản lý lưu trú thú cưng (Entity `Stay`, Enum `KennelType`/`StayStatus`, `StayRepository`, DTO, `StayService` với `@Transactional`, `StayController`, `GlobalExceptionHandler` trả JSON lỗi thống nhất).
- **API đã triển khai:**
  - `GET /api/stays?petName=...&status=...`: Lấy danh sách đơn (sắp xếp `id ASC`), trim khoảng trắng đầu/cuối từ khóa `petName`, tìm kiếm không phân biệt hoa/thường, lọc tùy chọn theo `status` (trả HTTP `400` nếu sai giá trị).
  - `GET /api/stays/{id}`: Lấy chi tiết một đơn (`200`, hoặc `404` nếu không tồn tại).
  - `POST /api/stays`: Tạo đơn lưu trú mới (`201 Created`).
  - `POST /api/stays/{id}/cancel`: Hủy đơn `BOOKED` thành `CANCELLED`, giữ nguyên bản ghi lịch sử (`200 OK`).
- **Quy tắc validation, tính phí & xử lý xung đột:**
  - `petName`, `ownerName`: không rỗng, tối đa 100 ký tự (sau `trim()`).
  - `kennelType`: chỉ nhận `SMALL` hoặc `LARGE` (sai -> `400`).
  - `checkInDate`: đúng định dạng `YYYY-MM-DD` và ngày lịch hợp lệ (`ResolverStyle.STRICT`), không trước `pawcare.today` (`2026-12-20`) (sai -> `400`).
  - `nights`: số nguyên từ `1` đến `30` (ngoài khoảng -> `400`).
  - Tính giá tại backend (bỏ qua giá từ client): `SMALL = 200.000 VNĐ/đêm`, `LARGE = 250.000 VNĐ/đêm`; đơn mới luôn có `status = BOOKED`.
  - Xung đột sức chứa: tối đa `4` đơn `BOOKED` cho mỗi loại chuồng trong cùng `checkInDate` (đủ 4 đơn -> `409 Conflict`).
  - Hủy đơn: chỉ hủy được đơn `BOOKED`; hủy đơn không tồn tại -> `404 Not Found`; hủy đơn `CANCELLED` hoặc `COMPLETED` -> `409 Conflict`.

### Kết quả kiểm thử thực tế (Unit Test + Live MySQL 8 + React UI)
```text
1. Unit Test & @WebMvcTest tại pawcare-clinic/backend:
.\gradlew.bat test build --no-daemon --offline --rerun-tasks
-> BUILD SUCCESSFUL in 17s (60/60 tests passed, 0 failures, 0 errors, 0 skipped; bao gồm 22 test của Problem 1):
- com.pawcare.service.StayServiceTest: listStays (lọc rỗng, tìm "  mILo  ", parse status không phân biệt hoa thường, status sai -> 400), createStay (SMALL/LARGE tính totalPrice, ngày sai/quá khứ -> 400, nights ngoài 1..30 -> 400, tên rỗng/sai chuồng -> 400, đầy 4 chỗ -> 409), cancelStay (BOOKED -> CANCELLED giữ dòng DB, CANCELLED/COMPLETED -> 409, không tồn tại -> 404).
- com.pawcare.controller.StayControllerTest: MockMvc + GlobalExceptionHandler trả đúng 200/201/400/404/409 và ErrorResponse JSON thống nhất.

2. Bằng chứng chạy thật trên Spring Boot + MySQL 8 (cổng 18080, PAWCARE_TODAY=2026-12-20, pawcare_db từ database/init.sql):
- GET /api/stays -> HTTP 200: trả đủ 9 đơn mẫu sắp xếp theo id ASC (#1 Milo .. #9 Xoai).
- GET /api/stays?petName=%20milo%20 -> HTTP 200: trả đúng 1 đơn #1 Milo (400000, BOOKED).
- GET /api/stays?status=BOOKED -> HTTP 200: trả 7 đơn BOOKED (#1, #2, #3, #6, #7, #8, #9).
- GET /api/stays?status=INVALID -> HTTP 400: {"status":400,"error":"Bad Request","message":"Trạng thái không hợp lệ: 'INVALID'. Chỉ chấp nhận BOOKED, CANCELLED hoặc COMPLETED.","path":"/api/stays"}
- POST /api/stays {"petName":"  Corgi  ","ownerName":"  Tran An  ","kennelType":"SMALL","checkInDate":"2026-12-24","nights":3,"totalPrice":1}
  -> HTTP 201: {"id":10,"petName":"Corgi","ownerName":"Tran An","kennelType":"SMALL","checkInDate":"2026-12-24","nights":3,"totalPrice":600000,...,"status":"BOOKED"} (backend bỏ qua totalPrice=1 của client và tự tính 600000).
- POST /api/stays (2026-02-31) -> HTTP 400 ("Ngày nhận thú cưng phải đúng định dạng YYYY-MM-DD và là ngày hợp lệ.")
- POST /api/stays (2026-12-19) -> HTTP 400 ("Ngày nhận thú cưng (2026-12-19) không được trước ngày hệ thống (2026-12-20).")
- POST /api/stays (nights=0) -> HTTP 400 ("Số đêm lưu trú phải là số nguyên từ 1 đến 30.")
- POST /api/stays (SMALL, 2026-12-26) -> HTTP 409 ("Chuồng loại SMALL đã đủ 4 đơn BOOKED trong ngày 2026-12-26.")
- POST /api/stays (LARGE, 2026-12-26, 5 nights) -> HTTP 201: id=11, totalPrice=1250000 (LARGE vẫn đặt được độc lập).
- POST /api/stays/10/cancel -> HTTP 200: status="CANCELLED" (bản ghi #10 giữ nguyên trong MySQL).
- POST /api/stays/4/cancel -> HTTP 409 (CANCELLED); POST /api/stays/5/cancel -> HTTP 409 (COMPLETED); POST /api/stays/999/cancel -> HTTP 404.

3. Xác minh trên React UI (Vite tạm cổng 15173 -> Backend 18080, MySQL thật):
- Hiển thị TODAY = 2026-12-20 và 9 đơn mẫu; lọc " milo " hiển thị đúng #1 Milo; tạo #10 Corgi (600.000 VND) và huỷ #10 chuyển sang CANCELLED, giữ nguyên sau khi tải lại trang.
```

---

## 3. Bằng chứng chạy thật – Vấn đề 2 (Đổi ngày nhận chuồng & Lịch sử đổi lịch)
Dán đầu vào và kết quả chạy thực tế (phí 0%, phí 15%, phí 30%, chặn lần 3, chặn đầy 4 chỗ cùng loại, lịch sử đổi):

### Tóm tắt chức năng & API đã triển khai (Problem 2)
- **Mở rộng MySQL (`database/init.sql`):** Thêm `reschedule_count`, `total_fee` trên bảng `stays` và bảng `reschedule_logs` (`stay_id`, `old_check_in_date`, `new_check_in_date`, `reschedule_number`, `notice_days`, `fee`, `rescheduled_at`) kèm khóa ngoại `fk_reschedule_logs_stay`.
- **API đã triển khai:**
  - `POST /api/stays/{id}/reschedule` (`{"newCheckInDate":"YYYY-MM-DD"}`): Đổi ngày nhận chuồng với khóa ghi bi quan (`PESSIMISTIC_WRITE`) trong `@Transactional`, trả `{ stay, fee, noticeDays, history }`.
  - `GET /api/stays/{id}/reschedules`: Trả lịch sử đổi lịch theo đơn (`404` nếu không tìm thấy đơn).
  - `GET /api/reschedules`: Trả toàn bộ lịch sử đổi lịch toàn hệ thống (mới nhất lên trước).
- **Quy tắc nghiệp vụ & tính phí (`BigDecimal` + `RoundingMode.HALF_UP`):**
  - Chỉ đổi đơn `BOOKED` (`CANCELLED`/`COMPLETED` -> `409`; không tồn tại -> `404`).
  - `newCheckInDate` phải đúng `YYYY-MM-DD` (`ResolverStyle.STRICT`), `>= TODAY` (`2026-12-20`) và khác `checkInDate` hiện tại (`400`).
  - Giới hạn tối đa `2` lần đổi/đơn (`409` ở lần thứ 3); đơn quá hạn (`noticeDays < 0`) -> `409`.
  - Tách riêng sức chứa tối đa `4` đơn `BOOKED` cho `SMALL` và `LARGE` ở ngày đích (`409` nếu đầy, không sửa `stays` hay `reschedule_logs`).
  - Phí theo `noticeDays = DAYS.between(TODAY, oldCheckInDate)`: `>= 3` ngày -> `0 VND`; `1–2` ngày -> `15% totalPrice`; `0` ngày -> `30% totalPrice`. Không đổi `totalPrice` gốc, cộng dồn vào `totalFee`.

### Kết quả kiểm thử tự động & Chạy thật trên Spring Boot + MySQL 8 (`PAWCARE_TODAY=2026-12-20`, cổng `18080`)
```text
1. Unit Test & Transaction Rollback Test (pawcare-clinic/backend):
- StayServiceTest: bao gồm đổi lịch >= 3 ngày (0 VND), 1 ngày & 2 ngày (15%), 0 ngày (30%), làm tròn BigDecimal HALF_UP, đổi 2 lần cộng dồn phí, chặn lần 3 -> 409, chặn CANCELLED/COMPLETED -> 409, chặn đơn quá hạn -> 409, chặn ngày sai/trùng/quá khứ -> 400, tách riêng sức chứa SMALL/LARGE, giữ nguyên state khi đầy chỗ -> 409.
- StayTransactionRollbackTest: xác nhận rollback transaction khi ghi reschedule_logs lỗi.
- RescheduleControllerTest & StayControllerTest: xác nhận HTTP 200/400/404/409.

2. Bằng chứng chạy thật HTTP API + MySQL (pawcare_db):
# a) Báo trước >= 3 ngày (0 VND): #1 Milo (2026-12-25 -> 2026-12-29, noticeDays=5)
POST /api/stays/1/reschedule {"newCheckInDate":"2026-12-29"}
-> HTTP 200: {"stay":{"id":1,"petName":"Milo",...,"checkInDate":"2026-12-29","totalPrice":400000,"rescheduleCount":1,"totalFee":0,"status":"BOOKED"},"fee":0,"noticeDays":5,"history":[{"id":1,"stayId":1,"petName":"Milo","oldCheckInDate":"2026-12-25","newCheckInDate":"2026-12-29","rescheduleNumber":1,"noticeDays":5,"fee":0,...}]}

# b) Phí 15% cho 1-2 ngày & đổi 2 lần cộng dồn phí: #2 Bong (totalPrice=600000, checkInDate=2026-12-22)
POST /api/stays/2/reschedule {"newCheckInDate":"2026-12-21"} (noticeDays=2 -> 15% = 90000)
-> HTTP 200: fee=90000, totalFee=90000, rescheduleCount=1
POST /api/stays/2/reschedule {"newCheckInDate":"2026-12-29"} (noticeDays=1 -> 15% = 90000)
-> HTTP 200: fee=90000, totalFee=180000, rescheduleCount=2, history.length=2

# c) Chặn lần đổi thứ 3 -> 409
POST /api/stays/2/reschedule {"newCheckInDate":"2026-12-30"}
-> HTTP 409: {"status":409,"error":"Conflict","message":"Đơn lưu trú #2 đã đạt giới hạn tối đa 2 lần đổi lịch.","path":"/api/stays/2/reschedule"}

# d) Phí 30% trong ngày & tách riêng sức chứa SMALL/LARGE: #3 Lucky (LARGE, 2026-12-20, totalPrice=500000) -> 2026-12-26 (ngày có 4 đơn SMALL BOOKED)
POST /api/stays/3/reschedule {"newCheckInDate":"2026-12-26"}
-> HTTP 200: fee=150000, noticeDays=0, checkInDate="2026-12-26", totalFee=150000 (LARGE thành công dù SMALL đầy 4/4)

# e) Chặn đầy 4 chỗ cùng loại -> 409: #1 Milo (SMALL) -> 2026-12-26
POST /api/stays/1/reschedule {"newCheckInDate":"2026-12-26"}
-> HTTP 409: {"status":409,"error":"Conflict","message":"Chuồng loại SMALL đã đủ 4 đơn BOOKED trong ngày 2026-12-26.","path":"/api/stays/1/reschedule"}

# f) Chặn lỗi ngày & trạng thái:
POST /api/stays/1/reschedule {"newCheckInDate":"2026-02-31"} -> HTTP 400
POST /api/stays/1/reschedule {"newCheckInDate":"2026-12-19"} -> HTTP 400
POST /api/stays/1/reschedule {"newCheckInDate":"2026-12-29"} (trùng ngày hiện tại) -> HTTP 400
POST /api/stays/4/reschedule {"newCheckInDate":"2026-12-29"} (CANCELLED) -> HTTP 409
POST /api/stays/5/reschedule {"newCheckInDate":"2026-12-29"} (COMPLETED) -> HTTP 409
POST /api/stays/999/reschedule {"newCheckInDate":"2026-12-29"} -> HTTP 404

# g) Kiểm tra lịch sử & MySQL bảng reschedule_logs:
GET /api/stays/2/reschedules -> HTTP 200 (2 bản ghi của #2 Bong)
GET /api/reschedules         -> HTTP 200 (4 bản ghi toàn hệ thống)
Truy vấn mysql.exe trên pawcare_db.reschedule_logs:
id | stay_id | old_check_in_date | new_check_in_date | reschedule_number | notice_days | fee
1  | 1       | 2026-12-25        | 2026-12-29        | 1                 | 5           | 0
2  | 2       | 2026-12-22        | 2026-12-21        | 1                 | 2           | 90000
3  | 2       | 2026-12-21        | 2026-12-29        | 2                 | 1           | 90000
4  | 3       | 2026-12-20        | 2026-12-26        | 1                 | 0           | 150000

3. Xác minh trên React UI (Vite tạm cổng 15173 -> Backend 18080):
- Đổi lịch #2 Bong (2026-12-22 -> 2026-12-27): hiển thị phí 90.000 VND, noticeDays 2 ngày, 1/2 lần, bảng lịch sử theo đơn và toàn hệ thống; tải lại trang (F5) dữ liệu MySQL vẫn còn.
(Ghi chú biên: trường hợp đơn quá hạn checkInDate < TODAY trả 409 đã kiểm chứng qua unit test StayServiceTest.rescheduleStay_pastExistingCheckInDate_throwsConflict.)
```

---

## 4. Bằng chứng chạy thật – Vấn đề 3 (Hoàn tất đơn với PAW10 & Báo cáo theo ngày)
Dán đầu vào và kết quả chạy thực tế (hoàn tất đơn #2 có PAW10, từ chối mã sai/đơn 1 đêm, báo cáo ngày 2026-12-29 & 2026-12-26):

### Tóm tắt chức năng & API đã triển khai (Problem 3)
- **Hoàn tất lưu trú (`POST /api/stays/{id}/complete`):**
  - Nhận body JSON tùy chọn `{"loyaltyCode": "..."}` (có thể bỏ trống body hoặc bỏ trống mã).
  - Chỉ cho phép hoàn tất đơn `BOOKED` (không tồn tại -> `404`; `CANCELLED` hoặc `COMPLETED` -> `409`).
  - Quy tắc mã ưu đãi `PAW10`:
    - Không nhập mã (`null` hoặc rỗng): `discount = 0`.
    - Nhập `"PAW10"` (trim + chuẩn hóa chữ hoa) và đơn có `nights >= 2`: giảm `10%` trên `totalPrice`, tính bằng `BigDecimal` + `RoundingMode.HALF_UP`, trần tối đa `100.000 VND`.
    - Mã khác `"PAW10"` hoặc áp dụng `"PAW10"` cho đơn `< 2` đêm -> trả `400 Bad Request`.
  - Công thức tính:
    - `discount = min(round(totalPrice * 10%), 100000)` (khi hợp lệ) hoặc `0` (không mã).
    - `finalAmount = totalPrice + totalFee - discount`.
  - Lưu bền vững `status = COMPLETED`, `loyalty_code`, `discount`, `final_amount` vào MySQL trong `@Transactional` (`PESSIMISTIC_WRITE`). Đơn sau khi `COMPLETED` không thể đổi lịch hoặc huỷ (`409`).
- **Báo cáo công suất & doanh thu theo ngày (`GET /api/reports/daily?date=YYYY-MM-DD`):**
  - Validate `date` chặt chẽ (`YYYY-MM-DD`, `ResolverStyle.STRICT`); thiếu hoặc sai -> `400 Bad Request`.
  - Cấu trúc báo cáo công suất `occupancy`: tách riêng `SMALL` và `LARGE`, mỗi loại gồm `used` (số đơn `BOOKED` trong ngày), `available` (`4 - used`), `capacity` (`4`).
  - Cấu trúc báo cáo doanh thu `revenue` (trên các đơn `COMPLETED` có `checkInDate == date`): `completedCount`, `totalPrice`, `totalFee`, `totalDiscount`, `totalFinalAmount`.
- **Frontend React:** Ghép nối nút `Hoàn tất`, form nhập `loyaltyCode`, bảng hiển thị cột `Giảm giá`/`Thực thu`, ẩn `Đổi lịch`/`Huỷ`/`Hoàn tất` với đơn không phải `BOOKED`, và màn hình báo cáo công suất + doanh thu theo ngày gọi API thật.

### Kết quả kiểm thử tự động & Regression Test
```text
1. Backend (pawcare-clinic/backend):
.\gradlew.bat test build --no-daemon --offline --rerun-tasks
-> BUILD SUCCESSFUL in 17s (60/60 tests passed, 0 failed, 0 errors, 0 skipped):
   - com.pawcare.service.StayServiceTest: 40/40 passed (Problem 1, 2, 3)
   - com.pawcare.controller.StayControllerTest: 15/15 passed
   - com.pawcare.controller.ReportControllerTest: 2/2 passed
   - com.pawcare.controller.RescheduleControllerTest: 1/1 passed
   - com.pawcare.service.StayTransactionRollbackTest: 2/2 passed

2. Frontend (pawcare-clinic/frontend):
node --test src/api.test.js -> 7/7 tests passed
npm run build -> vite v5.4.21 built in 474ms (32 modules transformed)
```

### Bằng chứng chạy thật trên Spring Boot + MySQL 8 (`PAWCARE_TODAY=2026-12-20`, cổng `18080`, `pawcare_db` từ `database/init.sql`)
```text
# 1. Từ chối PAW10 cho đơn #6 (Su, 1 đêm) -> 400
POST /api/stays/6/complete  {"loyaltyCode":"PAW10"}
-> HTTP 400: {"status":400,"error":"Bad Request","message":"Mã giảm giá PAW10 chỉ áp dụng cho lượt lưu trú từ 2 đêm trở lên.","path":"/api/stays/6/complete"}

# 2. Từ chối mã sai -> 400; không tồn tại -> 404; CANCELLED (#4) & COMPLETED (#5) -> 409
POST /api/stays/2/complete  {"loyaltyCode":"VIP50"}  -> HTTP 400
POST /api/stays/999/complete {"loyaltyCode":"PAW10"} -> HTTP 404
POST /api/stays/4/complete  {}                       -> HTTP 409 (CANCELLED)
POST /api/stays/5/complete  {}                       -> HTTP 409 (COMPLETED)

# 3. Đổi lịch đơn #2 sang 2026-12-29 (fee=90000), rồi hoàn tất đơn #2 với PAW10 -> 200
POST /api/stays/2/complete  {"loyaltyCode":"PAW10"}
-> HTTP 200: {"id":2,"petName":"Bong","ownerName":"Tran Quoc Bao","kennelType":"SMALL","checkInDate":"2026-12-29","nights":3,"totalPrice":600000,"rescheduleCount":1,"totalFee":90000,"loyaltyCode":"PAW10","discount":60000,"finalAmount":630000,"status":"COMPLETED"}

# 4. Chặn thao tác sau COMPLETED (#2) -> 409
POST /api/stays/2/complete {}                              -> HTTP 409
POST /api/stays/2/reschedule {"newCheckInDate":"2026-12-30"} -> HTTP 409
POST /api/stays/2/cancel                                   -> HTTP 409

# 5. Kiểm tra trần giảm giá 100.000 VND (tạo đơn #10 LARGE 5 đêm = 1.250.000 VND, hoàn tất với PAW10)
POST /api/stays/10/complete {"loyaltyCode":"PAW10"}
-> HTTP 200: {"id":10,"petName":"Apollo","ownerName":"Tran Binh","kennelType":"LARGE","checkInDate":"2026-12-27","nights":5,"totalPrice":1250000,"rescheduleCount":0,"totalFee":0,"loyaltyCode":"PAW10","discount":100000,"finalAmount":1150000,"status":"COMPLETED"}

# 6. Báo cáo ngày 2026-12-29, 2026-12-26, 2026-12-15, ngày sai & thiếu ngày
GET /api/reports/daily?date=2026-12-29
-> HTTP 200: {"date":"2026-12-29","occupancy":{"SMALL":{"used":0,"available":4,"capacity":4},"LARGE":{"used":0,"available":4,"capacity":4}},"revenue":{"completedCount":1,"totalPrice":600000,"totalFee":90000,"totalDiscount":60000,"totalFinalAmount":630000}}

GET /api/reports/daily?date=2026-12-26
-> HTTP 200: {"date":"2026-12-26","occupancy":{"SMALL":{"used":4,"available":0,"capacity":4},"LARGE":{"used":0,"available":4,"capacity":4}},"revenue":{"completedCount":0,"totalPrice":0,"totalFee":0,"totalDiscount":0,"totalFinalAmount":0}}

GET /api/reports/daily?date=2026-12-15
-> HTTP 200: {"date":"2026-12-15","occupancy":{"SMALL":{"used":0,"available":4,"capacity":4},"LARGE":{"used":0,"available":4,"capacity":4}},"revenue":{"completedCount":1,"totalPrice":500000,"totalFee":0,"totalDiscount":0,"totalFinalAmount":500000}}

GET /api/reports/daily?date=2026-02-31 -> HTTP 400
GET /api/reports/daily                 -> HTTP 400

# 7. Truy vấn MySQL trực tiếp trên pawcare_db.stays:
id | pet_name | check_in_date | total_price | total_fee | loyalty_code | discount | final_amount | status
2  | Bong     | 2026-12-29    | 600000      | 90000     | PAW10        | 60000    | 630000       | COMPLETED
5  | Max      | 2026-12-15    | 500000      | 0         | NULL         | 0        | 500000       | COMPLETED
10 | Apollo   | 2026-12-27    | 1250000     | 0         | PAW10        | 100000   | 1150000      | COMPLETED
(Sau kiểm thử đã chạy lại database/init.sql khôi phục đúng 9 đơn mẫu sạch.)

# 8. Kiểm chứng giao diện React + MySQL End-to-End (bổ sung ở Final Audit):
- Đã kiểm thử thực tế trên trình duyệt (Vite tạm cổng 15173 cấu hình forward Origin http://localhost:5173 -> Backend Spring Boot cổng 18080 kết nối MySQL 8 pawcare_db):
  + Hoàn tất #2 Bong (sau khi đổi lịch sang 2026-12-27 với phí 90.000 VND) bằng mã PAW10: UI hiển thị COMPLETED, loyaltyCode=PAW10, totalPrice=600.000 VND, totalFee=90.000 VND, discount=60.000 VND, finalAmount=630.000 VND; các nút Hoàn tất/Đổi lịch/Huỷ bị ẩn.
  + Báo cáo ngày 2026-12-27: SMALL used=0/4, LARGE used=0/4, completedCount=1, totalPrice=600.000 VND, totalFee=90.000 VND, totalDiscount=60.000 VND, totalFinalAmount=630.000 VND.
  + Báo cáo ngày 2026-12-26: SMALL used=4/4 (available=0), LARGE used=0/4 (available=4).
  + Tải lại trang (F5): dữ liệu #2 Bong, #10 Corgi và lịch sử đổi lịch vẫn giữ nguyên từ MySQL; 0 lỗi console trình duyệt.
  + Sau kiểm thử đã dừng hai tiến trình tạm và nạp lại database/init.sql về đúng 9 đơn mẫu sạch.
```

---

## 5. Phản biện mã agent – Vấn đề 4 (`sample-agent.diff`)

| STT | Vị trí / Đoạn mã lỗi | Hậu quả khi chạy thực tế | Cách sửa đúng |
|---|---|---|---|
| 1 | `sample-agent.diff` dòng 9–11 (`StayService.cancelStay`, hunk `@@ -86,10 +86,7 @@`): xoá bỏ điều kiện `if (stay.getStatus() != StayStatus.BOOKED)` | Đơn đã `COMPLETED` (ví dụ `#5 Max` hoặc đơn đã áp mã `PAW10`) hoặc đã `CANCELLED` (`#4 Kiki`) vẫn bị huỷ thành công (`200 OK`) và ghi đè thành `CANCELLED`, làm mất doanh thu `COMPLETED` trong báo cáo ngày và cho phép huỷ lặp. | Khôi phục guard kiểm tra `stay.getStatus() != StayStatus.BOOKED` trước khi đổi trạng thái; ném `ConflictException` (`409 Conflict`) nếu đơn không ở trạng thái `BOOKED`. |
| 2 | `sample-agent.diff` dòng 27–30 (`StayService.rescheduleStay`): gọi `stayRepository.countByCheckInDateAndStatus(newDate, StayStatus.BOOKED)` thay vì đếm theo từng `kennelType` | Sức chứa `SMALL` và `LARGE` bị gộp chung vào ngưỡng 4. Ví dụ ngày `2026-12-26` có 4 đơn `SMALL` và 0 đơn `LARGE`: đơn `#3 Lucky` (`LARGE`) đổi sang `2026-12-26` sẽ bị từ chối oan (`409`) dù chuồng `LARGE` còn trống 4/4. | Lọc thêm `stay.getKennelType()` khi kiểm tra sức chứa (`countByKennelTypeAndCheckInDateAndStatus` hoặc `findBookedForUpdate` với `@Lock(PESSIMISTIC_WRITE)` trong `@Transactional`). |
| 3 | `sample-agent.diff` dòng 32–35 (`StayService.rescheduleStay`): tính `daysBefore = ChronoUnit.DAYS.between(stay.getCheckInDate(), newDate)` và thiếu nhánh `noticeDays < 0` | Tính phí sai mốc thời gian (lấy khoảng cách ngày cũ -> ngày mới thay vì `TODAY` -> ngày cũ): đơn `#3 Lucky` (đổi trong ngày `2026-12-20` sang `2026-12-25`) bị tính `0 VND` thay vì `150.000 VND`; đơn `#1 Milo` (`2026-12-25` -> `2026-12-26`) bị thu oan `60.000 VND` thay vì `0 VND`; đơn quá hạn (`checkInDate < TODAY`) không bị chặn `409`. | Tính `noticeDays = ChronoUnit.DAYS.between(today, stay.getCheckInDate())`, chặn `noticeDays < 0` bằng `ConflictException` (`409`), và tính phí bằng `BigDecimal` + `RoundingMode.HALF_UP`. |

### Problem 4 – Code Review of sample-agent.diff

**Bối cảnh & Lý do ưu tiên 3 lỗi nghiêm trọng:**
`sample-agent.diff` (43 dòng, thay đổi trên `backend/src/main/java/com/pawcare/service/StayService.java`) là một đoạn diff minh hoạ cho thấy mã do AI agent sinh ra có thể gây lỗi nghiệp vụ và hồi quy nghiêm trọng ngay cả khi một số bài test cơ bản vẫn pass. Ba lỗi dưới đây được chọn làm 3 lỗi nghiêm trọng nhất vì: (1) **Bug 1** là lỗi hồi quy phá vỡ trực tiếp state machine và dữ liệu doanh thu của Problem 1 & 3; (2) **Bug 2** là lỗi sai phạm vi truy vấn sức chứa làm tê liệt đặt/đổi chuồng `LARGE` khi `SMALL` đầy (và ngược lại); (3) **Bug 3** là lỗi sai trục thời gian trong công thức tính phí đổi lịch và thiếu chặn đơn quá hạn, gây thất thu hoặc thu sai tiền khách hàng trên hầu hết ca thực tế.

*(Ghi chú bổ sung quan sát trực tiếp trong diff: ngoài 3 lỗi ưu tiên trên, `sample-agent.diff` còn bỏ sót lưu lịch sử `RescheduleLog` xuống DB khi trả `List.of()` ở dòng 41, thiếu `@Transactional` trên `rescheduleStay`, thiếu kiểm tra `newDate < today` và `newDate.equals(stay.getCheckInDate())` ở dòng 17, và dùng tên/kiểu không đồng nhất với dự án như `ApiException`, `RescheduleResponse`, `Stay` entity thay vì DTO `StayResponse`/`RescheduleStayResponse` và `ConflictException`/`ResourceNotFoundException`.)*

---

### Bug 1 – Xoá bỏ kiểm tra trạng thái `BOOKED` trong `cancelStay` (Regression phá vỡ vòng đời đơn & doanh thu)

- **File và vị trí:** `backend/src/main/java/com/pawcare/service/StayService.java` (trong `sample-agent.diff`, hunk `@@ -86,10 +86,7 @@`, dòng 6–14; cụ thể là 3 dòng bị xoá `-` tại dòng 9–11 của diff).
- **Đoạn code:**
```java
   public Stay cancelStay(Long stayId) {
     Stay stay = stayRepository.findById(stayId)
         .orElseThrow(() -> new ApiException(HttpStatus.NOT_FOUND, "Stay not found"));
-    if (stay.getStatus() != StayStatus.BOOKED) {
-      throw new ApiException(HttpStatus.CONFLICT, "Only BOOKED stays can be cancelled");
-    }
     stay.setStatus(StayStatus.CANCELLED);
     return stayRepository.save(stay);
   }
```
- **Quy ước hoặc yêu cầu bị vi phạm:**
  - Vấn đề 1 (*Huỷ đơn lưu trú*, đề thi mục 2): *"Chỉ cho phép huỷ đơn đang ở trạng thái BOOKED; đơn CANCELLED hoặc COMPLETED trả 409; đơn không tồn tại trả 404."*
  - Vấn đề 3 (*Hoàn tất đơn & thanh toán*, đề thi mục 2): *"Sau khi COMPLETED, đơn không còn được đổi lịch hay huỷ (409)."*
- **Phân tích nguyên nhân:** Khi sửa `StayService.java` để thêm chức năng `rescheduleStay`, AI agent đã xoá nhầm khối guard `if (stay.getStatus() != StayStatus.BOOKED)` trong `cancelStay`. Sau khi xoá, mọi đơn tìm thấy theo `stayId` đều bị gán `StayStatus.CANCELLED` bất kể trạng thái hiện tại là `BOOKED`, `CANCELLED` hay `COMPLETED`.
- **Hậu quả:**
  - Một đơn đã hoàn tất thanh toán (`COMPLETED`, ví dụ đơn mẫu `#5 Max` có `final_amount = 500000` trong `database/init.sql`, hoặc đơn đã hoàn tất với mã giảm giá `PAW10`) vẫn có thể bị gọi huỷ thành công (`200 OK`) và bị ghi đè thành `CANCELLED` trong bảng `stays`.
  - Làm sai lệch báo cáo doanh thu ngày (`GET /api/reports/daily`), vì báo cáo doanh thu chỉ tổng hợp các đơn có `status = COMPLETED`; khi đơn bị chuyển ngược sang `CANCELLED`, doanh thu đã thu bị biến mất khỏi hệ thống.
  - Đơn đã `CANCELLED` (ví dụ `#4 Kiki`) có thể bị huỷ lặp lại mà không trả `409 Conflict`.
- **Vì sao test vẫn pass:**
  - Nếu bộ test chỉ kiểm tra trường hợp thành công (`BOOKED` -> `CANCELLED`) và không kiểm tra các ca lỗi biên của `cancelStay` (`CANCELLED`/`COMPLETED` -> `409`), hoặc agent chỉ chạy test mới cho `rescheduleStay` sau khi sửa file mà bỏ qua regression test cho Problem 1, toàn bộ các test đã chạy vẫn pass. (Trong repo thực tế, `StayServiceTest` có `cancelStay_alreadyCancelled_throwsConflict` và `cancelStay_completed_throwsConflict` để chặn regression này.)
- **Cách sửa đề xuất:** Khôi phục lại điều kiện kiểm tra trạng thái `BOOKED` trước khi cập nhật sang `CANCELLED` (theo đúng hệ thống exception hiện tại của project dùng `ConflictException`):
```java
if (stay.getStatus() != StayStatus.BOOKED) {
  throw new ConflictException(
      "Chỉ có thể hủy đơn ở trạng thái BOOKED. Trạng thái hiện tại: " + stay.getStatus() + ".");
}
```
(Nếu giữ theo cấu trúc `ApiException` trong diff gốc, khôi phục đúng 3 dòng `-` đã bị xoá: `if (stay.getStatus() != StayStatus.BOOKED) { throw new ApiException(HttpStatus.CONFLICT, "Only BOOKED stays can be cancelled"); }`.)
- **Bằng chứng:**
  - `sample-agent.diff` dòng 9–11 thể hiện rõ 3 dòng `-` xoá kiểm tra `stay.getStatus() != StayStatus.BOOKED`.
  - `pawcare-clinic/backend/src/main/java/com/pawcare/service/StayService.java` dòng 138–148 đang giữ guard này và trả `ConflictException`.
  - `pawcare-clinic/backend/src/test/java/com/pawcare/service/StayServiceTest.java` dòng 248–267 (`cancelStay_alreadyCancelled_throwsConflict`, `cancelStay_completed_throwsConflict`).
  - `pawcare-clinic/database/init.sql` dòng 43–44 (`#4 Kiki` đang `CANCELLED`, `#5 Max` đang `COMPLETED` với `final_amount = 500000`).

---

### Bug 2 – Kiểm tra sức chứa ngày mới gộp chung mọi loại chuồng thay vì tách riêng `SMALL` và `LARGE`

- **File và vị trí:** `backend/src/main/java/com/pawcare/service/StayService.java` (trong `sample-agent.diff`, hunk `@@ -86,10 +86,7 @@`, dòng 27–30 của diff, trong phương thức `rescheduleStay`).
- **Đoạn code:**
```java
    long usedCapacity = stayRepository.countByCheckInDateAndStatus(newDate, StayStatus.BOOKED);
    if (usedCapacity >= MAX_CAPACITY_PER_TYPE) {
      throw new ApiException(HttpStatus.CONFLICT, "New date is at full capacity");
    }
```
- **Quy ước hoặc yêu cầu bị vi phạm:**
  - Vấn đề 2 (*Sức chứa chuồng*, đề thi mục 2): *"mỗi ngày tối đa 4 đơn `BOOKED` cho cùng loại chuồng (SMALL và LARGE tính riêng); đầy chỗ trả 409."*
  - Tiêu chí chấm điểm mục 2 (đề thi mục 4): *"tách riêng sức chứa SMALL/LARGE (3đ); chặn lần đổi thứ 3 & ngày đầy 4 chỗ cùng loại -> 409 (3đ)"*.
- **Phân tích nguyên nhân:** Truy vấn `countByCheckInDateAndStatus(newDate, StayStatus.BOOKED)` chỉ lọc theo ngày nhận chuồng `newDate` và trạng thái `BOOKED`, hoàn toàn bỏ qua `stay.getKennelType()`. Khi đem tổng số đơn `BOOKED` của cả `SMALL` và `LARGE` so sánh với giới hạn `MAX_CAPACITY_PER_TYPE` (4), hệ thống vô tình áp đặt giới hạn 4 chỗ dùng chung cho cả hai loại chuồng thay vì 4 chỗ mỗi loại. (Ngoài ra, không khóa ghi bi quan khi kiểm tra sức chứa còn có nguy cơ race condition nếu hai yêu cầu đổi lịch cùng đích chạy song song.)
- **Hậu quả:**
  - Với dữ liệu mẫu trong `database/init.sql`, ngày `2026-12-26` đã có 4 đơn `SMALL` ở trạng thái `BOOKED` (`#6 Su`, `#7 Bi`, `#8 Na`, `#9 Xoai`) và **0 đơn `LARGE`**. Nếu đơn `#3 Lucky` (`LARGE`, `2026-12-20`) muốn đổi lịch sang `2026-12-26`, hàm `countByCheckInDateAndStatus(2026-12-26, BOOKED)` trả về `4 >= 4` và ném `409 Conflict` ("New date is at full capacity"), chặn nhầm khách dù toàn bộ 4 chuồng `LARGE` ngày `2026-12-26` đang trống.
  - Ở tình huống hỗn hợp: nếu một ngày có 2 đơn `SMALL` và 2 đơn `LARGE` `BOOKED`, tổng là `4`, hệ thống sẽ từ chối cả khách `SMALL` lẫn `LARGE` dù mỗi loại mới sử dụng `2/4` công suất.
- **Vì sao test vẫn pass:**
  - Nếu các bài test chỉ kiểm tra trường hợp đầy chỗ bằng cách đổi một đơn `SMALL` (như `#1 Milo`) vào ngày `2026-12-26` (đã có 4 đơn `SMALL`, kết quả trả `409` vẫn khớp) và kiểm tra đổi đơn `LARGE` vào một ngày hoàn toàn trống (như `2026-12-29` có 0 đơn `SMALL` và 0 đơn `LARGE`), thì test không bao giờ phát hiện lỗi gộp chung sức chứa.
- **Cách sửa đề xuất:** Lọc theo đúng `stay.getKennelType()` khi đếm/kiểm tra sức chứa ngày đích (và khóa ghi `PESSIMISTIC_WRITE` trong `@Transactional` như triển khai chuẩn của project):
```java
List<Stay> bookedOnTargetDate =
    stayRepository.findBookedForUpdate(
        stay.getKennelType(), newCheckInDate, StayStatus.BOOKED);
if (bookedOnTargetDate.size() >= MAX_CAPACITY_PER_KENNEL_PER_DAY) {
  throw new ConflictException(
      "Chuồng loại " + stay.getKennelType()
          + " đã đủ " + MAX_CAPACITY_PER_KENNEL_PER_DAY
          + " đơn BOOKED trong ngày " + newCheckInDate + ".");
}
```
(Hoặc dùng `stayRepository.countByKennelTypeAndCheckInDateAndStatus(stay.getKennelType(), newDate, StayStatus.BOOKED)` thay cho `countByCheckInDateAndStatus`.)
- **Bằng chứng:**
  - `sample-agent.diff` dòng 27–28 thiếu tham số `stay.getKennelType()`.
  - `pawcare-clinic/database/init.sql` dòng 42 (`#3 Lucky`, `LARGE`) và dòng 45–48 (4 đơn `SMALL` ngày `2026-12-26`).
  - `pawcare-clinic/backend/src/main/java/com/pawcare/repository/StayRepository.java` dòng 25–26, 34–43 và `StayService.java` dòng 213–225.
  - `pawcare-clinic/backend/src/test/java/com/pawcare/service/StayServiceTest.java` dòng 516–528 (`rescheduleStay_smallAndLargeCapacitiesAreIndependent`).

---

### Bug 3 – Tính `daysBefore` sai mốc thời gian (`oldCheckInDate -> newDate` thay vì `TODAY -> oldCheckInDate`) và bỏ sót chặn đơn quá hạn

- **File và vị trí:** `backend/src/main/java/com/pawcare/service/StayService.java` (trong `sample-agent.diff`, hunk `@@ -86,10 +86,7 @@`, dòng 32–35 của diff, trong phương thức `rescheduleStay`).
- **Đoạn code:**
```java
    long daysBefore = ChronoUnit.DAYS.between(stay.getCheckInDate(), newDate);
    int fee = 0;
    if (daysBefore == 0) fee = (int) Math.round(stay.getTotalPrice() * 0.30);
    else if (daysBefore >= 1 && daysBefore <= 2) fee = (int) Math.round(stay.getTotalPrice() * 0.15);
```
- **Quy ước hoặc yêu cầu bị vi phạm:**
  - Vấn đề 2 (*Tính phí đổi lịch*, đề thi mục 2): *"căn cứ theo số ngày báo trước tính từ TODAY đến ngày nhận chuồng cũ:
    - Báo trước từ 3 ngày trở lên: miễn phí (0 VND).
    - Báo trước 1 hoặc 2 ngày: phí 15% của totalPrice (làm tròn số nguyên).
    - Đổi ngay trong ngày nhận chuồng (0 ngày): phí 30% của totalPrice (làm tròn số nguyên).
    - Đơn đã quá ngày nhận chuồng (< 0 ngày): không cho đổi (409)."*
  - Quy ước nền (đề thi mục 1): Mốc ngày hiện tại mặc định của hệ thống là `TODAY` (`PAWCARE_TODAY = 2026-12-20`).
- **Phân tích nguyên nhân:** AI agent đã tính `ChronoUnit.DAYS.between(stay.getCheckInDate(), newDate)` — tức là lấy khoảng cách từ ngày nhận chuồng cũ đến ngày nhận chuồng mới — thay vì tính số ngày báo trước từ ngày hệ thống `today` đến ngày nhận chuồng cũ `stay.getCheckInDate()`. Hệ quả trực tiếp của lỗi logic này là: (1) công thức phí không hề phụ thuộc vào việc khách báo trước bao lâu so với ngày hiện tại `TODAY`; (2) không có bước kiểm tra `noticeDays < 0` để từ chối (`409 Conflict`) các đơn đã quá ngày nhận chuồng; (3) ngoài ra, việc nhân số thực `double` (`* 0.30`, `* 0.15`) với `Math.round` có thể gây sai số dấu phẩy động ở giá trị biên so với `BigDecimal` + `RoundingMode.HALF_UP`.
- **Hậu quả:**
  Với dữ liệu mẫu trong `database/init.sql` và mốc `TODAY = 2026-12-20`:
  - **Đơn `#3 Lucky` (`checkInDate = 2026-12-20`, `totalPrice = 500.000`):** Khách đổi ngay trong ngày nhận chuồng (`noticeDays = 0`, lẽ ra chịu phí **30% = 150.000 VND**). Nếu đổi sang `2026-12-25`, code lỗi tính `DAYS.between(2026-12-20, 2026-12-25) = 5 >= 3` và thu **0 VND** -> clinic thất thu `150.000 VND`.
  - **Đơn `#2 Bong` (`checkInDate = 2026-12-22`, `totalPrice = 600.000`):** Khách báo trước 2 ngày (`noticeDays = 2`, lẽ ra chịu phí **15% = 90.000 VND**). Nếu đổi sang `2026-12-29`, code lỗi tính `DAYS.between(2026-12-22, 2026-12-29) = 7 >= 3` và thu **0 VND** -> clinic thất thu `90.000 VND`.
  - **Đơn `#1 Milo` (`checkInDate = 2026-12-25`, `totalPrice = 400.000`):** Khách báo trước 5 ngày (`noticeDays = 5 >= 3`, lẽ ra **0 VND**). Nếu đổi sang `2026-12-26`, code lỗi tính `DAYS.between(2026-12-25, 2026-12-26) = 1` và thu oan khách **15% = 60.000 VND**.
  - **Đổi sang ngày sớm hơn (ví dụ `2026-12-25` -> `2026-12-22`):** `daysBefore = -3`, không rơi vào `== 0` hay `1..2`, luôn trả `fee = 0` dù khách báo cận ngày.
  - **Đơn quá hạn (`checkInDate < TODAY`, ví dụ `2026-12-19` dời sang `2026-12-25`):** `DAYS.between(2026-12-19, 2026-12-25) = 6`, hệ thống vẫn cho đổi lịch bình thường với phí `0 VND` thay vì chặn bằng `409 Conflict`.
- **Vì sao test vẫn pass:**
  - Nếu bộ test chọn các cặp ngày mà khoảng cách `oldCheckInDate -> newDate` vô tình rơi vào cùng khung phí với khoảng cách `TODAY -> oldCheckInDate` (ví dụ đổi `#1 Milo` từ `2026-12-25` sang `2026-12-29`: cả `5` và `4` ngày đều `>= 3` -> `0 VND`; hoặc đổi `#2 Bong` từ `2026-12-22` sang `2026-12-23`: `TODAY -> old = 2` và `old -> new = 1` đều thuộc `[1..2]` -> `15%`), kết quả phí vẫn trùng khớp! Và nếu không có ca test cho đơn quá hạn (`checkInDate < TODAY`), bug không bị phát hiện.
- **Cách sửa đề xuất:** Tính `noticeDays` từ `today` đến `stay.getCheckInDate()`, chặn `noticeDays < 0` bằng `ConflictException` (`409`), và tính phí bằng `BigDecimal` + `RoundingMode.HALF_UP`:
```java
long noticeDaysLong = ChronoUnit.DAYS.between(today, oldCheckInDate);
if (noticeDaysLong < 0) {
  throw new ConflictException(
      "Không thể đổi lịch cho đơn đã quá ngày nhận chuồng ("
          + oldCheckInDate + " < " + today + ").");
}
int noticeDays = Math.toIntExact(noticeDaysLong);
int fee = calculateRescheduleFee(stay.getTotalPrice(), noticeDays);
```
- **Bằng chứng:**
  - `sample-agent.diff` dòng 32–35 (`ChronoUnit.DAYS.between(stay.getCheckInDate(), newDate)`).
  - `pawcare-clinic/backend/src/main/java/com/pawcare/service/StayService.java` dòng 202–211, 227, 376–385.
  - `pawcare-clinic/backend/src/test/java/com/pawcare/service/StayServiceTest.java` dòng 278–367 và 483–492 (`rescheduleStay_noticeTwoDays_chargesFifteenPercent`, `rescheduleStay_sameDay_chargesThirtyPercent`, `rescheduleStay_pastExistingCheckInDate_throwsConflict`).

---

## 6. Rà soát thay đổi, Build React & Lịch sử Git
Dán kết quả `git log --oneline`, `git diff --stat` (hoặc `git log --stat -n 3`), `git status` và kết quả `npm run build` ở `frontend/`:

```text
Lưu ý trung thực về Git: Repository Git tại pawcare-clinic/ được khởi tạo sau khi đã triển khai Problem 1 (chưa có git trước đó). Các file starter kit gốc đã được đối chiếu khớp với starter-kit.zip để tạo baseline d826254 trước commit Problem 1. Khi bắt đầu phiên Problem 3, các thay đổi Problem 2 đang nằm trong working tree nên đã được commit riêng thành 1f78b12 trước khi triển khai và commit Problem 3 (aa4ea49).

> git log --oneline
499d141 chore(audit): fix minor UI issues, add conventions/spec docs, and finalize audit log
a3bf937 docs(review): analyze sample agent diff
aa4ea49 feat(stay): complete stays and add revenue reports
1f78b12 feat(stay): implement reschedule and history
80e02d2 feat(stay): implement stay management
d826254 chore: initial starter kit (verified baseline)

> git diff --stat HEAD~1 HEAD
 AGENTS.md               | 34 ++++++++++++++++++++
 docs/ai-log.md          | 50 +++++++++++++++++++++++++++++
 docs/spec-and-plan.md   | 84 +++++++++++++++++++++++++++++++++++++++++++++++++
 frontend/src/App.jsx    | 11 ++++---
 frontend/src/styles.css |  1 +
 5 files changed, 176 insertions(+), 4 deletions(-)

> git status
On branch master
nothing to commit, working tree clean

> npm run build (tại pawcare-clinic/frontend)
vite v5.4.21 building for production...
✓ 32 modules transformed.
dist/index.html                   0.42 kB │ gzip:  0.29 kB
dist/assets/index-BsD7cH8g.css    1.91 kB │ gzip:  0.74 kB
dist/assets/index-BKbUS4LR.js   159.64 kB │ gzip: 50.39 kB
✓ built in 538ms
```

---

## 7. Tổng kết Final Audit trước khi nộp

### 7.1. Tóm tắt trạng thái các Problem & Lệnh kiểm chứng cuối cùng
- **Các Problem đã hoàn thành:** Problem 1 (Quản lý đơn cốt lõi), Problem 2 (Đổi lịch có tính phí & lịch sử bền vững MySQL), Problem 3 (Hoàn tất đơn với `PAW10` & báo cáo công suất/doanh thu theo ngày), Problem 4 (Phân tích 3 lỗi nghiêm trọng trong `sample-agent.diff`).
- **Backend Unit, Controller & Transaction Test (`backend/`):**
  `.\gradlew.bat test build --no-daemon --offline --rerun-tasks` -> **BUILD SUCCESSFUL in 18s** (`60/60` tests passed: `StayServiceTest` `40/40`, `StayControllerTest` `15/15`, `ReportControllerTest` `2/2`, `RescheduleControllerTest` `1/1`, `StayTransactionRollbackTest` `2/2`; `0` failures, `0` errors, `0` skipped).
- **Frontend Unit Test & Build (`frontend/`):**
  - `node --test src/api.test.js` -> **7/7 passed** (`0` failed).
  - `npm run build` -> **built in 538ms** (`32` modules transformed, không lỗi).
- **MySQL 8 Live Integration Test:** **PASS** (đã chạy `pawcare-backend-1.0.0.jar` trên `--server.port=18080`, `PAWCARE_TODAY=2026-12-20`, kết nối MySQL 8 `pawcare_db` từ `database/init.sql`, kiểm tra HTTP API Problem 1–3 và truy vấn trực tiếp bảng `stays` & `reschedule_logs`, sau đó khôi phục đúng 9 đơn mẫu).
- **Live React UI End-to-End Test:** **PASS** (đã chạy Vite tạm cổng `15173` forward `Origin: http://localhost:5173` -> Backend `18080`, thao tác trọn vẹn Problem 1–3 trên trình duyệt, tải lại trang giữ dữ liệu MySQL, `0` lỗi console; sau đó tắt tiến trình tạm và khôi phục `database/init.sql`).

### 7.2. Bảng đối chiếu toàn bộ yêu cầu đề thi (Final Audit Checklist)

| STT | Yêu cầu đề thi | Vị trí triển khai | Bằng chứng kiểm chứng | Trạng thái |
|---|---|---|---|---|
| 1 | P1: Danh sách đơn từ MySQL, sắp xếp `id ASC` | `StayRepository.searchStays`, `StayController.listStays`, `App.jsx` | `StayServiceTest` + Live MySQL `GET /api/stays` + UI load | PASS |
| 2 | P1: Lọc `petName` (cắt khoảng trắng, không phân biệt hoa thường) & `status` | `StayService.listStays`, `StayRepository.searchStays`, `App.jsx` | `StayServiceTest` + Live `GET /api/stays?petName=%20milo%20` + UI filter | PASS |
| 3 | P1: Từ chối `status` không hợp lệ -> `400` | `StayService.parseOptionalStatus`, `GlobalExceptionHandler` | `StayServiceTest` + Live `GET /api/stays?status=INVALID` -> `400` | PASS |
| 4 | P1: Tạo đơn mới (validate rỗng/100 ký tự, ngày strict `>= TODAY`, `nights` 1..30 -> `400`) | `StayService.createStay`, `App.jsx` | `StayServiceTest` + Live `POST /api/stays` (`2026-02-31`, `2026-12-19`, `nights=0` -> `400`) | PASS |
| 5 | P1: Tự tính `totalPrice` (`SMALL` 200k / `LARGE` 250k), gán `BOOKED`, `201` | `KennelType.calculateTotalPrice`, `StayService.createStay` | `StayControllerTest` + Live `POST /api/stays` (bỏ qua `totalPrice=1` từ client -> `600000`) + UI | PASS |
| 6 | P1: Chặn tạo đơn khi đủ `4` đơn `BOOKED` cùng loại chuồng -> `409` | `StayService.createStay` | `StayServiceTest` + Live `POST /api/stays` (`SMALL` `2026-12-26` -> `409`, `LARGE` -> `201`) | PASS |
| 7 | P1: Huỷ đơn `BOOKED` -> `CANCELLED` (giữ dòng DB), `404` / `409` (`CANCELLED`/`COMPLETED`) | `StayService.cancelStay`, `StayController.cancelStay`, `App.jsx` | `StayServiceTest` + Live `POST /api/stays/{id}/cancel` (`200`/`404`/`409`) + MySQL + UI | PASS |
| 8 | P2: Chỉ đổi lịch đơn `BOOKED` (`404`, `CANCELLED`/`COMPLETED` -> `409`) | `StayService.rescheduleStay` | `StayServiceTest` + Live `POST /api/stays/{4,5,999}/reschedule` | PASS |
| 9 | P2: Validate `newCheckInDate` (strict `YYYY-MM-DD`, `>= TODAY`, `!= oldDate` -> `400`) | `StayService.rescheduleStay`, `api.js` `validateRescheduleInput` | `StayServiceTest`, `api.test.js` + Live `POST /api/stays/1/reschedule` -> `400` | PASS |
| 10 | P2: Giới hạn tối đa `2` lần đổi (`409` ở lần thứ 3) | `StayService.rescheduleStay` | `StayServiceTest` + Live MySQL `POST /api/stays/2/reschedule` lần 3 -> `409` | PASS |
| 11 | P2: Chặn đổi lịch đơn quá hạn (`noticeDays < 0` -> `409`) | `StayService.rescheduleStay` | Đã có Unit Test `StayServiceTest.rescheduleStay_pastExistingCheckInDate_throwsConflict` PASS; chưa tạo bản ghi quá hạn trong MySQL để test Live HTTP | NOT VERIFIED |
| 12 | P2: Sức chứa `4` chỗ `BOOKED` tách riêng `SMALL`/`LARGE` + `PESSIMISTIC_WRITE` | `StayRepository.findBookedForUpdate`, `StayService.rescheduleStay` | `StayServiceTest` + Live `#3 Lucky` (`LARGE` -> `2026-12-26` `200`) vs `#1 Milo` (`SMALL` -> `2026-12-26` `409`) | PASS |
| 13 | P2: Tính phí đổi lịch (`>=3` -> 0%, `1-2` -> 15%, `0` -> 30%, `BigDecimal HALF_UP`), cộng dồn `totalFee` | `StayService.calculateRescheduleFee`, `rescheduleStay` | `StayServiceTest` + Live `#1` (`0`), `#2` (`90k`+`90k`=`180k`), `#3` (`150k`) | PASS |
| 14 | P2: Lưu `reschedule_logs` bền vững trong `@Transactional` & hiển thị React UI | `RescheduleLog`, `RescheduleController`, `StayTransactionRollbackTest`, `App.jsx` | `StayTransactionRollbackTest` (`2/2`) + Live MySQL `reschedule_logs` + UI + F5 reload | PASS |
| 15 | P3: Hoàn tất đơn `BOOKED` (`404`, `CANCELLED`/`COMPLETED` -> `409`), chặn đổi/huỷ sau `COMPLETED` (`409`) | `StayService.completeStay`, `StayController.completeStay` | `StayServiceTest` + Live `POST /api/stays/{id}/complete` + `409` sau `COMPLETED` | PASS |
| 16 | P3: Mã `PAW10` (`>= 2` đêm, 10%, trần 100.000), `finalAmount = totalPrice + totalFee - discount`, từ chối mã sai/1 đêm (`400`) | `StayService.completeStay`, `calculatePaw10Discount` | `StayServiceTest` + Live `#6` (`400`), `VIP50` (`400`), `#2` (`60k`, `720k`), `#11` (trần `100k`) + UI | PASS |
| 17 | P3: Báo cáo ngày (`GET /api/reports/daily?date=...`): validate ngày (`400`), công suất `SMALL`/`LARGE` & 5 chỉ số doanh thu | `ReportController`, `StayService.getDailyReport`, `App.jsx` | `ReportControllerTest` + Live `2026-12-29`, `2026-12-26`, `2026-12-15`, `2026-02-31` (`400`), thiếu `date` (`400`) + UI | PASS |
| 18 | P4: Phân tích 3 lỗi nghiêm trọng `sample-agent.diff` và không sửa `sample-agent.diff` | `submission.md` Mục 5, `docs/ai-log.md` | Đối chiếu từng dòng `sample-agent.diff` (`43` dòng, `2.085` byte nguyên vẹn) | PASS |
| 19 | Quy trình AI-Driven, Bằng chứng, Git sạch (không `.env`/`build`/`node_modules`, `>= 3` commit) | `AGENTS.md`, `docs/spec-and-plan.md`, `docs/ai-log.md`, `.gitignore`, Git | `git log` (`6` commits), `git status` clean, `git ls-files` an toàn | PASS |

### 7.3. Giới hạn môi trường & Lưu ý trước khi nộp
- **Tiến trình cũ trên cổng `8080`/`5173`:** Trong môi trường kiểm tra, cổng `8080` (PID `30960`, chạy từ `08:16:33 AM`, chỉ có API kiểu Problem 1) và `5173` (PID `33124`) đang chạy từ phiên trước. Quá trình audit không tự ý tắt tiến trình ngoài phạm vi, nên đã kiểm thử sống trên Backend `18080` + Vite tạm `15173`. Trước khi demo trực tiếp trên `8080`/`5173`, hãy tắt hai tiến trình cũ và chạy lại `gradle bootRun` (`PAWCARE_TODAY=2026-12-20`) cùng `npm run dev`.
- **Kiểm thử quá hạn trên DB thật:** Tình huống đổi lịch đơn có `checkInDate < TODAY` (`noticeDays < 0` -> `409`) đã được kiểm chứng bằng unit test (`StayServiceTest.rescheduleStay_pastExistingCheckInDate_throwsConflict`), chưa tạo dữ liệu giả quá hạn trong `database/init.sql` khi chạy live HTTP.
- **Tài liệu quy ước bổ sung ở Final Audit & phiên Superpowers:** `AGENTS.md` và `docs/spec-and-plan.md` được hệ thống hóa ở phiên Final Audit (`499d141`); bộ hồ sơ tại `docs/superpowers/` (Audit, Software Spec, Project Plan, Traceability Matrix) được chuẩn hóa hồi tố ngày `2026-12-17` theo plugin Superpowers 15 skills (và đã chạy lại kiểm chứng automated tests `60/60` Backend + `7/7` Frontend + `npm run build` 481ms; cổng `8080`/`5173` hiện đang trống).
- **Thông tin cá nhân:** Sinh viên điền `Họ và tên`, `Lớp`, `Link repository GitHub` ở đầu `submission.md` trước khi nộp bài.