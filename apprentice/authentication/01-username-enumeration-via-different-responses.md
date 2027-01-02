[← Authentication](README.md) · [Apprentice topics](../README.md)

# Username enumeration via different responses

[Original lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) · **Apprentice**

In the [Access control labs](../access-control/README.md), I kept asking what a signed-in customer could see. This lab took me back to the login page. **What could the shop reveal before anyone signed in?**

## What the lab showed

The shop gave different explanations for failed logins depending on whether it recognised the username. In both cases the customer stayed signed out, yet the response could confirm that someone had an account.

That’s **username enumeration**. Even if the account itself stays private, membership of a particular service can be sensitive information.

## Why it happened

The shop had a reason to distinguish between different failures internally. A support team investigating a login problem might find that detail useful. The person reading the login page, though, had yet to prove they owned the account.

The distinction I’d make is between the information a customer needs to try again and the information the support team needs to investigate.

## How I’d prevent it

I’d give the customer one message for unsuccessful credentials, such as “We couldn’t sign you in. Check your username and password or reset your password.”

I’d use the same public response format and HTTP status for those failures. I’d also keep the processing time comparable and apply rate limits to repeated attempts. Any diagnostic detail would stay in restricted logs, with passwords excluded.

## How I’d test the fix

I’d write tests for the login handler using a small set of fictional accounts.

| Test case | Expected behaviour |
| --- | --- |
| A sign-in fails because the account is unknown | The customer receives the standard message and stays signed out. |
| A sign-in fails for an existing account | The same message and status come back. The session stays signed out. |
| A customer supplies valid credentials | The shop continues to the next required sign-in step. |

I’d check the recovery page too. A careful login message does little for privacy if the reset form immediately confirms who has an account.

## What I’ll remember

A failed login can still answer a private question. I’d want the error to tell me what I can do next without telling anyone else whether I’m a customer.

[OWASP · Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
