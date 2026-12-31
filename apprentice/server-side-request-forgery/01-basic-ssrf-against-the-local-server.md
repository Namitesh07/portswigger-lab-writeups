[← Server-side request forgery](README.md) · [Apprentice topics](../README.md)

# Basic SSRF against the local server

[Original lab](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) · **Apprentice**

In the [XXE lab](../xml-external-entity-injection/02-exploiting-xxe-to-perform-ssrf.md), I wanted to know why an XML parser was making a network request. Here, the stock checker had a good reason to make one. It needed to ask the inventory service how many units were available.

That changed my question to **“Who gets to choose which service the shop contacts?”**

## What the lab showed

The shop let the browser supply the destination for the stock check. The server could use that destination to contact its own administration interface. A customer who couldn’t access the interface directly could then use the stock checker to perform an administrative action.

In this lab, that action was deleting a user account. The effect went beyond seeing a page that should have been private.

## Why it happened

Two decisions mattered here. The stock checker let a customer choose where the server sent a request. The administration interface trusted requests that came from the same machine.

From the administration interface’s point of view, the connection really was local. What it couldn’t tell from the connection was **who had asked the server to make it**. A customer checking stock and an administrator managing accounts have very different permissions.

## How I’d prevent it

I’d let the browser send a product ID and a store ID. The server would validate both and look up the inventory service in its own configuration. That keeps the choice of destination with the shop.

I’d also require the administration interface to verify the caller’s identity and permissions on every sensitive action, including requests from the same machine. The stock service only needs permission to read inventory.

## How I’d test the fix

I’d test the stock checker and the administration interface separately, using a mock inventory service and disposable test accounts.

| Test case | Expected behaviour |
| --- | --- |
| A customer selects a valid product and store | The shop contacts the configured inventory service and returns the correct quantity. |
| The stock request includes an unexpected destination | The shop rejects the request or ignores that field. No connection goes to the supplied destination. |
| A local caller without administrative permissions requests an account change | The administration interface denies the action and the account stays unchanged. |
| An authorised administrator makes the same change | The change succeeds for the intended test account. |

I’d keep the third test even after fixing the stock checker. If the shop stops sending unexpected requests, that alone tells me nothing about how the administration interface handles them.

## What I’ll remember

A local connection tells me where the last request came from. I still need to know whose decision led to it and what that person was allowed to do.

[OWASP · SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [OWASP · Authorisation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
