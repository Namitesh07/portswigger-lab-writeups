[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# DOM XSS in jQuery selector sink using a `hashchange` event

[Original lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event) · **Apprentice**

The homepage had a small convenience feature. A link could take a reader straight to a particular blog post by scrolling to its title. What stood out to me was that the browser could do this without requesting another page.

## What the lab showed

In the [previous jQuery lab](05-dom-xss-jquery-href-location-search.md), the page used a query parameter to decide where a link would go. Here, the page used the URL fragment to find a post that was already in the document.

I found it useful to separate three parts of the feature.

| Part | Role in the lab |
| --- | --- |
| Source | `location.hash` supplied the fragment containing the post title. |
| Event | `hashchange` told the page when the fragment changed. |
| Sink | The page passed a selector built from the title to jQuery’s `$()` function. |

The lab demonstrated that JavaScript could run during what should have been a simple lookup.

## Why it happened

The page needed to find an existing heading. The version of jQuery used in the lab could also interpret a string passed to `$()` as HTML and create elements. In this case, the title from the URL could change a lookup into an instruction to create markup.

There’s a detail here that matters when I’m using Burp Suite. The browser leaves the fragment out of the HTTP request. A request in Proxy history can show which page loaded, but it won’t show the fragment that the page’s JavaScript read.

## How I’d prevent it

For a page that already contains the posts, I’d give each heading a stable, unique ID and use the browser’s built-in fragment navigation.

```html
<a href="#post-42">Read the field notes</a>

<h2 id="post-42">Field notes from the workshop</h2>
```

The browser can now locate the heading directly. The post title can change without breaking a saved link, and the page no longer needs to build a jQuery selector from the URL.

## How I’d test the fix

- Open a saved link and check that it lands on the intended heading.
- Follow a link to a different post on the same page and check that the browser moves to the new heading.
- Give two posts the same visible title but different IDs. Each link should still reach the right post.

The last test is the one I’d keep. It checks that the feature identifies a post independently of the words in its title.

## What I’ll remember

Before writing an event handler, I’ll ask **what the browser already does for me**. Here, a regular link handles the scrolling and removes the risky string interpretation altogether.

[MDN · URL fragments](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment) · [MDN · hashchange](https://developer.mozilla.org/en-US/docs/Web/API/Window/hashchange_event) · [jQuery · Selecting and creating elements](https://api.jquery.com/jQuery/)
