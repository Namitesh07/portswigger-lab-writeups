[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# Stored XSS into anchor `href` attribute with double quotes HTML-encoded

[Original lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded) · **Apprentice**

When I click a commenter’s name on a blog, I expect to visit their website. In this lab, the name looked like an ordinary link, but clicking it ran JavaScript in the blog page.

## What the lab showed

The blog saved the website address with the comment. When a reader opened the post later, the blog used that address as the `href` of the author’s name.

In the [earlier stored XSS lab](02-stored-xss-html-context.md), displaying the comment was enough for the browser to run JavaScript. Here, the page could load normally. The important moment came when a reader followed the link.

## Why encoding the quotes wasn’t enough

The [previous lab on attribute encoding](07-reflected-xss-attribute-angle-brackets-encoded.md) left me with a question. Where does the browser think the attribute value ends? For a link, I need to ask a second question. **What will the browser do with that value?**

| Check | What it protects |
| --- | --- |
| HTML attribute encoding | Keeps the website address inside the quoted `href` when the page is rendered. |
| URL validation | Limits which kinds of destinations the blog accepts for an author link. |

The blog encoded double quotes, so the address could stay inside a single attribute. The browser still interpreted that attribute as a URL. The application had left the choice of URL scheme to the commenter.

## How I’d prevent it

For a blog that accepts external websites, I’d allow absolute HTTPS addresses. I’d parse the saved value before rendering the link so the rule also applies to older comments.

```js
function authorWebsite(value) {
  if (typeof value !== "string") return null;

  try {
    const url = new URL(value);
    return url.protocol === "https:" ? url.href : null;
  } catch {
    return null;
  }
}
```

If the function returns `null`, I’d display the author’s name as plain text. Otherwise, I’d put the returned URL in a quoted `href` using the template’s HTML attribute encoding. I’d escape the visible name as text in both cases.

The HTTPS rule limits the scheme. It makes no guarantee about the trustworthiness of the destination.

## How I’d test the fix

I’d check a new comment and one saved before the fix. An HTTPS address should produce a working link. A missing address, malformed URL or disallowed scheme should leave the author’s name visible without a link.

I’d also try `https://example.org/posts?year=2026&tag=security`. The rendered HTML should encode the ampersand, and the link should still carry both query parameters. That checks that the fix preserves a legitimate destination.

## What I’ll remember

A link can be perfectly well formed and still behave in a way the application never intended. I’ll check how the page builds the link and what happens when someone follows it.

[OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) · [MDN · URL constructor](https://developer.mozilla.org/en-US/docs/Web/API/URL/URL)
