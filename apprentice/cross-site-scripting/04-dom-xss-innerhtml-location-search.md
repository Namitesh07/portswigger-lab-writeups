[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# DOM XSS in `innerHTML` sink using source `location.search`

[Original lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink) · **Apprentice**

If I search a blog for `How does <mark> work?`, I expect the results page to show the question exactly as I typed it. The angle brackets are part of what I’m looking for.

## What the lab showed

The blog’s search page read the search term from the URL and displayed it inside a `div`. The pop-up that completed the lab showed that the browser could execute JavaScript while displaying the search term.

In the [previous DOM XSS lab](03-dom-xss-document-write-location-search.md), the search tracker used `document.write()`. This time, the page updated an element that already existed. Comparing the two helped me separate the **source** of the data from the **sink** that interpreted it.

| | Previous lab | This lab |
| --- | --- | --- |
| Source | `location.search` | `location.search` |
| Sink | `document.write()` | `innerHTML` |
| Purpose | Track a search | Display the search term |

## Why it happened

Assigning a string to `innerHTML` asks the browser to parse it as HTML and replace the element’s contents with the result. In my example, the browser would treat `<mark>` as the start of a highlighting element. The reader would lose the very tag they were searching for.

That harmless example illustrates the parsing mistake. The lab demonstrated its security impact by showing that JavaScript could run in the page.

## How I’d prevent it

I’d keep the results count and surrounding label in the page template and give the search term its own element. Then I’d set just that element’s text.

```js
function displaySearchTerm(element, term) {
  element.textContent = term;
}
```

Setting `textContent` replaces the element’s children. Giving the term its own element keeps the rest of the heading intact.

## How I’d test the fix

I’d use the same question from the opening example in a browser test.

```js
const label = document.createElement("span");
const term = "How does <mark> work?";

displaySearchTerm(label, term);

console.assert(label.textContent === term, "Keep the complete search term");
console.assert(label.childElementCount === 0, "Create no HTML elements");
```

The first check catches a fix that strips out part of the question. The second checks that the browser created no markup from it.

## What I’ll remember

The search tracker could do its job without touching the page. The results heading needed to display text. Asking what each feature actually needed made the choice of fix much clearer to me.

[MDN · Element.innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) · [MDN · Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
