# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 5 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 5 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 19/19 | 16/19 |
| Số dòng của plan | 136 | 160 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ phủ tiêu chí của spec (tự viết 19/19, agent 16/19) | Tự viết: Task 2, Task 3; Agent: Task 3, Task 4 | Plan tự viết tốt hơn ở độ phủ lệnh kiểm: chạy đủ 19/19 tiêu chí truy vấn (kể cả `assignee_id=9`, `q=đăng nhập` có dấu nguyên bản và `q=  đăng   nhập `). Plan của agent chỉ phủ 16/19 tiêu chí và bỏ sót lệnh kiểm trực tiếp `assignee_id=9`. |
| Cách tách module và khả năng kiểm từng lớp (tự viết gộp vào route, agent tách 2 tệp utils) | Tự viết: Task 1, Task 2, Task 3; Agent: Task 1, Task 2, Task 3, Task 4 | Plan của agent tốt hơn ở cấu trúc mã: tách `src/utils/text.js` (`foldText`) và `src/utils/task-filter.js` (`parseTaskFilter`, `filterTasks`) giúp `handleListTasks` ở Task 4 rất gọn và kiểm độc lập phần parse (Task 2) trước phần lọc (Task 3). Plan tự viết đặt logic parse và lọc trực tiếp trong `src/routes/tasks.js`. |
| Bộ test tự động bảo vệ hồi quy (tự viết có 1 task tạo tệp test, agent không có) | Tự viết: Task 4; Agent: không có task tương ứng | Plan tự viết tốt hơn ở kiểm thử dài hạn: Task 4 tạo tệp mới `test/tasks-search-filter.test.js` để `npm run check` chạy tự động mỗi lần sửa mã về sau. Plan của agent chỉ kiểm bằng lệnh `node -e` và `try-request.js` trong lúc làm ở Task 1–Task 4. |
| Mức độ chi tiết ràng buộc, rủi ro và điểm dừng review (tự viết 136 dòng, agent 160 dòng) | Tự viết: Task 1–Task 5; Agent: Global Constraints, Review Focus và bước dừng ở Task 1–Task 4 | Plan của agent tốt hơn ở kỷ luật triển khai: dù dài hơn (160 dòng so với 136 dòng), plan nêu rõ Global Constraints, Review Focus (nhấn mạnh bẫy chữ `đ`/`Đ` với `normalize('NFD')`), câu thông báo lỗi chuẩn và bước dừng đọc diff cuối mỗi task. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Plan tự viết gồm 5 task (136 dòng) phủ trọn 19/19 tiêu chí có truy vấn của spec và có thêm task viết test tự động, trong khi plan của agent gồm 4 task (160 dòng) phủ 16/19 tiêu chí và chưa có task tạo tệp test mới.
- Cả hai plan đều chặt chẽ về lệnh kiểm chứng và phụ thuộc khi cùng đạt 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự (5/5 task tự viết và 4/4 task của agent đều có `Run:` và `Expected:` cụ thể).
- Plan của agent dài hơn 24 dòng (160 so với 136 dòng) nhưng mạnh hơn ở cách tách riêng hai hàm tiện ích `parseTaskFilter` và `filterTasks`, nêu sẵn Global Constraints, Review Focus và điểm dừng đọc diff sau từng task.
- Lần sau khi tự viết plan, mình sẽ vẫn giữ độ phủ 19/19 tiêu chí và task viết test tự động, đồng thời học theo plan của agent tách logic parse/lọc ra tệp `src/utils/` riêng, bổ sung mục Review Focus và bước dừng đọc diff cuối mỗi task trong khoảng 4–5 task.
