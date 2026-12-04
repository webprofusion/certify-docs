---
title: "Post-Quantum Cryptography Roadmap: Recommended Settings, Upgraded Defaults and Planned Support"
description: How Certify Certificate Manager and Certify Management Hub are preparing for post-quantum cryptography, including upgraded default key types, recommended settings today, and planned PQC certificate support.
slug: post-quantum-cryptography-roadmap
authors: webprofusion-chrisc
tags: [certify, security, post-quantum, roadmap, management-hub]
hide_table_of_contents: false
---


Post-quantum cryptography (PQC) is moving rapidly from standards work into real-world TLS deployments. Following the recent [joint statement from ONCD, NSA, and CISA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) on advances in AI-assisted cryptanalysis — and the accompanying push from government agencies and major technology vendors to accelerate the transition away from classical RSA and ECC algorithms — cryptographic modernization is becoming an urgent priority even though no immediate, widespread threat exists today (at the time of writing). NIST has finalized its core post-quantum algorithms (ML-KEM, ML-DSA and SLH-DSA), browsers and operating systems are rolling out hybrid post-quantum key exchange, and Certificate Authorities are preparing their transition plans alongside shorter certificate lifetimes.

This post outlines our practical roadmap for supporting post-quantum cryptography in **Certify Certificate Manager** and **Certify Management Hub**: what we are changing in our defaults, what settings we recommend today, and how we plan to add native PQC certificate support as CAs, operating systems and deployment targets adopt it.

<!-- truncate -->

## Key Exchange vs. Certificate Signatures

When planning for post-quantum TLS, it helps to separate two distinct parts of a TLS connection:

1. **Key exchange (traffic confidentiality):** Protects session data against "harvest now, decrypt later" attacks. Hybrid post-quantum key exchange (such as `X25519MLKEM768` in TLS 1.3) is handled by your web server, reverse proxy, load balancer and operating system TLS stack. **It does not require a post-quantum certificate** — it works with your existing RSA or ECDSA certificates today.
2. **Certificate authentication (digital signatures):** Proves the identity of the server during the handshake. This is what your X.509 certificate and private key control, and where algorithms like **ML-DSA** (FIPS 204), **SLH-DSA** (FIPS 205), composite signatures, or dual-certificate deployments will eventually replace or supplement classical RSA and ECDSA certificates.

Because public CA support, browser trust, and OS/server support for PQC certificates are arriving in stages, the most important step right now is **crypto-agility**: keeping your certificate renewals automated, maintaining visibility over the key types in use across your estate, and moving off weaker classical key sizes.

## Upgraded Defaults

In our upcoming release, we are upgrading Certify's default certificate key settings to align with current Certificate Authority and NIST transitional guidance:

- **Default key type upgraded to RSA 3072:** New installations and certificates without an explicit key type now default to **RSA 3072** instead of RSA 2048.
- **ECDSA P-384 recommended for ECDSA:** Where ECDSA is used, **ECDSA P-384** is now marked as recommended over ECDSA P-256.
- **Existing installations keep their current settings:** If an existing installation or managed certificate already has **RSA 2048** or **ECDSA P-256** saved, Certify will not silently change it on upgrade. Changing key types can affect compatibility with some deployment targets (for example, older appliances, or targets such as AWS Certificate Manager that require a new certificate import when changing key type or size), so upgrades remain safe and predictable.
- **In-app key type recommendations:** Both Certify Certificate Manager and Certify Management Hub now highlight when an instance default or managed certificate is configured with **RSA 2048** or **ECDSA P-256**, recommending a move to **RSA 3072** or **ECDSA P-384** and reminding you to test target compatibility first.

### Why RSA 3072 Instead of ECDSA by Default?

We briefly defaulted to ECDSA P-256 in an earlier 6.x release, but many real-world Windows Server workloads — notably Microsoft Exchange and several legacy services — still require RSA keys. Defaulting to **RSA 3072** raises the baseline cryptographic strength for new deployments without breaking compatibility for Windows administrators, while **ECDSA P-384** remains a one-click option for modern environments.

## Recommended Settings Today

You do not need to wait for public PQC certificates to strengthen your deployments and prepare for the transition. Here is what we recommend configuring now:

### 1. Move to RSA 3072 or ECDSA P-384

