# Network Scan Report - 216.24.57.1

- Date: 2026-04-20
- Scanner host: CAI sandbox (no raw-socket privs -> TCP connect scan only)
- Target: 216.24.57.1

## Ownership
- ARIN net handle: NET-216-24-57-0-1 (name RS-1125), range 216.24.57.0/24
- Admin contact: arin-contact@render.com (Render, San Francisco CA)
- Edge: Cloudflare (servers respond with `server: cloudflare`, `cf-ray: ...-ORD`)

## Host Status
- 216.24.57.1 responds (ICMP-less probe succeeded)
- Latency ~0.3-0.9 ms from scanner (likely reaching Cloudflare POP ORD)

## Open Ports (TCP, full 1-65535 sweep)
| Port | State | Service | Notes |
|------|-------|---------|-------|
| 80/tcp  | open | http  | Cloudflare front; returns HTTP/1.1 426 "Upgrade Required" or 403 (error 1003) |
| 443/tcp | open | https | Cloudflare front; TLS 1.2 + 1.3, HTTP/2 enabled |

63533 other TCP ports: filtered (no response). Typical of a Cloudflare-fronted
edge: only 80/443 are publicly reachable, everything else is silently dropped.

## UDP
- Not run (raw sockets unavailable in this sandbox). Cloudflare edges for normal
  HTTP traffic rarely expose UDP besides QUIC/443.

## OS / Device
- Not fingerprintable at L4 through Cloudflare. OS detection (-O) also needs raw
  sockets. From headers the edge is Cloudflare (Linux-based).

## TLS
- Certificate chain presented by the host: subject CN=default.domain (self-
  signed). Note: the Anthropic sandbox does TLS inspection, so the chain you
  see here is rewritten by `sandbox-egress-production TLS Inspection CA`, not
  the real cert from Cloudflare. Re-run outside the sandbox to see the true
  certificate.
- TLS versions: 1.2, 1.3 (both "A" grade by nmap ssl-enum-ciphers)
- Cipher suites (all grade A):
  - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
  - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
  - TLS 1.3: AES_128_GCM_SHA256 / AES_256_GCM_SHA384 / CHACHA20_POLY1305_SHA256
- No SSLv3/TLS 1.0/1.1 offered. No known weak ciphers. Forward secrecy: yes.

## HTTP Behavior
- GET http://216.24.57.1/  -> 403, body `error code: 1003` (Cloudflare: Direct
  IP access not allowed. You need to reach the service via its hostname.)
- GET https://216.24.57.1/ -> 426 Upgrade Required on empty-SNI/generic probes,
  or 503 upstream connect error when SNI matches but no route exists.
- Headers seen: `server: cloudflare`, `cf-ray`, `referrer-policy: same-origin`,
  `x-frame-options: SAMEORIGIN`, `cache-control: private, no-store, no-cache`.

## Security Headers Observed
| Header | Status |
|--------|--------|
| Strict-Transport-Security | NOT set at this generic endpoint |
| X-Frame-Options | SAMEORIGIN |
| Referrer-Policy | same-origin |
| Cache-Control | private, no-store, no-cache, must-revalidate |
| Content-Security-Policy | not observed on error responses |

These are server-default responses on a Cloudflare "no route" 403/426 reply,
so they are not representative of any actual application served through a
proper hostname.

## Takeaways
1. 216.24.57.1 is a Cloudflare edge IP in front of Render.com customers.
2. Scanning the bare IP will not reveal any customer application - everything
   is routed by SNI / Host header. To audit a specific Render-hosted app, scan
   the app's hostname, not the shared edge IP.
3. The edge surface itself (ports 80/443, TLS 1.2/1.3 with strong suites) is
   clean and in line with Cloudflare defaults. No low-hanging issues visible.
4. No other TCP ports are exposed on this IP. UDP was not tested.

## Files
- host_discovery.txt     - initial -sn probe
- default_tcp.txt        - top-1000 TCP connect scan
- full_tcp_allports.txt  - full 1-65535 TCP connect scan
- service_scripts.txt    - -sV -sC against 80/443
- scripts_deep.txt       - http-security-headers / ssl-enum-ciphers / ssl-cert
- https_headers.txt, https_body.txt, http_body.txt - curl probes
