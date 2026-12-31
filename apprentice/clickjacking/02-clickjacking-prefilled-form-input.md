[← Clickjacking](README.md) · [Apprentice topics](../README.md)

# Clickjacking with form input data prefilled from a URL parameter

[Original lab](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input) · **Apprentice**

In the [first clickjacking lab](01-basic-clickjacking-with-csrf-token-protection.md), the question was whether the user knew which button they were pressing. An email change adds a second question. **Who chose the new address?**

## What the lab showed

The account page could fill the email field from a value in the URL. The user’s click reached the genuine update button, and the shop saved an address the user hadn’t chosen.

The difference between a filled form and a saved change matters here. Seeing an address in the field tells me what the form is ready to submit. The account’s email address after the update tells me what the server accepted.

## Why the CSRF token still passed

The shop’s own form carried a valid CSRF token for the signed-in session. The token check couldn’t tell whether the user had seen the proposed address or understood what their click would do.

That helped me see why the [email change in the CSRF lab](../cross-site-request-forgery/01-csrf-vulnerability-with-no-defenses.md) needed a different fix. There, the server lacked a check on the request. Here, the genuine form could submit a change while another page controlled what the user saw.

## How I’d prevent it

I’d keep the CSRF check and make three changes to the account settings page.

- **Block framing.** I’d send `Content-Security-Policy: frame-ancestors 'none'` as an HTTP response header on the account page.
- **Keep the proposed address out of the URL.** I’d display the current address from the account record and leave the new address field empty.
- **Confirm the change.** I’d show the current and proposed addresses together and require fresh authentication before saving the update.

## How I’d test the fix

| Test with a disposable account | Expected result |
| --- | --- |
| Open settings directly with a proposed address in the URL. | The current address is correct and the new address field stays empty. |
| Try to display settings inside a frame on a test page. | The browser blocks the page and reports a framing policy violation. |
| Enter a new address and cancel at confirmation. | Reloading settings shows the original address. |
| Enter a new address and complete confirmation and authentication. | Reloading settings shows the new address. |

I’d keep the first two tests separate. A browser that blocks framing could hide the fact that the form still accepts a proposed address from the URL.

## What I’ll remember

A request in Burp Suite can show me the exact value the browser submitted. To understand whether the user chose it, I also need to know how it got into the form and what the user could see before saving.

[OWASP · Clickjacking defense](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) · [OWASP · Authentication for sensitive changes](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
