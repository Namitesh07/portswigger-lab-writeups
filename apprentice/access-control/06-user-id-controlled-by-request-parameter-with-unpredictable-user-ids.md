[← Access control](README.md) · [Apprentice topics](../README.md)

# User ID controlled by request parameter, with unpredictable user IDs

[Original lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) · **Apprentice**

After the [previous lab](05-user-id-controlled-by-request-parameter.md), I had a question about the account page. If the shop gave every customer an ID that was almost impossible to guess, would that keep their account details private?

## What the lab showed

The shop identified each user with a globally unique identifier (GUID). The same person could appear as an author on the public blog and as a customer with a private account.

It makes sense for a reader to see who wrote a post. The problem was that the shop also let a signed-in customer read another author’s private account details, including their API key. Both customers had the same level of access, so this was another case of **horizontal privilege escalation**.

## Why it happened

The GUID told the shop which record to load. The account page still needed to check whether the person making the request had permission to read that record.

That distinction changes how I’d interpret a failed lookup. If the shop rejects a made-up ID, it might simply have no matching account. I’d learn much more from a test where the account exists and belongs to someone else.

## How I’d prevent it

I’d keep the public author page limited to information the author has chosen to publish. For My Account, I’d use the validated session to decide whose private details to load.

I’d keep the unpredictable IDs as an extra precaution. The ownership check should still work even if every reader knows the author’s ID.

## How I’d test the fix

I’d use two test customers with the same role. One would have a published blog post and a unique dummy value in a private account field.

| Test case | Expected result |
| --- | --- |
| A reader opens the public author page | The published details are visible. The private value is absent from the response. |
| The author opens My Account | The response contains the author’s private test value. |
| The other customer requests the author’s private account | The response contains none of the author’s private data. |

The second case gives me confidence in the third. It confirms the private value exists and the shop can return it to the right person.

## What I’ll remember

The question I’d ask during an access control review is **“Would this record still be private if its ID were public?”**

[OWASP · Insecure direct object reference prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
