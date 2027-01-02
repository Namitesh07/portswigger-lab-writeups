[← Access control](README.md) · [Apprentice topics](../README.md)

# User ID controlled by request parameter

[Original lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter) · **Apprentice**

In the [previous lab](04-user-role-can-be-modified-in-user-profile.md), a customer could change their own role. Here, two customers could have exactly the same role and still need different answers to one question. **Whose details should appear on the My Account page?**

## What the lab showed

The shop used a user ID from the request to decide which account to display. A signed-in customer could see another customer’s private account details, including their API key.

The customer kept the same permissions throughout. The data belonged to someone else. That’s what made this a case of **horizontal privilege escalation**.

## Why it happened

The shop had two pieces of information available to it.

| Information | What it told the shop |
| --- | --- |
| The signed-in session | Which customer was making the request. |
| The user ID in the request | Which account the browser was asking to view. |

The missing check was whether that customer could read that particular account. The shop used the ID to look up a record and returned it without enforcing ownership. That’s an **insecure direct object reference (IDOR)**.

## How I’d prevent it

For a page called My Account, I’d take the customer’s identity from the validated session and load their account directly. The browser has no reason to choose whose profile appears there.

A support tool might genuinely need to accept an account ID. In that case, I’d limit the lookup to the accounts the signed-in agent has permission to view and return only the fields they need.

## How I’d test the fix

I’d create two test customers with the same role and give each a different dummy value in the private account data. I’d check the response body against those values so I could tell whose record the server returned.

| Test case | Expected result |
| --- | --- |
| Each customer opens My Account | Each sees their own dummy value and never the other customer’s. |
| The requested account differs from the signed-in customer’s account | The server rejects the request or returns the signed-in customer’s own profile. The other customer’s data stays private. |
| A signed-out visitor opens My Account | The response contains neither customer’s private data. |

I’d run the ownership check in both directions. A page that always returned the first customer’s profile could pass a test that used only that customer.

## What I’ll remember

A role check can tell me that both customers are allowed to use My Account. I still need to check **which record each customer is allowed to read**.

[OWASP · Insecure direct object reference prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
