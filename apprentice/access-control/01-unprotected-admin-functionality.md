[← Access control](README.md) · [Apprentice topics](../README.md)

# Unprotected admin functionality

[Original lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) · **Apprentice**

In the [SSRF labs](../server-side-request-forgery/README.md), I looked at why an administration service trusted a request from the shop. This lab brought me back to a simpler question. **What permission does the shop check before it deletes an account?**

## What the lab showed

The shop exposed an administration panel without requiring administrator privileges. Someone without those privileges could view the user list and delete a user account.

I’d treat those as two separate findings. The list disclosed account information. The deletion showed that the server also accepted a change to someone else’s account.

## Why it happened

The shop left the permission check out of the administration feature. The detail that stood out to me was the difference between a rule for web crawlers and a rule for users.

A site can use `robots.txt` to ask crawlers to leave certain pages alone. The crawler decides whether to follow that instruction. Only the application can decide whether to return a list of users or carry out a deletion.

## How I’d prevent it

I’d apply a server-side access policy to the whole administration area and deny access by default. I’d also check the permission to delete accounts immediately before making that change. Someone who can review the user list might have no reason to remove anyone.

## How I’d test the fix

I’d use disposable accounts and check the saved account list after each test. For a shop that separates support staff from administrators, I’d expect these results.

| Visitor | Can view the user list? | Can delete a test account? |
| --- | --- | --- |
| Signed-out visitor | No | No |
| Customer | No | No |
| Support agent with read-only access | Yes | No |
| Administrator with deletion rights | Yes | Yes |

The support agent is the case I’d pay closest attention to. A single check for access to the panel would let that person in. The deletion still needs its own decision.

## What I’ll remember

When I see an admin panel, I’ll list the actions inside it and ask who should be allowed to perform each one.

[OWASP · Authorisation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
