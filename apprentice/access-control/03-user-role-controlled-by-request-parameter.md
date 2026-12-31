[← Access control](README.md) · [Apprentice topics](../README.md)

# User role controlled by request parameter

[Original lab](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) · **Apprentice**

In the [previous lab](02-unprotected-admin-functionality-with-unpredictable-url.md), the shop relied on keeping an address hard to guess. Here, the shop made a decision about the user’s role. I wanted to understand where the evidence for that decision came from.

## What the lab showed

The shop used a cookie to decide whether a signed-in user was an administrator. The browser could supply a different role value, and the shop accepted it as sufficient authority to manage accounts.

The account deletion in this lab showed that the role affected what the server would actually do. A change to the menu alone wouldn’t have established that.

## Why it happened

I found it helpful to separate two questions about the same request.

| Question | What I’d want the server to check |
| --- | --- |
| Who is signed in? | Which account belongs to the validated session? |
| Can that account delete users? | Does the account currently have permission to perform this action? |

The shop let a value the customer controlled answer the second question. Even when the session correctly identified a customer, the customer could claim privileges the shop had never granted. That’s **vertical privilege escalation**.

## How I’d prevent it

I’d use an opaque session ID in the cookie and keep the account’s permissions on the server. Before making an administrative change, I’d look up the permissions for the signed-in account and deny the action if the required permission was missing.

## How I’d test the fix

I’d use a disposable account as the target and verify its state after each request.

- A customer should be able to use their own account normally. Any role claim supplied by the browser should leave their permissions unchanged.
- An administrator with the right permission should be able to remove the test account.
- Once that permission is revoked, the same session should no longer be able to remove a second test account.

The last check matters because a role can change while someone is still signed in. I’d want to know when the server starts enforcing that change.

## What I’ll remember

For every value that grants access, I’ll ask **“Who set it, and how does the server know it can trust it?”**

[OWASP · Authorisation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
