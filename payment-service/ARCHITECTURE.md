# Payment Service Architecture

## Ownership

Payment Service là nguồn sự thật cho payment order, payment record, subscription period, credit grants/ledger và trạng thái renewal reminder. Catalog giá/quyền lợi được cấu hình ở backend; service khác hỏi entitlement qua internal API, không đọc database payment trực tiếp.

```text
Presentation (REST/JWT/internal key/webhook)
        ↓
Application (catalog, checkout, fulfillment, credit, subscription)
        ↓
Domain (order, payment, credit grant/allocation, entitlement)
        ↓
Infrastructure (PayOS adapter, MongoDB, RabbitMQ outbox, scheduler)
```

PayOS SDK được giữ trong infrastructure adapter. Domain và application dùng provider-neutral order/payment contracts; amount và product snapshot do server catalog quyết định.

## Payment fulfillment

```text
Authenticated client → create order from productCode
                    → persist PENDING order + snapshot + idempotency key
                    → PayOS create payment link
User → hosted PayOS payment page
PayOS → public /webhooks/payos → verify signature and compare orderCode/amount
                              → Mongo transaction: payment + fulfillment + grant + outbox
Reconciliation job → query PayOS for stale PENDING orders → same fulfillment service
Outbox dispatcher → RabbitMQ payment.events with stable eventId
```

Browser return/cancel is navigation only. Frontend asks the owner-scoped order endpoint for final state. Webhook and reconciliation share idempotent fulfillment; mismatches become `REVIEW_REQUIRED` and do not grant benefits.

## Credit model

Credit grants are separate for FREE, PRO and PURCHASE. FREE grants are monthly in `Asia/Ho_Chi_Minh`, PRO grants are tied to each paid period, and PURCHASE grants do not expire. FREE/PRO unused balances expire with their period and do not roll over. Debit consumes the active plan grant before PURCHASE and records allocations for one or more grants. Mongo transaction contains grant mutation, ledger/allocation writes, account projection and outbox event.

`referenceId` is globally unique for consume idempotency; a canonical fingerprint prevents cross-user or cross-operation replay from revealing another result. Internal consume requires `X-Internal-Api-Key`; Gateway blocks all `/api/v1/internal/**` paths from external clients.

## MongoDB collections and important indexes

Xem collection definitions và index options trong `payment-service/src/main/resources/db/mongo/database.js`. Luồng hiện hành gồm:

| Collection | Vai trò | Index cần có |
| --- | --- | --- |
| `tbl_payment_orders` | Order + product snapshot | unique `order_code`; unique owner/request key; status/created time |
| `tbl_payments` | Payment đã xác nhận | unique `order_id` và provider transaction id |
| `tbl_processed_payment_callbacks` | Callback audit/idempotency | unique callback identity |
| `tbl_payment_order_counters` | Atomic orderCode counter | Mongo `_id` |
| `tbl_credit_grants` | Nguồn balance và hạn dùng | unique grant key; user/source/expiry |
| `tbl_credit_transactions` | Ledger operation | unique active reference id; account/time |
| `tbl_credit_transaction_allocations` | Phân bổ debit vào grants | unique transaction/grant |
| `tbl_payment_outbox` | Event retry | unique event id; status/next retry |
| `tbl_subscriptions` | Kỳ gói hiện hành | user lookup |
| `tbl_renewal_reminders` | State panel/email theo kỳ | unique user/expired period; event id |

`database.js` mặc định là tài liệu read-only. Index annotations hoặc file mô tả không chứng minh index đã tồn tại trong database; việc tạo/đối chiếu index phải theo quy trình triển khai.

## Entitlement và messaging

Plan limits endpoint trả effective plan type, storage GB và max roadmaps cho user. `roadmap-service` chặn tạo thêm roadmap vượt limit nhưng vẫn cho đọc/sửa/xóa phù hợp; `storage-service` chặn upload tăng usage khi vượt quota, đồng thời giữ download/delete.

Payment ghi event vào outbox trong cùng Mongo transaction với thay đổi nghiệp vụ. Dispatcher retry gửi qua `payment.events`; notification/profile consumers xử lý `subscription.expired` idempotent theo event ID. Email và in-app reminder state cùng tham chiếu kỳ hết hạn.

## Security boundaries

- Public: plan catalog, credit package catalog, PayOS webhook (signature verification bắt buộc).
- User JWT: order, subscription, balance, history, reminder; identity lấy từ JWT subject và resource kiểm tra owner.
- Internal API key: consume credits và entitlement lookup.
- Secret PayOS và internal API key chỉ đến từ secret manager/runtime env; không lưu trong order, event payload hoặc log.
