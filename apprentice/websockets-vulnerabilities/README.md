[← All topics](../../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/websockets)

# WebSockets Vulnerabilities

**Apprentice · Completed** · 1 of 1 writeups published

In this live chat lab, I followed a customer’s message from the WebSocket connection to the support agent’s browser. I wanted to understand how a chat message could change what happened on someone else’s page.

## Lab index

| # | Academy lab | My writeup |
| --- | --- | --- |
| 01 | [Manipulating WebSocket messages to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities) | [Read writeup](01-manipulating-websocket-messages.md) |

## What I learned

The most useful question for me was who would read the message. A customer can see ordinary text in one chat window while the agent’s page handles the same content differently. That’s why I’d include both participants in a regression test.

I’d also check the live conversation and the saved transcript separately. Even if the live view handles text correctly, a different part of the application might render the transcript later. A harmless formatting tag makes that difference easy to spot.

## Portfolio summary

I learned how a WebSocket chat message could trigger cross-site scripting in a support agent’s browser. I would validate each message on the server and display its contents as plain text in the chat window.
