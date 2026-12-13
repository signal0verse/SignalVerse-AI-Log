# Spot Swing Trader post-release account audit

- Date: 2026-12-13, Asia/Kuala_Lumpur
- Ending commit: 5b78d757bf11a6d818748cb189c06065191f9e64
- Active production commit: 5b78d757bf11a6d818748cb189c06065191f9e64

## Demo scanner

- A scoped, read-only production query verified the top-200 setting and the successful displayed Demo run. The run and its retained sentiment history included both provider observations.
- The audit compared the stored priority adjustment payload, the technical order reconstructed from candidate scores, and the persisted candidate order. The retained history included downward score adjustments and zero changes in the candidate ordering.

## Real scanner

- The audited account lacked a saved Real scanner profile. The audit checked the selected venue connection prerequisite using only connection status. Current native scanner code requires a matching venue account to enable Real and schedules enabled profiles.
- Production evidence was collected in a read-only PostgreSQL transaction.
