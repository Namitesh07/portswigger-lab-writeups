[← Clickjacking](README.md) · [Apprentice topics](../README.md)

# Clickjacking with a frame buster script

[Original lab](https://portswigger.net/web-security/clickjacking/lab-frame-buster-script) · **Apprentice**

In the [prefilled form lab](02-clickjacking-prefilled-form-input.md), I focused on who chose the new email address. This time the account page already had JavaScript designed to keep it out of a frame. That raised a different question for me. **Who gets to decide whether the browser displays the page inside another site?**

## What the lab showed

The lab account’s email address changed even though the page had a frame buster. The important evidence was the saved address. A script in the page source told me what the developers intended to prevent. The account record showed what the application actually allowed.

## Why the script fell short

A frame buster runs inside the page it protects. It has to detect that the page is inside a frame and then do something about it. Its effectiveness depends on the script running and the browser allowing it to act.

A framing policy in an HTTP response header gives the browser a rule to enforce before it displays the page in a frame. That difference in timing matters for an account form.

## How I’d prevent it

I’d send this header on the account settings page, since the form has no reason to appear inside another page.

```http
Content-Security-Policy: frame-ancestors 'none'
```

The two CSP directives I’d check during a review sound similar, but they answer different questions.

| Directive | Question |
| --- | --- |
| `frame-ancestors` | Which pages may embed this account page? |
| `frame-src` | Which pages may this account page load in its own frames? |

For this lab, the first question matters. I’d set `frame-ancestors` explicitly because it doesn’t inherit the value of `default-src`.

## How I’d test the fix

I’d use a disposable account and check the response header in Burp Suite, then verify the browser’s behaviour separately.

- **Direct visit.** Account settings should load normally, and an authorised email change should still work.
- **Framed visit.** The browser should refuse to display the account page and report a framing policy violation. I’d check that the saved email address stays unchanged.
- **After sign-in.** If the site redirects through a login page, I’d verify that the final response serving the account form carries the policy too.

That last check matters because a header on the login page tells me nothing about the response that serves the form.

## What I’ll remember

The [first clickjacking lab](01-basic-clickjacking-with-csrf-token-protection.md) showed me why a genuine form submission can still be misleading. This one gave me a way to review the defence. I’d look for the rule on the sensitive page itself and confirm that the browser enforces it.

[OWASP · Clickjacking defense](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) · [MDN · CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
