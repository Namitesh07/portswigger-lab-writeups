[← Cross-site scripting](README.md) · [Apprentice topics](../README.md)

# Reflected XSS into attribute with angle brackets HTML-encoded

[Original lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded) · **Apprentice**

If I search for `27" monitors under $300`, the quotation mark is part of the screen size. In the HTML that puts my search term back into the search box, the same character can mark the end of an attribute value.

## What the lab showed

The blog returned my search term in the search field’s `value` attribute. It encoded the angle brackets, but the browser could still interpret part of the input as an additional attribute. The lab’s pop-up confirmed that JavaScript could run in the page.

That made me revisit the [first reflected XSS lab](01-reflected-xss-html-context.md). Both search pages returned user input, but the browser was reading it in two different places.

| Where the search term appears | What the page needs to preserve |
| --- | --- |
| Between the tags of a results heading | The search term stays plain text. |
| Inside the search field’s quoted `value` attribute | The entire search term stays within that one value. |

## Why it happened

The page handled characters that could introduce a new HTML tag. It missed the quotation mark that could end the existing attribute value. The browser could then read the rest of the input as part of the tag itself.

## How I’d prevent it

I’d keep the element and attribute names fixed, quote the value and use the template engine’s HTML attribute encoder when rendering the search term.

For the monitor example, this is one safe way the resulting HTML could look.

```html
<input type="search" name="search" value="27&quot; monitors under $300">
```

The browser reads `&quot;` as a quotation mark within the value. The person using the search box still sees `27" monitors under $300`.

## How I’d test the fix

I’d check both the text in the field and the structure of the parsed element.

- Search for `27" monitors under $300` and confirm the field keeps the quotation mark and every word after it.
- Search for `A & B < C` and confirm the field shows the original characters exactly once.
- Compare the input’s attribute names with those from a normal search. Only the value should change.

## What I’ll remember

**Where does the browser think this value ends?** That question explains why a search term can be safe to display in a heading and still need different handling inside a form field.

[OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
