[← Authentication](README.md) · [Apprentice topics](../README.md)

# Password reset broken logic

[Original lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic) · **Apprentice**

If I forget my password, the shop can send a reset link to my email address. I’d expect that link to let me choose a new password for exactly one account. **What keeps that account the same from the email to the final save?**

## What the lab showed

The shop’s recovery process could change a password for a different account from the one the reset link belonged to. That put someone else’s account at risk even though the shop had sent the original email to the right person.

The moment that matters most to me is when the server saves the password. Opening the form and changing the account are two separate decisions.

## Why it happened

The shop failed to enforce the link between the reset authorisation and the account it updated. This reminded me of the [account ownership lab](../access-control/05-user-id-controlled-by-request-parameter.md). There, the shop had to decide whose details it could display. Here, the decision affected who could sign in afterwards.

## How I’d prevent it

I’d have the server issue a short-lived, single-use token tied to one account. When saving a new password, the server would validate the token again and use the account recorded against it.

I’d save the password and mark the token as used in one transaction. That way, if two submissions arrived together, only one could succeed. I’d then notify the account owner and ask them to sign in through the usual login process.

## How I’d test the fix

I’d use two fictional customers in a test environment and check the saved state of both accounts after each case.

| Test case | Expected result |
| --- | --- |
| A customer completes a valid reset | Only that customer’s password changes. |
| The reset authorisation and the account being updated disagree | The service rejects the change. Both accounts stay as they were. |
| The reset has expired or has already been used | Neither account changes. |
| Two submissions arrive together for the same reset | Exactly one update succeeds for the intended account. |

I’d include the second customer even in the successful case. A confirmation page alone can’t tell me whose password changed.

## What I’ll remember

I’d follow a password reset all the way to the account the server updates. The permission granted by the email has to stay tied to that account until the change is saved.

[OWASP · Forgot password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
