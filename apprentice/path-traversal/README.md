[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/file-path-traversal)

# Path Traversal

**Apprentice**

A shop needs to serve the photo for a product. This lab showed me how letting the browser supply a filename could give a customer access to other files on the server.

## Writeup

- [File path traversal, simple case](01-file-path-traversal-simple-case.md)

## What I learned

The image directory gave the shop a place to start looking for a file. It didn’t guarantee that the file the server opened would still be inside that directory.

I’d test the fix with a published photo and a private draft that share a filename. A page that displays a valid image could still be showing the wrong one, so I’d compare the response with the exact photo the shop approved.

## Portfolio summary

I learned how a product image request can expose private files when the server trusts a supplied filename. I’d map image IDs to published files and limit what the image service can read.
