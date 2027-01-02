[← Authentication](README.md) · [Apprentice topics](../README.md)

# 2FA simple bypass

[Original lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) · **Apprentice**

If I enter my password and close the tab while the shop is waiting for a verification code, am I signed in? I’d expect my account to stay private until I finish both steps.

## What the lab showed

The shop asked for a second factor but allowed access to private account details while that check was still pending. The verification page made the login look incomplete. The server already treated the session as signed in.

That reminded me of the [redirect lab](../access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md). In both cases, the page the browser displayed gave an incomplete picture of what the server had allowed.

## Why it happened

The shop needed to remember which account was partway through signing in so it could verify the second factor. That raised two separate questions for me.

| Question | After the password is accepted |
| --- | --- |
| Does the shop know which account is signing in? | Yes, it can associate the verification step with that account. |
| Has the customer completed the required checks? | No, the second factor is still pending. |

The shop granted account access too early. That left the second factor with no power to protect the account.

## How I’d prevent it

I’d keep a short-lived record of the pending login on the server. At that stage, the customer could complete verification or cancel the attempt. The same access check would protect both the account page and the services that supply its data.

Only after the server verified the second factor for that login would I issue a fresh, fully authenticated session.

## How I’d test the fix

I’d use a test account with two-factor authentication enabled and a dummy value in its private profile.

- While verification is pending, the shop should withhold the profile and its private data.
- If the customer cancels or the challenge expires, the pending login should end without granting access.
- After successful verification, the new session should show the correct profile. The old pending session should remain unusable for account access.

I’d keep the successful case because a login flow that locked everyone out would pass the first two checks.

## What I’ll remember

The clearest sign that a second factor matters is **what the server withholds until verification succeeds**.

[OWASP · Multifactor authentication](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) · [OWASP · Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
