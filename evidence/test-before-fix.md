# Bằng chứng test trượt trước khi sửa (TDD Red Phase)

- **Lệnh chạy:** `npm test` tại `app/` (sau khi thêm test `excludes cancelled bookings from room bookedSlots in GET /api/rooms` vào `app/tests/booking.api.test.js`, trước khi sửa `app/server/index.js`).
- **Kết quả:** `28` test chạy -> `27 pass`, `1 fail`.

```text
ℹ tests 28
ℹ suites 3
ℹ pass 27
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 569.648

✖ failing tests:

test at tests\booking.api.test.js:304:3
✖ excludes cancelled bookings from room bookedSlots in GET /api/rooms (11.5921ms)
  AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
  + actual - expected

  + [
  +   {
  +     endTime: '11:00',
  +     startTime: '10:00'
  +   }
  + ]
  - []
```
