[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/information-disclosure)

# Information disclosure

**Apprentice**

A product page can fail and still tell a visitor quite a lot about the shop. I’m interested in what the server sends back and who actually needs that information.

## Writeups

- [Information disclosure in error messages](01-information-disclosure-in-error-messages.md)
- [Information disclosure on debug page](02-information-disclosure-on-debug-page.md)
- [Source code disclosure via backup files](03-source-code-disclosure-via-backup-files.md)

## What I learned

A customer with a broken product link needs a way back to the catalogue. A developer investigating the same failure needs to know where the lookup went wrong. I’d use a reference number to connect the customer’s report to the right log entry.

I’d also track the framework update separately. Removing a version number from an error page leaves the same software running on the server.
