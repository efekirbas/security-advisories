# Grok Web UI: HTML & Inline CSS Injection (Non-CVE Disclosure)

> Full technical writeup (with PoC video): [efek.me/blog/grok-web-ui-html-injection-vulnerability](https://efek.me/blog/grok-web-ui-html-injection-vulnerability)

| Field | Value |
|---|---|
| **Identifier** | Non-CVE Responsible Disclosure |
| **Vendor** | xAI |
| **Product** | Grok Web UI ([grok.com](https://grok.com)) |
| **Weakness** | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) / HTML & Inline CSS Injection |
| **Discovery Date** | 2026-06-12 |
| **Researcher** | Efe KIRBAŞ |
| **Status** | Patched |

## Summary

When pasting raw HTML containing inline `<style>`, `@keyframes`, `position: fixed`, and `<img>` elements into the Grok Web UI prompt input on `grok.com`, the frontend rendered structural HTML and inline CSS directly onto the chat interface instead of escaping them as plain text.

## Technical Details

Even with `<script>` tags and inline JS event handlers stripped, permitting unescaped structural HTML and arbitrary inline CSS inside chat messages enabled:

1. **Viewport breakout:** `position: fixed; inset: 0; z-index: 99999;` allowed injected elements to escape the message container and cover the full browser viewport (`100vw x 100vh`) above native navigation, prompt inputs, and account controls.
2. **Inline stylesheet injection:** `<style>` tags with `@keyframes` animations executed directly in the active chat document.
3. **External image fetches:** Injected `<img>` tags loaded assets from arbitrary third-party domains, exposing client IP, `Referer`, and `User-Agent` headers.

## Impact

- Full-screen UI overlays capable of rendering convincing fake sign-in/session-expired modals (phishing overlays) via shared chats or indirect prompt injection.
- Transparent clickjacking layers over native UI actions.
- Client-side UI denial of service blocking normal chat controls until reload.

## Remediation

Subsequent frontend updates resolved the issue by escaping raw HTML tags in rendered messages and stripping `<style>` tags and layout-breaking CSS properties (`position: fixed`, viewport overlays, arbitrary `z-index`).

## Disclosure Timeline

| Date & Time | Event |
|---|---|
| 2026-06-12 06:20 | Discovered and reported with PoC to the Grok development team |
| 2026-06-12 07:38 | Acknowledged by Grok web team developer (`grokwebdev`) |
| Post-disclosure | Frontend updated to escape structural HTML tags and strip layout-breaking styles |
| 2026-10-14 | Public writeup published on efek.me |

## References

- [Full Writeup & PoC Video on efek.me](https://efek.me/blog/grok-web-ui-html-injection-vulnerability)
