[← All topics](../../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/websockets)

# WebSockets Vulnerabilities

**Practitioner** · 0 of 2 writeups published

A live chat starts with an HTTP handshake. Once the WebSocket connection opens, the browser and server can exchange messages over that same connection. I want to understand what the server checks when it accepts the connection and what it still needs to check with each message.

## Lab index

| # | Academy lab | My writeup |
| --- | --- | --- |
| 01 | [Manipulating the WebSocket handshake to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities) | Pending |
| 02 | [Cross-site WebSocket hijacking](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab) | Pending |

## What I’m looking for

In Burp Suite, I’ll compare the handshake with the messages that follow it. The question I’ll keep in mind is whether the server can tell which site opened the connection and which actions the signed-in user is allowed to perform.
