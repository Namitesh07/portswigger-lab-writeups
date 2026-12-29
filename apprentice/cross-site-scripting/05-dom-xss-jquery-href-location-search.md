[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

[Original lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink) · **Apprentice**

A link can still say **Back** even when its destination has changed. That small detail connects this feedback form to the [previous lab on `innerHTML`](04-dom-xss-innerhtml-location-search.md). Both pages read data from the URL, but they used it for different jobs.

## What the lab showed

The feedback page used jQuery to find the Back link and set its `href` attribute using a value from the URL’s query string, `location.search`. The lab demonstrated that following the link could run JavaScript in the page.

The timing helped me understand the difference between the two labs.

| | Search results | Feedback form |
| --- | --- | --- |
| Where the value went | An element’s `innerHTML` | A link’s `href` |
| How the browser used it | Parsed it as HTML | Interpreted it as a URL |
| When the effect appeared | When the page displayed the results | When the user followed the link |

## Why it happened

The page let the query string decide where the Back link would go. jQuery’s `.attr()` method set the attribute, leaving the choice of acceptable destinations to the application.

In the search lab, I could use `textContent` to display the search term safely. Here, changing the link’s text would leave the destination untouched. The application needed a rule for which URLs the link could use.

## How I’d prevent it

If the link always goes home, I’d put that destination directly in the page template. If the form needs several return destinations, I’d let it accept a short name and look up the corresponding path in a fixed list.

Here’s a small example using two illustrative routes.

```js
const returnPaths = new Map([
  ["home", "/"],
  ["help", "/help"],
]);

function returnPathFor(pageName) {
  return returnPaths.get(pageName) ?? "/";
}
```

I’d use the function’s return value for the link’s `href`. The application supplies every possible path, including the fallback.

## How I’d test the fix

| Input | Expected destination | Reason |
| --- | --- | --- |
| `help` | `/help` | The form recognises the page name. |
| Missing value | `/` | The link still works when someone opens the form directly. |
| `/help` | `/` | A raw path falls back to home, even when it looks familiar. |

The last case is the one I’d keep in a regression test. It checks that the application still makes the decision about where the link goes.

## What I’ll remember

The source stayed the same across these DOM XSS labs. The fix changed with the job the browser was doing. For a link, I’ll check both **what the reader sees** and **what the browser does when they click**.

[jQuery · .attr()](https://api.jquery.com/attr/) · [OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
