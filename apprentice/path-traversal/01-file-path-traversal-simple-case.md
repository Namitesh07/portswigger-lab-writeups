[← Path Traversal](README.md) · [Apprentice topics](../README.md)

# File path traversal, simple case

[Original lab](https://portswigger.net/web-security/file-path-traversal/lab-simple) · **Apprentice**

A broken product image would tell me very little about what the shop sent back. The browser might have received an empty response, an error page or a perfectly readable text file. Those outcomes could look the same on the product page.

## What the lab showed

The shop used the `filename` parameter in an image request to decide which file to open. In this lab, the image response could contain the contents of a system file outside the product image directory.

The detail that mattered to me was **what came back in the response body**. Once the server sent the file contents, the disclosure had already happened, even if the browser couldn’t display them as an image.

## Why it happened

The shop started with its image directory and added the filename supplied by the browser. The filesystem interpreted the resulting path, including any references to parent directories. That let the final path point outside the folder where the lookup started.

The server process had permission to read the file. The shop still needed to decide whether a customer should be able to download it through a product page.

## How I’d prevent it

I’d give each published image an ID. The server would look up that ID in the product catalogue and serve only the file registered for it. If the lookup failed, I’d return an error without trying the supplied value as a filename.

I’d also limit the image service’s read access to the files it needs. That would reduce the impact of a mistake in the lookup code.

## How I’d test the fix

I’d put two images with the same filename in a test shop. One would be a published product photo and the other an unpublished draft in a separate directory. I’d give them visibly different content and compare the response bytes with the original files.

| Test case | Expected behaviour |
| --- | --- |
| Published image ID | The response matches the published photo exactly. |
| Unknown image ID | The shop returns an error without opening a file. |
| A filename supplied in place of an ID | The shop rejects it and returns neither image. |

I’d check the file access log as well. That would tell me whether the shop opened the private draft even if it never sent the contents back.

## What I’ll remember

The [Practitioner labs](../../practitioner/path-traversal/README.md) covered several ways a filename could pass a check. This example gives me a simpler question to ask first. **Why does the browser get to choose a filesystem path at all?**

[OWASP · Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
