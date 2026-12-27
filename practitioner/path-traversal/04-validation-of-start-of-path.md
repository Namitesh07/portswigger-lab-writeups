[← Path Traversal](README.md) · [All topics](../../README.md)

# File path traversal, validation of start of path

**Lab 04 · Practitioner · Completed**  
[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)

The shop only needed to know which product image to display. In this lab, the browser sent the **full path to the file**. That gave the browser a say in where the server looked for the image.

## What the response showed

I completed the lab when the product image handler returned text from the designated system file. The shop had accepted the start of the path, yet the file it served was outside the image folder.

The response confirmed read access to that specific file. I couldn’t infer from it which other files the shop could read or whether it could modify them.

## Why the prefix check fell short

The application compared the first part of the supplied path with the expected folder name. The filesystem had to interpret the entire path, including any later references to parent directories, to determine which file to open.

In [Lab 03](03-superfluous-url-decode.md), an extra decoding step changed the input after validation. Here, the text could stay exactly the same throughout. **The check only considered the beginning of the path, while the rest of it could change the destination.**

## How I’d fix it

I’d have the browser send an image ID. The server could then look up the approved file in its product catalogue and reject unknown IDs before accessing the filesystem.

If the handler still needs to accept paths, I’d resolve the trusted image directory and the requested file to their actual filesystem locations, including symbolic links. I’d use the filesystem’s path operations to check that the file belongs to that directory before opening it.

## Regression tests I’d add

I’d put two different copies of `shirt.jpg` in a test environment, one in the approved image folder and one in a private folder. I’d give them visibly different contents so the test could tell which file the handler served.

| Test case | Expected result |
| --- | --- |
| The approved product image | The response matches the approved copy. |
| A path that starts with the approved folder but resolves to the private copy | The handler denies access and returns no private image data. |
| A symbolic link inside the image folder that points to the private copy | The handler denies access to the linked file. |

The symbolic link case is an extra test I’d add to the application’s test suite.

## What I’ll remember

When I review a file access check, I’ll ask **“Where does the complete path lead?”** That’s the question the shop needed to answer before serving the image.

[Further reading · PortSwigger’s guide to preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
