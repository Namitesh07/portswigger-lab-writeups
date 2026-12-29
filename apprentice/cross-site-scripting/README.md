[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/cross-site-scripting)

# Cross-site scripting (XSS)

**Apprentice**

In the [WebSocket chat lab](../websockets-vulnerabilities/01-manipulating-websocket-messages.md), a message from one person reached another person’s browser. The part I want to understand better is how a browser decides whether to display a value as text or interpret it as part of the page.

## Writeups

- [Reflected XSS into HTML context with nothing encoded](01-reflected-xss-html-context.md)
- [Stored XSS into HTML context with nothing encoded](02-stored-xss-html-context.md)
- [DOM XSS in `document.write` sink using source `location.search`](03-dom-xss-document-write-location-search.md)
- [DOM XSS in `innerHTML` sink using source `location.search`](04-dom-xss-innerhtml-location-search.md)
- [DOM XSS in jQuery anchor `href` attribute sink using `location.search` source](05-dom-xss-jquery-href-location-search.md)
- [DOM XSS in jQuery selector sink using a `hashchange` event](06-dom-xss-jquery-selector-hashchange.md)
- [Reflected XSS into attribute with angle brackets HTML-encoded](07-reflected-xss-attribute-angle-brackets-encoded.md)
- [Stored XSS into anchor `href` attribute with double quotes HTML-encoded](08-stored-xss-anchor-href-double-quotes-encoded.md)
- [Reflected XSS into a JavaScript string with angle brackets HTML encoded](09-reflected-xss-javascript-string.md)

## What I’m looking for

I’ll follow a value from the original input to the point where it appears on the page. A product name might appear in a heading, an HTML attribute or a script. Each context has different rules for handling the same text safely.

[OWASP guide to preventing cross-site scripting](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
