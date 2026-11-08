# Hợp đồng tra cứu hỗ trợ thanh toán Admin

## Quyền truy cập

Các endpoint dưới đây thuộc `payment-service`, yêu cầu JWT có realm role `ADMIN`. API chỉ đọc; các projection chỉ trả trường cần để điều tra, không trả checkout URL, payment link ID, provider transaction/customer/subscription ID, request fingerprint, account ID, raw webhook hoặc raw ledger reference.

## Endpoint

Base path: `/api/v1/admin/payment-support`

| Endpoint | Filter | Kết quả |
| --- | --- | --- |
| `GET /orders` | `userId`, `orderCode`, `status`, `page`, `size` | Snapshot giá/quyền lợi của order, trạng thái và lý do `REVIEW_REQUIRED`, payment ID/trạng thái liên quan |
| `GET /payments` | `userId`, `orderCode`, `status`, `page`, `size` | Payment record allowlist cùng trạng thái/lý do review của order |
| `GET /subscriptions` | `userId`, `status`, `page`, `size` | Trạng thái, gói và kỳ hạn subscription; không có định danh provider |
| `GET /credit-ledger` | bắt buộc `userId`; tùy chọn `orderCode`, `type`, `page`, `size` | Giao dịch credit, nguồn, hạn dùng và order liên quan nếu có |
| `GET /cases/{orderCode}` | `orderCode` | Người phụ trách, outcome hỗ trợ và lịch sử actor/time |
| `POST /cases/{orderCode}/claim` | body `{requestId}` | Nhận case atomically; case gắn duy nhất một order |
| `POST /cases/{orderCode}/notes` | body `{requestId,note}` | Thêm ghi chú cho case do admin hiện tại phụ trách |
| `PATCH /cases/{orderCode}/outcome` | body `{requestId,outcome}` | Ghi `CUSTOMER_CONTACTED`, `NEEDS_FOLLOW_UP`, `ESCALATED_FOR_FINANCIAL_REVIEW` hoặc `RESOLVED` |

`page` bắt đầu từ 0, mặc định 0. `size` mặc định 20 và được giới hạn tối đa 100. Các trang sắp theo `createdAt` giảm dần. Spring `Page` trả `totalElements` tính với cùng filter trước khi áp dụng offset/limit. `REVIEW_REQUIRED` và `reviewReason` nằm trên order; payment projection liên kết ngược trạng thái đó.

## Cách dùng an toàn

- Chỉ cho phép operator đã xác thực bằng backend; ẩn menu ở UI không thay thế `@PreAuthorize`.
- Chỉ tìm dữ liệu theo filter của service sở hữu. Không có truy vấn chéo database.
- Credit ledger bắt buộc `userId`; API không trả `accountId` và không gọi luồng đọc có side effect `findOrCreate`.
- Các API giao dịch/ledger là read-only; case chỉ ghi nhận phân công, note và outcome hỗ trợ. Không có thao tác đổi trạng thái tài chính hoặc cấp/thu hồi credit.
- Ghi case yêu cầu `requestId` do client sinh riêng cho mỗi thao tác; replay cùng key/action trả trạng thái đã lưu, dùng lại key cho action khác bị từ chối. MongoDB atomic claim chỉ cho một admin sở hữu case; ghi chú/outcome chỉ cho người đang phụ trách.
- Case events lưu actor (JWT subject), action, note/outcome và thời gian; outcome thuộc workflow hỗ trợ, không chứa trạng thái thanh toán. Chỉ ghi nội dung điều tra cần thiết, không sao chép token, payload webhook hoặc dữ liệu thanh toán nhạy cảm vào ghi chú.

