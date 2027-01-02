[← Access control](README.md) · [Apprentice topics](../README.md)

# User ID controlled by request parameter with password disclosure

[Original lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) · **Apprentice**

In the [previous lab](07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md), the browser ended up on the home page after the shop had already sent private data. This time, the clue was a password field full of dots. The question I’d ask first is **“Who filled in that field?”**

## What the lab showed

A password manager can fill in a form using a password saved on my device. In this lab, the shop itself included the existing password in the account page it sent to the browser. The dots only changed how the browser displayed it.

The shop also let a signed-in customer view another user’s account based on the user ID in the request. That exposed the other user’s password. When the account belonged to an administrator, the disclosure put administrative functions at risk too.

## Why it happened

I found it useful to separate two decisions the shop had to make.

| Decision | What went wrong |
| --- | --- |
| Whose account can this customer view? | The shop used the supplied ID without enforcing account ownership. |
| Which fields belong on the page? | The shop sent the existing password back as part of the form. |

Fixing either problem alone would leave the other in place. Even on my own account page, I have no reason to receive a copy of my current password from the shop.

The response also tells me very little about the database. It shows that the application could return the password, but it doesn’t establish how the shop stored it.

## How I’d prevent it

I’d use the validated session to load the customer’s own account and keep password data out of the profile response entirely.

For a password change, I’d serve an empty form and ask the customer to confirm their current password. The server can verify it against a salted password hash without needing to recover the original password.

## How I’d test the fix

I’d use two test accounts with distinct dummy passwords and check the responses before browser autofill runs.

- Each customer should see their own profile details. Neither password should appear in the response.
- A request for the other account should return none of that customer’s private fields.
- A password change should succeed with the correct current password and fail with an incorrect one. Neither response should echo the submitted passwords.

## What I’ll remember

A password manager and a server can produce identical dots on the screen. The difference that matters to me is whether the server sent the password in the first place.

[OWASP · Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [MDN · Password inputs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/password)
