[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/access-control)

# Access control

**Apprentice**

A shop might let a support agent look up an account and reserve account deletion for an administrator. I’m interested in where the shop enforces that difference and what information it trusts when making the decision.

## Writeups

- [Unprotected admin functionality](01-unprotected-admin-functionality.md)
- [Unprotected admin functionality with unpredictable URL](02-unprotected-admin-functionality-with-unpredictable-url.md)
- [User role controlled by request parameter](03-user-role-controlled-by-request-parameter.md)
- [User role can be modified in user profile](04-user-role-can-be-modified-in-user-profile.md)
- [User ID controlled by request parameter](05-user-id-controlled-by-request-parameter.md)
- [User ID controlled by request parameter, with unpredictable user IDs](06-user-id-controlled-by-request-parameter-with-unpredictable-user-ids.md)
- [User ID controlled by request parameter with data leakage in redirect](07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
- [User ID controlled by request parameter with password disclosure](08-user-id-controlled-by-request-parameter-with-password-disclosure.md)
- [Insecure direct object references](09-insecure-direct-object-references.md)

## What I learned

I’d start a review by assuming everyone knows the address of the admin panel. A former administrator might still have it bookmarked. The first two labs helped me see why the page and the actions inside it each need a permission check.

The role cookie added another question. Even if the server checks for an administrator, who gets to say the user is one? I’d trace that decision back to the permissions the shop has actually granted.

For an action like deleting a user, I’d check the saved account list after each test. That gives me a way to tell whether the server enforced the rule even when the page looks unchanged.
