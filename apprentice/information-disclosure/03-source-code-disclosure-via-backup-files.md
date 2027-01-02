[← Information disclosure](README.md) · [Apprentice topics](../README.md)

# Source code disclosure via backup files

[Original lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files) · **Apprentice**

In the [debug page lab](02-information-disclosure-on-debug-page.md), the running application displayed a secret. This time, a backup copy of the source code was enough to expose one.

## Where I got stuck

I had no idea where to start, so I read just the first step of PortSwigger’s solution. It suggested visiting `/robots.txt`. That was the only hint I used. I found the rest of the lab straightforward.

I’d already written about `robots.txt` in the [first Access Control lab](../access-control/01-unprotected-admin-functionality.md). I knew what the file was for, but it didn’t occur to me here until I saw the hint.

## What the lab showed

The shop’s web server made a backup of its source code available to visitors. The code contained a hard-coded database password, so anyone who could read the backup could also read the password.

The distinction that stuck with me was between running a file and serving it. The shop didn’t have to run any of the backup code for the disclosure to happen. It only had to send the file as text.

## Why it happened

Two decisions made the leak more serious. The backup was stored where the public web server could serve it, and the application kept a database password in the code being copied.

A rule in `robots.txt` asks crawlers to stay away from a location. It leaves the decision to serve a file with the web server. Removing the rule would leave the backup just as accessible.

## How I’d prevent it

I’d keep backups in private storage and build the public site from an explicit list of files intended for release. I’d have the application load its database password from a secrets manager so future copies of the code wouldn’t contain it.

I’d also rotate the exposed password. Moving the backup would stop new downloads, but it wouldn’t change the password in copies people might already have.

## How I’d test the fix

I’d use a test deployment with a harmless backup file containing a unique phrase.

| Check | Expected result |
| --- | --- |
| Build the public site | The release contains the expected public files and excludes the backup. |
| Check what a visitor can download | Public files still load. The server never returns the backup or its test phrase. |
| Restore the backup through the authorised process | The restored file contains the expected phrase. |

I’d keep the restore test because accidentally deleting every backup would also pass the first two checks.

## What I’ll remember

When I review a backup process, I’ll ask two questions. **Who can retrieve a copy, and what secrets would they inherit with it?**

[RFC 9309 · Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html) · [OWASP · Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
