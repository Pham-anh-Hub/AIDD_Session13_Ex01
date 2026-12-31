# Báo cáo rà soát mã nguồn (Code Review Report)

> **Yêu cầu / Câu lệnh review:**
> ```text
> Đọc: lịch sử thay đổi, @[d:\RE-Learning\AIDD\homework-session-13-bank\ex03\app\docs\change-note.md] , vấn đề được báo lại từ người dùng
> Tìm: Logic của chức năng đang gặp vấn đề đó,
> Báo: Vấn đề/Lỗi logic đang gặp vấn đề, 
> Không làm gì: Không sửa code ngay
>
> Lập docs/reviews/review-report.md theo mẫu với ít nhất ba phát hiện
> ```

- **Ngày rà soát:** 30/12/2026
- **Phạm vi:** Ứng dụng Đặt phòng họp (`app/server/index.js`, `app/src/`, `app/tests/`)
- **Bối cảnh:** Rà soát theo phản hồi từ lễ tân trong [change-note.md](../change-note.md) về việc lịch đã hủy nhưng màn hình **Phòng họp** vẫn hiển thị khung giờ đó là "đã đặt", dù toàn bộ test hiện tại vẫn báo qua (`27/27` pass khi chạy `npm test`).

---

## Tóm tắt kết quả

| Mức độ | Số lượng | Ghi chú |
| --- | :---: | --- |
| Nghiêm trọng (High) | 1 | Lỗi logic trực tiếp gây sai lệch dữ liệu hiển thị ở màn Phòng họp |
| Trung bình (Medium) | 2 | Lỗ hổng kiểm thử tự động (false positive) và thiếu kiểm tra nghiệp vụ thời gian khi tạo lịch |
| Thấp (Low) | 1 | Thiếu xử lý lỗi mạng/HTTP khi tải danh sách phòng ở biểu mẫu đặt phòng |

---

## Chi tiết các phát hiện

### Phát hiện 1 [High]: `GET /api/rooms` không lọc `status = 'booked'` khiến lịch đã hủy vẫn hiển thị "đã đặt"

- **Vị trí:**
  - `server/index.js` (dòng 81–91, nhánh `GET /api/rooms`)
  - `src/RoomsView.jsx` (dòng 65–71)
- **Hiện trạng:**
  Khi người dùng hủy lịch qua `PATCH/POST /api/bookings/:id/cancel` (`server/index.js`, dòng 221–235), hệ thống không xóa bản ghi khỏi bảng `bookings` mà cập nhật `status = 'cancelled'`.
  Tuy nhiên, câu truy vấn lấy khung giờ đã đặt trong `GET /api/rooms` lại viết:
  ```sql
  SELECT start_time AS startTime, end_time AS endTime
  FROM bookings
  WHERE room_id = ? AND date = ?
  ORDER BY start_time ASC
  ```
  Truy vấn này thiếu điều kiện `AND status = 'booked'`.
- **Tác động:**
  Mọi lịch đã hủy (`status = 'cancelled'`) vẫn được trả về trong mảng `bookedSlots`, làm `RoomsView.jsx` tiếp tục hiển thị `HH:MM–HH:MM đã đặt` cho khung giờ đã trống.
- **Đề xuất khắc phục:**
  Bổ sung điều kiện `AND status = 'booked'` vào `slotStmt` trong `GET /api/rooms` (đồng bộ với `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`).

---

### Phát hiện 2 [Medium]: Bộ test tự động không kiểm tra `GET /api/rooms` sau khi hủy lịch (False Positive)

- **Vị trí:**
  - `tests/booking.api.test.js` (dòng 255–298, test `'cancels a booking by status and frees the slot for re-booking'`)
- **Hiện trạng:**
  Test hủy lịch chỉ kiểm tra:
  1. `GET /api/bookings?owner=Nam` trả về bản ghi có `status === 'cancelled'`.
  2. `POST /api/bookings` cho phép đặt lại khung giờ vừa hủy.
  Test **không gọi `GET /api/rooms?date=2030-12-28`** để xác nhận `bookedSlots` của phòng tương ứng đã loại bỏ khung giờ vừa hủy. Các test hủy chuỗi lặp hằng tuần ngay sau đó cũng thiếu bước kiểm tra này.
