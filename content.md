In HTML, the `<pre>`{.html} tag is used to display preformatted text. Unlike normal paragraph text, whitespace inside a `<pre>`{.html} element is preserved, including spaces, tabs, and line breaks.

For example, the following content is displayed with the same spacing and line breaks as written:

<pre>
<strong>This is a sample of preformatted text.</strong>
    It preserves spaces and line breaks.
</pre>

This was created using the following HTML code:

```html
<pre>
<strong>This is a sample of preformatted text.</strong>
    It preserves spaces and line breaks.
</pre>
```

HTML is still parsed inside `pre`{.html}. In the example above, the `<strong>`{.html} tag is interpreted as HTML, so the text "This is a sample of preformatted text." is displayed in bold.

Note that long lines inside `pre`{.html} usually do not wrap. For example, the following content is created using a single line in the HTML source:

<pre>
This is a very long line of preformatted text that does not wrap. It just goes on and on and on and on and on and on and on and on and on and on and on and on and on and on.
</pre>

In the Atomic Learning platform, the `pre`{.html} tag has custom styling (such as the different font and background) applied to it across the site, which provides the styling seen in the above examples.
