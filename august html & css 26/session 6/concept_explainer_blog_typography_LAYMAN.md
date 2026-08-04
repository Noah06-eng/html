# Concept Explainer (Plain-Language Version): Long-Form Typography & Pseudo-Elements

## Why long articles need different typography rules

A pricing card or a profile card gets read in a few seconds. A blog
article might get read for several minutes straight. That difference
matters a lot for typography - small readability problems that go
completely unnoticed on a short card become genuinely tiring across a
long article. This session is specifically about the typography choices
that make long-form reading comfortable.

## Building a real typography scale

So far, font sizes have been picked somewhat arbitrarily, element by
element. A **typography scale** is a small, deliberate SET of sizes, used
consistently throughout a page, so headings and body text always feel
proportionally related to each other, rather than randomly chosen.

```css
html {
    font-size: 16px;
}

body {
    font-size: 1rem;      /* 16px */
    line-height: 1.7;
}

h1 { font-size: 2.5rem; }    /* 40px */
h2 { font-size: 1.75rem; }    /* 28px */
h3 { font-size: 1.25rem; }     /* 20px */
```

Notice every size here is a `rem` value (from Session 2) - meaning if you
ever change the ROOT `font-size` later, every heading and the body text
all scale together automatically, staying proportionally consistent to
each other. This is exactly why `rem` was recommended for font sizes back
in Session 2.

## "Measure" - comfortable line length

**Measure** is a typography term for how many characters fit on a single
line of text. Lines that are too WIDE are surprisingly tiring to read -
your eye has to travel a long distance and can lose its place finding the
start of the next line. Lines that are too NARROW break up your reading
rhythm constantly, forcing your eye to jump down too often. There's a
well-known comfortable range: roughly 50-75 characters per line for body
text.

```css
article {
    max-width: 65ch;
    margin: 0 auto;
}
```

**`ch`** is a new unit meaning "the width of the number `0` character, in
the current font." Setting `max-width: 65ch` gives you a genuine target
measure of roughly 65 characters per line - regardless of the actual
screen size, this keeps line length comfortably within the ideal reading
range, which is precisely why `ch` exists as a unit in the first place.

## Semantic images with captions: `<figure>`/`<figcaption>`

```html
<figure>
    <img src="photo.jpg" alt="A description of the photo">
    <figcaption>A caption describing what's shown above.</figcaption>
</figure>
```

`<figure>` groups an image (or similar self-contained content) together
with its caption, as one single semantic unit. This means a screen reader
or search engine correctly understands that the caption specifically
belongs to that image, rather than reading as just another disconnected
paragraph sitting nearby.

## Styling a blockquote with a decorative quote mark

```css
blockquote {
    border-left: 4px solid #222;
    padding-left: 1.5rem;
    font-style: italic;
    position: relative;
}

blockquote::before {
    content: "\201C";
    font-size: 3rem;
    color: #ccc;
    position: absolute;
    left: -1rem;
    top: -1rem;
}
```

`\201C` is a **Unicode escape** - a way of referencing one specific
character (here, a large, elegant "curly" opening quotation mark: “) by
its code number, rather than needing to type the actual character
directly, which can be awkward depending on your keyboard or operating
system. This whole technique reuses `::before` and `position: absolute`
from Session 5, just applied to a brand new use case - a nice example of
how a small set of CSS tools keeps solving new-looking problems.

## A decorative drop cap with `::first-letter`

```css
.article-intro::first-letter {
    font-size: 3.5rem;
    font-weight: 700;
    float: left;
    line-height: 1;
    margin-right: 0.5rem;
}
```

`::first-letter` is another pseudo-element (a relative of `::before`),
but instead of inserting brand new content, it selects the actual FIRST
letter already present in the element's own text, letting you style just
that one character differently. This is the classic "drop cap" effect
seen at the start of chapters in many printed books and articles.

**`float: left`** is a new property here - it pulls the letter just far
enough out of the normal flow that the paragraph's following text wraps
around its right side, instead of the next line starting cleanly
underneath it. This is an older layout tool, mostly replaced today by
Flexbox and Grid for general page layout - but it remains the standard,
correct way to achieve this specific "text wraps around a big letter"
drop-cap effect.

## Quick self-check

If you wrote this CSS:

```css
blockquote::before {
    font-size: 3rem;
    color: #ccc;
    position: absolute;
    left: -1rem;
    top: -1rem;
}
```

...but forgot to include `content: "\201C"`, what would happen?

<details>
<summary>Answer</summary>

Nothing would appear at all - the entire `::before` pseudo-element simply
would not render. `content` is a REQUIRED property for `::before` (and
`::after`) to show up in the first place; without it, the browser treats
the pseudo-element as not existing, regardless of any other styling
you've given it. This is a genuinely easy detail to forget, and worth
double-checking any time a `::before`/`::after` seems to silently not be
working.
</details>
