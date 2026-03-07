> Go and study from course (Add Ons here)

# 1. New Connection to a Different Server

Suppose you have:

```id="bopjs8"
Client → Load Balancer → Server 42
```

TLS handshake occurs and generates:

```id="hngg8m"
session_key_1
```

Later the client reconnects and the load balancer sends it to:

```id="fswoae"
Client → Load Balancer → Server 77
```

Now a **new handshake happens**, producing:

```id="g4xvft"
session_key_2
```

So yes:

✔ new server
✔ new handshake
✔ new session keys

---

# 2. Optimization: TLS Session Resumption

To avoid doing a full handshake every time, TLS allows **session resumption**.

The server gives the client a **session ticket**.

Example flow:

```
First connection
Client ↔ Server
(full TLS handshake)
Server → sends session ticket
```

Later:

```
Client reconnects
Client sends session ticket
```

Now the server can **resume the session** and quickly recreate keys without a full handshake.

But this works only if the **server that receives the connection can decrypt the ticket**.

So in load-balanced systems, servers often share:

```id="q13q4k"
TLS session ticket encryption key
```

This allows **any server to resume the session**.

---

# Final picture

For 100 servers behind a load balancer:

| Situation             | What happens                                              |
| --------------------- | --------------------------------------------------------- |
| First connection      | Full TLS handshake                                        |
| Same server reconnect | Keys may be resumed                                       |
| Different server      | Usually new handshake unless session resumption is shared |

---


# 3. Alternative: Load Balancer handles TLS

When the load balancer handles TLS:

```text
Client → TLS → Load Balancer → Backend Servers
```

The TLS handshake and session keys exist **only between the client and the load balancer**.

So backend servers don't care about:

* certificates
* session keys
* TLS handshake

Therefore **TLS does NOT require session persistence**.

---

# 4. Why session persistence exists

Session persistence is about **application state**, not TLS.

Example scenario:

User logs into a website.

Server 1 stores:

```text
user_id = 123
session = logged_in
shopping_cart = [...]
```

Now if the next request goes to **Server 2**, that server might not have this data.

Result:

* user appears logged out
* cart disappears

To prevent this, the load balancer keeps sending that user to **the same server**.


It is needed when **application state is stored locally on servers**.

Example:

```
Client → Server 1 (login)
Client → Server 1 (next request must go here)
```


Modern systems usually don't need session persistence as they store session state in **shared storage** like:

* database
* distributed cache
* session store

Example:

* Redis
* Memcached

Now any server can access the session.

```
Client → Server 1
Client → Server 7
Client → Server 3
```

All servers read the session from the shared store.

So **sticky sessions are unnecessary**.

---

# 5. Summary

| Feature             | Purpose                            |
| ------------------- | ---------------------------------- |
| TLS termination     | Encrypt client connection          |
| Session persistence | Keep client on same backend server |

> Session persistence is **not necessary just because the load balancer handles TLS**. It is only needed if the **application stores session state on individual backend servers instead of shared storage**.
