[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/sql-injection)

# SQL injection

**Apprentice**

These labs use database queries to make two different decisions. In the shop, a query helps determine what a customer can see. In the login form, the result affects who the application believes that customer is.

## Writeups

- [Retrieving hidden data through a product category filter](01-retrieving-hidden-data.md)
- [Login bypass and account verification](02-login-bypass.md)

## What I learned

I’d start a review by identifying the parts of a query the application must control. The customer can supply a category or a username, while the server defines the rules for visibility and authentication. Parameterised queries keep those values separate from the query’s instructions.
