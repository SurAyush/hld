# O-RTT handshake in TLS 1.3

> The **0-RTT (Zero Round Trip Time) handshake** is a performance optimization used in **TLS 1.3** that allows a client to send application data to a server **immediately with the first message**, instead of waiting for the handshake to complete. The goal is to **eliminate one round-trip delay**, which can significantly reduce connection latency—especially on high-latency networks like mobile or satellite links.

To understand why this matters, it helps to first recall how a typical TLS handshake works.

- In older versions like **TLS 1.2**, establishing a secure connection usually required **2 round trips** before application data could be sent. 

- Even in **TLS 1.3**, a normal handshake requires **1 round trip (1-RTT)**:

Process: 

* Client → Server: *ClientHello*
* Server → Client: *ServerHello + certificate + key exchange*
* Client → Server: *Finished*

Only after this can encrypted application data be sent.

That round-trip delay becomes noticeable for web traffic, especially when loading pages over **HTTPS**.

> 0-RTT reduces this delay using **session resumption**.

When a client previously connected to a server, the server may issue a **session ticket** that contains cryptographic parameters allowing the session to be resumed later. When reconnecting, the client already has the required information to derive encryption keys.

With **0-RTT**, the client sends three things in the very first packet:

* ClientHello
* Session ticket (from a previous connection)
* Encrypted application data

So the flow becomes:

* Client → Server: *ClientHello + session ticket + early encrypted data*
* Server → Client: *ServerHello + handshake completion*

This means the server can **process the client’s request immediately**, saving a full round trip.

This optimization is heavily used in modern web protocols such as **HTTP/3** running over **QUIC**, where connection setup latency is a critical factor.

## Replay Attack Risk

Because the early data is sent **before the server fully verifies the handshake**, an attacker could potentially **capture and replay the early data packets**. If the request causes side effects (for example, a financial transaction or database update), replaying it could cause unintended duplication.

For that reason, servers typically restrict 0-RTT to **idempotent operations**—requests that can be repeated safely, such as:

* HTTP GET requests
* fetching static resources
* cacheable queries

Many systems disable 0-RTT for sensitive operations like login, payment processing, or account changes.

In practical terms, the benefits of 0-RTT are:

* eliminates one network round trip
* reduces page load time and API latency
* improves performance on mobile networks
* especially beneficial for **CDNs and edge services**

But it comes with trade-offs:

* early data is vulnerable to replay attacks
* requires session resumption
* servers must carefully decide which requests are allowed

In summary, **0-RTT in TLS 1.3 allows clients to send encrypted application data immediately during connection setup by reusing parameters from a previous session**, cutting connection latency while introducing replay-attack considerations.