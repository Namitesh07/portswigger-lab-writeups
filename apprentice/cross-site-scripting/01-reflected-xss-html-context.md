[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# Reflected XSS into HTML context with nothing encoded

[Original lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded) · **Apprentice**

A search page often repeats my search term above the results. If I search for the name of an HTML tag, I expect to see the angle brackets and the tag name exactly as I typed them.

## What the lab showed

In this lab, the search page included the search term in the HTML it sent back. The pop-up that completed the exercise showed that the browser had executed JavaScript in the context of the page.

I found it useful to separate two observations.

| Observation | What it established |
| --- | --- |
| The search term appeared in the response to the same request. | The application reflected the input. A search page can do this safely. |
| The browser ran JavaScript from the reflected input. | The way the page included that input allowed cross-site scripting. |

## Why it happened

The application put the search term between HTML tags without encoding characters that have a special meaning in HTML. When the browser parsed the response, it could treat part of the search term as page markup.

This reminded me of the [SQL injection lab on product filters](../sql-injection/01-retrieving-hidden-data.md). There, the database interpreted user input as part of a query. Here, the browser interpreted user input as part of a page. The difference tells me where the fix belongs.

## How I’d prevent it

I’d render the search term through a template with HTML auto-escaping enabled. In this part of the page, the template should encode a literal `<` as `&lt;` in the response. The reader still sees `<` on screen.

## How I’d test the fix

I’d use the harmless search term `How does <em> work?` and check the results heading in two ways.

- Its visible text should include the entire question, including both angle brackets.
- The browser should create no new `em` element from the search term.

The first check catches a fix that simply deletes characters. The second checks that the browser treats the question as text.

## What I’ll remember

Seeing my input appear on a page is only the first clue. The question I’ll ask next is **how the browser interprets it where it appears**.

[OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
