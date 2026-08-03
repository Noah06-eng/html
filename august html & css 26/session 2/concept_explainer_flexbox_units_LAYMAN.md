# Concept Explainer (Plain-Language Version): Flexbox, Units & Responsive Basics

## Why do we need Flexbox?

By default, block-level elements (from Session 1) just stack on top of
each other, one after another, top to bottom. That's fine for a simple
document, but real websites constantly need things arranged SIDE BY
SIDE - a row of navigation links, a row of pricing cards, an image next to
some text. **Flexbox** is a set of CSS tools specifically built for
arranging elements in a single row or a single column, with easy control
over spacing and alignment.

## Turning on Flexbox

```css
.container {
    display: flex;
}
```

That single line - `display: flex` - is the switch. The moment you set it
on a container, every direct child element inside immediately lines up in
a row, side by side, instead of stacking downward.

```html
<div class="container">
    <div class="box">1</div>
    <div class="box">2</div>
    <div class="box">3</div>
</div>
```

## Choosing a direction

```css
.container {
    display: flex;
    flex-direction: row;      /* default - side by side, left to right */
    /* flex-direction: column;  would stack items top to bottom instead */
}
```

## Controlling spacing: `justify-content`

`justify-content` controls how items are spaced out along the **main
direction** Flexbox is arranging them in (left-to-right, if it's a row).

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

Common values:
- `flex-start` — bunch everything at the start
- `center` — bunch everything in the middle
- `flex-end` — bunch everything at the end
- `space-between` — spread items apart evenly, with the first item touching
  the start and the last touching the end
- `space-around` — spread items apart evenly, with even space around each
  one (including a bit at both outer edges)

## Controlling alignment: `align-items`

`align-items` controls the **other direction** - the one Flexbox ISN'T
primarily arranging things along (up-and-down, if it's a row).

```css
.container {
    display: flex;
    align-items: center;   /* vertically centers items, when flex-direction is row */
}
```

Common values: `flex-start`, `center`, `flex-end`, `stretch` (the default -
items stretch to fill the full height available).

**A genuinely helpful way to remember the difference:** `justify-content`
controls spacing ALONG the direction things are laid out. `align-items`
controls the OTHER direction. If you flip `flex-direction` to `column`,
these two properties swap which direction they each control - `justify-content`
now controls up-and-down, and `align-items` now controls left-and-right.

## A real, recognizable example

```css
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 30px;
    background-color: #222;
}
```

This one small block of CSS solves an extremely common real pattern: a
logo sitting on the left, navigation links sitting on the right, and
everything vertically centered - something you've genuinely seen on nearly
every website you've ever visited.

## Units: px, %, em, and rem

So far, we've used plain pixels (`px`) for sizing. Pixels are an
**absolute unit** - always exactly the same physical size, no matter what.
But websites need to work well across a huge range of screen sizes, from
phones to giant monitors - so CSS also offers **relative units**, which
scale based on something else.

- **`px` (pixels)** — a fixed, absolute size. Predictable, but doesn't
  adapt to anything around it.
- **`%` (percent)** — relative to the size of the PARENT element.
  `width: 50%` means "half as wide as whatever contains this element."
- **`em`** — relative to the FONT SIZE of the current element (or its
  parent, if the current element doesn't set its own). `2em` means "twice
  the current font size."
- **`rem`** (short for "root em") — relative to the font size set on the
  ROOT of the entire page (the `<html>` element), rather than any nearby
  parent. This makes `rem` far more predictable than `em`, since its value
  doesn't shift depending on how deeply an element happens to be nested.

```css
html {
    font-size: 16px;    /* the "root" size everything else can be relative to */
}

.card {
    padding: 1.5rem;     /* always 24px (1.5 x 16px), no matter where this element sits */
}
```

**A sensible, common modern approach:** use `rem` for font sizes and
spacing, so everything scales together predictably if you ever change the
root font size. Reach for `%` specifically for widths that genuinely need
to be relative to their container. Plain `px` is still perfectly fine for
things that shouldn't scale at all, like a thin 1px border.

## A first taste of responsive design

**Responsive design** means a website adjusts its own layout depending on
the size of the screen displaying it - a row of 3 columns on a wide
desktop screen might need to become a single stacked column on a narrow
phone screen. The basic tool that makes this possible is called a **media
query**.

```css
.container {
    display: flex;
    flex-direction: row;
}

@media (max-width: 600px) {
    .container {
        flex-direction: column;
    }
}
```

Read this as: "normally, arrange `.container`'s children in a row. BUT, if
the browser window is 600px wide or narrower (roughly phone-sized), switch
to stacking them in a column instead." Everything inside the
`@media (...) { }` block only takes effect when that specific condition is
true - the rest of the time, it's simply ignored.

## Quick self-check

Given this CSS:

```css
.row {
    display: flex;
    justify-content: center;
    align-items: flex-end;
}
```

If `.row` contains three boxes of different heights, arranged in a row,
where would they end up positioned?

<details>
<summary>Answer</summary>

The three boxes would be **horizontally centered as a group** (because of
`justify-content: center`), and all of them would line up along their
**bottoms** (because of `align-items: flex-end`) - even though they're
different heights, their bottom edges would all sit at the same level,
with each box's top edge poking up by a different amount depending on how
tall it is.
</details>
