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
| GET | `/api/v1/subscriptions/plans` | Public | Catalog gói FREE/PRO/PREMIUM active và visible, giá VND; tier chưa được cấu hình đầy đủ không xuất hiện |
| GET | `/api/v1/credits/packages` | Public | Credit package active và visible, giá VND |
| GET | `/api/v1/subscriptions/current` | JWT | Gói hiện tại và kỳ quyền lợi |
| GET | `/api/v1/subscriptions/current/plan-limits` | JWT | Effective plan limits và usage theo kỳ của JWT subject |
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
| GET | `/api/v1/subscriptions/upgrade-quote?planCode=...` | JWT | Báo giá khấu trừ ba loại quyền lợi chưa dùng, chưa giữ chỗ |

Create request body:

```json
{
  "orderType": "PLAN_UPGRADE",
  "productCode": "PREMIUM_MONTHLY"
}
```

Headers: `Authorization: Bearer ...`, `Idempotency-Key: <stable-request-key>`. Không gửi amount hoặc credit từ client. Response order chứa snapshot sản phẩm, amount VND, trạng thái và checkout URL; response không chứa API key hoặc raw webhook payload.

Order types: `PRO_PERIOD`, `PLAN_UPGRADE`, `CREDIT_TOP_UP`. Upgrade order chứa snapshot giá niêm yết, tiền khấu trừ, giá trị chuyển tiếp và `sourcePeriodId`; `amountVnd` là số tiền thực tế gửi sang PayOS. Order states: `PENDING`, `PAID`, `FULFILLED`, `CANCELLED`, `EXPIRED`, `REVIEW_REQUIRED`. `PAID` do callback đã xác minh hoặc reconciliation backend ghi nhận. Query parameters trên return URL không được xem là bằng chứng thanh toán. Webhook và reconciliation dùng cùng fulfillment logic idempotent.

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
| GET | `/api/v1/internal/subscriptions/plan-limits-for-user?userId=...` | Internal API key | Trả plan hiện hành, snapshot `periodId`, quota và usage |
| POST | `/api/v1/internal/subscriptions/periods/{periodId}/usage/{reserve|commit|release}` | Internal API key | Idempotent giữ chỗ, chốt hoặc giải phóng lượt Roadmap/upload theo `operationId` |

Roadmap/storage services gọi endpoint này để enforce quota. Khi vượt quota, dữ liệu hiện có vẫn đọc/xóa được nhưng các mutation làm tăng usage bị từ chối. Internal endpoint không được proxy công khai qua Gateway.

## Quota kỳ và nâng cấp (contract v2)

- `periodId` định danh kỳ entitlement do payment-service cấp. Effective limits trả `periodId`, thời gian kỳ, `uploadBytesPerPeriod`, `maxRoadmaps`, usage counters và cờ `periodSnapshot` để phân biệt dữ liệu legacy.
- `GET /api/v1/subscriptions/upgrade-quote?planCode=...` trả giá niêm yết, phần khấu trừ riêng theo Credit/upload/Roadmap, tổng giá trị chuyển và số tiền phải trả. Quote chưa giữ chỗ; order sẽ tính và snapshot lại khi bắt đầu checkout.
- Checkout `PLAN_UPGRADE` giữ phần quyền lợi subscription bằng `reservedUpgradeOrderId` trên snapshot kỳ hiện tại trong 30 phút. Trong thời gian giữ chỗ, quota usage API từ Roadmap/Storage và debit Credit bỏ qua nguồn Credit PRO bị giữ. Link PayOS chỉ được tạo sau khi giữ chỗ kỳ thành công.
- Mỗi kỳ entitlement có optimistic versioning để hai lần reserve đồng thời không cùng ghi đè quota/hold. Dữ liệu legacy không có snapshot vẫn trả `periodSnapshot=false` và không được định giá lại từ tổng tài nguyên hiện còn.
- Roadmap-service giữ lượt trước khi tạo, chốt sau khi lưu Roadmap/draft và giải phóng khi thao tác lỗi; xóa Roadmap không hoàn lượt. Đếm theo `creationPeriodId`, không theo tổng tài nguyên còn tồn tại.
- Storage-service giữ dung lượng mới theo kỳ ở Payment và ghi sổ `periodUploadedBytes` riêng. Xóa file giảm `totalStoredBytes` nhưng không hoàn quota upload của kỳ. Reference không sao chép byte vật lý không tăng bộ đếm.
- Giới hạn tổng dung lượng lưu trữ cấu hình qua `STORAGE_MAX_TOTAL_BYTES`; giá trị mặc định `0` tắt giới hạn này. Quota upload theo kỳ vẫn hoạt động độc lập.
- Internal mutation API xác thực `X-Internal-Api-Key`, kiểm tra chủ sở hữu, kỳ, quota và trạng thái idempotency `operationId`. Gateway chặn toàn bộ `/payment/api/v1/internal/**`.
- Snapshot giá/quota/tỷ trọng được lưu tại kỳ và không thay đổi theo catalog. Không backfill usage lịch sử bằng cách suy ra từ tổng roadmap hoặc file đang tồn tại.

`periodSnapshot=false` báo dữ liệu subscription legacy không có snapshot kỳ; consumer dùng fallback tương thích và không suy ra usage lịch sử từ tài nguyên đang tồn tại.

## PayOS webhook

`POST /webhooks/payos` nhận callback do PayOS gửi (qua Gateway tại `/payment/webhooks/payos`). Endpoint không yêu cầu JWT nhưng kiểm tra signature bằng `PAYOS_CHECKSUM_KEY`. Backend đối chiếu `orderCode`, amount và order state, lưu payload hash/audit metadata, rồi mới ghi nhận payment và cấp đúng quyền lợi một lần. Sai signature, order không tồn tại hoặc amount mismatch không cấp quyền lợi.

PayOS return/cancel URL chỉ dùng điều hướng giao diện. Frontend poll endpoint owner-scoped để hiển thị trạng thái; không cập nhật subscription hoặc credit từ query string.

## Nhận webhook PayOS qua ngrok khi phát triển local

Chỉ public cổng `8090` của API Gateway. Frontend vẫn chạy local. Chạy `ngrok http 8090`, sau đó đăng ký URL HTTPS do ngrok cấp với PayOS theo đường dẫn `/payment/webhooks/payos` (ví dụ `https://<ngrok-domain>/payment/webhooks/payos`). Gateway chuyển tiếp webhook tới payment-service. Nếu URL ngrok thay đổi, cập nhật webhook URL trong cấu hình PayOS trước khi thử thanh toán.

Giữ URL quay về giao diện local theo cấu hình frontend; không đưa callback PayOS qua frontend. Dùng PayOS dashboard và order status API để đối chiếu callback. Không ghi `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY` hoặc internal API key vào tài liệu, log hay URL public.

## Ngoài phạm vi

Không có PayOS pay-out, refund API, auto-renew/thu tiền định kỳ, Enterprise catalog hoặc admin UI/API sửa giá. Refund hiện được thao tác thủ công.
