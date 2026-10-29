# Phương án D11/D12 do Người C chuẩn bị

> Cập nhật 29/10/2026: người dùng đã chốt D11 (heartbeat tương tác, timeout 2 phút; inactive 7 ngày, bỏ dở 3 ngày) và D12 (nhắc trước 24h/quá hạn cho học sinh, inactive 7 ngày cho giáo viên, in-app lúc 08:00 UTC+7). Nguồn quyết định hiện hành là `implementation-plan/DECISIONS.md`; phần đề xuất dưới đây được giữ làm lịch sử, không còn là trạng thái OPEN của D11/D12.

Trạng thái: **ĐỀ XUẤT, CHƯA ĐƯỢC CHỐT**. Không dùng tài liệu này làm bằng chứng hoàn thành C3–C5. D07/D08/D14 đã có xác nhận riêng; tài liệu này không thay đổi các quyết định đó.

## D11 — Hoạt động gần nhất và thời gian học

Đề xuất dùng sự kiện học gắn đầy đủ `classId`, `allocationId`, `versionId`, `nodeId`, danh tính người học và nguồn phát A/B. Backend lấy danh tính từ token hoặc kênh service đã xác thực; không tin userId tự khai từ trình duyệt.

Mỗi sự kiện có `eventId` để xử lý idempotent, `occurredAt` theo UTC và `receivedAt` do backend ghi. Sự kiện đến trễ không được làm lùi mốc hoạt động gần nhất. Phải phân biệt thời điểm thao tác của người học với thời điểm giáo viên chấm bài; việc chấm không làm học sinh trở thành “vừa hoạt động”.

Đề xuất tách hai chỉ số:

- **Lần học gần nhất:** lần tương tác học hợp lệ mới nhất từ tài liệu/video/bài làm của chính học sinh trong phạm vi được chọn.
- **Thời gian học:** tổng khoảng học chủ động hợp lệ, không đồng nhất với thời gian mở tab, thời gian video đã xem hoặc thời gian từ lúc bắt đầu đến lúc nộp bài.

Client gửi khoảng hoạt động theo phiên học; backend chống trùng/chéo khoảng từ nhiều tab và nhiều loại nội dung. Một khoảng không được cộng đồng thời vào nhiều lớp/phiên bản nếu không xác định được ngữ cảnh học. Không tự cộng thời gian khi trang ẩn, mất kết nối hoặc không có bằng chứng tương tác.

**Cần chủ dự án và A/B chốt trước triển khai:**

1. Những sự kiện nào được tính là hoạt động học (đọc, phát video, trả lời, lưu nháp, nộp bài, học flashcard…).
2. Điều kiện nhận diện học chủ động, chu kỳ heartbeat, thời gian không tương tác và giới hạn khoảng sự kiện hợp lệ. Tài liệu này **không tự đặt ngưỡng số giây/phút**.
3. Cách xử lý offline, sự kiện đến trễ, sai đồng hồ client, nhiều tab và nhiều thiết bị.
4. Cách phân bổ thời gian khi chuyển node/chủ đề/lớp, và thời điểm chụp dữ liệu cho báo cáo.

**Tiêu chí kiểm chứng sau khi chốt:** sự kiện lặp không tăng thời gian, khoảng chồng nhau không cộng đôi, sự kiện đến trễ không lùi lastActiveAt, chấm bài không cập nhật hoạt động học sinh, cùng người học ở hai lớp không trộn số liệu.

## D12 — Cảnh báo chậm tiến độ

Đề xuất phân biệt **thông báo do giáo viên chủ động đăng** (đã có ở C2) với **cảnh báo tự động** (C5, chưa triển khai). Không dùng việc có Notification service làm bằng chứng rằng C5 đã hoàn thành.

Nguồn cảnh báo phải là yêu cầu học thực tế, deadline hiệu lực và trạng thái tiến độ của đúng allocation/version. Nội dung tùy chọn, node trang trí hoặc bài đang chờ chấm không tự được phân loại thành “không đạt”. Điều kiện “ngừng hoạt động” chỉ được sử dụng sau khi D11 và ngưỡng tương ứng đã được chốt.

Đề xuất dùng kênh thông báo trong ứng dụng hiện có làm phương án đầu tiên; người nhận học sinh/giáo viên, lịch quét, thời điểm gửi và việc bổ sung email vẫn cần xác nhận. Không tự triển khai email hoặc chọn số ngày cảnh báo.

Đề xuất khóa chống trùng theo người nhận + lớp + allocation + phiên bản + nội dung + loại cảnh báo + phiên bản deadline. Quét lại cùng sự kiện không gửi lại. Khi giáo viên sửa/bỏ hạn hoặc học sinh rời lớp, phải đánh giá lại tính hợp lệ trước khi gửi những cảnh báo đang chờ. Đường dẫn mở đúng bài học phải kiểm tra quyền hiện tại.

**Cần chốt trước triển khai:**

1. Loại cảnh báo: thiếu nội dung bắt buộc, sắp đến hạn, quá hạn, ngừng hoạt động; định nghĩa và ngưỡng cho từng loại.
2. Người nhận từng loại: học sinh, giáo viên hay cả hai; có cho phép người dùng tắt loại nào không.
3. Kênh, lịch quét/gửi, múi giờ, giờ không làm phiền và chính sách gửi lại/escalation.
4. Cách cập nhật hoặc vô hiệu hóa thông báo khi hạn thay đổi, hoàn thành muộn, chuyển phiên bản hoặc rời lớp.

**Tiêu chí kiểm chứng sau khi chốt:** đúng người/nội dung/deadline, không gửi trùng khi retry, không gửi cho thành viên đã bị gỡ, sửa/bỏ hạn làm cảnh báo chờ thay đổi tương ứng và đường dẫn không vượt quyền.

## Hợp đồng cần phối hợp

Đây là danh sách trường đề xuất để A/B cùng review, **chưa phải API hoặc hợp đồng đã thống nhất**: định danh sự kiện, các định danh lớp/lần giao/phiên bản/node/nội dung, loại hoạt động, ngữ cảnh phiên học, thời gian xảy ra/nhận và định danh phiên bản deadline. Các quyết định D01/D02/D10 có thể ảnh hưởng cách diễn giải sự kiện; cần đối chiếu trước khi đóng D11/D12.
