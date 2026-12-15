# Outbox and Transactions

> Collection date: 2026-09-11.

1. Persist the business change and Outbox message in one transaction. A local domain notification does not imply an Event Store append or Outbox row. The 2.0.x order sample wires reliable `place` separately from payment.
2. Relay claims atomically.
3. Confirm after a successful send.
4. Backoff and retry on failure.
5. Send to dead-letter after exceeding the limit.
6. Consume and publish are idempotent by event / message id.
7. Crash-recovery tests cover the windows after claim, after send, and before confirm.
