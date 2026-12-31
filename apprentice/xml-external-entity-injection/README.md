[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/xxe)

# XML external entity (XXE) injection

**Apprentice**

A stock checker expects a product ID and a store ID. Before the shop can use either value, an XML parser has to read the request. I wanted to understand what else that parser could access along the way.

## Writeups

- [Exploiting XXE using external entities to retrieve files](01-xxe-using-external-entities-to-retrieve-files.md)
- [Exploiting XXE to perform SSRF attacks](02-exploiting-xxe-to-perform-ssrf.md)

## What I learned

I’d usually check how the shop handles an invalid product ID. This lab gave me a reason to look one step earlier, at how the parser produced the value the shop rejected.

I’d test the parser and the error handler separately. A generic error can keep file contents out of the response, but I’d still want a test that fails if the parser tries to open the file.

The second lab added a network request to that picture. In both labs the shop reported an invalid product ID, yet the parser had read a local file in one case and contacted an internal service in the other.

I’d now check for attempted access as well as successful access. A blocked connection tells me the network policy worked. I’d still want to know why parsing a product ID caused the connection attempt in the first place.

## Portfolio summary

I learned how an XML parser can expose local files or send requests to internal services. I’d disable external entity resolution, restrict outbound connections and test for unexpected access during parsing.
