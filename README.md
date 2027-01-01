# Security Advisories

Public security advisories and coordinated vulnerability disclosures reported by **Efe KIRBAŞ** ([efek.me](https://efek.me)).

Each directory contains a structured advisory with technical details, impact, remediation guidance, disclosure timeline, and official references. Full long-form writeups with screenshots and walkthroughs are published on [efek.me/blog](https://efek.me/blog).

## Published CVEs (2026)

| CVE | Vendor | Product | Vulnerability | CWE | CVSS | Advisory | Writeup |
|---|---|---|---|---|---|---|---|
| [CVE-2026-16272](https://www.cve.org/CVERecord?id=CVE-2026-16272) | PayTR | WHMCS iFrame API | Client IP Spoofing via Untrusted HTTP Headers | CWE-348 | 9.1 (Critical) | [Advisory](./advisories/2026/CVE-2026-16272/README.md) | [efek.me](https://efek.me/blog/paytr-whmcs-payment-gateway-vulnerabilities) |
| [CVE-2026-16037](https://www.cve.org/CVERecord?id=CVE-2026-16037) | PayTR | WHMCS iFrame API | Callback Authentication Bypass via Timing Attack | CWE-208 | 7.5 (High) | [Advisory](./advisories/2026/CVE-2026-16037/README.md) | [efek.me](https://efek.me/blog/paytr-whmcs-payment-gateway-vulnerabilities) |
| [CVE-2026-16025](https://www.cve.org/CVERecord?id=CVE-2026-16025) | PayTR | WHMCS iFrame API | Improper Payment Amount Validation | CWE-1284 | 7.5 (High) | [Advisory](./advisories/2026/CVE-2026-16025/README.md) | [efek.me](https://efek.me/blog/paytr-whmcs-payment-gateway-vulnerabilities) |
| [CVE-2026-80443](https://www.cve.org/CVERecord?id=CVE-2026-80443) | HAVELSAN | Sef AI Platform | Insecure TLS Certificate Validation in API Tool Runner | CWE-295 | 7.4 (High) | [Advisory](./advisories/2026/CVE-2026-80443/README.md) | [efek.me](https://efek.me/blog/havelsan-liman-and-sef-vulnerabilities) |
| [CVE-2026-124465](https://www.cve.org/CVERecord?id=CVE-2026-124465) | Trendyol | kafka-konsumer | Denial of Service via Batch Consumer Panic | CWE-617 | 7.1 (High) | [Advisory](./advisories/2026/CVE-2026-124465/README.md) | [GHSA](https://github.com/Trendyol/kafka-konsumer/security/advisories/GHSA-jjgw-p88q-qrxr) |
| [CVE-2026-77707](https://www.cve.org/CVERecord?id=CVE-2026-77707) | HAVELSAN | Liman Render Engine | TLS Certificate Verification Bypass in Keycloak Flow | CWE-295 | 5.9 (Medium) | [Advisory](./advisories/2026/CVE-2026-77707/README.md) | [efek.me](https://efek.me/blog/havelsan-liman-and-sef-vulnerabilities) |
| [CVE-2026-77703](https://www.cve.org/CVERecord?id=CVE-2026-77703) | HAVELSAN | Liman Render Engine | Strict SSH Host Key Verification Bypass | CWE-322 | 5.9 (Medium) | [Advisory](./advisories/2026/CVE-2026-77703/README.md) | [efek.me](https://efek.me/blog/havelsan-liman-and-sef-vulnerabilities) |
| [CVE-2026-134553](https://www.cve.org/CVERecord?id=CVE-2026-134553) | Wiro AI | `@wiro-ai/wiro-mcp` | Unrestricted URL Fetch / SSRF in `upload_file` | CWE-918 | 5.3 (Medium) | [Advisory](./advisories/2026/CVE-2026-134553/README.md) | [efek.me](https://efek.me/blog/wiro-ai-mcp-server-side-request-forgery) |

## Non-CVE Disclosures (2026)

| Date | Vendor | Product | Vulnerability | Status | Advisory | Writeup |
|---|---|---|---|---|---|---|
| 2026-06-12 | xAI | Grok Web UI | HTML & Inline CSS Injection | Patched | [Advisory](./advisories/2026/grok-web-ui-html-injection/README.md) | [efek.me](https://efek.me/blog/grok-web-ui-html-injection-vulnerability) |

## Coordinated Disclosure Policy

All vulnerabilities listed in this repository were reported privately to the respective vendors or maintainers first under coordinated disclosure and published only after remediation or vendor confirmation.

## Contact

- Website: [efek.me](https://efek.me)
- Contact form: [efek.me/#contact](https://efek.me/#contact)
- Security contact: [efek.me/.well-known/security.txt](https://efek.me/.well-known/security.txt)
