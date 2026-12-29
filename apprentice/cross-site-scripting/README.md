[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/cross-site-scripting)

# Cross-site scripting (XSS)

**Apprentice**

In the [WebSocket chat lab](../websockets-vulnerabilities/01-manipulating-websocket-messages.md), a customer’s message reached a support agent’s browser. These labs helped me understand how the same piece of text can behave differently in a heading, a form field, a link or a script.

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

## What I learned

The clearest lesson for me came from comparing three uses of the same search term. The results heading needs text, the form needs an attribute value, and the tracker may only need to record that a search happened.

The comment labs added another question. Who reads this value later? A saved comment can appear safely in the author’s view and still cause trouble if another page handles it differently. I’d include the reader’s view in a regression test and check both what appears on screen and what the browser does when a link is followed.

[OWASP guide to preventing cross-site scripting](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

## Portfolio summary

I learned to trace user input through HTML, URLs and JavaScript to understand how the browser interprets it. I’d use text-only rendering, validate link destinations and keep user data out of executable code.
