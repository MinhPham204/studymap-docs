# Payment Service API

Tài liệu này phản ánh controller hiện hành trong `payment-service`. Base trực tiếp là `http://localhost:8087/payment`; qua API Gateway là `http://localhost:8090/payment`. OpenAPI runtime tại `/api-docs` là nguồn kiểm tra schema chính xác.

## Xác thực và response

- API người dùng yêu cầu `Authorization: Bearer <JWT>`. `userId` lấy từ JWT subject, không nhận tùy ý từ client.
- Catalog `GET /api/v1/subscriptions/plans`, `GET /api/v1/credits/packages` và `POST /webhooks/payos` được phép truy cập công khai. Webhook phải vượt qua kiểm tra signature PayOS.
- `/api/v1/internal/**` chỉ dành cho service-to-service, yêu cầu `X-Internal-Api-Key`; Gateway từ chối mọi request ngoài vào prefix này.
- Các API JSON trả envelope `{ "code": 1000, "data": ... }`; webhook có response riêng.
- Order/history/balance truy xuất theo owner. Tạo order yêu cầu `Idempotency-Key`; giá, credit và kỳ hạn chỉ do catalog server quyết định.

## Catalog và quyền lợi

| Method | Path | Auth | Mô tả |
| --- | --- | --- | --- |
| GET | `/api/v1/subscriptions/plans` | Public | Catalog gói FREE/PRO active và visible, giá VND |
| GET | `/api/v1/credits/packages` | Public | Credit package active và visible, giá VND |
| GET | `/api/v1/subscriptions/current` | JWT | Gói hiện tại và kỳ quyền lợi |
| GET | `/api/v1/subscriptions/current/plan-limits` | JWT | Effective plan limits của JWT subject |
| POST | `/api/v1/subscriptions/subscribe` | JWT | Tạo order PRO period, trả checkout URL |
| PUT | `/api/v1/subscriptions/change` | JWT | Yêu cầu đổi sang plan được hỗ trợ |
| POST | `/api/v1/subscriptions/cancel` | JWT | Từ chối gia hạn kỳ tiếp theo |
| GET | `/api/v1/subscriptions/reminder` | JWT | Đọc panel nhắc thanh toán từ server |
| POST | `/api/v1/subscriptions/reminder/snooze` | JWT | Nhắc lại theo thời điểm do server lưu |
| POST | `/api/v1/subscriptions/reminder/decline` | JWT | Đánh dấu không gia hạn kỳ tiếp theo |

`ENTERPRISE` không được công khai trong catalog hiện hành. Chưa có admin catalog API; giá/package phải được cấu hình phía backend. FREE cấp 50 credit theo tháng `Asia/Ho_Chi_Minh`; PRO cấp credit sau khi payment của kỳ được xác nhận. Cả hai loại credit theo kỳ đều hết hạn, không cộng dồn.

## Payment orders và history

| Method | Path | Auth | Mô tả |
| --- | --- | --- | --- |
| POST | `/api/v1/payment-orders` | JWT | Tạo order `PRO_PERIOD` hoặc `CREDIT_TOP_UP` từ product code |
| GET | `/api/v1/payment-orders/{orderId}` | JWT, owner | Đọc trạng thái order |
| GET | `/api/v1/payment-orders/by-order-code/{orderCode}` | JWT, owner | Đọc order sau PayOS redirect |
| POST | `/api/v1/payment-orders/{orderId}/cancel` | JWT, owner | Hủy order còn pending |
| GET | `/api/v1/payments/history` | JWT | Lịch sử payment dạng DTO owner-only, phân trang |

Create request body:

```json
{
  "orderType": "CREDIT_TOP_UP",
  "productCode": "CREDIT_PACKAGE_CODE"
}
```

Headers: `Authorization: Bearer ...`, `Idempotency-Key: <stable-request-key>`. Không gửi amount hoặc credit từ client. Response order chứa snapshot sản phẩm, amount VND, trạng thái và checkout URL; response không chứa API key hoặc raw webhook payload.

Order states: `PENDING`, `PAID`, `FULFILLED`, `CANCELLED`, `EXPIRED`, `REVIEW_REQUIRED`. `PAID` do callback đã xác minh hoặc reconciliation backend ghi nhận. Query parameters trên return URL không được xem là bằng chứng thanh toán. Webhook và reconciliation dùng cùng fulfillment logic idempotent.

## Credits

| Method | Path | Auth | Mô tả |
| --- | --- | --- | --- |
| GET | `/api/v1/credits/balance` | JWT | Tổng balance khả dụng và breakdown FREE/PRO/PURCHASE |
| GET | `/api/v1/credits/history` | JWT | Ledger và allocations của JWT subject |
| POST | `/api/v1/internal/credits/consume` | Internal API key | Consume credit cho service đã xác thực |

History hỗ trợ query `type`, `featureType`, `from`, `to`, `page`, `size`, `sort`. Một usage có thể tạo nhiều allocation records nếu balance cần lấy từ nhiều grant. Debit ưu tiên nguồn quyền lợi hiện tại trước, rồi credit PURCHASE; purchase credit không hết hạn và vẫn còn khi đổi gói.

Consume request:

```json
{
  "userId": "keycloak-subject",
  "featureType": "AI_GENERATION",
  "amount": 10,
  "referenceId": "globally-unique-operation-id",
  "description": "Generate a roadmap"
}
```

Caller phải là service-to-service và có shared key. `referenceId` được dùng toàn hệ thống; replay cùng fingerprint trả kết quả đã ghi, reuse với nội dung khác bị conflict.

## Internal entitlement API

| Method | Path | Auth | Mô tả |
| --- | --- | --- | --- |
| GET | `/api/v1/internal/subscriptions/plan-limits-for-user?userId=...` | Internal API key | Trả `planType`, `planCode`, credit, `storageGb`, `maxRoadmaps` |

Roadmap/storage services gọi endpoint này để enforce quota. Khi vượt quota, dữ liệu hiện có vẫn đọc/xóa được nhưng các mutation làm tăng usage bị từ chối. Internal endpoint không được proxy công khai qua Gateway.

## PayOS webhook

`POST /webhooks/payos` nhận callback do PayOS gửi. Endpoint không yêu cầu JWT nhưng kiểm tra signature bằng live `PAYOS_CHECKSUM_KEY`. Backend đối chiếu `orderCode`, amount và order state, lưu payload hash/audit metadata, rồi mới ghi nhận payment và cấp đúng quyền lợi một lần. Sai signature, order không tồn tại hoặc amount mismatch không cấp quyền lợi.

PayOS return/cancel URL chỉ dùng điều hướng giao diện. Frontend poll endpoint owner-scoped để hiển thị trạng thái; không cập nhật subscription hoặc credit từ query string.

## Ngoài phạm vi

Không có PayOS pay-out, refund API, auto-renew/thu tiền định kỳ, Enterprise catalog hoặc admin UI/API sửa giá. Refund hiện được thao tác thủ công.
