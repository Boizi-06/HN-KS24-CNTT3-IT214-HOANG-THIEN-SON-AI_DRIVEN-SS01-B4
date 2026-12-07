# Nhật ký rà soát & sửa bài P3 (Báo cáo tuần)

## Bảng Giữ – Sửa – Loại bỏ

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 9 (`t.due <= today`) | **Loại bỏ / Sửa** | Agent đổi `<` thành `<=` nằm ngoài phạm vi nhiệm vụ thêm báo cáo tuần, làm sai định nghĩa "quá hạn" (tính nhầm cả việc đến hạn đúng hôm nay như `T2`). Khôi phục về `<` và thêm kiểm tra `t.due` khác `null`/rỗng (`!t.done && t.due && t.due < today`). | Trước sửa: `npm test` báo `fail 2/4` (`test/filters.test.js`: `'T1,T2' !== 'T1'`; `test/render.test.js`: `'Việc của nhóm · 2 quá hạn' !== 'Việc của nhóm · 1 quá hạn'`). Sau sửa: `npm test` đạt `4/4 pass`. |
| `src/report.js` dòng 9 (`tasks.sort((a, b) => a.due.localeCompare(b.due))`) | **Sửa** | Gồm 2 lỗi: (1) gọi `.localeCompare` trên `due: null` (`T4`) gây crash `TypeError`; (2) `tasks.sort(...)` sắp xếp tại chỗ làm đổi thứ tự mảng `tasks` gốc, vi phạm yêu cầu màn hình lịch sử vẫn dùng danh sách gốc. Đổi sang lọc ra mảng mới trước rồi mới `.sort()`. | Trước sửa: `node thu_bao_cao.js` lỗi `TypeError: Cannot read properties of null (reading 'localeCompare')` tại dòng 9; chạy riêng trên mảng không có `null` (`T1,T2,T3`) bị đổi thứ tự thành `T1,T3,T2`. Sau sửa: `node thu_bao_cao.js` in `Trước: T1,T2,T3,T4` và `Sau: T1,T2,T3,T4` giữ nguyên. |
| `src/report.js` dòng 10 (`sorted.find(t => !t.done && t.due >= today)`) | **Sửa** | Gộp điều kiện lọc `!t.done && t.due && t.due >= today` trước bước `.sort()` và lấy `upcoming[0]`, giúp loại rõ ràng việc `due: null` và chọn đúng việc chưa xong có hạn sớm nhất từ hôm nay trở đi. | Chạy kiểm tra nhiều mốc: `06/12 23:30` → `Gần nhất: Gửi báo cáo tuần`; `07/12 09:00` → `Gần nhất: Họp nhóm`; `08/12 06:30` → `Gần nhất: không có`; mảng chưa sắp thứ tự (`A: 12-10, B: 12-08, C: null`) → `Gần nhất: Trước` và thứ tự gốc `A,B,C` không đổi. |
| Vá nhanh `tasks.sort((a, b) => (a.due \|\| '9999').localeCompare(b.due \|\| '9999'))` *(đề xuất không nhận)* | **Loại bỏ** | Chỉ tránh được lỗi `TypeError` với `null` nhưng vẫn gọi `tasks.sort(...)` trực tiếp trên mảng gốc, tiếp tục làm hỏng thứ tự `tasks` của màn hình lịch sử. | Thử trên mảng không có `null` (`T1,T2,T3`) xác nhận `tasks.sort(...)` vẫn đảo thành `T1,T3,T2`. |
| `src/report.js` dòng 5 (`const today = todayLocal(now);`) | **Giữ** | Lấy ngày hiện tại theo giờ máy từ `todayLocal`, tránh lỗi lệch ngày theo UTC ở các múi giờ khác nhau. | `node thu_bao_cao.js` (UTC+7) và `TZ=America/New_York node thu_bao_cao.js` đều cho cùng kết quả `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |
| `src/report.js` dòng 6–8 (`done`, `late`, `noDue`) | **Giữ** | Đếm đúng việc đã xong, quá hạn (tái sử dụng `overdue(tasks, now)`) và chưa có hạn (`!t.due`), đều dùng `.filter()` nên không làm biến đổi mảng gốc. | `node thu_bao_cao.js` lúc `09:00 ngày 07/12` in đúng `Xong 1 · Quá hạn 1 · Chưa có hạn 1`; với mảng rỗng `[]` in `Tổng 0 · Xong 0 · Quá hạn 0 · Chưa có hạn 0 · Gần nhất: không có`. |
| `src/report.js` dòng 11–12 (`nextTitle` và chuỗi kết quả trả về) | **Giữ** | Xử lý an toàn trường hợp không còn việc sắp đến hạn (`'không có'`) và hiển thị đầy đủ 5 chỉ số báo cáo tuần theo yêu cầu. | Lúc `07/12 09:00` in `Gần nhất: Họp nhóm`; lúc `08/12 06:30` in `Gần nhất: không có`. |
| `src/app.js` dòng 3–6 (gọi `weeklyReport(tasks, now)`) | **Giữ** | Kết nối hàm báo cáo tuần vào điểm chạy chính của ứng dụng với cùng mốc thời gian `now`, đúng phạm vi yêu cầu. | `node src/app.js` chạy thành công, in cả dòng tiêu đề `Việc của nhóm · 1 quá hạn` và dòng báo cáo tuần. |

## Lịch sử commit & kiểm tra cuối

- Commit 1: `Bản agent giao: thêm báo cáo tuần` (lưu nguyên trạng trước khi sửa).
- Commit 2: `Sửa lỗi overdue, xử lý due null và không làm đổi mảng tasks gốc` (chỉ sửa `src/filters.js` và `src/report.js`, không đụng các tệp trong `test/`).
- Kiểm tra cuối:
  - `git status --short`: sạch (không in gì).
  - `npm test`: `tests 4`, `pass 4`, `fail 0`.
  - `node thu_bao_cao.js`:
    - `Trước: T1,T2,T3,T4`
    - `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`
    - `Sau: T1,T2,T3,T4`
