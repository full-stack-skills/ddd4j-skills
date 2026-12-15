# Review a payment retry

> 支付已落库，进程内事件发布失败了。重试时再发一次可以吗？

Locate the commit before changing retry behavior. In the [order payment path](../references/workflow.md#payment), the first transition persisted successfully. The same confirmation returns the same aggregate and produces no second state update or event. A mismatched amount is rejected. The request failure alone does not tell the caller whether the transaction committed.

Review under R03, R07 and R09. Inspect `CatalogTradeTest.paymentRetryAfterPostCommitPublicationFailureDoesNotPublishTwice`. Preserve the retry semantics. If the business requires guaranteed downstream delivery, first check whether that exact operation persists an Outbox row in the business transaction. The optional order-placement integration does not establish reliable payment delivery.