- **Tác động:**
  Toàn bộ `27/27` test trong `npm test` vẫn pass dù API `GET /api/rooms` trả về dữ liệu sai, khiến lỗi lọt qua bước kiểm thử tự động trước khi giao cho người dùng.
- **Đề xuất khắc phục:**
  Bổ sung assertion gọi `GET /api/rooms?date=...` sau bước hủy lịch trong `tests/booking.api.test.js` để xác minh `bookedSlots` không còn chứa khung giờ đã hủy.

---

### Phát hiện 3 [Medium]: `POST /api/bookings` chưa chặn đặt lịch trong quá khứ

- **Vị trí:**
  - `server/index.js` (dòng 127–145, nhánh `POST /api/bookings`)
- **Hiện trạng:**
  Các nhánh `PATCH/POST /api/bookings/:id/cancel` (dòng 215, 228) và `PATCH /api/bookings/:id/reschedule` (dòng 270) đều sử dụng `isBookingNotStarted(...)` để chặn thao tác trên lịch đã bắt đầu hoặc đã qua. Tuy nhiên, `POST /api/bookings` chỉ kiểm tra định dạng ngày (`isValidDate`) và khoảng giờ (`isValidTimeRange`), không kiểm tra thời điểm đặt có nằm ở quá khứ hay không.
- **Tác động:**
  Người dùng hoặc client vẫn có thể tạo mới lịch họp cho ngày/giờ đã qua trong quá khứ, dẫn đến dữ liệu lịch không nhất quán với quy tắc thời gian của các API còn lại (tạo xong thậm chí không thể hủy hay đổi giờ vì bị `isBookingNotStarted` chặn).
- **Đề xuất khắc phục:**
  Xác nhận lại yêu cầu nghiệp vụ; nếu không cho phép đặt lịch quá khứ, bổ sung kiểm tra `isBookingNotStarted` (hoặc điều kiện tương ứng cho từng ngày trong chuỗi lặp) tại `POST /api/bookings`.

---

### Phát hiện 4 [Low]: `BookingForm.jsx` thiếu xử lý lỗi khi tải danh sách phòng

- **Vị trí:**
  - `src/BookingForm.jsx` (dòng 20–24)
- **Hiện trạng:**
  ```js
  useEffect(() => {
    fetch('/api/rooms')
      .then((response) => response.json())
      .then(setRooms);
  }, []);
  ```
  Khác với `RoomsView.jsx` và `MyBookingsView.jsx`, lời gọi `fetch('/api/rooms')` trong `BookingForm.jsx` không kiểm tra `response.ok` và không có `.catch()`.
- **Tác động:**
  Nếu server tạm thời lỗi hoặc mất kết nối, `response.json()` có thể throw lỗi không được bắt (unhandled promise rejection) và người dùng không nhận được thông báo lỗi rõ ràng trên giao diện.
- **Đề xuất khắc phục:**
  Kiểm tra `response.ok`, bổ sung `.catch()` để hiển thị thông báo lỗi thân thiện khi không tải được danh sách phòng.

---

## Tự tái hiện phát hiện (Phát hiện 1)

- **Cách tái hiện:** Khởi động server với CSDL tạm (`DB_PATH` riêng), gọi `POST /api/bookings` tạo lịch ngày `2031-03-20` (`09:00–10:00`) -> gọi `PATCH /api/bookings/4/cancel` -> gọi `GET /api/rooms?date=2031-03-20`.
- **Kết quả quan sát trước khi sửa:** Dù `GET /api/bookings?owner=Nam` đã ghi nhận `status: 'cancelled'`, `GET /api/rooms?date=2031-03-20` vẫn trả về `bookedSlots: [{"startTime":"09:00","endTime":"10:00"}]` thay vì `[]`.
- **Bằng chứng & xác minh sau sửa:**
  - Log tái hiện trước sửa: [reproduce-finding-1.md](../../evidence/reproduce-finding-1.md)
  - Log test trượt trước sửa (`27 pass / 1 fail`): [test-before-fix.md](../../evidence/test-before-fix.md)
  - Log toàn bộ test qua sau khi sửa `AND status = 'booked'` (`28/28 pass`): [test-after-fix.txt](../../evidence/test-after-fix.txt)
