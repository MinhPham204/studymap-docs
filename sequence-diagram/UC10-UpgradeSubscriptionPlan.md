# UC10 — Mua kỳ PRO qua PayOS

```mermaid
sequenceDiagram
    autonumber
    actor User as Người dùng
    participant FE as memap-frontend
    participant GW as API Gateway
    participant PAY as payment-service
    participant DB as MongoDB replica set
    participant POS as PayOS live
    participant MQ as RabbitMQ

    User->>FE: Mở Billing
    FE->>GW: GET /payment/api/v1/subscriptions/plans (public)
    GW->>PAY: Forward catalog request
    PAY-->>FE: FREE/PRO catalog, VND
    FE->>GW: GET /payment/api/v1/subscriptions/current (JWT)
    GW->>PAY: Forward user-scoped request
    PAY-->>FE: Plan hiện tại/kỳ hạn
    FE-->>User: Hiển thị gói và quyền lợi

    User->>FE: Chọn PRO và thanh toán
    FE->>GW: POST /payment/api/v1/payment-orders + Idempotency-Key (JWT)
    GW->>PAY: Forward request
    PAY->>PAY: Resolve product và amount từ catalog server
    PAY->>DB: Ghi PENDING order + snapshot + request key
    PAY->>POS: Create payment link
    POS-->>PAY: checkoutUrl, paymentLinkId
    PAY->>DB: Cập nhật payment link vào order
    PAY-->>FE: Order + checkoutUrl
    FE-->>POS: Redirect đến hosted checkout
    User->>POS: Hoàn tất thanh toán

    POS->>GW: POST /payment/webhooks/payos
    GW->>PAY: Forward public webhook
    PAY->>POS: Verify webhook signature
    PAY->>PAY: So orderCode, amount và trạng thái order
    alt Signature và dữ liệu hợp lệ
        PAY->>DB: Transaction: payment + fulfillment + PRO grant + outbox
        PAY-->>POS: Acknowledge webhook
        PAY->>MQ: Dispatch outbox event sau commit
    else Invalid, unknown order hoặc amount mismatch
        PAY->>DB: Ghi audit/review state, không cấp quyền lợi
        PAY-->>POS: Trả lỗi phù hợp
    end

    POS-->>FE: Redirect đến return URL với orderCode
    FE->>GW: GET /payment/api/v1/payment-orders/by-order-code/{orderCode} (JWT)
    GW->>PAY: Owner-scoped order lookup
    PAY-->>FE: PENDING, FULFILLED hoặc trạng thái xử lý
    Note over FE,PAY: Return query không tự xác nhận payment; UI poll hữu hạn

    opt Webhook bị trễ hoặc thất lạc
        PAY->>POS: Reconciliation query order đang chờ
        POS-->>PAY: Trạng thái payment link
        PAY->>DB: Gọi cùng fulfillment idempotent nếu PAID khớp
    end
```
