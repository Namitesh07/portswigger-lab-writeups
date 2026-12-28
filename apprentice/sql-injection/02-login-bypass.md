[← SQL injection](README.md) · [Apprentice topics](../README.md)

# SQL injection in a login form

[Original lab](https://portswigger.net/web-security/sql-injection/lab-login-bypass) · **Apprentice**

A username can identify an account. What proves that the person signing in owns it?

## What the lab showed

The login function allowed someone to sign in without knowing the account’s password. In the [product filter lab](01-retrieving-hidden-data.md), a query decided which products appeared. Here, the application used a query result to decide whose session to create.

The difference matters. An account lookup can succeed even when the person at the keyboard has supplied the wrong password.

## How I’d prevent it

I’d use a parameterised query to look up the account and a trusted password verification function to check the submitted password against the stored hash. The application should create an authenticated session only when verification succeeds.

## How I’d test the fix

I’d use a test account and start each case with a fresh session.

| Case | Expected behaviour |
| --- | --- |
| Known account and correct password | The session belongs to that account. |
| Known account and incorrect password | The session stays unauthenticated. |
| Unknown account | The session stays unauthenticated and the user sees the same error as for an incorrect password. |

I’d check the session state as well as the message on the page. The important question is whether the application granted access.

## What I’ll remember

Finding an account and verifying someone’s identity are separate decisions. I want to be able to point to the check that connects them.

[OWASP · Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP · SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
