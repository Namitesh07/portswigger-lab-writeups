[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/csrf)

# Cross-site request forgery (CSRF)

**Apprentice**

A signed-in browser can send a request to one site while the user is visiting another. In this lab, I looked at what that means for a shop’s email change form.

## Writeup

- [CSRF vulnerability with no defenses](01-csrf-vulnerability-with-no-defenses.md)

## What I learned

The useful distinction for me was between reading a response and causing a change. A browser can prevent one site from reading another site’s response even after the server has updated an account.

That changes how I’d test a fix. I’d check the stored email address after a rejected request, then confirm that the account owner can still change it through the normal form.

## Portfolio summary

I learned how a browser can send an authenticated request that the user never intended. I’d validate a session-bound CSRF token before saving account changes and verify that rejected requests leave the account unchanged.
