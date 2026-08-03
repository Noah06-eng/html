# Concept Explainer (Plain-Language Version): Cards, Circles, Shadows & Hover Effects

## Centering ONE element on the whole page

So far, Flexbox has arranged several elements in a row. It's just as good
at centering a single element - both horizontally AND vertically - right
in the middle of the entire browser window. This exact pattern shows up
everywhere: login forms, single cards, popup boxes.

```css
body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    margin: 0;
}
```

A new unit here: **`vh`** stands for "viewport height." `100vh` means
"100% of the browser window's visible height" - completely different from
a percentage of a parent element, since `vh` (and its sibling `vw`, for
"viewport width") is always measured against the actual browser window
itself, no matter what.

## Rounding corners with `border-radius`

```css
.card {
    border-radius: 12px;
}
```

`border-radius` rounds the corners of literally any element's box - not
just images. Here's a handy trick worth knowing: if an element is a
perfect square (equal width and height), setting `border-radius: 50%`
turns it into a perfect circle.

```css
.avatar {
    width: 120px;
    height: 120px;
    border-radius: 50%;
}
```

This is exactly how nearly every profile picture on the internet gets
turned into a circle - it's not a circular image file, it's a square
image with a CSS trick applied on top.

## Adding depth with `box-shadow`

```css
.card {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
```

Four values, in order:
- **Horizontal offset (`0`)** — shifts the shadow left or right (`0` keeps
  it centered)
- **Vertical offset (`4px`)** — shifts the shadow up or down (a positive
  number pushes it downward)
- **Blur radius (`12px`)** — how soft and spread-out the shadow's edge
  looks (bigger number = softer, more diffuse shadow)
- **Color (`rgba(0, 0, 0, 0.15)`)** — the shadow's color

**`rgba()`** is the same red-green-blue color system, plus a fourth
number - the "a," for "alpha" - controlling transparency, from `0`
(completely see-through) to `1` (completely solid). `0.15` here means "only
15% opaque," which is what makes this read as a soft, subtle shadow
instead of a harsh black block.

## Making images behave with `object-fit`

A common frustration: you give an `<img>` a fixed width and height, and
the image ends up looking squished or stretched, because its real
proportions don't match the box you gave it.

```css
.avatar {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    object-fit: cover;
}
```

`object-fit: cover` is the one you'll reach for constantly: it fills the
ENTIRE box you've given the image, cropping off whatever spills outside
that box, but it never squishes or stretches the image's original,
correct proportions.

## Interactive feedback: `:hover` and `transition`

So far, everything on our pages has looked completely static, no matter
what a visitor does with their mouse. A **pseudo-class** lets you style an
element differently depending on a certain state - `:hover` specifically
means "while the mouse is currently sitting on top of this element."

```css
.button {
    background-color: #222;
    color: white;
    padding: 10px 20px;
    border-radius: 6px;
    transition: background-color 0.2s ease;
}

.button:hover {
    background-color: #555;
}
```

Breaking down `transition`:
- **`background-color`** — which specific property should animate
  smoothly, rather than changing instantly the moment the state flips
- **`0.2s`** — how long the animation should take (0.2 seconds here)
- **`ease`** — the "easing" - describes how the speed changes across that
  time (a little slower at the very start and end, a little faster in the
  middle, which tends to feel more natural than a perfectly constant
  speed)

**An important, easy-to-miss detail:** `transition` goes on the ORIGINAL,
non-hover rule (`.button`), not on the `:hover` rule itself. Put simply:
you're telling the button "whenever ANY of your properties change, animate
that change smoothly" - and then `:hover` is just one of the things that
can trigger such a change. If you only put `transition` on `.button:hover`,
the color would still snap instantly when hovering OFF the button, which
usually isn't what you want.

## Quick self-check

Given this CSS:

```css
.avatar {
    width: 100px;
    height: 60px;
    border-radius: 50%;
    object-fit: cover;
}
```

What shape would this actually produce - a perfect circle, or something
else?

<details>
<summary>Answer</summary>

**Not a perfect circle** - since `width` (100px) and `height` (60px) are
different, `border-radius: 50%` produces an **oval/ellipse** shape instead.
`border-radius: 50%` only creates a perfect circle when the element's
width and height are exactly equal. This is a genuinely common mistake -
always double-check that width and height match if you're going for a true
circle.
</details>
