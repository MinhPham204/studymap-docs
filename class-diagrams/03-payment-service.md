# Payment Service — Class Diagram

```mermaid
classDiagram
    class PaymentOrderDocument {
        +String id
        +long orderCode
        +String userId
        +PaymentOrderType orderType
        +ProductSnapshot productSnapshot
        +PaymentOrderStatus status
        +String provider
        +String paymentLinkId
        +String checkoutUrl
        +Instant paidAt
        +Instant fulfilledAt
    }
    class PaymentRecordDocument {
        +String id
        +String orderId
        +long orderCode
        +String providerTransactionId
        +String userId
        +long amountVnd
        +String currency
        +Instant paidAt
    }
    class CreditGrantDocument {
        +String id
        +String userId
        +CreditSource source
        +long originalAmount
        +long remainingAmount
        +Instant startsAt
        +Instant expiresAt
        +String grantKey
        +CreditGrantStatus status
    }
    class CreditTransactionDocument {
        +String id
        +String accountId
        +TransactionType type
        +long amount
        +String referenceId
        +String requestFingerprint
    }
    class CreditTransactionAllocationDocument {
        +String transactionId
        +String grantId
        +CreditSource source
        +long amount
    }
    class PaymentOutboxDocument {
        +String eventId
        +String eventType
        +String routingKey
        +String aggregateId
        +String status
        +int attemptCount
    }
    class RenewalReminderDocument {
        +String userId
        +Instant expiredPeriodEnd
        +String eventId
        +String status
        +Instant snoozedUntil
    }
    class PayOSPaymentGatewayAdapter {
        +createPaymentLink(order) PaymentLink
        +getPaymentLink(orderCode) ProviderPayment
        +cancelPaymentLink(paymentLinkId) void
        +verifyWebhook(payload, signature) boolean
    }
    class PaymentOrderController {
        +createOrder(request, idempotencyKey) PaymentOrderResponseDto
        +getOwnedOrder(orderId) PaymentOrderResponseDto
        +cancelOwnedOrder(orderId) PaymentOrderResponseDto
    }
    class PayOSWebhookController {
        +handleWebhook(payload) WebhookResponse
    }
    class PaymentFulfillmentService {
        +fulfill(orderCode, providerPayment) FulfillmentResult
    }

    PaymentOrderDocument "1" --> "0..1" PaymentRecordDocument : fulfilled by
    PaymentOrderDocument "1" --> "0..*" CreditGrantDocument : creates entitlement
    CreditTransactionDocument "1" --> "1..*" CreditTransactionAllocationDocument : allocates debit
    CreditTransactionAllocationDocument "*" --> "1" CreditGrantDocument : consumes
    PaymentFulfillmentService --> PayOSPaymentGatewayAdapter : verify/query
    PayOSWebhookController --> PaymentFulfillmentService : validated callback
    PaymentFulfillmentService --> PaymentOutboxDocument : writes in transaction
```

Catalog fields and REST DTOs are omitted here; consult the service persistence documents and [Payment API](../payment-service/API.md) for the current contract.
