[← Access control](README.md) · [Apprentice topics](../README.md)

# Insecure direct object references

[Original lab](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references) · **Apprentice**

In the [Path Traversal lab](../path-traversal/01-file-path-traversal-simple-case.md), I wanted to keep file requests inside the product image directory. This lab gave me a case where a file could be in exactly the right directory and still belong to the wrong person.

## What the lab showed

The shop saved live chat conversations as text files. Each transcript had its own download URL. The shop could return a private conversation to someone who hadn’t taken part in it.

One of the transcripts contained a password. In the [previous lab](08-user-id-controlled-by-request-parameter-with-password-disclosure.md), the shop exposed a password on an account page. Here, an ordinary chat download carried the same risk.

## Why it happened

The download URL identified a file. The server used that reference to retrieve the transcript without checking whether the person requesting it had permission to read that conversation.

That’s an **insecure direct object reference (IDOR)**. The object in this case was a text file. Even a check that allowed only genuine transcripts from the correct folder would still accept another customer’s transcript.

## How I’d prevent it

I’d keep transcripts outside the publicly served folder and associate each one with its conversation. On every download, the server would check whether the signed-in customer took part in that conversation before sending the file.

If support agents needed access, I’d give them a separate permission limited to the conversations they’re responsible for. I’d also give customers a secure password reset option so they never need to share a password in chat.

## How I’d test the fix

I’d create two test conversations with different customers and put a distinct, harmless phrase in each one. Then I’d keep the requested transcript the same and change only who was asking for it.

| Who requests the first transcript? | Expected result |
| --- | --- |
| The customer who took part | The download contains the first conversation’s phrase and none of the second. |
| The other customer | The server denies access and returns no transcript content. |
| A signed-out visitor | The server requires sign-in without sending any part of the conversation. |

I’d repeat the test for the second transcript. That would also catch a mix-up where the shop always sends the first file, even when both customers use their own download links.

## What I’ll remember

The admin panel labs made me ask who could use a feature. Both customers here could legitimately use the download feature. The question that mattered was **“Who can read this particular conversation?”**

[OWASP · Insecure direct object reference prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
