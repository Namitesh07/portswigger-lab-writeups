[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# Reflected XSS into a JavaScript string with angle brackets HTML encoded

[Original lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded) · **Apprentice**

A search for `O'Reilly books` contains no angle brackets. It still contains a character that can have a special meaning in JavaScript. That example helped me understand why the search tracker needed a different safeguard from the results heading.

## What the lab showed

The server included the search term in a JavaScript string in the response. The tracker used that string when the page loaded. The pop-up that completed the exercise showed that the browser could execute JavaScript supplied through the search term.

I’d seen the same search feature in different settings across these labs. The useful comparison for me was where the term ended up.

| Where the term appeared | What the browser interpreted |
| --- | --- |
| [Results heading](01-reflected-xss-html-context.md) | Text between HTML tags |
| [Search field](07-reflected-xss-attribute-angle-brackets-encoded.md) | A quoted HTML attribute value |
| Search tracker | A string inside JavaScript source code |

## Why it happened

The application encoded angle brackets for HTML. Inside the script, the JavaScript parser still had to decide where the string ended. It gives quotes and backslashes their own meaning.

An apostrophe in a book search is ordinary punctuation. If the server builds JavaScript by inserting that search term directly into the source, the same apostrophe can change how the browser reads the program. The lab demonstrated the security impact of that mistake.

## How I’d prevent it

I’d first ask whether the tracker needs the search text at all. If the goal is to count searches, recording a search event is enough.

If the tracker needs the term, I’d keep the script fixed and read the value at runtime. This example prepares a structured event without sending it anywhere.

```js
function searchEvent(queryString) {
  const term = new URLSearchParams(queryString).get("search");
  if (term === null) return null;
  return { type: "search", term };
}
```

The term is now a value in an object. If an analytics dashboard later displays it, I’d render it as plain text there too.

## How I’d test the fix

I’d check that the tracker preserves ordinary punctuation and handles a page with no search.

| Case | Expected result |
| --- | --- |
| `O'Reilly books` | The apostrophe stays in the term. |
| `Arts & Crafts` | The complete phrase arrives as one value. |
| `5 < 10` | The event contains the literal comparison. |
| No search parameter | The function returns `null`. |

I’d also compare the tracking script in the responses for different searches. Its source should stay identical even when the event data changes.

## What I’ll remember

The search term can appear in several places on one page. **Which part of the browser reads each copy?** That’s the question I’ll ask before choosing how to handle the value.

[OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) · [MDN · URLSearchParams.get()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/get)
