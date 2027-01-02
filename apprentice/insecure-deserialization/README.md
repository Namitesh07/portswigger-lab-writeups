[← Apprentice topics](../README.md) · [PortSwigger topic guide](https://portswigger.net/web-security/deserialization)

# Insecure deserialization

**Apprentice**

A shop needs to remember who I am between requests. This lab explored what happens when the shop sends a user object to my browser and later trusts the permissions in the copy it gets back.

## Writeups

- [Modifying serialized objects](01-modifying-serialized-objects.md)

## What I learned

I’d be careful about treating a user object as trustworthy just because the application can read it. A role can have the right data type and still describe permissions the customer never had.

I’d also test what happens when an administrator loses access during an active session. That gives me a way to check whether the shop uses current permissions or relies on a decision it made at sign-in.
