# Payment Service

Payment Service quản lý credit, catalog FREE/PRO, payment order và entitlement của StudyMap. Thanh toán dùng PayOS payment link ở môi trường **live** và tiền tệ VND. Service không dùng sandbox, không tự động gia hạn, không cung cấp pay-out hoặc refund API; hoàn tiền thủ công. Enterprise và admin catalog UI/API tạm thời không có.

## Thành phần chính

- Spring Boot 3.5, Java 21, MongoDB replica set, Redis/Caffeine, RabbitMQ và Keycloak JWT.
- PayOS hosted checkout, webhook signature validation và backend reconciliation.
- Transactional outbox cho event sau khi order/payment/credit entitlement commit.
- Ba credit grant riêng: FREE, PRO, PURCHASE; API balance có thể tổng hợp thành một số dư.

## Tài liệu

- [API](API.md): route hiện có, auth, order, webhook và credit contract.
- [Architecture](ARCHITECTURE.md): ownership, transaction boundary, event và collection.
- [Implementation](IMPLEMENTATION.md): luồng runtime và vận hành.
- [Thiết kế database Stripe (tài liệu lịch sử)](STRIPE_DATABASE_DESIGN.md): chỉ để tra cứu thiết kế cũ; không phải schema hiện hành và không được áp dụng cho PayOS.

Nguồn schema/index hiện hành là `payment-service/src/main/resources/db/mongo/database.js` và các persistence documents trong service. File database.js mặc định chỉ in tài liệu, không tạo hoặc sửa collection/index.

## Cấu hình go-live

Nạp `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY` từ secret manager/runtime env; không commit hoặc log giá trị. Cấu hình return/cancel URL, giá PRO và package catalog phía backend trước khi bật thanh toán. Mặc định PRO không active và credit package list rỗng; change này không tạo admin UI/API để sửa catalog.

Tạo giao dịch và xác nhận bằng backend webhook/reconciliation, không bằng browser return URL. Chỉ mở luồng live sau khi PayOS account/channel, callback URL và catalog đã được cấu hình phù hợp.
