# PortSwigger Lab Writeups

[![Web Security Academy](https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-FF6633?style=flat-square)](https://portswigger.net/web-security)
![Burp Suite](https://img.shields.io/badge/Tool-Burp%20Suite-243447?style=flat-square)
![Apprentice learning path complete](https://img.shields.io/badge/Apprentice%20learning%20path-Complete-218349?style=flat-square)

[Apprentice labs](apprentice/) · [Practitioner labs](practitioner/)

## Path Traversal

| # | My writeup | PortSwigger |
| --- | --- | --- |
| 01 | [Absolute path bypass](practitioner/path-traversal/01-absolute-path-bypass.md) | [Open lab](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass) |
| 02 | [Non-recursive filtering of traversal sequences](practitioner/path-traversal/02-non-recursive-filtering.md) | [Open lab](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively) |
| 03 | [Extra URL decoding after validation](practitioner/path-traversal/03-superfluous-url-decode.md) | [Open lab](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode) |
| 04 | [Validation of the start of a path](practitioner/path-traversal/04-validation-of-start-of-path.md) | [Open lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path) |
| 05 | [File extension validation and the null byte bypass](practitioner/path-traversal/05-file-extension-null-byte-bypass.md) | [Open lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass) |

## WebSockets Vulnerabilities

### Apprentice

| # | My writeup | PortSwigger |
| --- | --- | --- |
| 01 | [Manipulating WebSocket messages to exploit vulnerabilities](apprentice/websockets-vulnerabilities/01-manipulating-websocket-messages.md) | [Open lab](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities) |

### Practitioner

| # | Academy lab | My writeup |
| --- | --- | --- |
| 01 | [Manipulating the WebSocket handshake to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities) | Pending |
| 02 | [Cross-site WebSocket hijacking](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab) | Pending |

## Apprentice labs

| Topic | Writeups published | Status |
| --- | --- | --- |
| [WebSockets Vulnerabilities](apprentice/websockets-vulnerabilities/) | 1 / 1 | Completed |

## Practitioner labs

| Topic | Writeups published | Status |
| --- | :---: | --- |
| [Path Traversal](practitioner/path-traversal/) | 5 / 5 | Completed |
| [WebSockets Vulnerabilities](practitioner/websockets-vulnerabilities/) | 0 / 2 | In progress |

## My learning journey

I started learning Burp Suite in December 2026 and completed the Apprentice learning path in PortSwigger’s Web Security Academy. I’m working through additional Apprentice labs alongside the Practitioner topics. I found SSRF, access control and authentication especially tricky. Walkthroughs helped me get unstuck, but I still wanted to be able to explain why a solution worked in my own words.

That’s what I’m practising here. For each lab I’ll write down what I expected, what I saw in Burp Suite and which observation changed my mind.

[Writeup template](templates/lab.md) · [Academy lab catalogue](https://portswigger.net/web-security/all-labs) · [Namitesh Pandey](https://github.com/Namitesh07)
