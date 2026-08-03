# Concept Explainer (Plain-Language Version): HTML Structure & the Box Model

## HTML and CSS: the house analogy

Think of building a house. **HTML** is the structure - the walls, the
rooms, the doors: what exists, and where it is. **CSS** is the paint, the
furniture, the decor: what it all actually looks like. You could build a
house with rooms and walls but no paint or furniture - it would be
usable, just plain and ugly. HTML without CSS is exactly like that: it
works, but it looks completely unstyled.

- **HTML** (HyperText Markup Language) describes the CONTENT and STRUCTURE
  of a page - what's a heading, what's a paragraph, what's a list
- **CSS** (Cascading Style Sheets) describes the APPEARANCE of that
  content - colors, spacing, fonts, positioning

## The basic shape of every HTML page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first web page.</p>
</body>
</html>
```

Breaking down every line:

- **`<!DOCTYPE html>`** — always the very first line of any HTML file. It
  tells the browser "treat this as a modern HTML document."
- **`<html>`** — the outermost container wrapping the entire page
- **`<head>`** — information ABOUT the page that isn't shown directly on
  screen (the title shown in the browser tab, links to CSS files, and
  more)
- **`<body>`** — everything that's actually visible on screen
- **A "tag"** — the basic building block of HTML, written as
  `<tagname>content</tagname>`. Most tags come in matched pairs: an
  opening tag, and a closing tag with a forward slash (`</tagname>`).

## Semantic HTML: naming things by what they actually ARE

Instead of wrapping everything in generic, meaning-less containers, HTML
gives you tags that describe what a section of the page actually *is*.
This is called **semantic HTML**. It matters for two big reasons: it
makes your own code much easier for another human (including future-you)
to read, and it helps tools like screen readers (used by visually
impaired visitors) and search engines correctly understand what your page
contains.

```html
<header>...</header>     <!-- the top of the page: logo, site name, main navigation -->
<nav>...</nav>              <!-- a group of navigation links -->
<main>...</main>              <!-- the main, unique content specific to this one page -->
<section>...</section>          <!-- a distinct, grouped section of related content -->
<article>...</article>             <!-- a self-contained piece of content (a blog post, a card) -->
<footer>...</footer>                  <!-- the bottom of the page: copyright, contact links -->
```

Compare this to `<div>` - a plain, generic container with no built-in
meaning at all. `<div>` still has its place (for purely visual grouping
where no specific meaning applies), but it's good practice to reach for a
semantic tag first whenever one genuinely fits what you're building.

## Block vs. inline: two default behaviors

Every HTML element behaves one of two ways by default, even before any
CSS gets involved:

- **Block-level element** — takes up the FULL available width, and always
  starts on its own new line (examples: `<div>`, `<p>`, `<h1>`,
  `<section>`)
- **Inline element** — only takes up as much width as its own content
  needs, and sits IN LINE alongside surrounding text, without forcing a
  line break (examples: `<span>`, `<a>`, `<strong>`, `<em>`)

```html
<p>This is a paragraph with <strong>bold text</strong> and
<a href="#">a link</a> sitting inline within it.</p>
```

Here, `<strong>` and `<a>` don't break the flow of the sentence - they sit
right in the middle of it, exactly where you'd expect a word to go.

## CSS selectors: choosing WHAT to style

CSS works by **selecting** which HTML elements you want to style, then
describing how they should look. There are three basic ways to select
something, from broadest to most specific:

```css
/* Element selector - targets EVERY <p> tag on the whole page */
p {
    color: #333;
}

/* Class selector - targets any element with class="highlight" */
.highlight {
    background-color: yellow;
}

/* ID selector - targets the ONE specific element with id="main-title" */
#main-title {
    font-size: 2em;
}
```

```html
<p class="highlight">This paragraph has a yellow background.</p>
<h1 id="main-title">This is the one main title.</h1>
```

Notice the syntax difference: a class selector in CSS starts with a dot
(`.highlight`), an ID selector starts with a hash/pound sign
(`#main-title`) - but in the HTML itself, both are written as plain
attributes (`class="highlight"`, `id="main-title"`), with no dot or hash.

**Rule of thumb:** use a **class** for any styling you might want to reuse
on multiple different elements. Use an **ID** only for something that
genuinely appears once on the entire page - there should only ever be one
element on a page with any given ID.

## The box model: every element is a box

Here's something that surprises a lot of beginners: every single HTML
element, no matter what it looks like, is actually a rectangular box under
the hood. CSS's **box model** describes the four layers of that box, from
the inside out:

```
┌─────────────────────────────────────┐
│              margin                  │  <- space OUTSIDE the box, between it and neighboring elements
│  ┌─────────────────────────────┐    │
│  │           border              │    │  <- the box's own visible edge/outline
│  │  ┌───────────────────────┐   │    │
│  │  │        padding          │   │    │  <- space INSIDE the box, between the border and the content
│  │  │  ┌─────────────────┐   │   │    │
│  │  │  │     content       │   │   │    │  <- the actual text, image, or whatever is inside
│  │  │  └─────────────────┘   │   │    │
│  │  └───────────────────────┘   │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

```css
.box {
    padding: 20px;              /* space between the content and the border */
    border: 2px solid black;     /* the visible line around the box */
    margin: 10px;                  /* space between this box and everything else nearby */
}
```

A handy way to remember the order, from the inside out: **content →
padding → border → margin.** Most browsers' developer tools will actually
show you this exact diagram, with real numbers, when you inspect any
element on a page - genuinely one of the fastest ways to understand this
concept, by seeing it on a page you already recognize.

## Quick self-check

Given this CSS:

```css
p {
    color: blue;
}

.warning {
    color: red;
}

#error-message {
    color: orange;
}
```

And this HTML:

```html
<p class="warning" id="error-message">Something went wrong!</p>
```

What color will the text actually appear? (Hint: this one's tricky on
purpose - it previews something we'll cover properly later: when multiple
rules could apply to the same element, CSS has specific rules for which
one "wins.")

<details>
<summary>Answer</summary>

**Orange.** All three rules technically match this element (it's a `<p>`,
it has the class `warning`, and it has the ID `error-message`) - but when
rules conflict, CSS gives ID selectors more "weight" than class selectors,
and gives class selectors more weight than plain element selectors. This
is called **specificity**, and it's a topic worth revisiting in more depth
once selectors feel comfortable - for now, just know that IDs "win" over
classes, which "win" over plain element selectors, when there's a direct
conflict.
</details>
