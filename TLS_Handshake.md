# 1. TCP 3-Way Handshake (Connection Establishment)

TCP must establish a reliable connection before data transfer.

### Step 1 — SYN

Client requests connection.

```
Client → Server
SYN
Seq = x
```

Meaning:

* Client wants to start communication
* Sends initial sequence number

---

### Step 2 — SYN-ACK

Server acknowledges and sends its own sequence number.

```
Server → Client
SYN = 1
ACK = x + 1
Seq = y
```

Meaning:

* Server received client request
* Server is ready to communicate

---

### Step 3 — ACK

Client confirms server's sequence number.

```
Client → Server
ACK = y + 1
```

Now the **TCP connection is established**.

---

### Result

```
Client                Server
  | ---- SYN -------> |
  | <--- SYN+ACK ---- |
  | ---- ACK -------> |

Connection established
```

After this, **data transfer begins**.

---

# 2. TLS Handshake (Establish Secure HTTPS Connection)

TLS occurs **after the TCP handshake**.

Goal of TLS:

1. **Authenticate the server**
2. **Generate shared secret**
3. **Create symmetric session keys**

---

# Step 1 — Client Hello

Client sends:

* supported TLS versions
* supported cipher suites
* random number (client_random)
* key exchange data (client public key)

Purpose:

> "These are the encryption methods I support."

---

# Step 2 — Server Hello

Server responds with:

* chosen cipher suite
* server_random
* key exchange data (server public key)
* certificate

---

# Step 3 — Certificate Verification

Example certificate:

```
Domain: example.com
Public Key: K_server
Issuer: DigiCert
Signature: CA_signature
```

### Important concept

Browsers already store **trusted CA public keys** from organizations like:

* DigiCert
* Let's Encrypt

These are inside the **browser / OS trust store**.

---

### How verification works

The browser:

1. Reads the certificate
2. Uses the **CA public key**
3. Verifies the **CA signature**

If valid → browser trusts that:

```
K_server belongs to example.com
```

Important:

* Browser **does not contact the CA**
* Verification happens locally

---

# Step 4 — Key Exchange (Diffie-Hellman)

Both sides generate temporary key pairs.

```
Client: private a → public A
Server: private b → public B
```

They exchange:

```
Client sends A
Server sends B
```

Both compute the **shared secret**:

```
Client: B^a
Server: A^b
```

Both results are identical.

Attacker cannot compute it without private keys.

---

# Important Clarification (Your Doubt)

The **certificate public key** is **NOT used to generate the shared secret**.

There are **two different keys**:

| Key                        | Purpose                |
| -------------------------- | ---------------------- |
| Certificate public key     | Authenticate server    |
| Diffie-Hellman public keys | Generate shared secret |

---

# Step 5 — Server Proves Identity

Server signs handshake data using its **certificate private key**.

Client verifies the signature using:

```
K_server (public key from certificate)
```

If verification succeeds → the client knows:

> "This key exchange really came from the server."

This prevents **Man-in-the-Middle attacks**.

---

# Step 6 — Session Key Generation

The shared secret is combined with:

```
shared_secret
client_random
server_random
```

to produce:

```
session encryption keys
```

These are **symmetric keys**.

---

# Step 7 — Finished Messages

Both sides send **Finished messages encrypted with the session key**.

Purpose:

* confirm both computed the same keys
* ensure handshake was not modified

---

# Step 8 — Secure Communication Begins

Now all data is encrypted using **symmetric encryption**.

Example:

```
Client → encrypted HTTP request
Server → encrypted response
```

---

# Key Concepts to Remember

### 1. Public Key vs Shared Secret

| Item                | Role                 |
| ------------------- | -------------------- |
| CA public key       | verifies certificate |
| Server public key   | authenticates server |
| Diffie-Hellman keys | create shared secret |
| Session keys        | encrypt data         |

---

### 2. Why public keys being visible is safe

Security depends on:

```
private keys remaining secret
```

Public keys are meant to be shared.

---

# Full Connection Flow

```
1. TCP handshake
2. TLS handshake
3. Secure HTTPS communication
```

Flow:

```
Client                      Server

TCP:
SYN ----------------------->  
<---------------------- SYN+ACK
ACK ----------------------->

TLS:
ClientHello -------------->
<------------ ServerHello + Certificate
Key Exchange ------------->
<------------- Key Exchange
Finished ----------------->
<---------------- Finished

Secure encrypted communication
```

---
