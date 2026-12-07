# Payment and Tax Receipt Integration

[Back to the case study](README.md)

## Integration boundary

Robokassa is a Russian payment gateway with a hosted checkout page. The application creates server-priced payment requests and sends buyers to that checkout. Robokassa reports each payment through a signed server-to-server notification, and the application posts the matching lesson credit and accounting receipt in one database transaction.

This integration targets Robokassa's provider-managed receipts for Russia's self-employed tax regime (NPD). The provider generates the tax receipt from service line items the application sends. That receipt is separate from the school's own accounting. The application doesn't implement a tax engine or integrate directly with a tax authority.

## Invoice terms and authoritative pricing

A staff member selects an eligible enrollment and a lesson quantity. The server resolves the price for the course and format, validates the calculation, and saves a pricing snapshot.

The snapshot preserves historical terms. A later catalog change doesn't change an existing invoice, and checkout terms are protected against rewriting after preparation. Service names distinguish the supported courses and individual or group formats. Buyers and client code never supply trusted prices or service names.

## Receipt line items and signing

The provider's receipt format uses a minimal line item with:

- Service name.
- Quantity.
- Total line amount, covering the full quantity.
- `tax` set to `"none"` for this provider-confirmed receipt scenario.

The required item fields are `name`, `quantity`, `sum`, and `tax`. Optional fields from other fiscalization schemes are not added by assumption.

**Illustrative example** (synthetic values, not a real invoice or price):

```json
{
  "items": [
    {
      "name": "Illustrative lesson service",
      "quantity": 2,
      "sum": 240,
      "tax": "none"
    }
  ]
}
```

`sum` is the full line total (240), not a unit price to multiply again. The application checks that the line total equals the invoice amount.

The application serializes the receipt as UTF-8 JSON and signs the once URL-encoded receipt. The GET query string adds a second layer of encoding relative to the JSON. Conceptually, the request signature input is:

```text
merchant : total : invoiceId : encodedReceipt : requestSecret : orderedCustomParameters
```

The configured hash algorithm and the order of custom parameters are preserved. No live configuration or credentials are included here.

Payment notifications use their own protocol signature, and the receipt is not added to it.

## Processing sequence

```mermaid
sequenceDiagram
    actor Staff as Staff member
    actor Buyer
    participant App as Next.js application
    participant DB as PostgreSQL
    participant Provider as Robokassa
    participant Tax as Provider tax receipt service
    Staff->>App: Request invoice for an enrollment
    App->>DB: Save server-side price and checkout snapshot
    App-->>Staff: Hosted checkout link
    Staff-->>Buyer: Share link manually
    Buyer->>Provider: Review order and pay
    par Payment notification
        Provider->>App: Signed payment notification
        App->>App: Verify signature, amount, identity, and mode
        alt Invalid parameters or signature
            App-->>Provider: HTTP 400 or 403, no success acknowledgment
        else Protocol verification passes
            App->>DB: BEGIN and try transaction-level invoice gate
            alt Gate is busy
                App->>DB: ROLLBACK
                App-->>Provider: HTTP 503, no success acknowledgment
            else Gate acquired
                App->>DB: Lock enrollment and invoice, verify frozen terms
                alt Invoice already posted
                    App->>DB: Verify the stored financial result matches
                else Invoice not yet posted
                    App->>DB: Confirm invoice, insert credit and payment receipt
                    App->>DB: Apply eligible existing allocations
                end
                alt A check or write fails before commit
                    App->>DB: ROLLBACK
                    App-->>Provider: HTTP 409, 503, or 500, no success acknowledgment
                else Ready to commit
                    App->>DB: COMMIT
                    alt Commit confirmed
                        DB-->>App: Committed
                        App-->>Provider: HTTP 200 with OK and invoice ID
                    else Commit outcome uncertain
                        App->>DB: Attempt rollback and release or discard connection
                        App-->>Provider: Non-success HTTP response, result unconfirmed
                        Note over App,DB: A later valid retry reconciles the stored result. Rollback cannot undo a completed commit.
                    end
                end
            end
        end
    and Tax receipt
        Provider->>Tax: Submit service line items
        Tax-->>Provider: Tax receipt outcome
    end
    Note over App,Provider: Possible repeated notifications follow the same flow. Actual provider retry timing was not independently verified.
    Note over App,DB: The accounting payment receipt and the provider tax receipt are different records.
```

