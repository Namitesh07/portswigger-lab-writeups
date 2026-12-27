[← Path Traversal](README.md) · [All topics](../../README.md)

# File path traversal, traversal sequences stripped non-recursively

**Lab 02 · Practitioner · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively)

In [Lab 01](01-absolute-path-bypass.md), the shop used its image folder as a starting point for relative filenames. In this lab, the shop also edited the filename before opening the file. That raised a question for me. **What does the filesystem see after the filter finishes?**

## What the response showed

I completed the lab when the product image handler returned the contents of the designated system file. The response body confirmed that the handler could read a file outside the image directory. A broken image on the page alone wouldn’t have proved that.

## What “non-recursive” means here

The filter made one pass over the supplied filename and removed the traversal sequences it recognised. One pass can remove several matches. The important detail is that the filter never checked the result of those removals.

Deleting text can bring previously separated characters together. In this lab, the edited filename could still contain a parent-directory reference. The filesystem interpreted that final name when it opened the file.

That’s the distinction I want to remember from these two labs. The first was about **where a path starts**. This one was about **how a path changes before the application uses it**.

## How I’d fix it

I’d let the browser request an image by ID and have the server look up the corresponding file in a catalogue of approved images. An unknown ID should fail before the application tries to open a file.

If the application needs to accept filenames, I’d allow only approved names and check that the resolved file is inside the image directory before opening it. Repeating the filter would still leave the application without a direct check on which file it’s about to serve.

### Regression tests I’d add

| Test case | Expected result |
| --- | --- |
| An approved product image | The handler returns the correct image. |
| An unrecognised name that would become valid after editing | The handler rejects the name without silently changing it. |
| A path that resolves to a harmless test file outside the image directory | The handler denies access and returns none of the file’s contents. |

## What I’ll remember

When I review a filter that rewrites input, I’ll trace the value all the way to the operation that uses it. Here, the security check that mattered was whether the **file being opened** belonged to the shop’s image collection.

[Further reading · PortSwigger’s guide to preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
