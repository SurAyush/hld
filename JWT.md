# Authentication and JWT
---

# 1. Traditional Session-Based Authentication

Flow:

```
Client → Login request
Server → Creates session
Server → Stores session in memory/database
Server → Sends session_id cookie
```

Example:

```
session_id = abc123
```

Server stores:

```
abc123 → user_id = 42
```

Next request:

```
Client sends cookie: session_id=abc123
Server looks it up in session store
```

### Problem with sessions in distributed systems

With multiple servers:

```
Client → Load Balancer → Server 1
```

Session created on **Server 1**.

Next request:

```
Client → Load Balancer → Server 2
```

Server 2 **doesn't know the session** unless you use:

* session persistence
* shared session store

---

# 2. JWT (JSON Web Token)

JWT solves this by making authentication **stateless**.

The server **does not store the session**.

Instead, the client stores a **signed token**.

JWT stands for **JSON Web Token**.

---

# 3. Structure of JWT

JWT has **three parts**:

```
HEADER.PAYLOAD.SIGNATURE
```

Example:

```
xxxxx.yyyyy.zzzzz
```

---

### 1️⃣ Header

Contains algorithm information.

Example:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

---

### 2️⃣ Payload

Contains user information (claims).

Example:

```json
{
  "user_id": 42,
  "role": "admin",
  "exp": 1710000000
}
```

Important:
Payload is **not encrypted**, only encoded.

---

### 3️⃣ Signature

The server signs the token using a **secret key**.

Conceptually:

```
signature =
HMAC(
   base64(header) + "." + base64(payload),
   secret_key
)
```

This prevents tampering.

---

# 4. Login Flow with JWT

### Step 1 — User logs in

```
Client → username/password → Server
```

Server verifies credentials.

---

### Step 2 — Server creates JWT

Server generates token:

```
JWT = header.payload.signature
```

---

### Step 3 — Token sent to client

```
Server → JWT → Client
```

Usually stored in:

* cookie
* local storage

---

### Step 4 — Client sends JWT in requests

```
Authorization: Bearer <JWT>
```

---

### Step 5 — Server verifies JWT

Server checks:

1. signature valid?
2. token expired?
3. token structure correct?

If valid → user authenticated.

---

# 5. Why JWT works well with load balancers

JWT contains the **user information inside the token**.

So any server can verify it.

Example:

```
Client → LB → Server 1
Client → LB → Server 5
Client → LB → Server 2
```

Each server simply:

```
verify JWT signature
```

No session lookup required.

So **session persistence is unnecessary**.

---

# 6. Who handles JWT?

### Load balancer

Usually **does not handle JWT**.

It only forwards requests.

---

### Backend servers

Servers:

* create JWT
* sign JWT
* verify JWT

So JWT logic is handled by **application servers**.

---

# 7. Why JWT is popular in microservices

Benefits:

✔ stateless authentication
✔ works with load balancers
✔ works across multiple services
✔ no session storage needed

---

# 8. Symmetric Signing (Shared Secret)

Algorithm example:

```
HS256
```

The JWT is signed using a **single secret key**.

```
signature = HMAC(data, secret_key)
```

### What happens in a load-balanced system

All servers must have the **same secret key**.

Example:

```
Server 1 → creates JWT using SECRET
Server 2 → verifies JWT using SECRET
Server 5 → verifies JWT using SECRET
```

So configuration looks like:

```
SECRET = "super-secret-key"
```

stored in:

* environment variables
* secrets manager
* config system

This works because:

```
signing and verification both use the same key
```

---

# 9. Asymmetric Signing (Public/Private Key)

Algorithms:

```
RS256
ES256
```

Here we use **two keys**.

```
Private key → used to sign JWT
Public key → used to verify JWT
```

### Architecture

```
Auth Server
    │
    │ signs token
    ▼
JWT signed with private key
```

Other services verify using the **public key**.

```
Server 1 → verify using public key
Server 2 → verify using public key
Server 3 → verify using public key
```

This is common in:

* OAuth systems
* microservices architectures
* identity providers

---

# 10. Why asymmetric signing is often preferred

Advantages:

* private key stays **only on auth server**
* other services **cannot create tokens**
* safer for large distributed systems

---

# Comparison

| Method | Keys shared between servers      |
| ------ | -------------------------------- |
| HS256  | shared secret across all servers |
| RS256  | only public key shared           |


# Final Summary

| Feature                     | Sessions            | JWT             |
| --------------------------- | ------------------- | --------------- |
| Server stores session       | Yes                 | No              |
| Works with multiple servers | Needs session store | Works naturally |
| Client stores data          | No                  | Yes (token)     |
| Load balancer involvement   | None                | None            |

---
