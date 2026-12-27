[← WebSockets Vulnerabilities](README.md) · [All topics](../../README.md)

# Manipulating WebSocket messages to exploit vulnerabilities

**Lab 01 · Apprentice · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities)

In the shop’s live chat, a customer sends a message and a support agent sees it almost immediately. The interesting part of this lab was that the result appeared in the **agent’s browser**, on the other side of the conversation.

## What I expected

If I ask support how to display an HTML tag on a product page, I expect the agent to see the tag exactly as I typed it. The chat window should treat the whole message as text.

## What the lab showed

I completed the lab by triggering the required pop-up in the simulated support agent’s browser. That demonstrated cross-site scripting (XSS). Content from a customer’s message could run as JavaScript in the agent’s view.

The pop-up confirmed script execution in that view. It didn’t establish that any private data had been read or that the message would run again if the conversation was reopened.

## Why it happened

The WebSocket carried the message between the two chat clients. The problem arose when the receiving page interpreted customer-controlled content as part of the page.

A message can have exactly the structure the server expects and still contain text that a browser could interpret as HTML. That’s why I’d check two things separately.

| Where | What I’d check |
| --- | --- |
| Server | Does the incoming message have the expected fields, types and size? |
| Agent’s chat window | Does the browser display the message as literal text? |

## How I’d prevent it

For a plain-text chat, I’d validate each message on the server and use `textContent` to display the message body in the browser. I’d use the same rendering code for live messages and chat history so the two views handle text consistently.

## Regression test I’d add

I’d send the harmless message `How do I use <strong>bold</strong>?` in a test conversation. Both participants should see the angle brackets and the tag names. I’d also check that the message created no `strong` element in the page, then repeat the check after reopening the conversation.

## What I’ll remember

The next time I review a chat feature, I’ll follow one message all the way to the person who reads it. A successful delivery tells me the message arrived. I still need to know how the receiving browser displayed it.

[OWASP · WebSocket security](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) · [OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
