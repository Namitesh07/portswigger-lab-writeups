[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/authentication)

# Authentication

**Apprentice**

If I mistype my password, leave a verification code unanswered or ask for a reset link, what can the shop safely tell me or let me do? These labs made me look at the decisions the server makes while a customer is still proving who they are.

## Writeups

- [Username enumeration via different responses](01-username-enumeration-via-different-responses.md)
- [2FA simple bypass](02-2fa-simple-bypass.md)
- [Password reset broken logic](03-password-reset-broken-logic.md)

## What I learned

A failed login can keep an account closed and still reveal that someone uses the service. I’d check what the error tells a visitor as well as whether the shop lets them in.

The other two labs gave me a way to think about partial progress. A correct password can be enough to start a second check. A recovery email can give someone permission to change one account’s password. Each step should grant only the access needed to finish that task.

I’d test what happens when someone stops halfway through. If a customer leaves the verification page or lets a reset link expire, their account should stay protected.