[Mermaid source](diagrams/payment-processing.mmd)

The diagram is conceptual. It does not establish the observed order of tax receipt creation and payment notification delivery.

## Callback processing

Before any financial posting, the handler validates the signature, invoice identity, amount, request identity, merchant, mode, and saved checkout terms.

Within one database transaction, the handler:

1. Tries to acquire a transaction-level gate for the invoice; a busy gate returns HTTP 503 without posting.
2. Locks the relevant enrollment and invoice.
3. Confirms that the event matches the frozen terms.
4. Verifies an already posted result when its financial facts match, without creating another credit.
5. Otherwise records the payment confirmation, credits the purchased lesson units once, and creates one accounting payment receipt.
6. Applies eligible existing financial allocations.
7. Commits, and only then acknowledges the provider.

A browser success redirect never creates a financial result.

The guarantee is **replay-safe financial effects for the same invoice**, not exactly-once network delivery. Repeated valid notifications do not create another credit. A concurrent request may receive HTTP 503 while the transaction gate is busy; a later retry verifies the committed result. Actual provider retry timing and attempt counts were not independently verified.

## Failure handling

| Situation | Safeguard |
|---|---|
| Invalid signature | HTTP 403; malformed parameters can return 400, with no new financial posting |
| Mismatched frozen terms | HTTP 409, with no new financial posting |
| Concurrent notifications for one invoice | A busy transaction gate returns 503; database uniqueness also protects posting |
| A check or financial write fails before commit | Related writes roll back; the handler returns a non-success HTTP response |
| Commit outcome is uncertain | Do not assume nothing was posted; reconcile through the original invoice |
| Commit succeeds but the response is lost | A matching retry verifies the stored result and posts nothing new |
| Same operation ID with different intent | Returns a conflict |
| Two different valid invoices are paid | Treated as two separate payments, with no cross-invoice deduplication |

The success acknowledgment is HTTP 200 with `OK` followed by the invoice ID. Error paths still return HTTP responses: business conflicts use 409, selected temporary database failures use 503, and unexpected or rollback failures use 500. They do not return the provider's success acknowledgment. A rollback attempt cannot undo a commit that already completed.

A payment link that was already shared can't be revoked by hiding it or changing a local status. Replacing a shared unpaid invoice requires reconciliation and a safe provider-side transition.

## Test mode

Test and live operation are separated. They use different provider secrets, and each request carries a signed mode marker.

The provider preview used synthetic invoices without a database connection and checked single- and multi-lesson line items without completing a payment. Test payments are not completed unless notifications are routed to an isolated environment.

## Validation

Payment receipt release (`076d05f`):

- 213/213 targeted offline tests passed.
- 35/35 PostgreSQL integration test groups passed.
- The production build passed on Node.js 22.
- A provider preview confirmed the line items for both tested quantities.
- In production, I verified a real payment for one group lesson, including the automatic tax receipt and the expected enrollment balance. A later administrator review confirmed consistent financial-summary results.

Automated checks cover supported course and format combinations, quantity handling, exact amounts, encoding, signatures, tampering, legacy invoices, transaction rollback, and repeated or concurrent notifications.

Production acceptance was a workflow-level check. It did not independently verify the raw ResultURL delivery log, unique underlying financial rows for that transaction, receipt delivery timing and channel, or income visibility in the separate tax application. Tax treatment of package prepayments was not confirmed: a multi-lesson preview proves itemization transport, not tax correctness. See [Known limitations](TESTING.md#known-limitations).

No receipts, QR codes, transaction IDs, signed URLs, or financial totals are published.

## Staff workflow

The staff interface prepares and copies a payment link, and staff share it with the buyer. The application doesn't email invoices. The hosted checkout asks the buyer for an email address for the receipt; that field alone is not evidence of successful email delivery.
