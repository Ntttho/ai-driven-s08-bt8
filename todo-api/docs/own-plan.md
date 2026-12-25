# Plan tự viết: Tìm kiếm và lọc danh sách việc cho GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `cleanTitle(text)` đang có trong `src/utils/input.js`.
- Produces: `normalizeQueryText(text)` xuất từ `src/utils/input.js`, gọi `cleanTitle` để bỏ khoảng trắng thừa, đổi chữ thường, bỏ dấu bằng `normalize('NFD')` và đổi riêng `đ`/`Đ` thành `d`; chuỗi rỗng hoặc chỉ khoảng trắng trả `""`.

- [ ] **Step 1:** Thêm hàm `normalizeQueryText(text)` vào `src/utils/input.js` và xuất thêm trong `module.exports`.
- [ ] **Step 2:** Kiểm tra hàm với chữ hoa/thường, dấu tiếng Việt, chữ `đ`/`Đ` và khoảng trắng thừa.

Run: `node -e "const { normalizeQueryText } = require('./src/utils/input'); console.log(JSON.stringify([normalizeQueryText('  đăng   nhập '), normalizeQueryText('ĐĂNG Nhập'), normalizeQueryText('Đặt phòng họp'), normalizeQueryText('   ')]))"`
Expected: Mã thoát 0, in ra `["dang nhap","dang nhap","dat phong hop",""]`.

### Task 2: Kiểm tra tham số và lọc `q`, `assignee_id`, `done` trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeQueryText` từ Task 1; `parseId`, `parseFlag` (`src/utils/input.js`); `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: `handleListTasks` từ chối mọi tham số ngoài `q`, `done`, `assignee_id`, `due_from`, `due_to` bằng `400 INVALID_QUERY`; hỗ trợ tìm theo `q` (rỗng là không tìm), lọc `assignee_id` (`parseId`, rỗng hoặc sai dạng trả `400 INVALID_QUERY`, số nguyên dương không có trong nhóm trả `[]`) và giữ nguyên lọc `done`.

- [ ] **Step 1:** Trong `handleListTasks` của `src/routes/tasks.js`, kiểm tra tập tên tham số hợp lệ `['q', 'done', 'assignee_id', 'due_from', 'due_to']`; gặp tên lạ trả `sendError(res, 400, 'INVALID_QUERY', ...)`.
- [ ] **Step 2:** Giữ nguyên kiểm `done` qua `parseFlag`; bổ sung lọc `q` dùng `normalizeQueryText` (nếu kết quả khác `""`) và lọc `assignee_id` dùng `parseId`.
- [ ] **Step 3:** Chạy lệnh kiểm các tiêu chí tìm kiếm, `assignee_id`, `done` và tham số lạ.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, việc #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: HTTP 200, việc #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Thêm lọc khoảng ngày hạn `due_from`, `due_to` trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: kiểm tham số và lọc `q`, `done`, `assignee_id` từ Task 2; `isValidDate` đang có trong `src/utils/date.js`.
- Produces: `handleListTasks` lọc thêm theo `due_from` và `due_to` (tính cả hai đầu, loại việc có `due_date === null`), trả `400 INVALID_QUERY` khi ngày sai hoặc `due_from > due_to`, kết hợp AND với `q`, `done`, `assignee_id`.

- [ ] **Step 1:** Đọc `due_from` và `due_to` trong `handleListTasks`; kiểm tra từng giá trị có mặt bằng `isValidDate`, trả `400 INVALID_QUERY` nếu sai.
- [ ] **Step 2:** Nếu có cả `due_from` và `due_to` mà `due_from > due_to`, trả `400 INVALID_QUERY`.
- [ ] **Step 3:** Lọc bỏ việc có `due_date === null` khi có `due_from` hoặc `due_to`, rồi giữ việc thỏa `due_from <= t.due_date` và `t.due_date <= due_to`.
- [ ] **Step 4:** Chạy lệnh kiểm các tiêu chí ngày hạn và kết hợp nhiều bộ lọc.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: HTTP 200, việc #1, #2, #3, #5, #6 (không có #4).

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 4: Thêm bộ test tự động cho tìm kiếm và lọc

**Files:**
- Create: `test/tasks-search-filter.test.js` (không sửa `test/tasks.test.js`)

**Interfaces:**
- Consumes: hành vi `GET /tasks` từ Task 2 và Task 3; `startApp` từ `test/test-helpers.js`.
- Produces: tệp `test/tasks-search-filter.test.js` kiểm tự động mọi nhánh tìm kiếm, lọc và lỗi `INVALID_QUERY`.

- [ ] **Step 1:** Tạo `test/tasks-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp`.
- [ ] **Step 2:** Viết test cho tìm kiếm không dấu/hoa thường/khoảng trắng/chữ `đ`/`q=`/`[]`, lọc `assignee_id`/`done`/`due_from`/`due_to` (bỏ `due_date: null`), kết hợp nhiều bộ lọc và các lỗi 400 `INVALID_QUERY`.
- [ ] **Step 3:** Chạy riêng tệp test mới.

Run: `node --test test/tasks-search-filter.test.js`
Expected: Mã thoát 0, mọi test trong `test/tasks-search-filter.test.js` pass (`fail 0`).

### Task 5: Cập nhật `docs/api.md` và chạy `npm run check`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: danh sách 5 tham số và lỗi `INVALID_QUERY` từ Task 2, Task 3; bộ test từ Task 4.
- Produces: dòng `GET /tasks` trong `docs/api.md` cập nhật đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và điều kiện trả `400 INVALID_QUERY`.

- [ ] **Step 1:** Sửa dòng `GET /tasks` trong `docs/api.md` liệt kê 5 tham số, quy tắc khớp tên không dấu/hoa thường/khoảng trắng, bỏ việc chưa có hạn khi lọc hạn và lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Chạy kiểm tên, test và kiểm `data/` không bị thay đổi.

Run: `npm run check`
Expected: Mã thoát 0, `Kiểm tên: 0 lỗi.`, các test cũ và mới đều pass (`fail 0`).

Run: `git status --short data/`
Expected: không in gì.
