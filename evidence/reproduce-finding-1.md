# Bằng chứng tự tái hiện Phát hiện 1

- **Mục tiêu:** Chứng minh `GET /api/rooms?date=...` vẫn trả về khung giờ của lịch đã hủy (`status = 'cancelled'`) trước khi sửa mã nguồn.
- **Môi trường:** Server Node.js (`app/server/index.js`) chạy trên cổng tạm `5299` với CSDL SQLite tạm (`DB_PATH` tách biệt để không ảnh hưởng `server/data.db`).

## Các bước thực hiện & Output thực tế

1. Tạo lịch đặt mới qua `POST /api/bookings` (`roomId: 1`, `date: '2031-03-20'`, `09:00–10:00`).
2. Kiểm tra `GET /api/rooms?date=2031-03-20` trước khi hủy.
3. Hủy lịch qua `PATCH /api/bookings/4/cancel` (`{"scope":"single"}`).
4. Kiểm tra trạng thái qua `GET /api/bookings?owner=Nam` và kiểm tra lại `GET /api/rooms?date=2031-03-20`.

```text
1. POST /api/bookings: 201 { ok: true }
2. Created booking: { id: 4, status: 'booked', startTime: '09:00', endTime: '10:00' }
3. GET /api/rooms BEFORE cancel (room 1 bookedSlots): [{"startTime":"09:00","endTime":"10:00"}]
4. PATCH /api/bookings/4/cancel: 200 { ok: true, id: 4, status: 'cancelled', cancelledIds: [ 4 ] }
5. Booking status in /api/bookings after cancel: cancelled
6. GET /api/rooms AFTER cancel (room 1 bookedSlots): [{"startTime":"09:00","endTime":"10:00"}]
```

## Kết luận
Dòng (5) cho thấy lịch `id: 4` đã chuyển sang `cancelled`, nhưng dòng (6) cho thấy `GET /api/rooms?date=2031-03-20` vẫn trả về `[{"startTime":"09:00","endTime":"10:00"}]` trong `bookedSlots` thay vì `[]`.
