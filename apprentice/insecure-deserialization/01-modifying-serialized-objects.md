[← Insecure deserialization](README.md) · [Apprentice topics](../README.md)

# Modifying serialized objects

[Original lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects) · **Apprentice**

In the [Access Control lab on user roles](../access-control/03-user-role-controlled-by-request-parameter.md), I asked who had set the value that identified an administrator. Here, the shop itself created the original user object. That left me with a second question. **What could the shop still trust after that object had been to the browser and back?**

## What the lab showed

The shop kept a serialized user object in the session cookie. When the browser returned the cookie, the server rebuilt the object and used its contents to decide whether the customer had administrator privileges.

The shop accepted a change to those privileges that it had never granted. An ordinary customer could then delete another user’s account. That made the impact clear to me. The server had allowed a restricted action.

## Why it happened

Serialization turns an object and its fields into a form the application can store or send. Deserialization builds the object again from that data.

The part I found useful was separating two checks that can look similar in application code.

| Question | What answers it? |
| --- | --- |
| Can the application rebuild a user object from this data? | The deserializer can tell whether it understands the format. |
| Can this customer delete an account? | The server needs to check the customer’s current permissions. |

A user object can have exactly the fields and types the application expects and still contain a false claim about the user’s role. The shop trusted that claim when it made the access decision.

## How I’d prevent it

I’d keep the session on the server and give the browser a random session ID. That removes the need to rebuild a user object from a cookie.

Before deleting an account, I’d use the validated session to identify the caller and check their current permissions on the server. If the session is invalid or the permission is missing, the account should stay intact.

## How I’d test the fix

I’d use a disposable account and check whether it still exists after each test.

| Test case | Expected result |
| --- | --- |
| A customer with a valid session requests a deletion | The shop denies the action and the account remains. |
| An administrator with deletion rights requests a deletion | The shop removes only the intended test account. |
| An administrator loses deletion rights while signed in | The shop denies the next deletion and the account remains. |

The last case matters even when nobody has changed the cookie. A role that was correct at sign-in can be out of date by the time the server needs it.

## What I’ll remember

When I see a role on a user object, I’ll ask **“Where did that value come from, and who can confirm it’s still valid?”**

[OWASP · Deserialization](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) · [OWASP · Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
