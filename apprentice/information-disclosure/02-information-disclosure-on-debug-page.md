[← Information disclosure](README.md) · [Apprentice topics](../README.md)

# Information disclosure on debug page

[Original lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page) · **Apprentice**

I found this lab harder than the [previous one](01-information-disclosure-in-error-messages.md). In that lab, the product page itself returned the error that exposed the framework version. Here, the information was on a separate debug page, and finding that page was where I needed help.

## Where I got stuck

PortSwigger’s solution uses **Find comments**, one of the [Engagement tools](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools) in Burp Suite Professional. I’m using Community Edition, so I didn’t use that tool. I copied the debug page path from the official solution and used it to finish the lab.

I’d like to revisit the discovery part on my own. That’s the part the solution gave me.

## What the lab showed

The debug page displayed information about the environment the application was running in. One of the values it exposed was the application’s secret key.

In the first lab, the error told me which software the shop was running. This time, the page returned a secret the application used. That difference changes what I’d do after fixing the page.

## Why it happened

The application made a developer diagnostic page available to visitors. It included environment variable values in the response, so anyone who could view the page could read information intended for the application.

Keeping a secret in an environment variable can keep it out of the source code. The application can still disclose it if it prints its configuration in a response.

## How I’d prevent it

I’d disable the debug page in production. If the support team needed to check the configuration, I’d give them a restricted view that reports whether required settings are present without displaying their values.

I’d also replace the exposed key and retire the old one. Taking the page down stops further disclosure, but anyone who already saw the key could still have a copy.

## How I’d test the fix

I’d use a dummy secret with a recognisable value in a test deployment configured like production.

| Check | Expected result |
| --- | --- |
| A visitor requests the debug page | The application returns no diagnostic output. |
| An authorised support user checks the configuration | The view confirms the setting is present without including the dummy value in the response. |
| The required setting is missing | Support can identify the missing setting without needing a dump of the environment. |

## What I’ll remember

For a configuration check, I’d ask **“Does the person troubleshooting this need to see the secret, or just know that it’s set?”**

[OWASP · Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
