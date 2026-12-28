[← SQL injection](README.md) · [Apprentice topics](../README.md)

# SQL injection in a product category filter

[Original lab](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data) · **Apprentice**

A customer can choose which category to browse. The shop decides which products are ready to publish. This lab put both decisions in the same database query.

## What the lab showed

The category filter exposed products that the shop had marked as unreleased. The distinction that matters to me is who controls each condition.

| Condition | Who should control it? |
| --- | --- |
| Which product category to display | The customer |
| Whether a product is public | The shop |

The application let a category value change the logic of the query. That meant the shop’s rule about unpublished products could stop applying.

## How I’d prevent it

I’d keep the visibility rule in the server’s query and pass the selected category as a bound parameter. The database can then treat the category as a value while the application controls the query structure.

## How I’d test the fix

I’d put two products in the same test category, one public and one unreleased. I’d also put a public product in a different category. The response for the first category should contain exactly one product. Checking the returned product IDs would also catch a private item that the page merely hides from view.

## What I’ll remember

When I review a filter, I’ll separate what the user wants to see from what the application is allowed to show.

[OWASP · SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
