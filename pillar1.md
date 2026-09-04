# Pillar 1 — Advanced Networking, Traffic Flow & Edge Engineering

A reference for how a packet becomes a name, a name becomes a connection, a connection becomes a
request, and a request becomes a routed, observable, splittable unit of traffic.

**Mental model — the request lifecycle:**

```
Client
  │ 1. DNS      resolve name → IP            (recursive resolver, TTL, CoreDNS)
  │ 2. TCP      3-way handshake to VIP       (NLB / L4, conntrack, SNAT)
  │ 3. TLS      handshake, SNI, ALPN, mTLS   (TLS 1.3, cert chain, ACME)
  │ 4. L7       parse HTTP, route, retry     (ALB / Nginx / Envoy)
  │ 5. Mesh     mTLS east-west, split, mirror(Istio/Linkerd sidecar → Envoy)
  ▼ 6. App      business logic
```

Every outage in this pillar lives at a **boundary between two layers that disagree about state** —
TTL vs. reality, conntrack vs. UDP, keep-alive vs. idle timeout, stateful SG vs. stateless NACL.

---

## Table of contents

1. [DNS & Core Architecture](#1-dns--core-architecture)
2. [Certificates, TLS & SSL](#2-certificates-tls--ssl)
3. [Layer 4 vs. Layer 7 Traffic](#3-layer-4-vs-layer-7-traffic)
4. [Cloud Networking & SDN](#4-cloud-networking--sdn)
5. [Service Mesh & East-West Routing](#5-service-mesh--east-west-routing)
6. [Progressive Delivery: Canary, Shadow, A/B](#6-progressive-delivery-canary-shadow-ab)
7. [Debugging Cheat Sheet](#7-debugging-cheat-sheet)

---

## 1. DNS & Core Architecture

### 1.1 Recursive resolution flow

There are two distinct behaviours often conflated:

- **Recursive query** — "give me the final answer or an error." What a stub resolver asks.
- **Iterative query** — "give me the answer or a referral." What the recursive resolver asks
  everyone else.

```
app (getaddrinfo)
  └─> stub resolver        /etc/resolv.conf, no cache, sends ONE recursive query
       └─> recursive resolver (8.8.8.8 / CoreDNS / unbound)
            ├─> root servers (.)        → referral: "ask com. NS"
            ├─> TLD servers (com.)      → referral: "ask ns1.example.com, glue 1.2.3.4"
            └─> authoritative (example.com.) → ANSWER: api.example.com A 203.0.113.10
       <── answer cached for TTL seconds, returned to stub
```

Key details people miss:

- **Glue records.** `example.com`'s nameserver is `ns1.example.com` — resolving it requires
  resolving `example.com`. The `.com` registry breaks the loop by returning the A record of
  `ns1` as *glue* in the additional section. Missing glue = intermittent NXDOMAIN.
- **Root hints, not root queries.** Resolvers ship a static `named.root` file; they only hit
  the root for cache misses on TLD delegations (rare in practice).
- **13 root "servers" is 13 *identities*** (a.root-servers.net … m), each anycast to hundreds
  of physical sites. The limit came from the 512-byte UDP DNS response cap.
- **EDNS0** (RFC 6891) raises the UDP payload to 1232–4096 bytes. Beyond that → `TC=1`
  truncation flag → client retries over **TCP/53**. Firewalls that block TCP/53 cause
  "works for small zones, breaks for DNSSEC/large TXT" bugs.

### 1.2 Record types that matter

| Record | Purpose | Gotcha |
|---|---|---|
| `A` / `AAAA` | name → IPv4 / IPv6 | Dual-stack means **two** queries per lookup; a broken AAAA path costs you a timeout |
| `CNAME` | alias name → canonical name | **Cannot coexist with any other record at the same name** (RFC 1034 §3.6.2) and therefore **cannot exist at the zone apex** (apex always has SOA + NS) |
| `ALIAS` / `ANAME` / CNAME-flattening | apex → LB hostname | Vendor-specific (Route 53 alias, Cloudflare flattening). Resolved server-side, returns an `A` |
| `TXT` | SPF, DKIM, DMARC, domain verification, ACME `_acme-challenge` | Each string ≤ 255 bytes; longer values are split into multiple concatenated strings |
| `NS` | delegation | Lives at both parent (registry, authoritative for delegation) and child. **Parent TTL is set by the registry** (`.com` = 172800s) and you cannot lower it |
| `SOA` | zone metadata | Its `MINIMUM` field is the **negative cache TTL** (RFC 2308) — how long NXDOMAIN is cached |
| `MX`, `SRV` | mail, service discovery | `SRV` carries port + priority + weight; used by `_grpclb`, Kubernetes headless services, Consul |
| `CAA` | which CAs may issue for this domain | Checked by the CA at issuance time; a stale CAA blocks Let's Encrypt |

**Route 53 Alias vs. CNAME:** Alias records are free to query, work at the apex, and are
health-check aware. Use them for ALB/NLB/CloudFront/S3 targets. Use CNAME only for
non-apex, non-AWS targets.

### 1.3 Global TTL strategy

TTL is a bet: **low TTL = agility + query cost + resolver load; high TTL = cache efficiency +
slow failover.**

| Record class | Suggested TTL | Reason |
|---|---|---|
| Apex / www / API endpoints behind a stable LB | 300–3600s | LB hostname rarely changes; the LB itself handles failover |
| Failover / GSLB records with health checks | 30–60s | TTL is your RTO floor |
| Records about to be migrated | 60s (lowered ≥ 2× old TTL in advance) | See migration runbook |
| `NS` at the child | 3600–172800s | Must be stable; delegation churn is dangerous |
| Static infra (MX, SPF, DKIM) | 3600–86400s | Change rarely, cached widely |

**TTL is advisory.** Real-world resolvers clamp it: many ISPs enforce a minimum (often 30–60s)
and a maximum (often 24–48h); some corporate resolvers and old JVMs cache forever
(`networkaddress.cache.ttl=-1` was the historical JVM default with a SecurityManager). Plan for
a **long tail of 24–72h** on any DNS change.

### 1.4 Zero-downtime DNS migration runbook

The invariant: **at every instant, every possible cached answer must be valid.** You never
"switch" DNS; you make both answers correct, then retire one.

**Phase 0 — Prepare (T-72h)**
1. Inventory the zone: `dig +noall +answer @<auth-ns> example.com AXFR` or export from the provider.
2. Record current TTLs. Note the **parent NS TTL** (`dig +trace example.com NS`) — this is your
   hard floor for delegation changes.
3. Verify the new target already serves traffic correctly when addressed directly
   (Host header override: `curl -H 'Host: api.example.com' https://<new-ip>/healthz --resolve ...`).

**Phase 1 — Lower TTL (T-48h)**
4. Set the record's TTL to 60s. **Wait at least the OLD TTL** (e.g. old 3600s → wait ≥ 1h;
   be conservative and wait 24–48h) so every cached copy has expired and been replaced by the
   60s version.

**Phase 2 — Dual-serve (T-24h)**
5. Make old and new backends **both** correct: same certs (same SANs), same routing, shared or
   replicated state, sticky sessions off or shared. During the cutover, some clients hit old and
   some hit new — simultaneously.
6. For **provider/NS migration**: replicate the full zone at the new provider first, then add the
   new NS records alongside the old at the registrar so both provider sets are authoritative and
   identical. Only remove the old NS after ≥ 2× the parent NS TTL (48h+ for `.com`).

**Phase 3 — Cut over (T-0)**
7. Change the A/ALIAS/CNAME value. Weighted routing lets you do 10% → 50% → 100% instead of a
   binary flip.
8. Watch: new-target RPS climbing, old-target RPS decaying, 5xx rate, TLS handshake failures,
   and **resolver propagation** across geographies.

**Phase 4 — Drain & restore (T+24h … T+7d)**
9. Keep the old backend alive until its traffic is ~0 for 24h+ (long-tail caches, hardcoded IPs,
   mobile apps that cache DNS in-process).
10. Raise TTL back to steady state. Decommission old infra. Update CAA/SPF/DKIM if the provider changed.

**Rollback:** because TTL is 60s, reverting the record restores the old target within ~1 minute,
*provided the old backend is still running.* That is the entire reason for Phase 4.

### 1.5 CoreDNS internals

CoreDNS is a plugin chain, not a monolith. Order in the Corefile matters — it defines the
request pipeline.

```corefile
.:53 {
    errors
    health {
        lameduck 5s              # fail readiness 5s before shutdown → LB drains first
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure            # 'verified' does an API lookup per pod-IP query (expensive)
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    prometheus :9153             # coredns_dns_request_duration_seconds, cache_hits/misses
    forward . /etc/resolv.conf {
        max_concurrent 1000      # bounds in-flight upstream queries
        prefer_udp
    }
    cache 30 {
        success 9984 30
        denial 9984 5            # cache NXDOMAIN only 5s — search-domain misses churn
    }
    loop                         # detects forwarding loops at startup, refuses to run
    reload                       # picks up ConfigMap changes without restart
    loadbalance                  # shuffles A records in the response
}
```

Resolution inside the `kubernetes` plugin:

- `svc.ns.svc.cluster.local` → **ClusterIP** (one A record).
- Headless service (`clusterIP: None`) → **all ready pod IPs** as A records.
- `pod-ip-a-b-c-d.ns.pod.cluster.local` → the literal IP (useful for StatefulSet peers).
- `_port._tcp.svc.ns.svc.cluster.local` → SRV with port + target.
- Endpoints come from a **watch** on Services/EndpointSlices, so DNS updates are eventually
  consistent with the control plane — typically sub-second, but not atomic with a rollout.

### 1.6 The `ndots:5` problem

A pod's `/etc/resolv.conf`:

```
nameserver 10.96.0.10
search bpi.svc.cluster.local svc.cluster.local cluster.local ec2.internal
options ndots:5
```

`ndots:5` means: **if the queried name contains fewer than 5 dots, try every search domain
first, and only then try the name as-is (absolute).**

Resolving `api.stripe.com` (2 dots) from a pod:

```
1. api.stripe.com.bpi.svc.cluster.local   → NXDOMAIN
2. api.stripe.com.svc.cluster.local       → NXDOMAIN
3. api.stripe.com.cluster.local           → NXDOMAIN
4. api.stripe.com.ec2.internal            → NXDOMAIN
5. api.stripe.com                         → ANSWER          ← 5th attempt
```

And glibc's `getaddrinfo` issues **A and AAAA in parallel** for `AF_UNSPEC`, so that's
**10 DNS queries** to resolve one external hostname. At scale this is the single largest source
of CoreDNS load and p99 latency in Kubernetes.

Why is the default 5? So that a partially-qualified name like `svc.namespace` (1 dot) still
resolves via search domains. It optimizes convenience over external-lookup cost.

**Fixes, in order of preference:**

1. **Fully-qualify external names with a trailing dot** — `api.stripe.com.` — zero dots
   consumed, search list skipped entirely. Note many HTTP clients/TLS stacks mishandle the
   trailing dot in SNI/Host; test it.
2. **Per-pod `dnsConfig`** — lower ndots for pods that mostly talk externally:

   ```yaml
   spec:
     dnsPolicy: ClusterFirst
     dnsConfig:
       options:
         - name: ndots
           value: "2"
         - name: single-request-reopen   # glibc: use separate sockets for A/AAAA (see §1.7)
   ```

3. **CoreDNS `autopath` plugin** — server-side search-path resolution: CoreDNS recognises the
   pod's namespace and answers the *first* query with a CNAME to the correct target, collapsing
   5 round trips into 1. Costs a pod-IP → namespace lookup (needs `pods verified`), so it trades
   CoreDNS CPU for network round trips.
4. **NodeLocal DNSCache** — makes the misses cheap and local (below).

### 1.7 The Linux conntrack UDP race (the "5-second DNS" bug)

**Symptom:** occasional DNS lookups take exactly **5.000s** (or 2.5s, or 10s — glibc's
`RES_TIMEOUT` default is 5s, `attempts:2`). Not slow — *timed out and retried*.

**Root cause:** a race in netfilter's connection tracking during DNAT.

1. glibc sends A and AAAA queries **from the same socket, same source port, back-to-back**
   (`send`/`send` without waiting).
2. Both packets are UDP to `10.96.0.10:53` (kube-dns ClusterIP), which kube-proxy DNATs to a real
   CoreDNS pod IP.
3. Both packets traverse `nf_conntrack` **concurrently on different CPUs**. Each does a lookup
   (miss), creates a tentative conntrack entry, and races to `__nf_conntrack_confirm()`.
4. Only one entry can be inserted for a given tuple. The loser is **silently dropped** and
   `conntrack -S` increments `insert_failed`.
5. The client waits the full resolver timeout, then retries.

Related failure modes: `nf_conntrack: table full, dropping packet` (raise
`net.netfilter.nf_conntrack_max`), and DNAT source-port collisions fixed upstream by
`--random-fully` on the MASQUERADE rule (iptables 1.6.2+, kernel 3.13+).

Kernel fixes landed in 5.0/5.1 (races in `nf_nat_l4proto_unique_tuple` and confirm), but the
insert_failed race can still be observed in mixed-version fleets and with heavy DNAT.

**Mitigations:**

| Mitigation | Mechanism | Trade-off |
|---|---|---|
| `single-request-reopen` (glibc resolv option) | A and AAAA use **different source ports** → different tuples → no race | glibc-only (no effect on musl/Alpine, Go's pure resolver, or Java) |
| `single-request` | A and AAAA sent **sequentially** | Doubles latency for every dual-stack lookup |
| **NodeLocal DNSCache** | Removes DNAT from the hot path entirely | +1 DaemonSet, +cache staleness |
| `use-vc` | Force **TCP** for DNS | TCP conntrack is not subject to this race; higher per-query cost |
| Disable AAAA at the app | One query instead of two | Not always possible; breaks IPv6 |

**NodeLocal DNSCache — why it actually fixes it:**

```
BEFORE:  pod → 10.96.0.10:53 (ClusterIP)  --[iptables DNAT + conntrack]--> CoreDNS pod (maybe remote node)

AFTER:   pod → 169.254.20.10:53 (link-local, on a dummy iface on THIS node)
              └─ node-cache (CoreDNS) listens locally: NO DNAT, NO conntrack for the pod hop
                 ├─ cache hit  → answer immediately (sub-ms)
                 └─ cache miss → upstream to kube-dns over **TCP** (conntrack-safe, connection reused)
```

Properties:
- The link-local address is bound on a dummy interface (`nodelocaldns`) on every node; a NOTRACK
  iptables rule in `raw` prevents conntrack entries for that traffic.
- Upstream to CoreDNS uses **TCP with connection reuse**, sidestepping the UDP race and reducing
  conntrack churn cluster-wide.
- Cuts CoreDNS QPS dramatically (cache hit rate is typically 70–90% given search-domain churn).
- Removes a network hop and the cross-node p99 tail.
- **Caveat:** on node-cache pod restart, in-flight queries fail; run it as a DaemonSet with a
  proper `lameduck`, and keep `forceTCP` on. Also ensure the interface/IP doesn't collide with
  other link-local users (e.g. 169.254.169.254 metadata is different, but some CNIs use 169.254.x).

---

## 2. Certificates, TLS & SSL

### 2.1 What a certificate actually is

An X.509 certificate binds **a public key** to **a set of identities** (SANs), signed by a CA.
"SSL" is dead terminology — everything in production is TLS 1.2 or 1.3.

```
Root CA (in OS/browser trust store, self-signed, offline, 20yr)
   └─ signs → Intermediate CA (online, 5–10yr)
        └─ signs → Leaf / end-entity cert (your domain, 90 days with ACME, max 398d publicly)
```

Fields that cause real incidents:

- **SAN (Subject Alternative Name)** — the *only* field modern clients check. `CN` has been
  ignored by Chrome since 58. A cert without a matching SAN fails even if CN matches.
- **Chain completeness** — servers must send **leaf + intermediates**, never the root. A missing
  intermediate works in browsers (AIA fetching) and fails in Go/Java/curl. Classic
  "works in Chrome, fails in the service mesh."
- **notBefore / notAfter** — clock skew on a node makes a valid cert invalid. Always run NTP.
- **Key usage / EKU** — `serverAuth` vs `clientAuth`. mTLS client certs need `clientAuth`.
- **OCSP stapling** — server fetches its own revocation proof and staples it to the handshake,
  saving the client an OCSP round trip and a privacy leak. `ssl_stapling on;` in nginx.
- **Certificate Transparency** — public CAs log every issuance; monitor CT logs
  (crt.sh, Cert Spotter) to detect mis-issuance for your domains.

### 2.2 TLS 1.3 handshake (1-RTT)

The headline change: the client **guesses** the key-exchange group and sends its key share in the
very first message, so the server can derive keys immediately.

```
Client                                              Server
  │
  │ ClientHello                                          
  │   + supported_versions: TLS1.3
  │   + supported_groups: x25519, secp256r1
  │   + key_share: x25519 pubkey            ← the guess
  │   + server_name (SNI): api.example.com  ← PLAINTEXT
  │   + ALPN: h2, http/1.1
  ├──────────────────────────────────────────────────>
  │                                        ServerHello
  │                                          + key_share (server pubkey)
  │                             ── from here everything is ENCRYPTED ──
  │                                        {EncryptedExtensions}   ← ALPN result, hidden
  │                                        {CertificateRequest}    ← mTLS only
  │                                        {Certificate}           ← cert chain is ENCRYPTED in 1.3
  │                                        {CertificateVerify}     ← proves possession of priv key
  │                                        {Finished}
  │ <──────────────────────────────────────────────────
  │ {Certificate}{CertificateVerify}   ← mTLS only
  │ {Finished}
  │ [Application Data]                ← 1 RTT total
  ├──────────────────────────────────────────────────>
```

TLS 1.3 vs 1.2:

| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Full handshake | 2 RTT | **1 RTT** |
| Resumption | 1 RTT (session ID / ticket) | **0-RTT** (PSK + early data) |
| Key exchange | RSA (no PFS) or DHE/ECDHE | **ECDHE/DHE only — always forward secret** |
| Cipher suites | 300+, many broken (RC4, CBC, export) | **5**, all AEAD (`TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, + 2 CCM) |
| Certificate | plaintext on the wire | encrypted |
| Renegotiation | yes (attack surface) | removed (`key_update` instead) |
| Compression | yes (CRIME) | removed |
| Key derivation | PRF | **HKDF-Extract/Expand** key schedule |

**0-RTT is replay-able.** An attacker can capture and resend early data. Only ever send
**idempotent** requests (GET without side effects) in early data; Envoy/nginx gate this and
set `Early-Data: 1` so the origin can 425 Too Early.

**HelloRetryRequest:** if the client guessed a group the server doesn't support, the server sends
HRR and the handshake becomes 2-RTT. Aligning `supported_groups` (x25519 first) keeps you at 1-RTT.

### 2.3 SNI

`server_name` in the ClientHello lets one IP:443 host many certificates. It is sent **in the
clear** — a passive observer learns which site you're visiting even under TLS 1.3.

- **Virtual hosting**: ALB/nginx/Envoy select the cert *and often the filter chain / backend*
  from SNI, before any HTTP parsing. This is how an L4-ish proxy can route by hostname
  (`ssl_preread` in nginx, `tls_inspector` listener filter in Envoy).
- **SNI ≠ Host header.** They're set independently. A mismatch is a classic bug: correct cert
  served, then a 404 or 421 Misdirected Request from the L7 router. In Go:
  `http.Transport.TLSClientConfig.ServerName` vs `Request.Host`.
- **ECH (Encrypted Client Hello)** — successor to the withdrawn ESNI. Encrypts the whole inner
  ClientHello to a public key published in an `HTTPS`/`SVCB` DNS record, leaving only a generic
  outer SNI visible. Adoption is growing (Cloudflare, Firefox); it also *requires* DNS to be
  trustworthy (DoH/DoT).
- **No SNI** → server falls back to a default cert. Very old clients and some IoT stacks omit
  it; this shows up as "one customer gets the wrong cert."

### 2.4 mTLS

Mutual TLS = the server also demands and verifies a client certificate. Identity becomes
cryptographic instead of network-topological ("zero trust": being inside the VPC proves nothing).

Configuration surface:

```nginx
# nginx server block
ssl_client_certificate /etc/ssl/ca/internal-root.pem;   # CA bundle to verify clients against
ssl_verify_client on;                                    # 'optional' to allow both
ssl_verify_depth 2;                                      # leaf + intermediate
# pass identity to the app
proxy_set_header X-Client-DN   $ssl_client_s_dn;
proxy_set_header X-Client-Verify $ssl_client_verify;
```

```yaml
# Istio: strict mTLS for a namespace + authorization by SPIFFE identity
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: bpi }
spec:
  mtls: { mode: STRICT }            # PERMISSIVE during migration: accept both mTLS and plaintext
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: payments-callers, namespace: bpi }
spec:
  selector: { matchLabels: { app: payments } }
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/bpi/sa/checkout"]   # SPIFFE ID
      to:
        - operation: { methods: ["POST"], paths: ["/v1/charge"] }
```

- **SPIFFE/SVID**: identity is a URI SAN, `spiffe://cluster.local/ns/<ns>/sa/<serviceaccount>`,
  derived from the pod's ServiceAccount token — not its IP.
- **Istio rotation**: istiod is the CA; certs are ~24h and rotated at ~50% lifetime, delivered
  over the **SDS** API to Envoy in-memory (never written to disk, never a Secret).
- **Migration path**: `PERMISSIVE` everywhere → verify `istio_requests_total{connection_security_policy="mutual_tls"}`
  is 100% → flip to `STRICT`. Flipping first causes an instant outage for any un-sidecar'd client.
- **Client-side pitfalls**: revocation (CRL/OCSP) is often unimplemented for internal PKI — rely
  on short lifetimes instead. Load balancers that terminate TLS **break mTLS**; you need TCP
  passthrough or L7 cert forwarding (`XFCC` header) with a trusted-hop boundary.

### 2.5 Certificate lifecycle automation (cert-manager + ACME)

ACME (RFC 8555) proves domain control, then issues. cert-manager models each step as a CRD, which
makes debugging a matter of walking the chain.

```
Ingress (annotation) ──┐
Certificate  ──────────┴─> CertificateRequest ─> Order ─> Challenge ─> Secret (tls.crt/tls.key)
   spec.issuerRef             (one per attempt)   (ACME)   (HTTP-01 / DNS-01)
```

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: letsencrypt-prod }
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform@example.com
    privateKeySecretRef: { name: letsencrypt-prod-account-key }   # ACME account key — back this up
    solvers:
      # Wildcards REQUIRE DNS-01
      - selector: { dnsNames: ["*.example.com"] }
        dns01:
          route53:
            region: us-east-1
            hostedZoneID: Z123456ABCDEF
            # IRSA: SA annotated with an IAM role allowing route53:ChangeResourceRecordSets
      - http01:
          ingress: { ingressClassName: nginx }
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: api-tls, namespace: bpi }
spec:
  secretName: api-tls                 # the Ingress/Gateway references this
  issuerRef: { name: letsencrypt-prod, kind: ClusterIssuer }
  dnsNames: ["api.example.com", "www.example.com"]
  duration: 2160h                     # 90d
  renewBefore: 720h                   # renew at 60d → 30d of runway to fix failures
  privateKey: { algorithm: ECDSA, size: 256, rotationPolicy: Always }
```

Operational realities:

- **HTTP-01** needs port 80 reachable from the internet and a working Ingress path for
  `/.well-known/acme-challenge/`. Breaks behind WAFs, `redirect all → https`, or private ALBs.
- **DNS-01** works for wildcards and private endpoints, but is slow (propagation checks) and needs
  DNS write credentials. Use a **delegated `_acme-challenge` CNAME** to a low-privilege zone so
  cert-manager never gets write access to your production zone.
- **Rate limits (Let's Encrypt):** 50 certs/registered domain/week, 5 duplicate certs/week,
  300 pending orders. Always develop against the **staging** directory; a CrashLooping
  cert-manager can burn the weekly quota in minutes.
- **Renew early.** `renewBefore` of 1/3 lifetime gives 30 days of alerting headroom. Alert on
  `certmanager_certificate_expiration_timestamp_seconds - time() < 21d` **and** on
  `Certificate.status.conditions[Ready]=False`.
- **Also monitor certs you don't control**: ACM (auto-renews only if the domain is validated and
  the cert is in use), third-party API certs, client certs, and the **ACME account key** itself.
- **Cert rotation ≠ reload.** nginx needs `SIGHUP`; Envoy picks up SDS automatically; some apps
  read the cert once at boot — mount the Secret and use a reloader, or you'll serve an expired
  cert from a pod that's been up for 90 days.

---

## 3. Layer 4 vs. Layer 7 Traffic

### 3.1 The core distinction

**L4 forwards bytes; L7 understands messages.** L4 decides once per *connection*; L7 decides once
per *request* — and a single connection carries many requests.

| | **L4 (NLB, HAProxy TCP, IPVS)** | **L7 (ALB, Nginx, Envoy, Traefik)** |
|---|---|---|
| Decision unit | TCP/UDP flow (5-tuple) | HTTP request / gRPC stream |
| Sees | IP, port, TCP flags, (with `tls_inspector`) SNI | Method, path, headers, body, trailers |
| Routing | Target group per listener; hash on 5-tuple | Host/path/header/method/weight, regex, rewrite |
| Source IP | **Preserved** (NLB w/ instance targets) | Replaced; original in `X-Forwarded-For` |
| Retries | None (a TCP reset is fatal to the client) | Per-request retries, hedging, timeouts |
| TLS | Passthrough (mTLS works end-to-end) or terminate | Terminates; re-encrypts to backend if configured |
| Latency | ~µs, no buffering | ~ms, parses + buffers |
| Throughput | Millions of flows, scales to zero-config | CPU-bound on parsing/TLS |
| Idle timeout | NLB: **350s, not configurable** | ALB: 60s default, configurable 1–4000s |
| Use for | gRPC/TCP/UDP, extreme throughput, static IPs, mTLS passthrough, non-HTTP protocols | Anything HTTP where you need routing, canaries, auth, WAF |

**Why gRPC breaks on L4 load balancers:** gRPC is HTTP/2 over a **long-lived** connection. An L4
LB pins that connection to one backend forever, so all requests from a client hit one pod — a
scale-out does nothing. You need either an L7 proxy that balances per-*stream*, or client-side LB
with `round_robin` + a headless service, or periodic `MAX_CONNECTION_AGE` from the server to force
re-resolution.

### 3.2 AWS NLB specifics

- **Flow hash**: (protocol, src IP, src port, dst IP, dst port, TCP seq). Same flow → same target.
- **Cross-zone load balancing is OFF by default** (unlike ALB, where it's on and free). Off means
  a zone with 1 target and a zone with 10 targets get the same share of traffic. Turning it on
  costs inter-AZ data transfer but fixes the imbalance. Know which you want.
- **Static IPs / EIPs per AZ** — the reason to pick NLB for partner allow-listing.
- **Preserves client IP** with instance/IP targets; this means the **target's security group must
  allow the client's IP**, not the LB's. (SG-on-NLB support exists now; before it, NLB traffic
  bypassed SG evaluation for IP targets in surprising ways.)
- **Hairpinning/loopback**: a pod calling the NLB that points back at its own node fails, because
  the source and destination IP are the same after DNAT. Symptom: "works from outside, times out
  from inside." Fix with `externalTrafficPolicy` awareness, or resolve internally to the ClusterIP.
- **`externalTrafficPolicy: Local`** on the Service preserves client IP and avoids a second hop,
  but only nodes running a pod pass health checks — you must spread pods or you get imbalance.
- **350s idle timeout, no keep-alive from the LB.** Long-lived idle connections (DB proxies,
  websockets) get silently reset. Enable TCP keep-alives on the app (`SO_KEEPALIVE`,
  `net.ipv4.tcp_keepalive_time=180`) so packets flow before 350s.

### 3.3 ALB / Nginx / Envoy specifics

- **ALB**: host + path + header + query + source-IP rules, weighted target groups (native
  canary), OIDC auth, WAF integration, HTTP/2 and gRPC target groups. Terminates TLS with ACM
  certs (SNI-based multi-cert). Adds `X-Forwarded-For/-Proto/-Port` and `X-Amzn-Trace-Id`.
- **Nginx**: `upstream` + `keepalive`, `proxy_next_upstream` for retries, `ssl_preread` for
  SNI-based L4 routing in `stream {}`. Config reloads are graceful (`SIGHUP` forks new workers).
- **Envoy**: the mesh data plane; dynamic config via **xDS** (LDS listeners, RDS routes, CDS
  clusters, EDS endpoints, SDS secrets), per-try timeouts, retry budgets, outlier detection,
  and a WASM/Lua extension surface. Everything below in §5 is Envoy.

### 3.4 Keep-alive timeout mismatch → intermittent 502

This is the highest-value debugging pattern in the whole pillar.

**Setup:** the LB keeps a pool of idle TCP connections to each backend and reuses them. The
backend independently decides when to close an idle connection.

**The race:**

```
t=0      LB and backend share an idle keep-alive connection.
t=5.000  Backend's keepAliveTimeout fires → backend sends FIN.
t=5.000  LB, at the same instant, writes a new request onto that connection.
         The FIN and the request cross in flight.
t=5.001  Backend receives data on a closing socket → responds RST.
t=5.001  LB has no response, cannot safely retry (request may be non-idempotent)
         → returns 502 Bad Gateway to the client.
```

**Signature in ALB access logs:**

```
elb_status_code=502  target_status_code=-   received_bytes=0  target_processing_time=-1
```

`target_status_code=-` is the tell: **the target never produced a response.** Compare with a real
application 502 (`target_status_code=502`) or a timeout (`elb_status_code=504`,
`target_processing_time` ≈ idle timeout).

**The rule:**

> **backend idle/keep-alive timeout MUST be strictly greater than the load balancer's idle timeout.**
> Whoever times out first must be the one holding the connection pool — the LB.

Add a margin (5–10s) for clock skew and network delay.

| Component | Setting | Default | Safe value (ALB idle = 60s) |
|---|---|---|---|
| AWS ALB | `idle_timeout.timeout_seconds` | 60 | 60 (baseline) |
| Node.js | `server.keepAliveTimeout` | **5s** (≤ v18), 5s | `65_000` |
| Node.js | `server.headersTimeout` | 60s | `66_000` (must be > keepAliveTimeout) |
| Nginx (as backend) | `keepalive_timeout` | 75s | 75 ✓ |
| Nginx (as proxy) | `proxy_read_timeout` / upstream `keepalive` | 60s / off | 75s / `keepalive 64;` |
| Envoy | `common_http_protocol_options.idle_timeout` | 1h | ≥ 65s |
| Go `net/http` | `Server.IdleTimeout` | falls back to `ReadTimeout`, else none | `65 * time.Second` |
| Gunicorn | `--keep-alive` | **2s** | `75` |
| Tomcat | `connectionTimeout` / `keepAliveTimeout` | 20s | 65000 |
| Spring Boot (Netty) | `server.netty.idle-timeout` | none | 65s |
| HAProxy | `timeout http-keep-alive` | 10s | 75s |

**Nginx as a reverse proxy also needs upstream keep-alive enabled correctly** — the default is
HTTP/1.0 with `Connection: close`, which silently disables pooling:

```nginx
upstream app {
    server app-svc:8080;
    keepalive 64;                 # idle connections retained per worker
    keepalive_timeout 75s;
    keepalive_requests 1000;
}
server {
    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;       # REQUIRED for keep-alive
        proxy_set_header Connection ""; # REQUIRED: clear the inherited 'close'
    }
}
```

Node.js fix:

```js
const server = http.createServer(app);
server.keepAliveTimeout = 65_000;   // > ALB 60s
server.headersTimeout  = 66_000;    // must exceed keepAliveTimeout
server.listen(8080);
```

**Related 502/504 causes to rule out** (don't stop at keep-alive):
- Backend crashed / OOMKilled mid-request → check `kubectl get events`, restart counts.
- Pod terminated without draining: no `preStop: sleep 10` + `terminationGracePeriodSeconds`, so
  the pod dies before it's removed from the LB target group. **Endpoint removal and iptables
  updates are asynchronous** — always sleep before exiting.
- Response headers exceed proxy buffer (`proxy_buffer_size`) — large cookies/JWTs → 502.
- HTTP/2 `GOAWAY` handling, or an ALB with an HTTP/1.1 target group talking to an h2-only server.
- mTLS/cert expiry on the backend leg.

---

## 4. Cloud Networking & SDN

### 4.1 VPC and CIDR design

A VPC is a software-defined L3 domain: private address space, route tables per subnet, and a
distributed virtual router. Nothing is a physical switch; everything is encapsulated and
enforced at the hypervisor.

**Sizing rules:**

- Pick a **/16** per VPC per region (65,536 addresses) unless you know better. You cannot shrink
  a VPC CIDR later; you *can* add secondary CIDRs.
- **Never overlap** CIDRs across VPCs/accounts/on-prem you might ever peer or connect via Transit
  Gateway — peering does not do NAT. Maintain a central IPAM allocation registry from day one.
- AWS reserves **5 IPs in every subnet**: `.0` network, `.1` VPC router, `.2` DNS
  (the "AmazonProvidedDNS" / VPC+2 address), `.3` reserved, and the last address (broadcast).
  A `/28` gives you 11 usable, not 16.
- Size subnets for **Kubernetes pod density**. The AWS VPC CNI assigns a real VPC IP to every pod;
  an m5.large supports 29 pods and burns 29 subnet IPs. A `/24` per AZ is almost always too small
  for EKS.

**Example layout (10.20.0.0/16, 3 AZs):**

```
10.20.0.0/20    public-az-a     (4091 usable)   IGW route, NAT GW, ALB/NLB ENIs
10.20.16.0/20   public-az-b
10.20.32.0/20   public-az-c
10.20.48.0/18   private-app-az-a (16379)        NAT route, EKS nodes + pods
10.20.112.0/18  private-app-az-b
10.20.176.0/18  private-app-az-c
10.20.240.0/22  private-data-az-a               NO internet route, RDS/ElastiCache
10.20.244.0/22  private-data-az-b
10.20.248.0/22  private-data-az-c
100.64.0.0/16   secondary CIDR                  EKS pods only (CGNAT space, saves routable IPs)
```

The `100.64.0.0/10` (RFC 6598 CGNAT) trick: attach it as a **secondary VPC CIDR** and run pods
there via the CNI's custom networking, so pod IPs never consume enterprise-routable address space.

### 4.2 Internet Gateway vs. NAT Gateway

| | **Internet Gateway (IGW)** | **NAT Gateway** |
|---|---|---|
| Direction | Bidirectional (inbound needs a public IP on the resource) | **Outbound only** |
| Placement | One per VPC, attached to the VPC | One per AZ, **lives in a public subnet** |
| Route entry | `0.0.0.0/0 → igw-xxx` in the public subnet's table | `0.0.0.0/0 → nat-xxx` in the private subnet's table |
| Address translation | 1:1 NAT between the private IP and the resource's EIP/public IP | Many-to-one PAT via the NAT GW's EIP |
| Cost | **Free** | **~$0.045/hr + ~$0.045/GB processed** — both directions |
| HA | Fully managed, no SPOF | **Per-AZ; a single NAT GW is an AZ SPOF and incurs cross-AZ charges** |
| Limits | — | 55,000 concurrent connections *per unique destination* |

**A subnet is "public" iff its route table has a route to an IGW.** That's the only definition.

Cost traps:
- One NAT GW for all AZs → every byte from other AZs pays NAT processing **plus** inter-AZ
  transfer. Deploy **one NAT GW per AZ** and route each private subnet to its local one.
- `ErrorPortAllocation` / `IdleTimeoutCount` CloudWatch metrics reveal the 55k-per-destination
  limit — common when all traffic goes to one S3 or partner endpoint.
- NAT GW data processing is often a top-3 line item in an EKS bill because **pulling container
  images and talking to AWS APIs from private subnets goes through it.**

### 4.3 VPC Endpoints — the NAT cost killer

Keep AWS-service traffic on the AWS backbone instead of routing it out through NAT.

**Gateway Endpoints — S3 and DynamoDB only. FREE.**
- Implemented as a **route-table entry** with a prefix list (`pl-xxxx → vpce-xxxx`), not an ENI.
- No hourly charge, no data-processing charge. There is no reason not to have these.
- Only works from inside the VPC (not over VPN/DX/peering, because it's a route, not an address).

**Interface Endpoints (AWS PrivateLink) — almost every other service.**
- Creates an **ENI with a private IP in your subnet** per AZ; private DNS overrides the public
  service hostname to resolve to that ENI.
- Cost: ~$0.01/hr per endpoint per AZ + ~$0.01/GB processed — roughly **4–5× cheaper per GB than
  NAT** and it removes the NAT hourly cost driver.
- Works across VPC peering, Transit Gateway, VPN, and Direct Connect — so on-prem can reach
  AWS services privately.
- Supports **endpoint policies** (IAM-style resource policies) for a data-perimeter control:
  "only my accounts' S3 buckets are reachable from this VPC."

**Break-even math:** an interface endpoint costs ~$7.20/month/AZ. NAT processing is $0.045/GB vs.
endpoint $0.01/GB — a $0.035/GB saving. Break-even is ~**206 GB/month per AZ**. For ECR, S3, CloudWatch
Logs, STS, SSM, Secrets Manager and Kinesis in a busy EKS cluster, you cross that in days.

High-value endpoints for EKS: `s3` (gateway), `ecr.api`, `ecr.dkr`, `logs`, `sts`, `ec2`,
`elasticloadbalancing`, `autoscaling`, `ssm`, `ssmmessages`, `ec2messages`, `secretsmanager`, `kms`.

> **PrivateLink also works the other way:** publish your own service behind an NLB as an
> **Endpoint Service**, and consumers create an interface endpoint in *their* VPC. No peering, no
> CIDR coordination, no overlap problems, unidirectional by construction. This is the standard
> SaaS-in-VPC pattern.

### 4.4 Security Groups (stateful) vs. NACLs (stateless)

| | **Security Group** | **Network ACL** |
|---|---|---|
| Attached to | ENI (instance, pod w/ SG-for-pods, RDS, LB) | **Subnet** |
| State | **Stateful** — return traffic is automatically allowed | **Stateless** — return traffic needs an explicit rule |
| Rules | **Allow only** (implicit deny-all) | **Allow and Deny** |
| Evaluation | **All rules evaluated; any match = allow** (order irrelevant) | **Ordered by rule number; first match wins; stops evaluating** |
| Default | Deny all inbound, allow all outbound | Default NACL: allow all; custom NACL: deny all |
| Reference by | SG ID, CIDR, prefix list | CIDR only |
| Quantity | Multiple SGs per ENI (union of allows) | Exactly one NACL per subnet |
| Use for | **Primary control.** Micro-segmentation, service-to-service | Coarse guardrails, explicit IP denylists, compliance |

**The stateless trap.** If you add a NACL that allows inbound 443, outbound responses leave from
port 443 to the client's **ephemeral port** — you must also allow **outbound 1024–65535**. Miss
this and every connection hangs after the SYN-ACK. Linux ephemeral range is 32768–60999
(`net.ipv4.ip_local_port_range`), but NLB/other clients use 1024–65535, so allow the wide range.

**SG referencing is the superpower**: `allow tcp/5432 from sg-app` — no CIDRs, no re-plumbing when
instances scale or IPs change. Build a chain: `sg-alb → sg-app → sg-db`, each referencing the
previous. This is real micro-segmentation and it survives autoscaling.

**Guidance:** put ~95% of your policy in Security Groups. Use NACLs only for blast-radius
guardrails (e.g. "the data subnet may never reach 0.0.0.0/0") and explicit deny of known-bad IPs,
which SGs cannot express. Debugging a NACL problem is far harder than a SG problem because the
drop is silent and symmetric-looking.

**Reachability Analyzer / VPC Flow Logs** are the tools: Flow Logs show `REJECT` with the ENI, but
**do not tell you whether an SG or a NACL rejected it** — a NACL reject appears on the way in,
an SG reject appears on the ENI. Reachability Analyzer names the exact blocking component.

---

## 5. Service Mesh & East-West Routing

**North-south** = client ↔ cluster (ingress). **East-west** = service ↔ service inside the
cluster. A mesh exists because east-west needs the same features as north-south (mTLS, retries,
timeouts, routing, telemetry) but you don't want to implement them in 40 services in 6 languages.

### 5.1 Sidecar injection

```
kubectl apply Pod
      │
      ▼
kube-apiserver ──> MutatingAdmissionWebhook (istio-sidecar-injector / linkerd-proxy-injector)
      │              triggered by: namespace label istio-injection=enabled
      │                            or pod annotation sidecar.istio.io/inject="true"
      │              mutates the PodSpec:
      │                + initContainer istio-init  → iptables rules (or istio-cni, no init needed)
      │                + container istio-proxy     → Envoy
      ▼
Pod scheduled with 2+ containers sharing one network namespace
```

The `istio-init` container writes iptables rules in the pod's netns:

```
OUTBOUND: all TCP from app  → REDIRECT to 127.0.0.1:15001  (Envoy outbound listener)
INBOUND:  all TCP to pod    → REDIRECT to 127.0.0.1:15006  (Envoy inbound listener)
EXCLUDED: Envoy's own UID (1337) — otherwise infinite loop
          15090 (prom), 15020 (health), 15021 (readiness), plus user excludePorts
```

Operational consequences:

- **`istio-cni`** replaces the privileged init container with a node-level CNI plugin, removing
  `NET_ADMIN` from every pod. Prefer it.
- **Race at startup**: the app may start before Envoy is ready and its first outbound calls fail.
  Fix with `holdApplicationUntilProxyStarts: true` (Istio) or Kubernetes **native sidecars**
  (`initContainers` with `restartPolicy: Always`, 1.29+), which guarantees ordering.
- **Race at shutdown**: the app finishes but Envoy keeps running → the pod never terminates
  (classic for Jobs). Use `EXIT_ON_ZERO_ACTIVE_CONNECTIONS`, or for Jobs call
  `curl -X POST localhost:15020/quitquitquit`.
- **Ambient mode (Istio)** removes the per-pod sidecar entirely: a per-node `ztunnel` DaemonSet
  handles L4 + mTLS, and an optional per-namespace **waypoint proxy** handles L7. Lower memory
  overhead, no pod restarts to enroll, but L7 policy costs an extra hop.
- **Linkerd** uses a purpose-built Rust micro-proxy (`linkerd2-proxy`) instead of Envoy: far
  smaller footprint and simpler, at the cost of Envoy's extensibility.

### 5.2 Envoy filter chains

Envoy's request path is a pipeline of composable filters at three levels.

```
Listener :15006
  └─ Listener filters        (run before any filter chain is chosen)
       ├─ tls_inspector      → peeks at ClientHello: SNI + ALPN
       ├─ http_inspector     → detects HTTP/1 vs HTTP/2
       └─ original_dst       → recovers the pre-DNAT destination
  └─ FilterChainMatch        (select chain by: SNI, ALPN, dst port, src IP, transport protocol)
       └─ Transport socket   → downstream TLS: cert (SDS), mTLS validation, SPIFFE SAN check
       └─ Network filters (L4)
            ├─ envoy.filters.network.rbac        → L4 authz (identity/port), cheap
            ├─ tcp_proxy                          → for opaque TCP: forward to a cluster, done
            └─ http_connection_manager (HCM)      → for HTTP: parse, then run HTTP filters
                 └─ HTTP filters (ordered; router MUST be last)
                      ├─ cors
                      ├─ jwt_authn                → verify JWT, populate metadata
                      ├─ rbac                     → L7 authz on path/method/claims
                      ├─ fault                    → injected delays/aborts (chaos testing)
                      ├─ local_ratelimit / ratelimit (global, via RLS)
                      ├─ ext_authz                → call out to an external authz service
                      ├─ wasm / lua               → custom logic
                      └─ router                   → match route → pick cluster → LB → upstream
                                                     retries, timeouts, mirroring, hedging live HERE
  └─ Cluster (upstream)
       ├─ Endpoints from EDS
       ├─ LB policy: ROUND_ROBIN | LEAST_REQUEST | RING_HASH | MAGLEV | RANDOM
       ├─ circuit_breakers   → connection-pool limits
       ├─ outlier_detection  → eject unhealthy endpoints
       └─ Transport socket   → upstream mTLS
```

Everything is programmed dynamically over **xDS**: LDS (listeners), RDS (routes), CDS (clusters),
EDS (endpoints), SDS (secrets). Istio's control plane (istiod) translates
`VirtualService`/`DestinationRule`/`Gateway` CRDs into xDS. `istioctl proxy-config
{listeners,routes,clusters,endpoints} <pod>` dumps exactly what a sidecar received — this is the
first command in any mesh debug session.

### 5.3 Circuit breaking and outlier detection

Envoy splits what people call "circuit breaking" into two mechanisms. Both matter.

**1. Circuit breakers = connection-pool limits (back-pressure / bulkheads).** They protect the
*caller* from unbounded queueing and prevent one slow dependency from exhausting all threads.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: payments, namespace: bpi }
spec:
  host: payments.bpi.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100          # cap concurrent TCP conns to this upstream
        connectTimeout: 250ms
        tcpKeepalive: { time: 60s, interval: 10s }
      http:
        http1MaxPendingRequests: 10  # queue depth; exceeded → 503 with UO flag, FAST
        http2MaxRequests: 1000       # max concurrent streams
        maxRequestsPerConnection: 0  # 0 = unlimited; set to 1 to disable keep-alive
        maxRetries: 3                # concurrent retries across the whole cluster
        idleTimeout: 60s
```

Exceeding a limit produces an **immediate 503 with response flag `UO` (upstream overflow)** — fail
fast instead of queueing forever. That is the entire point: bounded latency under overload.

**2. Outlier detection = the actual circuit breaker (per-endpoint ejection).**

```yaml
    outlierDetection:
      consecutive5xxErrors: 5        # 5 consecutive 5xx from ONE endpoint...
      consecutiveGatewayErrors: 5    # ...or 502/503/504 specifically
      interval: 10s                  # analysis sweep interval
      baseEjectionTime: 30s          # ejected for 30s × (number of times ejected) — exponential
      maxEjectingPercent: 50         # never eject more than half the pool (prevents self-DoS)
      minHealthPercent: 40           # below this, outlier detection disables itself entirely
```

Flow: endpoint trips the threshold → removed from the LB set → after `baseEjectionTime` it is
returned (half-open probe) → if it fails again, ejection time doubles. This is passive health
checking: no synthetic probes, just observed traffic.

**Guardrails**: `maxEjectingPercent` and `minHealthPercent` exist because a *dependency* outage
makes every endpoint return 5xx, and naive ejection would remove the entire cluster and turn a
partial failure into a total one.

**Pair with retries — carefully.** Retries multiply load exactly when a service is dying.

```yaml
# VirtualService
    retries:
      attempts: 3
      perTryTimeout: 500ms                 # attempts × perTry MUST be < overall timeout
      retryOn: 5xx,reset,connect-failure,retriable-4xx
      retryRemoteLocalities: true
    timeout: 2s                            # hard ceiling for the whole request
```

Rules: only retry **idempotent** operations; always set `perTryTimeout`; cap total time; use a
**retry budget** (Linkerd's model: retries ≤ 20% of base traffic) rather than a fixed count, so
retries can never amplify an outage. Never retry at more than one layer of the stack — 3 retries
at 3 layers is 27× load.

### 5.4 Traffic splitting (weighted routing)

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: checkout, namespace: bpi }
spec:
  host: checkout
  subsets:                            # define WHAT the destinations are
    - name: stable
      labels: { version: v1 }
    - name: canary
      labels: { version: v2 }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: checkout, namespace: bpi }
spec:
  hosts: ["checkout"]
  http:
    # Rule order matters: first match wins. Header-pinned routes go FIRST.
    - match:
        - headers:
            x-canary: { exact: "true" }
      route:
        - destination: { host: checkout, subset: canary }
    - route:                          # default: weighted split
        - destination: { host: checkout, subset: stable }
          weight: 95
        - destination: { host: checkout, subset: canary }
          weight: 5
```

**Weights are per-request, not per-user.** A user making 20 requests will hit the canary at least
once with high probability. For a coherent experience use consistent hashing:

```yaml
  trafficPolicy:
    loadBalancer:
      consistentHash:
        httpHeaderName: x-user-id     # or httpCookie / useSourceIp
```

---

## 6. Progressive Delivery: Canary, Shadow, A/B

These three are frequently conflated. They answer different questions.

| | **Canary** | **Blue/Green** | **Shadow (mirror)** | **A/B test** |
|---|---|---|---|---|
| Question | "Is v2 safe to release?" | "Can I switch atomically?" | "How would v2 behave under real load?" | "Which variant performs better for users?" |
| Traffic to new | 1% → 100%, gradual | 0% then 100% | **100% copied, 0% served** | Fixed split, e.g. 50/50 |
| User impact | Small blast radius | All-at-once | **None** (responses discarded) | Intentional — that's the experiment |
| Success metric | Error rate, latency (technical) | Smoke tests | Latency, errors, diff vs. baseline | Business KPI (conversion, quality) |
| Duration | Minutes–hours | Minutes | Hours–days | Days–weeks (statistical power) |
| Rollback | Shift weight back | Flip the pointer | Delete the mirror | Pick the winner |
| Assignment | Random per request | N/A | N/A | **Sticky per user** |

### 6.1 Automated canary with Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: checkout, namespace: bpi }
spec:
  replicas: 10
  strategy:
    canary:
      canaryService: checkout-canary       # Argo manages the selectors on these
      stableService: checkout-stable
      trafficRouting:
        istio:
          virtualService:
            name: checkout
            routes: ["primary"]
          destinationRule:
            name: checkout
            canarySubsetName: canary
            stableSubsetName: stable
      analysis:                             # runs alongside every step
        templates: [{ templateName: success-rate }, { templateName: latency-p99 }]
        startingStep: 2
        args:
          - name: service
            value: checkout-canary
      steps:
        - setWeight: 5
        - pause: { duration: 5m }           # bake: enough requests for signal
        - setWeight: 20
        - pause: { duration: 10m }
        - analysis:                          # a hard gate
            templates: [{ templateName: error-budget-check }]
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: success-rate, namespace: bpi }
spec:
  args: [{ name: service }]
  metrics:
    - name: success-rate
      interval: 60s
      count: 10
      successCondition: result[0] >= 0.99
      failureLimit: 2                        # 2 consecutive failures → automatic rollback
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(istio_requests_total{
              destination_service=~"{{args.service}}.*",
              response_code!~"5.."}[2m]))
            /
            sum(rate(istio_requests_total{
              destination_service=~"{{args.service}}.*"}[2m]))
```

**The hard part is the metric, not the mechanism.** A 5% canary generates 5% of the traffic, so
low-frequency errors need long bake times to be statistically visible. Compare canary against the
**concurrent stable** (not against yesterday) so diurnal patterns cancel out.

### 6.2 Shadow / mirrored deployments

Send a **copy** of production traffic to a new version. The response is **discarded** — the client
never sees it and never waits for it.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: checkout, namespace: bpi }
spec:
  hosts: ["checkout"]
  http:
    - route:
        - destination: { host: checkout, subset: stable }   # 100% of real traffic
          weight: 100
      mirror:
        host: checkout
        subset: shadow                                       # gets a fire-and-forget copy
      mirrorPercentage: { value: 10.0 }                      # start small; mirroring costs capacity
```

Mechanics:
- Envoy duplicates the request, appends `-shadow` to the `Host`/`Authority` header (so the shadow
  service can detect it), and **ignores the response, including errors and timeouts**.
- The client's latency is unaffected — mirroring is asynchronous.

**Best for:** validating a rewrite (language/framework migration), a database engine change, a
new ML model's latency profile, or a caching layer — anything where you want production traffic
shape without production risk.

**The danger is side effects.** A mirrored request that charges a card, sends an email, publishes
to Kafka, or writes to the primary DB is a production incident with extra steps. Requirements:

1. **Isolate all writes** — shadow gets its own database (a restored snapshot), its own queues,
   its own cache namespace.
2. **Stub or sandbox every downstream** — payment providers, email, SMS, third-party APIs.
3. **Propagate a shadow flag** — check the `-shadow` authority suffix or inject
   `x-shadow-request: true` and enforce read-only mode at the data-access layer.
4. **Capacity-plan it** — mirroring at 100% means running two full production fleets.
5. **Scrub telemetry** — shadow errors must not page anyone or pollute SLO dashboards. Route
   shadow metrics to a separate label/namespace.
6. **Watch for PII duplication** — you now have prod data in a second system with a second
   compliance boundary.

**Traffic replay** is the offline cousin: capture requests (GoReplay, VCR, Envoy tap filter),
store them, replay against a candidate at arbitrary speed, and **diff the responses** against
the recorded baseline. Better for correctness (you get a diff), worse for realism (state drift).

### 6.3 A/B evaluation for models — header- and latency-aware routing

For ML/LLM services, "which version is better" is not answerable from error rates. You need
**deterministic assignment**, **model-specific latency metrics**, and **quality metrics**.

**Header-based, sticky assignment.** The experiment assignment is computed once (edge/gateway/app)
from a stable key, then carried as a header so every hop routes consistently:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: inference, namespace: ml }
spec:
  hosts: ["inference"]
  http:
    # 1. Explicit override — QA and internal dogfooding, highest priority
    - match:
        - headers:
            x-model-override: { exact: "gpt-oss-120b" }
      route: [{ destination: { host: inference, subset: model-b } }]

    # 2. Experiment cohort, assigned upstream from hash(user_id) → stable per user
    - match:
        - headers:
            x-experiment-bucket: { regex: "^(model-b)$" }
      route: [{ destination: { host: inference, subset: model-b } }]

    # 3. Latency-tier routing: long-context requests go to the high-memory pool
    - match:
        - headers:
            x-prompt-tokens-bucket: { exact: "long" }
      route: [{ destination: { host: inference, subset: long-context } }]
      timeout: 120s

    # 4. Default weighted split for unassigned traffic
    - route:
        - destination: { host: inference, subset: model-a }
          weight: 90
        - destination: { host: inference, subset: model-b }
          weight: 10
      timeout: 60s
      retries:
        attempts: 2
        perTryTimeout: 30s
        retryOn: reset,connect-failure,503     # NOT on 5xx from the model itself (expensive replay)
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: inference, namespace: ml }
spec:
  host: inference
  trafficPolicy:
    loadBalancer:
      consistentHash: { httpHeaderName: x-session-id }  # keep a conversation on one replica (KV cache!)
    connectionPool:
      http:
        http1MaxPendingRequests: 4     # GPU queue depth: shed load rather than queue for minutes
        maxRequestsPerConnection: 0
  subsets:
    - name: model-a
      labels: { model: llama-3-70b }
    - name: model-b
      labels: { model: gpt-oss-120b }
    - name: long-context
      labels: { pool: high-mem }
```

**Why consistent hashing matters for LLMs specifically:** vLLM/TGI keep a **KV cache** per
conversation prefix. Routing a follow-up turn to a different replica throws away the prefix cache
and re-computes the whole prompt — a 5–10× TTFT regression. Session affinity is a *performance*
requirement, not just a UX one.

**The metrics that actually matter for token-streaming workloads:**

| Metric | Definition | Why it matters |
|---|---|---|
| **TTFT** (time to first token) | Request sent → first token received | Dominated by **prefill** (prompt length² -ish) and queue wait. This is perceived responsiveness. |
| **TPOT / ITL** (time per output token / inter-token latency) | Steady-state gap between tokens | Dominated by **decode**, memory-bandwidth-bound. Determines reading speed. |
| **E2E latency** | TTFT + TPOT × output_tokens | The only number a non-streaming client sees |
| **Throughput** | tokens/sec/GPU, requests/sec | Batching raises throughput and *raises* TTFT — a direct trade-off |
| **Queue time** | Time before prefill starts | The first thing to explode under load; alert on it |
| **Cost / 1k tokens** | $ per unit of output | The real comparison axis between models |
| **Goodput** | Requests meeting an SLO (e.g. TTFT<1s AND TPOT<50ms) | Better than raw throughput: counts only *useful* work |

**Standard p99 latency alerting is wrong for streaming.** A request that streams for 90 seconds
isn't slow — it's long. Alert on **TTFT p99** and **TPOT p99** separately, never on total duration.

**Quality evaluation, which routing cannot give you:**
- **Online**: A/B on business outcomes — task completion, thumbs-up rate, retry/regeneration rate,
  escalation-to-human rate, conversion. These are the ground truth.
- **Interleaved / side-by-side**: serve both, ask the user to pick (Chatbot-Arena style). Highest
  signal per sample, but only viable in some products.
- **Offline**: golden-set evals, LLM-as-judge with a fixed rubric and a fixed judge model,
  regression suites in CI. Fast and cheap, but correlates imperfectly with real usage.
- **Statistics**: fix the metric and sample size *before* looking; use sequential testing if you
  must peek; define **guardrail metrics** (cost, p99 TTFT, safety-filter trigger rate) that
  auto-abort the experiment regardless of the primary metric.

**A layered rollout for a model change:**

```
1. Offline evals on a golden set                  → catches gross regressions, minutes
2. Shadow at 10% (responses diffed, not served)   → real prompts, real latency, zero risk
3. Canary 1% → 5% → 25%, gated on TTFT/error rate → technical safety
4. A/B 50/50 with sticky assignment, 1–2 weeks    → business quality
5. Ramp to 100%; keep the old model warm for 48h  → instant rollback path
```

---

## 7. Debugging Cheat Sheet

**DNS**

```bash
dig +trace api.example.com                    # full delegation path, root → TLD → authoritative
dig +short api.example.com @1.1.1.1           # what a public resolver sees
dig api.example.com @<authoritative-ns>       # bypass all caches — the source of truth
dig +noall +answer api.example.com | awk '{print $2}'   # actual TTL remaining
dig api.example.com CNAME +short              # is there a hidden alias chain?

# In-cluster
kubectl run -it --rm dnsutils --image=registry.k8s.io/e2e-test-images/jessie-dnsutils:1.3 -- bash
cat /etc/resolv.conf                          # confirm ndots and search domains
dig +search svc.ns                            # exercise the search path
dig svc.ns.svc.cluster.local
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100
kubectl -n kube-system get cm coredns -o yaml
# CoreDNS health
curl -s <coredns-pod-ip>:9153/metrics | grep -E 'coredns_dns_(requests|responses)_total|cache_(hits|misses)'
```

**conntrack / the 5s bug**

```bash
conntrack -S | grep -E 'insert_failed|drop|early_drop'   # insert_failed climbing = the race
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
dmesg | grep -i 'conntrack.*table full'
# Reproduce: look for exactly-5s lookups
for i in $(seq 200); do /usr/bin/time -f %e getent hosts api.example.com; done 2>&1 | sort -rn | head
```

**TLS**

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null
openssl s_client -connect api.example.com:443 -tls1_3 -servername api.example.com </dev/null | grep -E 'Protocol|Cipher'
openssl x509 -in cert.pem -noout -text | grep -A2 'Subject Alternative Name'
openssl x509 -in cert.pem -noout -dates
echo | openssl s_client -connect host:443 -status 2>/dev/null | grep -A5 'OCSP Response'
# mTLS
openssl s_client -connect host:443 -cert client.crt -key client.key -CAfile ca.pem
curl -vk --cert client.crt --key client.key https://host/healthz
# Chain completeness (fails where browsers succeed)
curl -sS --cacert /etc/ssl/certs/ca-certificates.crt https://api.example.com/ -o /dev/null -w '%{http_code}\n'
```

**cert-manager**

```bash
kubectl get certificate,certificaterequest,order,challenge -A
kubectl describe certificate api-tls -n bpi          # walk down the chain until you find the error
kubectl describe challenge -n bpi
kubectl -n cert-manager logs -l app=cert-manager --tail=200 | grep -i error
kubectl get secret api-tls -n bpi -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -dates
```

**502 / keep-alive**

```bash
# ALB access logs in Athena — the diagnostic query
# WHERE elb_status_code='502' AND target_status_code='-'   → keep-alive race
# WHERE elb_status_code='504'                              → backend exceeded idle timeout
aws elbv2 describe-load-balancer-attributes --load-balancer-arn <arn> \
  | jq '.Attributes[] | select(.Key=="idle_timeout.timeout_seconds")'
# Confirm the backend's actual idle behaviour
curl -v -H 'Connection: keep-alive' http://backend:8080/healthz   # look for 'Connection: close'
ss -tanp state established '( dport = :8080 )' | wc -l
```

**AWS networking**

```bash
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-xxx
aws ec2 describe-security-groups --group-ids sg-xxx --query 'SecurityGroups[].IpPermissions'
aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=subnet-xxx
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=vpc-xxx --query 'VpcEndpoints[].[ServiceName,VpcEndpointType,State]' --output table
# Definitive answer to "what is blocking this?"
aws ec2 create-network-insights-path --source eni-A --destination eni-B --protocol tcp --destination-port 443
# NAT cost/limit signals
aws cloudwatch get-metric-statistics --namespace AWS/NATGateway --metric-name ErrorPortAllocation ...
```

**Istio / Envoy**

```bash
istioctl analyze -n bpi                                  # config lint, catches most mistakes
istioctl proxy-status                                    # is every sidecar SYNCED with istiod?
istioctl proxy-config listeners <pod> -n bpi
istioctl proxy-config routes    <pod> -n bpi -o json
istioctl proxy-config clusters  <pod> -n bpi
istioctl proxy-config endpoints <pod> -n bpi             # are there healthy endpoints at all?
istioctl proxy-config secret    <pod> -n bpi             # mTLS cert present and unexpired?
istioctl x describe pod <pod> -n bpi                     # which policies apply to this pod
kubectl logs <pod> -c istio-proxy -n bpi | grep -v ' 200 '
# Envoy admin (from inside the pod)
curl -s localhost:15000/stats | grep -E 'upstream_rq_(pending_overflow|retry|timeout)|circuit_breakers.*open|outlier'
curl -s localhost:15000/clusters | grep -E 'health_flags|cx_active'
curl -s -XPOST localhost:15000/logging?level=debug       # temporarily; it is very loud
```

**Envoy response flags you will actually see in access logs:**

| Flag | Meaning |
|---|---|
| `UO` | Upstream overflow — circuit breaker / connection-pool limit hit |
| `UF` | Upstream connection failure — can't connect (mTLS mismatch, no listener, SG block) |
| `URX` | Upstream retry limit exceeded |
| `UT` | Upstream request timeout |
| `UH` | No healthy upstream — **zero endpoints**, usually a selector/label mismatch |
| `NR` | No route configured — VirtualService doesn't match the request |
| `DC` | Downstream connection termination (client gave up) |
| `RL` | Rate limited |
| `UAEX` | External authorization denied |

---

## Further reading

- RFC 1034/1035 (DNS), RFC 2308 (negative caching), RFC 6891 (EDNS0), RFC 8555 (ACME), RFC 8446 (TLS 1.3), RFC 6598 (CGNAT space)
- CoreDNS plugin docs — `kubernetes`, `autopath`, `cache`, `forward`
- Kubernetes: [Customizing DNS](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/), [NodeLocal DNSCache](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/)
- Envoy docs — Life of a Request; circuit breaking; outlier detection
- Istio — traffic management, security (PeerAuthentication/AuthorizationPolicy), ambient mesh
- Argo Rollouts — canary strategy and AnalysisTemplates
- AWS — VPC Endpoints, ELB idle timeouts, Reachability Analyzer, VPC Flow Logs
