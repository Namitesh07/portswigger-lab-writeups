[← Path Traversal](README.md) · [All topics](../../README.md)

# File path traversal, validation of file extension with null byte bypass

**Lab 05 · Practitioner · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)

In [Lab 04](04-validation-of-start-of-path.md), the shop checked the beginning of a file path. The final lab moved the check to the other end. The shop required an image extension, but two parts of the application disagreed about **where the filename ended**.

## What the response showed

I completed the lab when the product image handler returned the contents of the designated system file. The response body confirmed that the handler could read a file outside the image directory even though the request had passed the extension check.

## Why the extension check failed

A null byte is a byte with the value zero. Some software uses it to mark the end of a string. Other software tracks the length of the string separately and can read past an embedded null byte.

That difference explains the behaviour in this lab. The validator saw a name ending in the expected image extension. The component opening the file treated the name as ending earlier, so the extension the validator had approved played no part in selecting the file.

There’s a second problem here. Even if both components agree on the filename, a private image and a public product image can both end in `.jpg`. The extension alone can’t tell the shop which one it may serve.

## How I’d fix it

I’d let the browser send an image ID and have the server look it up in a catalogue of approved product images. That gives the shop control over which files the image handler can open.

If the handler needs to accept filenames, I’d reject embedded null bytes during input validation, before calling any file API. I’d also verify that the resolved file is inside the approved image directory and use that same verified path when opening it.

## Regression tests I’d add

| Test case | Expected result |
| --- | --- |
| An approved product image | The handler returns the correct image. |
| A filename containing an embedded null byte | Validation rejects the request before any file is opened. |
| A private test image with the same extension as an approved image | The handler denies access and returns no private image data. |

For the second test, I’d record calls to the file-opening function. A generic error response alone wouldn’t tell me whether the application rejected the input or tried to open a file and failed.

## What I’ll remember

The question I’ll take from all five labs is **“How does the server know the file it opens is one it’s allowed to serve?”** In this lab, answering that meant checking that every component agreed on the filename and that the file belonged to the shop’s approved collection.

[MITRE CWE-158 · Null byte handling](https://cwe.mitre.org/data/definitions/158.html) · [PortSwigger · Preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
