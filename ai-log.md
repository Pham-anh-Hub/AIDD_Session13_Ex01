# Nhật ký làm việc với AI (`ai-log.md`)

- **Bài tập:** Rà soát và xử lý lỗi sau thay đổi (`ex03`)
- **Phạm vi mã nguồn:** `app/` (Ứng dụng Đặt phòng họp)
- **Thời gian thực hiện:** 30/12/2026 – 31/12/2026

---

## Phiên 1: Giao việc review theo 4 điều & khoanh vùng lỗi (không sửa code ngay)

- **Prompt gửi AI:**
  ```text
  Đọc: lịch sử thay đổi, @[d:\RE-Learning\AIDD\homework-session-13-bank\ex03\app\docs\change-note.md] , vấn đề được báo lại từ người dùng
  Tìm: Logic của chức năng đang gặp vấn đề đó,
  Báo: Vấn đề/Lỗi logic đang gặp vấn đề, 
  Không làm gì: Không sửa code ngay
  ```
- **Kết quả AI trả về:**
  - Chỉ ra đúng nguyên nhân tại nhánh `GET /api/rooms` trong `app/server/index.js` (dòng 81–91): câu truy vấn `slotStmt` lấy `bookedSlots` từ bảng `bookings` chỉ lọc `room_id = ? AND date = ?` mà **thiếu điều kiện `AND status = 'booked'`**.
  - Đối chiếu với luồng hủy lịch (`PATCH/POST /api/bookings/:id/cancel`) chỉ đổi `status` sang `'cancelled'` chứ không xóa dòng, dẫn đến màn **Phòng họp** (`app/src/RoomsView.jsx`) vẫn hiển thị khung giờ đã hủy là `"đã đặt"`.
  - Tuân thủ yêu cầu: chưa chỉnh sửa mã nguồn.

---

## Phiên 2: Lập biên bản review chuẩn

- **Prompt gửi AI:**
  ```text
  Lập docs/reviews/review-report.md theo mẫu với ít nhất ba phát hiện
  ```
- **Kết quả AI trả về:**
  - Tạo [review-report.md](file:///d:/RE-Learning/AIDD/homework-session-13-bank/ex03/app/docs/reviews/review-report.md) với **4 phát hiện** (1 High, 2 Medium, 1 Low) kèm vị trí file/dòng, hiện trạng, tác động và đề xuất khắc phục.
  - Bổ sung câu lệnh review gốc lên đầu báo cáo theo yêu cầu bổ sung của người dùng.

---

## Phiên 3: Tự tái hiện Phát hiện 1 & phản biện hiện tượng trên UI

- **Prompt gửi AI:**
  - `tái hiện lại 1 trong 3 phát hiện (chon ph 1)`
  - `sao hiện tại tôi test vẫn hủy thành công nhỉ, load lại vẫn là đã hủy`
- **Kết quả AI trả về:**
  - Chạy tái hiện trực tiếp trên server với CSDL tạm (`DB_PATH` riêng): tạo lịch `09:00–10:00` ngày `2031-03-20` -> hủy lịch (`status: 'cancelled'`) -> gọi `GET /api/rooms?date=2031-03-20` vẫn nhận về `[{"startTime":"09:00","endTime":"10:00"}]`.
  - Giải thích rõ sự khác biệt giữa 2 màn hình:
    - Màn **Lịch của tôi** (`MyBookingsView.jsx`) gọi `GET /api/bookings?owner=Nam` có đọc cột `status`, nên sau khi hủy và tải lại trang vẫn hiển thị đúng nhãn `Đã hủy`.
    - Màn **Phòng họp** (`RoomsView.jsx`) gọi `GET /api/rooms?date=...` bị thiếu lọc `status = 'booked'`, nên mới hiển thị sai khung giờ đã hủy là `đã đặt`.

---

## Phiên 4: Sửa riêng lỗi lịch đã hủy theo quy trình test trượt trước (TDD)

- **Prompt gửi AI:**
  ```text
  sửa lại sửa riêng lỗi lịch đã hủy đó, có test trượt trước
  ```
- **Kết quả AI trả về:**
  1. Thêm test mới `excludes cancelled bookings from room bookedSlots in GET /api/rooms` vào `app/tests/booking.api.test.js` (dòng 304–336).
  2. Chạy `npm test` trước khi sửa code -> xác nhận test mới **trượt** (`27 pass, 1 fail`, thực tế nhận `[{"startTime":"10:00","endTime":"11:00"}]` thay vì `[]`).
  3. Sửa duy nhất câu SQL trong `GET /api/rooms` tại `app/server/index.js` (bổ sung `AND status = 'booked'`).
  4. Chạy lại `npm test` -> toàn bộ **`28/28` test qua** (`0 fail`).

---

## Phiên 5: Hoàn thiện bộ sản phẩm bàn giao

- Bổ sung đầy đủ các sản phẩm còn thiếu theo phản hồi đánh giá tại thư mục `ex03/`:
  - `ai-log.md`
  - `answers.md`
  - `evidence/` (`reproduce-finding-1.md`, `test-before-fix.md`, `test-after-fix.txt`)
  - Cập nhật mục tự tái hiện Phát hiện 1 vào `app/docs/reviews/review-report.md`.
