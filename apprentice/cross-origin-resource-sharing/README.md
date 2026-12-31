[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/cors)

# Cross-origin resource sharing (CORS)

**Apprentice**

When I sign in to a shop, I expect its account page to show my details. CORS lets the shop tell the browser which other origins may read that information.

## Writeups

- [CORS vulnerability with basic origin reflection](01-cors-basic-origin-reflection.md)
- [CORS vulnerability with trusted null origin](02-cors-trusted-null-origin.md)

## What I learned

The session cookie helps the shop identify my account. I learned to look at the response headers as well, because they tell the browser which other pages can read the details the shop sends back.

I’d compare an approved origin with an unfamiliar one. If the server simply echoes both, a header that looks restrictive in one response can give any site permission to read private data.

The second lab changed how I’d test that policy. A server could reject every unfamiliar website I tried and still trust `null`. Different opaque origins all appear as `null` in the request header, so I’d check that case separately and verify what each page can read in the browser.

## Portfolio summary

I learned how reflecting arbitrary origins or trusting the null origin can expose private account data. I’d restrict cross-origin access to approved applications and verify in a browser which pages can read authenticated responses.
