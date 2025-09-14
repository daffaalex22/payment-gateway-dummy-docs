
 ---

# 📄 Internal Documentation — Payment Gateway Company

---

# Page 4: API Authentication 🔑

To ensure secure access, all API requests to our Payment Gateway must be authenticated. We support two primary methods of authentication: **API Keys** and **OAuth 2.0**.

---

## 1. API Keys

API Keys are the simplest way to authenticate requests. They are recommended for **server-to-server communication** or environments where keys can be securely stored.

### Obtaining Your API Key

1. Log in to the Merchant Dashboard.
2. Navigate to **Developers → API Keys**.
3. Generate a **Public Key** (for client-side) and a **Secret Key** (for server-side).

### Using the API Key

Include your Secret Key in the request header:

```http
POST /v1/payments
Host: api.yourgateway.com
Authorization: Bearer sk_test_51H9xx...
Content-Type: application/json
```

---

## 2. OAuth 2.0

OAuth 2.0 is recommended for **multi-user integrations** or when acting on behalf of another merchant.

### Step 1: Obtain an Access Token

```http
POST /oauth/token
Host: api.yourgateway.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
client_id=YOUR_CLIENT_ID
client_secret=YOUR_CLIENT_SECRET
```

### Step 2: Use the Access Token

Include the token in the `Authorization` header:

```http
GET /v1/payments
Host: api.yourgateway.com
Authorization: Bearer ACCESS_TOKEN
```

---

## 3. Token Expiration & Refresh

* **Access Tokens** expire after **1 hour**.
* Use the **Refresh Token** endpoint to obtain a new Access Token without re-authentication.

```http
POST /oauth/token
Host: api.yourgateway.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
refresh_token=REFRESH_TOKEN
client_id=YOUR_CLIENT_ID
client_secret=YOUR_CLIENT_SECRET
```

---

✅ **Best Practice**:

* Always store API Keys and Tokens securely (e.g., environment variables, secret manager).
* Never expose your **Secret Key** on the client side.

---
