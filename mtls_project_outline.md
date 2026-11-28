# Project Outline: mTLS Between Microservices

## 1. Title

**Securing Service-to-Service Communication in Distributed Systems with Mutual TLS (mTLS): A Proof of Concept**

Shorter alternative: *Implementing and Evaluating Mutual TLS for Microservice Authentication*

## 2. Procedure

**Step 1: Define the scenario**
Two small services, e.g. a `client-service` (frontend/API consumer) and a `backend-service` (e.g. returns "sensitive" data such as user records). Run them in Docker containers or on localhost with different ports.

**Step 2: Build the baseline (insecure)**
Implement both services with plain HTTP (Python Flask or Node/Express). Capture the traffic with Wireshark to show that data is readable in clear text. This is your "before" state.

**Step 3: Add one-way TLS**
Create a self-signed certificate for the backend and enable HTTPS. Show that traffic is now encrypted, but that the backend still accepts requests from anyone (no client authentication).

**Step 4: Create your own Certificate Authority (CA)**
Using OpenSSL (or step-ca):

- Generate a root CA key and certificate
- Generate a server key and certificate signing request (CSR) for the backend, sign it with the CA
- Generate a client key and CSR for the client service, sign it with the CA
- Make sure certificates include proper Subject Alternative Names (SANs)

**Step 5: Enable mutual TLS**
Configure the backend to require and verify client certificates against your CA. Configure the client to present its certificate and verify the server's.

**Step 6: Test positive and negative cases**

- Valid client certificate: request succeeds
- No client certificate: connection rejected
- Certificate signed by a different (rogue) CA: rejected
- Expired certificate: rejected
- Revoked certificate (optional, via CRL): rejected

**Step 7: Analyze the traffic**
Capture the TLS handshake in Wireshark for both one-way TLS and mTLS. Show the extra `CertificateRequest` and client `Certificate` messages in the mTLS handshake.

**Step 8: Optional extensions**

- Use the certificate's Common Name or SAN for authorization (e.g. only `client-service` may access `/admin`)
- Automate certificate issuance and rotation with short-lived certificates
- Run everything with Docker Compose
- Measure the handshake overhead (latency with and without mTLS)

**Step 9: Document and present**
Write the report (theory, setup, results with screenshots and code) and prepare a live demo of Steps 5 and 6, which is the strongest part for a 10-minute presentation.

## 3. Research Questions

**Main research question:**
How does mutual TLS improve the security of service-to-service communication in a distributed system compared to plain HTTP and one-way TLS?

**Sub-questions:**

1. Which threats (eavesdropping, man-in-the-middle, service impersonation, unauthorized access) does each setup (HTTP, TLS, mTLS) protect against?
2. How can a private CA be set up to issue and manage certificates for internal services?
3. What happens during the mTLS handshake, and how does it differ from a standard TLS handshake?
4. How does the system behave when certificates are missing, invalid, expired, or issued by an untrusted CA?
5. What is the operational and performance overhead of mTLS (certificate management, rotation, handshake latency)?

> **Tip:** For a 5-10 page report, keep the main question plus 3 of the sub-questions (1, 3, and 4 are the easiest to answer with your demo).
