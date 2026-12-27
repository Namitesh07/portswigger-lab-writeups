[← All topics](../../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/file-path-traversal)

# Path Traversal

**Practitioner · Completed** · 5 of 5 writeups published

I completed all five Practitioner labs on Path Traversal. Each one used a shop’s product images to explore the same question. How does the server know that the file it opens belongs to the shop’s public image collection?

## Lab index

Each lab name opens PortSwigger. The last column links to my published notes.

| # | Academy lab | My writeup |
| :---: | --- | --- |
| 01 | [Absolute paths](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass) | [Read writeup](01-absolute-path-bypass.md) |
| 02 | [Non-recursive filtering](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively) | [Read writeup](02-non-recursive-filtering.md) |
| 03 | [Extra URL decoding](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode) | [Read writeup](03-superfluous-url-decode.md) |
| 04 | [Path prefix validation](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path) | [Read writeup](04-validation-of-start-of-path.md) |
| 05 | [File extension validation](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass) | [Read writeup](05-file-extension-null-byte-bypass.md) |

## What I learned across the five labs

The first lab showed me why a default folder alone can’t restrict file access. In Labs 02 and 03, filtering and decoding changed what the application passed to the filesystem. Labs 04 and 05 showed why checking either end of a filename leaves the server guessing about the file it will actually open.

My preferred design is to give each product image an ID and let the server map it to an approved file. To test that design, I’d check both sides of the rule. A customer should get the right product image, and a private file should stay private even if it has the same name or extension.

*This index covers the five Practitioner labs. I completed the Apprentice lab separately.*

## Portfolio summary

I learned how decoding a filename after validation can expose files outside the image directory. I would map image IDs to approved files on the server and verify that each resolved path stays inside that directory.
