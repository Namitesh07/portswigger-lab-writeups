[← Path Traversal](README.md) · [All topics](../../README.md)

# File path traversal, traversal sequences blocked with absolute path bypass

**Lab 01 · Practitioner · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)

For my first Practitioner lab, I worked on a shop’s product images. The feature had a simple job. Given a product image name, it should return a picture from the shop’s image folder. I completed the lab by retrieving the designated system file through that same feature.

## What the response showed

| Request | What the application returned |
| --- | --- |
| A normal product image request | The image the shop needed to display |
| The request that completed the lab | Text from a system file outside the image folder |

The important evidence was the **content of the response**. An error or a missing picture alone wouldn’t have told me whether the server had read a file outside the folder. The returned text did.

## Why the filter fell short

The application blocked sequences that move up through parent directories. That left a gap in the way it handled filenames.

A relative path needs a starting directory. An absolute path already specifies a location from the filesystem root. In this lab, the image folder served as the starting point for relative names, but the application never enforced it as the limit on which files it could serve.

That explains how the filter could work as designed and the application could still disclose a file. The result confirmed a read outside the image folder. It didn’t establish that every file was readable or that I could change anything on the server.

## How I’d fix it

I’d have the shop accept an image ID and look it up in a server-side catalogue of approved images. That lets the browser choose a product image while the server controls the file location.

If the feature has to accept filenames, I’d restrict them to approved names, resolve the final path and use a filesystem-aware check to ensure it stays inside the image directory before opening it.

**Regression test.** In a test environment, I’d put a harmless text file just outside the image folder. A valid product image should still load, and the image handler should reject any request that resolves to the test file without returning its contents.

## What I’ll remember

A default folder answers “Where does the search start?” The question I’ll ask next time is **“Which files is this feature allowed to return?”**

[Further reading · PortSwigger’s guide to preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
