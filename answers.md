# Tổng hợp trả lời & Bảng rà soát (`answers.md`)

## 1. Bảng tổng hợp các phát hiện khi rà soát

| STT | Mức độ | Vị trí | Mô tả ngắn gọn | Trạng thái xử lý |
| :-: | --- | --- | --- | --- |
| 1 | High | `app/server/index.js` (dòng 81–91) | `GET /api/rooms` thiếu `AND status = 'booked'` trong truy vấn `bookings`, làm lịch `cancelled` vẫn hiện `"đã đặt"` ở màn Phòng họp | **Đã sửa** + có test kiểm chứng |
| 2 | Medium | `app/tests/booking.api.test.js` (dòng 255–298) | Test hủy lịch không kiểm tra lại `GET /api/rooms?date=...`, gây false positive (`27/27` pass dù API sai) | **Đã bổ sung** test kiểm chứng (`excludes cancelled bookings...`) |
| 3 | Medium | `app/server/index.js` (dòng 127–145) | `POST /api/bookings` chưa kiểm tra `isBookingNotStarted`, cho phép tạo lịch trong quá khứ | Ghi nhận trong biên bản review (ngoài phạm vi sửa nóng lần này) |
| 4 | Low | `app/src/BookingForm.jsx` (dòng 20–24) | `fetch('/api/rooms')` thiếu kiểm tra `response.ok` và `.catch()` | Ghi nhận trong biên bản review |

---

## 2. Giải đáp các câu hỏi cốt lõi

### Câu 1: Vì sao trước đó agent báo *"Đã ổn, toàn bộ test qua"* nhưng lễ tân vẫn gặp lỗi?
- Trong bộ test cũ (`27` test), ca kiểm thử hủy lịch (`cancels a booking by status and frees the slot for re-booking`) chỉ kiểm tra:
  1. `GET /api/bookings?owner=Nam` trả về bản ghi có `status === 'cancelled'`.
  2. `POST /api/bookings` đặt lại được vào khung giờ vừa hủy.
- Bộ test **không kiểm tra `GET /api/rooms?date=...`** (endpoint cấp dữ liệu cho màn **Phòng họp**). Do đó khi `GET /api/rooms` bị thiếu điều kiện `AND status = 'booked'`, toàn bộ 27 test vẫn báo qua nhưng giao diện **Phòng họp** vẫn hiển thị sai.

### Câu 2: Vì sao khi tự test hủy lịch và tải lại trang ở *Lịch của tôi* vẫn thấy `Đã hủy`?
- Chức năng hủy lịch (`PATCH /api/bookings/:id/cancel`) hoạt động đúng: cập nhật `status = 'cancelled'` trong bảng `bookings`.
- Màn **Lịch của tôi** (`MyBookingsView.jsx`) gọi `GET /api/bookings?owner=Nam` có lấy trường `status`, nên tải lại trang vẫn hiển thị đúng nhãn `Đã hủy`.
- Lỗi chỉ xuất hiện ở màn **Phòng họp** (`RoomsView.jsx`) khi chọn đúng ngày của lịch vừa hủy, vì màn này lấy dữ liệu từ `GET /api/rooms?date=...`.

---

## 3. Tự tái hiện Phát hiện 1 (trước khi sửa)

- **Kịch bản tái hiện:** Khởi động server với CSDL tạm (`DB_PATH` riêng), tạo một lịch đặt mới -> hủy lịch đó -> gọi `GET /api/rooms?date=...` để kiểm tra `bookedSlots`.
- **Kết quả quan sát được trước khi sửa:**
  1. `POST /api/bookings` (phòng `1`, ngày `2031-03-20`, `09:00–10:00`) -> `201 { ok: true }` (`id: 4`, `status: 'booked'`).
  2. `GET /api/rooms?date=2031-03-20` -> `bookedSlots: [{"startTime":"09:00","endTime":"10:00"}]`.
  3. `PATCH /api/bookings/4/cancel` -> `200 { ok: true, id: 4, status: 'cancelled', cancelledIds: [4] }`.
  4. `GET /api/rooms?date=2031-03-20` sau khi hủy -> vẫn trả về `[{"startTime":"09:00","endTime":"10:00"}]` thay vì `[]`.
- **Bằng chứng chi tiết:** Xem [reproduce-finding-1.md](evidence/reproduce-finding-1.md), [test-before-fix.md](evidence/test-before-fix.md), và [test-after-fix.txt](evidence/test-after-fix.txt).
