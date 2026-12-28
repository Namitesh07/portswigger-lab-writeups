[← All writeups](../../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/websockets)

# WebSockets Vulnerabilities

**Practitioner**

A live chat starts with an HTTP handshake. Once the connection opens, the browser and server can both send messages. I’m interested in where the server checks who opened the connection and how it decides which actions that person may take.

For a look at how a chat message reaches the person reading it, see my [Apprentice writeup on WebSocket messages](../../apprentice/websockets-vulnerabilities/01-manipulating-websocket-messages.md).
