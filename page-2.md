
---

# 📄 Internal Documentation — Payment Gateway Company

---

## Page 2: Payments & Refunds

**Processing Payments**

* **Supported Methods**: Credit/Debit Cards (Visa, MasterCard, Amex), Bank Transfers, E-Wallets.
* **Authorization Flow**:

  1. Customer initiates payment.
  2. Payment Gateway checks fraud rules & risk scoring.
  3. Issuer bank authorizes or declines transaction.
  4. Transaction status is updated in real-time (`success`, `failed`, `pending`).

**Transaction Status Definitions**

* **Success** → Funds captured and will settle on the next payout cycle.
* **Pending** → Transaction under review (e.g., 3D Secure authentication not completed).
* **Failed** → Payment declined by issuer, or fraud rules triggered.

**Refund Policy**

* Refunds can be **Full** or **Partial**.
* Refunds must be requested within **180 days** of the original transaction date.
* Refunds are processed back to the original payment method (no alternative methods supported).

**Refund Flow**

1. Merchant requests refund through Dashboard or API.
2. Payment Gateway verifies available balance.
3. Refund is initiated to issuing bank or e-wallet provider.
4. Customer receives funds within **5–10 business days** (depending on bank).

**Common Issues**

* *Refund failed due to insufficient balance*: Merchant must top up settlement account.
* *Duplicate refund request*: API automatically blocks second refund on same transaction.
* *Customer hasn’t received refund after 10 days*: Usually a bank-side delay; escalate if unresolved.

---
