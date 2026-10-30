# Kiểm chứng bản local trước khi push vutran — 30/10/2026

## Phạm vi

- `roadmap-service`: đọc snapshot Published cũ; tự đánh dấu từng node; tracking riêng theo học sinh/lần giao/bản nội dung; heartbeat flashcard khi yêu cầu học của lớp chưa cấu hình.
- `memap-frontend`: thao tác node trong outline/canvas; luồng học sinh trong lớp; flashcard; dashboard không tải danh mục dành cho giáo viên khi modal đóng; hiển thị các lần giao cũ và mới; giao diện lớp/flashcard hiện có trong workspace.
- Sửa cách cô lập DOM/storage ở ba file test frontend để chạy toàn bộ suite trên Node 26. Không xóa hoặc bỏ qua ca test lỗi để làm xanh kết quả.
- Giữ nhánh `vutran` ở repo tổng và các submodule có thay đổi. Người dùng yêu cầu commit/push, không yêu cầu merge vào `develop`.

## Kết quả tự động

| Kiểm tra | Kết quả |
| --- | --- |
| Frontend: `node node_modules/typescript/bin/tsc --noEmit` | PASS |
| Frontend: `node node_modules/vitest/vitest.mjs run --pool=forks --poolOptions.forks.singleFork` | PASS: 30 file, 136 test |
| Frontend: `node node_modules/vite/bin/vite.js build` | PASS; còn cảnh báo kích thước bundle và đường dẫn ảnh đã có |
| Backend: `mvn -B -ntp -o surefire:test` trên image builder chứa mã đã sửa | Maven BUILD SUCCESS: 227 ca được liệt kê, 149 PASS, 78 skipped, 0 failure/error |
| Kiểm tra whitespace phần staged | PASS |

Lượt backend đầu chạy không có mạng/dịch vụ phụ thuộc bị lỗi `contextLoads` vì thiếu Redis. Lượt xác minh sau dùng MongoDB và Redis thử nghiệm trên mạng Docker riêng, không publish cổng, không dùng DB của project. Test khởi động tạo DB/Redis stream với hậu tố ngẫu nhiên. Các container, volume và network của lượt thử được dọn sau khi chạy. Không sửa code ứng dụng để bỏ qua lỗi kết nối.

78 ca skipped là các bài tích hợp/rehearsal có điều kiện môi trường riêng, gồm các luồng lớp, learning, migration và transaction; không được coi là đã PASS. Chưa chạy E2E trình duyệt toàn bộ hệ thống hoặc migration dữ liệu thật.

## Đối chiếu local và Git

- Đã đăng nhập local bằng `student.dev` để đối chiếu API lớp: `Class-02` có một lần giao cũ, danh sách allocation mới rỗng. Đây là nguyên nhân tab lớp từng báo chưa giao roadmap.
- API đọc Published của roadmap đã kiểm tra bằng `teacher.dev` trả HTTP 200 với 8 node; API lớp/tracking đã kiểm tra bằng `student.dev` trả HTTP 200 sau khi cập nhật service.
- Các lần kiểm tra đăng nhập dùng cấu hình fixture local; không ghi mật khẩu hoặc token vào tài liệu/log.
- Fetch repo tổng và 12 submodule trước khi commit. Các nhánh đang theo dõi không có commit remote mới bị thiếu; `origin/develop` là tổ tiên của `vutran` ở StudyMap tại thời điểm kiểm tra.
- Đánh giá ancestry tại thời điểm kiểm tra không bảo đảm không có conflict nếu đồng đội tiếp tục cập nhật nhánh chung sau đó.
