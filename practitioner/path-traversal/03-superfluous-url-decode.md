[← Path Traversal](README.md) · [All topics](../../README.md)

# File path traversal, traversal sequences stripped with superfluous URL-decode

**Lab 03 · Practitioner · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)

In [Lab 02](02-non-recursive-filtering.md), the filter changed the filename as it removed text. This time, the application changed the filename **after the filter had already accepted it**.

## What the response showed

I completed the lab when the shop’s product image handler returned text from the designated system file. That response confirmed that the handler could read outside the image directory. To understand why, I went back to the order of operations described in the lab.

## Why the extra decoding mattered

Consider a harmless image name. In a URL, `blue%20shirt.jpg` can represent `blue shirt.jpg`. Decoding turns the encoded space into a literal space. The same process can also change characters that affect how the filesystem interprets a path.

| Stage | What happened in the lab |
| --- | --- |
| Filename check | The application checked the filename for traversal sequences and accepted it. |
| Extra URL decoding | The application decoded the accepted value again, changing its meaning as a path. |
| File access | The image handler opened the file using the changed path. |

The filter made its decision on one version of the filename. The filesystem received another. That gap explains how a request could pass the check and still lead outside the image folder.

## How I’d fix it

I’d have the shop accept an image ID and look up the approved file on the server. That keeps the choice of filesystem path with the application.

If the feature needs filenames, I’d first check what the web framework already decodes and remove the redundant decoding step. I’d then validate the final name against an allowlist and verify that the resolved file is inside the image directory before opening it.

## Regression tests I’d add

| Test case | Expected result |
| --- | --- |
| An approved image with a space in its name | The shop returns the correct image after normal URL decoding. |
| An unknown name that would match an approved image only after an extra decoding pass | The handler rejects it and never opens the image. |
| A filename that resolves to a harmless test file outside the image directory | The handler denies access and returns none of the file’s contents. |

The second test is the one I’d keep specifically for this bug. It would catch an accidental second decode even if every file in the test stayed inside the image folder.

## What I’ll remember

When I see a filename check, I’ll ask **“Can anything still change this value before the file is opened?”**

[Further reading · PortSwigger’s guide to preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
