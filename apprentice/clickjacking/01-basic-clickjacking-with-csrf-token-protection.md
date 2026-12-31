[← Clickjacking](README.md) · [Apprentice topics](../README.md)

# Basic clickjacking with CSRF token protection

[Original lab](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected) · **Apprentice**

In the [previous CSRF lab](../cross-site-request-forgery/01-csrf-vulnerability-with-no-defenses.md), I’d recommended adding a CSRF token to the email change form. This time, the account deletion form already had one. So how could someone still delete their account by mistake?

## What the lab showed

The user thought they were clicking a harmless control on another site. The click actually reached the shop’s **Delete account** button. The shop’s own form submitted the request with a valid CSRF token, and the lab account was deleted.

The token check could work exactly as intended. The problem was that another site could embed the account page in a frame and mislead the user about what they were clicking.

## Why the distinction matters

| Question | What answers it? |
| --- | --- |
| Did the request carry the CSRF token expected for this session? | The server’s token check |
| Can another site display the account page inside a frame? | The account page’s framing policy, enforced by the browser |
| Did the user understand that the click would delete their account? | A valid token alone can’t tell us. |

For me, the most useful detail is what a request in Burp Suite can leave out. I could see the submitted action and token in the request, but I couldn’t reconstruct what the user saw from that request alone.

## How I’d prevent it

I’d keep the CSRF check. Since the account page has no reason to appear inside another page, I’d also send this HTTP response header on the account page itself.

```http
Content-Security-Policy: frame-ancestors 'none'
```

This tells the browser to block framing even by another page on the same site. I’d also require the user to confirm their identity again before permanently deleting an account.

## How I’d test the fix

I’d use a disposable test account and check these cases separately.

| Case | Expected result |
| --- | --- |
| Open account settings directly. | The page loads and the account controls are available. |
| Load account settings inside a frame on a test page. | The browser blocks the framed page. |
| Submit the form without a valid CSRF token. | The server rejects the request and the account remains active. |

For the framing test, I’d check the browser’s console for a policy violation. An empty frame by itself could also mean the page failed to load for an unrelated reason.

## What I’ll remember

When I review a sensitive action, I’ll look at both the request the server accepted and the decision the user thought they were making.

[OWASP · Clickjacking defense](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) · [MDN · CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
