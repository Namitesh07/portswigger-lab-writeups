[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# Stored XSS into HTML context with nothing encoded

[Original lab](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded) · **Apprentice**

In the [reflected XSS lab](01-reflected-xss-html-context.md), the search request carried the input and the response displayed it. In this lab, the request that mattered most was the one that **loaded the blog post later**.

## What the lab showed

The blog saved a comment and included it in the page when someone viewed the post. The pop-up that completed the lab appeared when the browser displayed that page. The reader didn’t have to submit the comment.

That timing helped me separate two questions.

| Question | What the lab showed |
| --- | --- |
| Why was the XSS stored? | The application kept the comment and returned it in a later response. |
| Why could the comment run code? | The page included the comment in HTML without encoding it as text. |

## Why it happened

Saving a comment is normal behaviour for a blog. The mistake was treating the saved value as safe to insert directly into the page. The browser could interpret part of a reader’s comment as markup from the site itself.

That also explains why the issue could affect other readers. Anyone viewing the post could receive the same saved content.

## How I’d prevent it

For plain-text comments, I’d use a template that automatically escapes the comment body for HTML when rendering the post. Putting that protection in the rendering code also covers comments saved before the fix.

## How I’d test the fix

I’d start with a comment saved before the fix that says `What does <em> mean?`. Then I’d add the same comment after the fix and open the post in a separate browser session.

Both comments should display the full question, including the angle brackets. Neither should create an `em` element. If only the newer comment displays correctly, I’d check whether the fix protects older comments too.

## What I’ll remember

When reviewing a feature that saves user input, I’ll follow it beyond the submission form. **Who sees this value later, and how does their browser interpret it?**

[OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
