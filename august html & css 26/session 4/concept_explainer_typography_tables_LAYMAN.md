# Concept Explainer (Plain-Language Version): Typography, Tables & Background Images

## Bringing in real fonts with Google Fonts

Every device only comes with a small handful of fonts built in. **Google
Fonts** is a free library of hundreds of professionally designed
typefaces, usable on any website, that a visitor's browser downloads
automatically when they load your page - no design software needed on
your end.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@400;700&display=swap" rel="stylesheet">
```

```css
h1, h2 {
    font-family: 'Playfair Display', serif;
}

body {
    font-family: 'Lato', sans-serif;
}
```

That single `<link>` tag can request MULTIPLE fonts and MULTIPLE weights
at once - notice `wght@400;700`, which means "give me both the normal
weight and the bold weight of Lato." The names listed after `font-family`
form a FALLBACK LIST: if `'Playfair Display'` somehow fails to load, the
browser tries the next name (`serif`, a safe, built-in category every
browser has), and so on down the list.

**Font pairing - a simple, reliable rule of thumb:** pick ONE distinctive
font for headings (often a **serif** font - one with small decorative
strokes at the ends of letters, which tends to feel more elegant or
formal) and ONE clean, simple font for body text (often a **sans-serif**
font - without those strokes, which tends to be easier to read in long
paragraphs).

## Fine-tuning how text actually reads

```css
body {
    font-family: 'Lato', sans-serif;
    line-height: 1.6;
    letter-spacing: 0.3px;
}

h1 {
    font-weight: 700;
    text-transform: uppercase;
}
```

- **`line-height`** — controls the space BETWEEN lines of text, expressed
  as a multiple of the font size. Without enough of it, paragraphs feel
  cramped and are genuinely harder to read; `1.5` to `1.6` is a commonly
  recommended, comfortable range for body text.
- **`letter-spacing`** — controls the space BETWEEN individual letters. A
  small positive value can make uppercase headings feel more elegant and
  less cramped-together.
- **`font-weight`** — a number (or a keyword like `bold`/`normal`)
  controlling how thick the letters look. This only works if the specific
  font you loaded actually includes that weight - which is exactly why the
  Google Fonts link above requested `wght@400;700`, to make sure both
  weights are actually available to use.
- **`text-transform: uppercase`** — lets you type completely normal,
  regular-case text in your HTML, while CSS handles displaying it in all
  capitals. This keeps your actual HTML content readable and easy to edit
  later, while still getting the stylistic all-caps look on screen.

## Styling a real HTML table

Tables are the correct HTML element specifically for GENUINELY tabular
data - rows and columns of clearly related information, like a beverage
list with a name column and a price column. (Tables should NOT be used
just to build a general page layout - that job belongs to Flexbox and
Grid - but for data that's actually shaped like a table, `<table>` remains
exactly the right semantic choice.)

```html
<table>
    <thead>
        <tr>
            <th>Beverage</th>
            <th>Price</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>House Red Wine</td>
            <td>$8</td>
        </tr>
    </tbody>
</table>
```

- **`<thead>` / `<tbody>`** — semantic grouping separating the header
  row(s) from the actual data rows
- **`<th>` vs. `<td>`** — `<th>` ("table header") for column labels,
  `<td>` ("table data") for the actual values in each row

```css
table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 10px;
    text-align: left;
    border-bottom: 1px solid #ddd;
}

tbody tr:nth-child(even) {
    background-color: #f9f9f9;
}
```

- **`border-collapse: collapse`** — without this, adjacent cell borders
  double up into a visibly thicker line wherever they touch each other;
  this setting merges them into one single, clean line instead.
- **`:nth-child(even)`** — a pseudo-class (the same family as `:hover`
  from Session 3) that selects every EVEN-numbered child element (the
  2nd, 4th, 6th, and so on). This is the standard technique for creating
  "zebra-striped" alternating row colors in a table, purely with CSS - no
  need to manually add a class to every other row by hand.

## A menu list where the price lines up on the right

Not every section needs a full `<table>` - a styled list often looks more
natural, especially when each item also needs a description underneath.
Flexbox (from Sessions 2-3) is exactly the right tool for putting a name
on the left and a price on the right, on the same line.

```html
<div class="menu-item-header">
    <span class="menu-item-name">Grilled Salmon</span>
    <span class="menu-item-price">$18</span>
</div>
```

```css
.menu-item-header {
    display: flex;
    justify-content: space-between;
}
```

This is the exact same `justify-content: space-between` trick used for
the nav bar back in Session 2 - just applied to a completely different
kind of content. It's worth noticing how the same small handful of
Flexbox tools keeps solving very different-looking layout problems.

## Background images on a hero section

```css
.hero {
    background-image: url('...');
    background-size: cover;
    background-position: center;
    color: white;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
}
```

- **`background-size: cover`** — behaves just like `object-fit: cover`
  from Session 3, but for CSS background images instead of `<img>` tags:
  it fills the entire area, cropping whatever doesn't fit, without ever
  stretching or distorting the image.
- **`background-position: center`** — keeps the image visually centered
  within its box while any necessary cropping happens.
- **`text-shadow`** — the same 4-value pattern as `box-shadow` from
  Session 3 (horizontal offset, vertical offset, blur, color), but applied
  to text instead of a whole element's box. This helps keep light-colored
  text readable when it's sitting on top of a busy, detailed photo.

## Quick self-check

If a table is missing `border-collapse: collapse`, what would you actually
notice, visually?

<details>
<summary>Answer</summary>

The borders between adjacent cells would appear noticeably THICKER than a
single cell's own border - because each cell draws its own separate
border, and where two cells sit next to each other, both borders stack up
side by side rather than merging into one clean line. `border-collapse: collapse`
fixes exactly this, merging touching borders into a single, uniform line.
</details>
