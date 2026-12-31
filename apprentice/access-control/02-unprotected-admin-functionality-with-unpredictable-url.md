[← Access control](README.md) · [Apprentice topics](../README.md)

# Unprotected admin functionality with unpredictable URL

[Original lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) · **Apprentice**

The [first lab](01-unprotected-admin-functionality.md) left me with a useful way to think about this one. Suppose a customer and an administrator both bookmark the same administration page. What should happen when each of them opens it tomorrow?

## What the lab showed

The shop gave its administration panel an address that would be difficult to guess. The application also included that address in JavaScript it sent to the browser.

Once the address was known, the panel still allowed someone without administrator privileges to delete an account. The unusual address had changed how easy the panel was to find. The permissions were the same as in the first lab.

## Why it happened

The page used JavaScript to decide whether to show an admin link. A customer could receive the code for that decision even when the menu never displayed the link.

That helped me separate two responsibilities. The menu helps people find features they can use. The server handling each request has to check what the current user is allowed to do, however they reached the page.

## How I’d prevent it

I’d check the current user’s permissions on the server before returning the panel or processing any account changes. I’d still leave the link out of a customer’s menu to keep the navigation useful.

## How I’d test the fix

I’d give an administrator and a customer the same saved link in a test environment. I’d also include a former administrator because that person has a perfectly ordinary reason to know the address.

| Who opens the bookmark? | Expected result |
| --- | --- |
| Current administrator | The panel shows the user list. |
| Customer | The server withholds the panel and all user data. |
| Former administrator whose access has been revoked | The saved link no longer gives access. |

I’d also check what happens if the former administrator left the page open. The server should reject a later account change even if the old page still shows the controls.

## What I’ll remember

I like the bookmark test because it takes guessing out of the picture. **Would the feature still be safe if everyone knew its address?**

[PortSwigger · Access control](https://portswigger.net/web-security/access-control)
