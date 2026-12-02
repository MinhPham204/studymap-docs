# Admin account access revocation

This operational contract supports the `admin-p0-user-lifecycle-and-invitations` OpenSpec change.

## Trust boundaries and behavior

- Keycloak is disabled for new login by Profile's admin-only deactivation operation.
- Profile stores the authoritative `EUserStatus`; `REMOVED` and `BANED` have no active access.
- API Gateway validates the client JWT and checks its `sub` against Profile for every protected HTTP request. The check is uncached and fails closed when Profile is unavailable.
- Profile's `GET /profile/internal/users/{userId}/status` requires `X-Internal-Api-Key`. The route is not a browser contract; Gateway, Hocuspocus, and Profile share the key through environment configuration. No frontend receives it.
- Hocuspocus checks Profile during connection authentication, checks disabled state before applying document messages, and closes that user's active WebSocket connections when it receives `user-account-disabled` from Redis.
- Notification Service subscribes to the same Redis channel and completes the disabled user's active SSE emitters. It also revalidates connected users against Profile every 15 seconds, closing sessions when the Redis event was missed or Profile cannot verify the account. The normal `user_notif:{userId}` delivery channel remains unchanged.

The event body is a plain Keycloak user ID, serialized with `StringRedisTemplate`. Duplicate events are safe: closing a missing/already closed room or emitter has no effect.

## Deployment order

1. Apply the reviewed Profile `admin_account_audit` migration through the normal controlled database process.
2. Configure one high-entropy `INTERNAL_API_KEY` for Gateway, Hocuspocus, and Notification Service and the same value as Profile's `SECURITY_INTERNAL_API_KEY`. Keep it out of `.env` samples, client bundles, and logs.
3. Deploy Profile and verify the protected admin endpoints and the internal status endpoint from a trusted service network.
4. Deploy Gateway status enforcement, Hocuspocus connection/update handling, and Notification SSE revocation/reconciliation.
5. Deploy admin UI list/detail/deactivation and invitation pagination/filter.

Local Compose override contains only the non-production value `local-admin-revocation-dev-key`; production must provide a secret through its existing secret-management path. The root Compose base intentionally has an empty fallback, which leaves protected status checks fail-closed until configured.

## Recovery and scope

Account restoration and role changes are not included. Do not manually set a deactivated Profile record to `ACTIVE`: it can make Gateway accept an old still-valid token. Any restoration needs its own approved identity/status/audit flow. See [Profile API and lifecycle details](../profile-service/docs/ADMIN_ACCOUNT_LIFECYCLE.md) and [Gateway auth rules](api-gateway/README.md).
