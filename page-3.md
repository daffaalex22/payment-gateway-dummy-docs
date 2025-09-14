
---

# 📄 Internal Documentation — Payment Gateway Company

---

## Page 3: Settlements & Payouts

**Settlement Cycles**

* Standard settlement cycle: **T+2 business days** (transaction date + 2 working days).
* Premium merchants (on approval): **T+1** cycle.
* Settlement is paused on weekends and national holidays.

**Payout Process**

1. At the end of each cycle, net balances are calculated (Total Captured Transactions − Refunds − Fees).
2. Funds are transferred to merchant’s **registered bank account**.
3. A **Settlement Report** (CSV/Excel) is generated in Dashboard.

**Settlement Report Contents**

* Merchant ID
* Date range of settlement
* Number of transactions
* Total volume (gross)
* Total refunds
* Fees deducted
* Final payout amount

**Fees & Deductions**

* **Transaction fee**: 2.9% + fixed amount (varies by payment method).
* **Chargeback fee**: Flat \$25 per case (non-refundable).
* **Refund processing**: No additional fee, but transaction fee is non-refundable.

**Exceptions**

* *Negative balance*: Settlement will be rolled over to the next cycle until positive balance is restored.
* *Payout failed (invalid bank account)*: Funds will be held until merchant updates bank details.
* *Early settlement request*: Available for select merchants, subject to an extra fee.

---
