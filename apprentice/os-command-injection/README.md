[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/os-command-injection)

# OS command injection

**Apprentice**

A stock check needs a product ID and a store ID. This lab showed me how those two values could influence what the server ran when the shop used a shell to look up inventory.

## Writeup

- [OS command injection, simple case](01-os-command-injection-simple-case.md)

## What I learned

The stock checker helped me separate what the server did from what the browser displayed. Hiding the command output would change the page, but the shell would still interpret the customer’s input.

I’d check the fix from both sides. The customer should get the right quantity, including zero for an empty shelf. On the server, I’d verify that the lookup no longer starts a shell.

## Portfolio summary

I learned how including user input in a shell command can change what a server executes. I’d use a direct inventory lookup, validate both identifiers and verify that stock checks never start a shell.
