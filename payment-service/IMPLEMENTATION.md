# Payment Service Implementation Notes

Tài liệu mô tả cách flow PayOS hiện hành được triển khai. Xem [API](API.md) để biết route/auth và [Architecture](ARCHITECTURE.md) để biết boundary dữ liệu.

## Checkout và xác nhận payment

1. Controller xác thực JWT, lấy `userId` từ subject và yêu cầu `Idempotency-Key`.
2. `PaymentOrderCheckoutService` resolve product từ catalog server, tạo snapshot bất biến và orderCode unique; client không quyết định số tiền hoặc credit.
3. PayOS adapter tạo hosted payment link và lưu provider IDs/URL trên order.
4. Webhook verifies signature bằng `PAYOS_CHECKSUM_KEY`, đối chiếu orderCode và số tiền; callback chỉ được ghi nhận khi khớp.
5. Fulfillment chạy trong Mongo transaction, ghi payment, cập nhật order/subscription/credit grants, projection/ledger và outbox. Unique keys và state transition ngăn callback lặp cấp quyền lợi hai lần.
6. Reconciliation job truy vấn PayOS cho order chờ quá ngưỡng và gọi cùng fulfillment service; trạng thái mismatch đi vào đối soát thủ công.

Return/cancel URL không thay đổi trạng thái backend. Màn hình frontend tra order bằng owner-scoped API và poll có giới hạn.

## Credit provisioning

- `MonthlyFreeCreditService` cấp 50 FREE credit mỗi tháng theo `Asia/Ho_Chi_Minh`; unique grant key ngăn cấp trùng.
- Payment fulfillment cấp grant PRO cho kỳ PRO vừa thanh toán; kỳ mới không cộng dồn grant cũ.
- Top-up tạo grant PURCHASE không hết hạn.
- `CreditGrantDebitWorker` trừ nguồn plan hiện hành trước PURCHASE, có thể phân bổ một usage qua nhiều grant.
- Grant state, allocation/ledger, account projection và outbox được cập nhật trong cùng transaction.

## Subscription expiration and reminders

Expiry scheduler kết thúc PRO period, đổi effective entitlement về FREE và phát `subscription.expired` qua outbox. Renewal reminder lưu state trên server để đồng nhất giữa refresh/device. In-app panel hỗ trợ thanh toán, nhắc lại và từ chối gia hạn; email consumer lưu delivery idempotency riêng. Khi vượt quota sau downgrade, dữ liệu hiện tại vẫn được xem/xóa, còn hành động tăng usage bị chặn.

## Runtime configuration

`application.yml` đọc PayOS live credentials và URL từ `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY`, `PAYOS_RETURN_URL`, `PAYOS_CANCEL_URL`. Không đặt secret vào source hoặc log. `PAYMENT_PRO_ACTIVE` mặc định false; `payment.plans.credit-packages` mặc định rỗng. Backend catalog phải được cấu hình và kiểm tra trước khi bật checkout.

Mongo transaction yêu cầu replica set. `database.js` chỉ in collection/index definitions theo mặc định; index chưa được bảo đảm có trên database cho đến khi được triển khai/đối chiếu theo kế hoạch vận hành.

## Phạm vi chưa có

Không có pay-out, refund API, auto-renew, Enterprise, hay admin API/UI cho catalog. Refund được xử lý thủ công. Không di chuyển payment Stripe production data trong change này.
