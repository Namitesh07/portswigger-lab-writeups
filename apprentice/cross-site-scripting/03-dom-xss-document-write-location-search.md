[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# DOM XSS in `document.write` sink using source `location.search`

[Original lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink) · **Apprentice**

The [reflected XSS lab](01-reflected-xss-html-context.md) and this one both involved a search box. What changed was where the search term became part of the page. Here, even the code that tracked searches could change what the browser displayed.

## What the lab showed

The search tracker read a value from the page URL and used it to build HTML in the browser. The lab’s pop-up confirmed that JavaScript could run in the page through that tracking code.

Two terms from the lab title helped me understand how that happened.

| Term | Role in this lab |
| --- | --- |
| Source | `location.search` supplied the query string from the page URL. |
| Sink | `document.write()` passed the generated string to the browser’s HTML parser. |

## Why it happened

The tracker needed the search term as data. By putting it into a string of HTML, the tracker let the browser interpret part of that data as markup.

The distinction I’ll remember is between the **HTML response** and the **live DOM**. The response shows what the server sent. The DOM is the browser’s current representation of the page, which JavaScript can change after the response arrives. Reading the response alone would leave out the tracker’s changes.

## How I’d prevent it

I’d remove `document.write()` from the tracker. The application can send a tracking request without adding any HTML to the page. I’d start with a fixed, same-origin tracking URL and use `url.searchParams.set()` to assign the search term as a single query parameter.

## How I’d test the fix

I’d use the harmless search term `Arts & Crafts` and check two things.

- The tracking endpoint should receive the complete phrase as one value, including the ampersand.
- The tracker should add no elements to the page. The search results themselves should still display normally.

That checks both jobs separately. The application can record a search without giving the tracker a role in rendering the results.

## What I’ll remember

In the [stored XSS lab](02-stored-xss-html-context.md), I asked when a saved comment reached the reader. This lab added another question for me. **Which part of the application turned the data into HTML?**

[MDN · Document.write()](https://developer.mozilla.org/en-US/docs/Web/API/Document/write) · [MDN · URLSearchParams.set()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/set)
