[← OS command injection](README.md) · [Apprentice topics](../README.md)

# OS command injection, simple case

[Original lab](https://portswigger.net/web-security/os-command-injection/lab-simple) · **Apprentice**

In the [SSRF labs](../server-side-request-forgery/README.md), I followed the stock check from the shop to another service. This time, the same **Check stock** button led me to a question about the shop’s own server. Why did looking up a quantity involve a shell?

## What the lab showed

The shop took a product ID and a store ID from the browser, included both in a shell command and sent the command’s output back to the page.

I’d expect the response to tell me how many units were available. In this lab, it could also tell me which operating system account ran the command. That account belonged to the server process, separate from any customer account on the shop.

## Why it happened

The shop needed two values to look up a stock level. It put those values into the same text that told the shell what to run. The shell interpreted the whole string, so input from the browser could change the operation the server performed.

Returning the raw output made the problem visible. Even if the page displayed only a number, the shell could still have carried out an unintended operation before the shop formatted the response.

## How I’d prevent it

I’d replace the shell command with a direct call to the inventory service. I’d validate both IDs on the server, pass them as separate values and return the quantity from the result.

If the shop had to keep an external inventory program, I’d fix the executable in the application’s configuration and use a process API that passes arguments separately with the shell disabled. I’d give the program only the permissions it needs to read stock levels.

## How I’d test the fix

For the direct inventory lookup, I’d use a test inventory with a known quantity at one store and no stock at another. I’d record calls to the inventory service and check whether the application started a shell during either lookup.

| Test case | Expected behaviour |
| --- | --- |
| Valid product at the first store | The page shows the expected quantity. |
| Same product at the second store | The page shows zero units available. |
| Malformed product or store ID | The shop rejects the request before calling the inventory service. |

I’d expect no shell process in any of these cases. I’d keep the zero-stock test because a valid result of zero should still be distinguishable from a failed lookup.

## What I’ll remember

When I review a feature like this, I’ll ask **“What reads the product ID next, and how does it interpret that value?”**

[OWASP · OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
