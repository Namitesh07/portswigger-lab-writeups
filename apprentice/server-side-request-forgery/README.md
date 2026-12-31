[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/ssrf)

# Server-side request forgery (SSRF)

**Apprentice**

When I check stock, my browser asks the shop a question and the shop contacts an inventory service. I’m interested in how much control I have over that second request and what the receiving service trusts about it.

## Writeups

- [Basic SSRF against the local server](01-basic-ssrf-against-the-local-server.md)
- [Basic SSRF against another back-end system](02-basic-ssrf-against-another-back-end-system.md)

## What I learned

A customer should be able to choose a store. The shop can use that choice to look up the right inventory service without letting the customer supply a network address.

I’d also check the service receiving the request. In the first lab, the administration interface treated a local connection as proof of permission. That assumption gave a stock check the power to change an account.

In the second lab, the administration interface ran on a different machine. The shop could still reach it. I learned to check which services the stock checker can contact and what each one allows it to do.

I’d test those controls separately. If the network blocks a connection, the administration service never gets a chance to show whether it would reject an unauthorised request.

## Portfolio summary

I learned how SSRF can give a stock checker access to administrative functions on local and internal servers. I’d restrict outbound connections and require each service to verify the caller’s permissions.
