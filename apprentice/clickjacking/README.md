[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/clickjacking)

# Clickjacking

**Apprentice**

A genuine button can receive a click meant for something else. These labs explored how that can affect account deletion and email changes, even when the application already has security checks.

## Writeups

- [Basic clickjacking with CSRF token protection](01-basic-clickjacking-with-csrf-token-protection.md)
- [Clickjacking with form input data prefilled from a URL parameter](02-clickjacking-prefilled-form-input.md)
- [Clickjacking with a frame buster script](03-clickjacking-with-a-frame-buster-script.md)

## What I learned

The [CSRF lab](../cross-site-request-forgery/README.md) made me think about how the server checks a request. The account deletion lab showed me what a valid CSRF token leaves out. It can’t tell me which button the person thought they were pressing.

The email change form added another question. Who chose the address that the form submitted? Even a perfectly valid email address might have come from a link someone else supplied.

I’d now review a sensitive form from both sides. In Burp Suite, I’d check the framing policy on the response that serves the form. In the browser, I’d verify that the form works when opened directly and that an unauthorised site can’t display it inside a frame.

## Portfolio summary

I learned how clickjacking can lead someone to submit a genuine form without understanding the action. I’d restrict framing on sensitive pages and verify that the browser enforces the policy.
