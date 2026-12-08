In HTML, the `<pre>`{.html} tag is used to display preformatted text. Unlike normal paragraph text, whitespace inside a `<pre>`{.html} element is preserved, including spaces, tabs, and line breaks.

For example, the following image shows how preformatted text is displayed with the same spacing and line breaks as written:

![Some pre-formatted text with a monospaced font. The first line is in bold and the second is indented](resources/pre-example.png)

This was created using the following HTML code:

```html
<pre>
<strong>This is a sample of preformatted text.</strong>
    It preserves spaces and line breaks.
</pre>
```

HTML is still parsed inside `pre`{.html}. In the example above, the `<strong>`{.html} tag is interpreted as HTML, so the text "This is a sample of preformatted text." is displayed in bold.

Note that long lines inside `pre`{.html} usually do not wrap. For example, the following image shows content created using a single line in the HTML source:

![A pre box containing text that does not wrap and requires horizontal scrolling](resources/pre-horizontal-scroll.png)

The `pre`{.html} tag can have custom styling applied to it across the site, which provides the styling (such as the font and background) seen in the above examples.
