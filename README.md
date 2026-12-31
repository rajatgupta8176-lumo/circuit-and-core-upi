# Circuit & Core EP01: UPI payment timeout and double debit

₹500 is debited, the screen says "failed", and the friend gets nothing. This spec shows how a wrong retry turns that into a double debit, and how to fix it.

**The fix:** a timeout means "unknown", not "failed". Mark the payment PENDING, keep the same transaction ID, and check its status instead of paying again.

## Scale numbers

- UPI averaged 824 million (82.4 crore) payments a day in November 2026, per NPCI data.
- "8,000+ log" is an example, not a statistic: 1 in 1 lakh of 82.4 crore is about 8,240.
- The live counter is an estimate: 824 million a day is about 9,537 payments a second.

## Before (broken)

```mermaid
flowchart TD
  A[Payment app] -->|"1: Pay, TXN-A71"| N[NPCI switch]
  N -->|"2: Debit Rs 500"| B[Aapka bank]
  N -->|"3: Credit Rs 500"| D[Dost ka bank]
  D -.->|"4: Reply lost"| N
  N -->|Timeout| A
  A -->|"5: Retry, NEW ID TXN-B08"| N
  style D fill:#EF4444,color:#fff
```

## After (patched)

```mermaid
flowchart TD
  A[Payment app] -->|"1: Pay, TXN-A71"| N[NPCI switch]
  N -->|"2: Debit Rs 500"| B[Aapka bank]
  N -->|"3: Credit Rs 500"| D[Dost ka bank]
  D -.->|"4: Reply lost"| N
  N -->|Timeout| P[Mark PENDING]
  P -->|"5: Status check, SAME ID TXN-A71"| N
  style P fill:#10B981,color:#fff
```

## Diff

```diff
 try:
   pay(p, txn_id=p.txn_id)
 except Timeout:
-  pay(p, txn_id=new_id())
+  mark_pending(p)
+  check_status(p.txn_id,
+      after=90)
```

This is a simplified example, not any real app's code. The flow leaves out the payment service provider (PSP) bank between the app and NPCI.

## Database lock

```sql
ALTER TABLE payments
  ADD UNIQUE (request_id);

INSERT INTO payments (request_id, txn_id, amount)
VALUES ('REQ-1', 'TXN-A71', 500)
ON CONFLICT (request_id) DO NOTHING;
```

PostgreSQL syntax, simplified. The same request can arrive 100 times and still create one row.

## Trade-offs

| | Change |
|---|---|
| Latency | The user waits on PENDING instead of getting an instant answer |
| Cost | Extra status-check calls |
| Complexity | A new PENDING state to track and close |

## Checklist

- [ ] Treat a timeout as unknown, never as failed
- [ ] Keep one transaction ID for the life of the payment
- [ ] Wait 90 seconds before the first status check, and send at most 3 within 2 hours
- [ ] Show the user PENDING, with a "check status" button instead of "pay again"

## Sources

- RBI turnaround-time rules: https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11693
- RBI rules, December 2026: https://www.business-standard.com/amp/finance/news/new-rbi-rules-100-daily-compensation-delayed-digital-payment-reversals-126122500111_1.html
- NPCI status-check limits: https://www.medianama.com/2025/04/223-npci-new-guidelines-upi-outage/
- NPCI limit of 3 checks in 2 hours: https://upstox.com/news/business-news/latest-updates/banks-told-to-audit-upi-systems-follow-new-api-usage-norms-amid-outages-npci-circular/article-164050/
- UPI volume, November 2026: https://clearingpost.com/insights/npci-reports-24-72-billion-upi-transactions-for-november-2026/
- Sound effects: Pixabay
- Music: https://pixabay.com/music/corporate-penguinmusic-atmospheric-minimal-tech-12634/
