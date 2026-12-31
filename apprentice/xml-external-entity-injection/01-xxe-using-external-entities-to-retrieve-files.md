[← XML external entity injection](README.md) · [Apprentice topics](../README.md)

# Exploiting XXE using external entities to retrieve files

[Original lab](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files) · **Apprentice**

In the [Path Traversal labs](../../practitioner/path-traversal/README.md), the shop already had a reason to open a file. Here, all I wanted to know was how many units of a product a store had in stock. Why would the server need to open a local file to answer that?

## What the lab showed

The shop’s **Check stock** feature accepted a product ID and a store ID in an XML request. When the shop rejected an invalid product ID, it included the value it had received from the XML parser in the error message.

In this lab, that error included the contents of a file on the server. The shop had rejected the product ID, but the file read had already happened.

## Why it happened

An external entity lets an XML document refer to content stored outside the document. The shop’s parser could read that content and put it in place of the reference. By the time the stock checker examined the product ID, the parser had already filled in the value.

That order helped me separate two problems. The parser could open a file using the application’s permissions. The error handler then sent the contents back to the browser.

Changing the error message alone would hide the evidence I could see in the response. The parser could still open the file.

## How I’d prevent it

A stock check only needs two IDs, so I’d configure the XML parser to reject document type definitions (DTDs), disable external entity resolution and keep XInclude disabled.

I’d also validate both IDs and return a short error message without echoing the rejected value. I’d limit the files the stock service can read to those it needs for its job.

## How I’d test the fix

I’d test the same parser configuration the stock checker uses. In the test environment, I’d record any attempt to open an external resource and fail the test if one occurred.

| Test case | Expected behaviour |
| --- | --- |
| Valid product and store IDs | The shop returns the correct stock level. |
| An ordinary invalid product ID | The shop returns a validation error without repeating the input. |
| An XML document with a DTD | The parser rejects the document before attempting to read any external resource. |

## What I’ll remember

An error tells me where the application stopped. I also need to ask **“What work had the parser already done by then?”**

[OWASP · XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
