[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/clickjacking)

# Clickjacking

**Apprentice**

A click can reach a genuine button while the user believes they’re choosing something else. I’m looking at what the browser lets other sites display around sensitive controls and how applications can restrict that.

## Writeups

- [Basic clickjacking with CSRF token protection](01-basic-clickjacking-with-csrf-token-protection.md)

## What I learned

The [CSRF lab](../cross-site-request-forgery/README.md) made me think about how the server checks a request. Clickjacking added a question about the page that came before it. Could someone else control what the user sees when they make that request?
