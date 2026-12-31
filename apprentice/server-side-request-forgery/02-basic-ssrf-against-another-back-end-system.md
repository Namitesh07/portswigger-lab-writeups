[← Server-side request forgery](README.md) · [Apprentice topics](../README.md)

# Basic SSRF against another back-end system

[Original lab](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system) · **Apprentice**

In the [first SSRF lab](01-basic-ssrf-against-the-local-server.md), the shop contacted an administration interface on its own machine. This time, that interface ran on a separate server. Moving it off the shop’s server still left one important question. **Which other systems could the stock checker reach?**

## What the lab showed

The shop needed access to an internal inventory service to answer a stock enquiry. It could also reach a separate administration service on the private network.

The stock checker let the browser influence where the shop sent its request. As a result, a customer could use a feature meant for checking quantities to delete an account on another system.

## Why it happened

I found it useful to look at the request from each service’s point of view.

The stock checker accepted a destination from the browser. That gave the customer a say in two decisions that should have been separate. Which store did I want to check? Which server should the shop contact to get the answer?

The administration service received a request from inside the network. It allowed the account change without establishing that the caller had permission to manage users. Keeping that service off the public internet still left it exposed to requests from the shop.

## How I’d prevent it

I’d keep a list of store IDs and their inventory services in the shop’s configuration. The customer could select a store, and the server would look up the destination. An unknown store ID would fail before the shop sent a request.

I’d also restrict outbound connections from the stock checker to the services it needs. The administration service should authenticate callers and check their permissions on every account change. The stock checker has no reason to hold those permissions.

## How I’d test the fix

I’d use a test shop with two stores, each with a different quantity of the same product. That gives me a way to check whether the shop still contacts the right inventory service.

| Test case | Expected behaviour |
| --- | --- |
| Select each store in turn | Each store shows its own quantity. Only the corresponding inventory service receives a request. |
| Submit an unknown store ID | The shop rejects it without contacting either service. |
| Check the stock service’s network permissions | The network policy allows inventory traffic and blocks access to the administration service. |
| Test the administration service separately with the stock service’s identity | The service denies the account change and the test account stays intact. |

I’d run the last check separately because a blocked connection never reaches the code that checks permissions.

## What I’ll remember

When I see an internal service, I’ll ask **“Which applications can reach it, and what can each one do once it gets there?”**

[OWASP · SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [OWASP · Authorisation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
