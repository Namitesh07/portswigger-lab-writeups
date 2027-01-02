[← Access control](README.md) · [Apprentice topics](../README.md)

# User ID controlled by request parameter with data leakage in redirect

[Original lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) · **Apprentice**

In the [previous lab](06-user-id-controlled-by-request-parameter-with-unpredictable-user-ids.md), I asked whose account details the shop returned. This time, the browser ended up on the home page. If I’d judged the access check by that page alone, I’d have called it a success.

## What the lab showed

When a signed-in customer requested another customer’s account, the shop redirected the browser to the home page. The body of that redirect response still contained the other customer’s private API key.

It helped me to think of the redirect and the home page as two separate responses.

| Response | What the browser received |
| --- | --- |
| Reply to the account request | A `Location` header pointing to the home page and a body containing private account data. |
| Reply to the follow-up request | The home page the browser eventually displayed. |

By the time the browser requested the home page, it had already received the private data.

## Why it happened

The shop recognised that the customer shouldn’t see the requested account. It used that decision to send the browser elsewhere, but still included protected content in the reply.

A redirect can have a response body. The `Location` header tells the browser where to go next. It places no restriction on what the server sends alongside it.

## How I’d prevent it

For My Account, I’d load the customer’s record using the identity from the validated session. If a request falls outside that customer’s permissions, I’d return a denial or a redirect immediately, before rendering any account details.

## How I’d test the fix

I’d give two test customers distinct dummy values in their private account data. I’d keep automatic redirects off in the test client so I could check the first response separately from the destination page.

- Each customer should see their own test value on their account page.
- If the shop redirects a customer away from someone else’s account, the redirect body and headers should contain no private data from that account.
- Following the redirect should load the expected public page.

The middle check is the one that would have caught this lab’s bug. A test that checked only the final page could pass while the data was still leaking.

## What I’ll remember

When a shop sends me away from a restricted page, I’ll ask **“What did the server send me on the way out?”**

[MDN · Redirections in HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections)