- **Choose ECDSA P-384** where all of your target servers, load balancers and clients support it. ECDSA P-384 offers smaller keys and signatures than RSA 3072, faster handshakes, and aligns with CNSA 2.0 transitional guidance.
- **Choose RSA 3072** where RSA compatibility is required (such as Microsoft Exchange or older Windows/appliance targets).
- **Test before switching globally:** Update a single certificate or staging instance first and verify your deployment tasks and target services before changing the instance-wide default key type. See [Certificate Signing & Security](/docs/guides/csr#csr-signing-key-algorithm-private-key) for configuration details.

### 2. Audit Your Certificate Inventory by Key Type

If you manage certificates across multiple servers, use **Certify Management Hub** to track which key types are still in use:

- The **Summary** page breaks down your managed certificates by **key type** and **CA**.
- Select any key type (such as `RSA 2048` or `ECDSA P-256`) to open **Browse All** filtered to those certificates so you can plan upgrades methodically.

See [CA, key type and issuer](/docs/hub/guides/certificate-operations#ca-key-type-and-issuer) for more details.

### 3. Enable Hybrid PQC Key Exchange on Your Servers

Review TLS 1.3 and hybrid key exchange support (`X25519MLKEM768` / ML-KEM) on your operating systems, reverse proxies, CDNs and load balancers. Keeping your OS and TLS libraries current gives you immediate protection against harvest-now-decrypt-later traffic capture using your existing certificates.

### 4. Keep Key Rotation Enabled

Leave **Use the same Private Key for Renewals** turned off (the default) unless a specific integration requires key pinning. Generating a fresh key on each renewal ensures you can switch key algorithms cleanly without manual key-rotation procedures.

### 5. Stay Ready for ACME Profiles and Shorter Lifetimes

CAs are increasingly using [ACME Profiles](/blog/acme-profiles-draft) to expose new certificate types — from short-lived certificates to future PQC and hybrid certificate profiles — without relying on fragile CSR conventions. Certify already supports selecting ACME profiles per managed certificate, as well as percentage-based renewal schedules and maintenance windows for shorter certificate lifetimes (200 days in 2026, dropping to 100 days in 2027 and 47 days in 2029).

## Planned PQC Support

Adding post-quantum certificate support requires coordination across the whole TLS stack: ACME libraries, underlying cryptographic providers (.NET, OpenSSL, Windows CNG), Certificate Authorities, and each deployment target (IIS, Exchange, nginx, Apache, HAProxy, cloud load balancers, etc.).

Our planned rollout is organized into three phases:

| Phase | Focus | Status |
| --- | --- | --- |
| **Phase 1: Stronger Classical Baseline & Visibility** | Default new installations to RSA 3072, recommend ECDSA P-384, in-app key type guidance, and Hub key-type inventory reporting. | Available / Dec 2026 |
| **Phase 2: PQC Keys, CSRs & Private/Test ACME CAs** | ML-DSA (FIPS 204) key generation and CSR signing, PQC ACME order support for private/enterprise CAs and public CA staging endpoints, and PEM/PFX export where supported by the host runtime. | Planned |
| **Phase 3: Hybrid / Dual-Certificate Workflows & Public CA Rollout** | Production public CA PQC profiles (including emerging standards such as composite signatures or Merkle Tree Certificates), optional dual-certificate deployment (classical + PQC side by side), and target-specific deployment task updates. | Planned (ecosystem-dependent) |

### What Phase 2 and Phase 3 Involve

- **Cryptographic foundation:** We currently target .NET 10+, which introduces native post-quantum cryptographic APIs (`MLDsa`, `MLKem`, `SlhDsa`, and composite primitives) backed by OpenSSL 3.5+ on Linux and Windows CNG PQC support on Windows, alongside BouncyCastle support in our ACME client library. We will expose **ML-DSA** (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`) key types once CSR signing, ACME finalization, and certificate storage/export work reliably end to end.
- **Private and enterprise ACME CAs first:** Internal PKIs and private ACME servers (such as Step-CA, EJBCA, and OpenSSL-based CAs) are expected to adopt PQC certificates earlier than publicly trusted web PKIs. Supporting PQC key types and custom ACME CAs will let organizations test and deploy internal PQC certificates ahead of public browser root transitions.
- **Public CA profiles and transition mechanisms:** Public CAs and browsers are actively working through bandwidth and compatibility trade-offs (such as certificate chain sizes and Merkle Tree Certificates). As CAs publish standardized ACME profiles for PQC or hybrid certificates, we will add first-class support for selecting and renewing them.
- **Dual-certificate and deployment task support:** During the transition period, some web servers and reverse proxies will serve both a classical certificate (RSA/ECDSA) and a PQC certificate for the same domain. We are tracking deployment target capabilities so that our deployment tasks — including Windows certificate store / IIS, nginx, Apache, HAProxy, and cloud targets — adopt PQC and dual-certificate configurations cleanly as each platform adds support.

## Staying Up to Date

Post-quantum timelines continue to evolve across NIST, IETF, the CA/Browser Forum, OS vendors and individual Certificate Authorities. We will update our [Product Roadmap](/docs/hub/hub-roadmap) and documentation as new PQC capabilities become available for testing and production use.

If your organization is already testing post-quantum certificates with a private ACME CA or has specific compliance or deployment-target requirements, let us know at `support at certifytheweb.com` or on the [Certify Community](https://community.certifytheweb.com) forum — customer feedback directly shapes what we prioritize next.

Most importantly, keep Certify The Web products up to date to benefit from the latest changes and also ensure your operating systems are receiving the latest updates. If your operating system vendor has marked your OS end-of-life you should migrate your application workloads as soon as possible.

For Window Server, *Windows Server 2025* is the first version to [natively support](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389) PQC so you should start planning migration now where possible.