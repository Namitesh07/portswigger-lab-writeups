[← Cross-origin resource sharing](README.md) · [Apprentice topics](../README.md)

# CORS vulnerability with basic origin reflection

[Original lab](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack) · **Apprentice**

In the [CSRF lab](../cross-site-request-forgery/01-csrf-vulnerability-with-no-defenses.md), I cared about whether the shop saved a new email address. Here, every detail on the account could stay exactly the same and the user could still lose control of private information.

## What the lab showed

The lab’s account response included a private API key. The browser’s same-origin policy would normally keep JavaScript on an unrelated site from reading that response. The shop’s CORS policy gave the other site permission to read it.

## Why it happened

The browser sent an `Origin` header identifying the page that made the request. The shop copied that value into `Access-Control-Allow-Origin` without checking whether it trusted the origin. That’s the reflection in the lab title.

The shop also set `Access-Control-Allow-Credentials` to `true`. When the browser included the user’s session cookie, those two response headers together let JavaScript on the requesting page read the signed-in user’s account data.

The detail I’ll remember is how ordinary a single response can look. Seeing one specific origin in the response tells me very little about how the server chose it. A server that approves every origin can look identical to one that approves only a trusted site.

## How I’d prevent it

I’d first check whether any other origin needs to read the account data. If the shop’s own pages are the only consumers and they share the same origin, I’d leave CORS disabled for that response.

If a separate front end needs access, I’d compare the full origin against an explicit allowlist, including the scheme, host and port. I’d allow credentials only where the front end needs them and keep the account access checks on the server.

## How I’d test the fix

For a shop with one approved front end, I’d use a test account and check what JavaScript can read in the browser. I’d keep the session and browser cookie settings consistent across the tests.

| Page making the request | Expected result |
| --- | --- |
| The shop’s own account page | The user can still see their account details. |
| The approved front end | Its script can read the authorised response. |
| The approved host on an unlisted port | Its script can’t read the response. |
| An unrelated site | Its script can’t read the response. |

## What I’ll remember

A `200 OK` in Burp tells me the server returned a successful response. My next question is **“Could JavaScript on the other page read the body?”**

[MDN · Cross-origin resource sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
