[← Information disclosure](README.md) · [Apprentice topics](../README.md)

# Information disclosure in error messages

[Original lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages) · **Apprentice**

In the [username enumeration lab](../authentication/01-username-enumeration-via-different-responses.md), a login error revealed something about a customer. Here, an error on a product page revealed something about the shop itself.

## What the lab showed

The shop expected a numeric product ID. When it couldn’t interpret the value as a number, it returned a stack trace to the browser. Among the diagnostic details were the name of the framework, Apache Struts, and the exact version the shop was running.

A stack trace helps a developer follow the calls that led to an exception. As a customer trying to view a product, I’d only need to know that the link was invalid and how to get back to the catalogue.

## Why it happened

The shop let details from an internal exception become part of the public response. The failed lookup explained why the product page didn’t load. The error handler determined how much the customer learned about the server.

The version mattered because it identified a vulnerable release. I’d record the disclosure and flag the dependency for an update. The error alone wouldn’t tell me whether anyone had taken advantage of a flaw in that release.

## How I’d prevent it

I’d validate the product ID before looking up the item. For unexpected failures, I’d use a central error handler that gives the customer a short message and a reference number.

I’d put the same reference number in restricted server logs alongside the diagnostic details. That way, support could find the right error without asking a customer to send a screenshot of a stack trace.

## How I’d test the fix

I’d use a test catalogue with one known product and check the full response for each case.

| Test case | Expected behaviour |
| --- | --- |
| Valid ID for the known product | The shop displays the correct item. |
| Invalid ID format | The shop returns a helpful validation message without exception details. |
| Valid ID for a product that no longer exists | The shop explains that the product is unavailable and offers a link back to the catalogue. |
| Simulated catalogue failure | The customer gets a reference number. Support can match it to the exception in the logs. |

I’d keep the last test even after fixing the product ID check. Input validation handles one expected failure. A catalogue outage would tell me whether the general error handler also keeps diagnostic details private.

## What I’ll remember

For each line of an error message, I’ll ask **“What can the customer do with this information?”** If only the developer can act on it, I’d keep it in the logs.

[OWASP · Error handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) · [OWASP · Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
