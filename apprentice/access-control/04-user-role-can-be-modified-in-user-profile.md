[← Access control](README.md) · [Apprentice topics](../README.md)

# User role can be modified in user profile

[Original lab](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile) · **Apprentice**

In the [previous lab](03-user-role-controlled-by-request-parameter.md), I’d suggested keeping permissions on the server. This lab gave me a follow-up question. **Who can change the role the server has on file?**

## What the lab showed

The shop let customers update their email address from their profile. The same update could also change the role attached to the account. A customer could gain administrator privileges and delete another user’s account.

What stood out to me was where the permission check went wrong. The admin panel checked the role on the account. By the time it did that, the profile update had already changed the answer.

## Why it happened

I’d expect the shop to check that I’m editing my own profile. That still leaves a separate decision for each field on the account.

| Account field | Who should be able to change it? |
| --- | --- |
| Contact email | The account owner, after any required verification. |
| User role | Someone with explicit permission to assign roles. |

The shop let the account owner change both. That’s how an ordinary profile edit led to **vertical privilege escalation**.

## How I’d prevent it

I’d give the email update its own short list of accepted fields. The server would take the account identity from the signed-in session, validate the new email address and save only that field.

I’d handle role changes separately and check that the person making the change has permission to grant the requested role.

## How I’d test the fix

I’d start with a customer account and record its email address and role. After each test, I’d reload the saved account and check whether it could access the admin panel.

| Test case | Expected result |
| --- | --- |
| Customer completes a valid email change | The new email is saved. The role stays the same and admin access remains denied. |
| Customer submits a profile change that includes a protected field | The server rejects the update. Both saved values stay the same and admin access remains denied. |
| An authorised administrator grants the test account an admin role | The role changes through the approved process and the account gains the expected access. |

I’d keep the first test because blocking every profile change would also stop customers from updating their email.

## What I’ll remember

Being able to edit my own account leaves one more question to ask. **Which parts of it am I allowed to change?**

[OWASP · Mass assignment prevention](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
