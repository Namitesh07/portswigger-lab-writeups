[← Cross-origin resource sharing](README.md) · [Apprentice topics](../README.md)

# CORS vulnerability with trusted null origin

[Original lab](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack) · **Apprentice**

After the [first CORS lab](01-cors-basic-origin-reflection.md), I’d have checked whether the shop trusted an unfamiliar website. This lab gave me a case that check could miss. What if the browser sends `null` where I’d expect to see a website’s address?

## What the lab showed

The shop treated `null` as a trusted origin. It returned `Access-Control-Allow-Origin: null` and allowed credentials. When the browser included the signed-in user’s session cookie, a page with an opaque origin could read the private API key in the account response.

## Why it happened

The distinction that mattered to me was between a missing `Origin` header and a header containing the literal text `null`. In the second case, the server has a value it can compare against its allowlist.

The problem is what that value represents. A browser can give two unrelated documents separate **opaque origins** to keep them isolated. When it writes either origin into an HTTP header, both appear as `null`.

That means the shop could match the text exactly and still have no way to tell which of those documents was asking to read my account details.

## How I’d prevent it

I’d remove `null` from the allowlist. If the account page only needs same-origin access, I’d omit CORS headers from the account response altogether.

If a separate front end needs access, I’d allow its exact scheme, host and port. For any other origin, I’d leave out `Access-Control-Allow-Origin`. Returning `null` as a fallback would bring the same problem back.

## How I’d test the fix

I’d use a test account with a recognisable dummy value in the response. For a shop with one approved front end, I’d check both the response headers and what the browser lets each page read.

| Request origin | Expected response header | Can the page read the dummy value? |
| --- | --- | --- |
| Approved front end | `Access-Control-Allow-Origin` names that front end. | Yes, with a valid session and credentials allowed. |
| Unrelated website | `Access-Control-Allow-Origin` is absent. | No. |
| Opaque origin sent as `null` | `Access-Control-Allow-Origin` is absent. | No. |

I’d confirm the account response actually contained the dummy value in each case. An expired session could otherwise make a broken policy look safe.

## What I’ll remember

When I review an allowlist, I’ll ask **“Can two unrelated pages both match this entry?”** With `null`, the browser keeps the pages separate even though the server sees the same text.

[MDN · Opaque origins](https://developer.mozilla.org/en-US/docs/Glossary/Origin#opaque_origin) · [MDN · Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin)
