# Concept Explainer (Plain-Language Version): CSS Grid, Aspect Ratio & Hover Overlays

## Flexbox vs. Grid: one dimension vs. two

Flexbox, which we've used since Session 2, is fundamentally a
**one-dimensional** layout tool - it arranges things in a single row OR a
single column at a time. **CSS Grid** is **two-dimensional** - it
arranges things in ROWS AND COLUMNS simultaneously, as one coordinated
system. A photo gallery - genuinely a grid of images, several per row,
several rows deep - is the textbook example of where Grid is a better fit
than Flexbox.

The good news: everything you already know still applies. Grid uses many
of the same underlying ideas as Flexbox (a parent "container" controlling
child "items"), just extended to handle two dimensions at once instead of
one.

## Turning on Grid and defining columns

```css
.gallery {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1rem;
}
```

- **`display: grid`** — the switch that turns on Grid, exactly parallel
  to `display: flex` from Session 2
- **`grid-template-columns`** — defines how many columns exist, and how
  wide each one should be
- **`1fr`** — a new unit meaning "1 fraction of the available space."
  `1fr 1fr 1fr` means "divide the available width into 3 equal shares" -
  similar in spirit to `flex: 1` from Session 5, but specifically used
  for defining Grid's column structure
- **`gap`** — the exact same property from Flexbox (Session 3), working
  identically here - it controls the space between both rows AND columns
  at once

### The `repeat()` shorthand

```css
grid-template-columns: repeat(3, 1fr);
```

This is identical to writing `1fr 1fr 1fr` - just a shorter way to say
"repeat this pattern 3 times."

## The single most useful Grid pattern: responsive without media queries

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
}
```

This looks intimidating at first, so let's take it piece by piece:

- **`minmax(220px, 1fr)`** — "each column should be AT LEAST 220px wide,
  but can grow to share the available space equally (`1fr`) if there's
  room."
- **`auto-fit`** — "figure out, automatically, how many columns of at
  least 220px can actually fit into the available width, and use exactly
  that many."

Put together: the browser automatically fits as many 220px+ columns as
comfortably fit in the available space, and stretches them to evenly fill
any leftover room. Make the browser window narrower, and columns
automatically drop down to fewer per row - all without writing a single
media query.

This one line replaces what would otherwise need several separate media
queries with specific breakpoints (e.g. "at 600px wide, use 2 columns; at
900px, use 3 columns"). It's a genuinely elegant solution once it clicks,
and one of the most widely reused patterns in real-world CSS.

## Keeping images a consistent shape: `aspect-ratio`

Real photos come in all sorts of different proportions - some wide, some
tall, some square. A gallery usually looks best when every photo slot is
the SAME shape, no matter what shape the original photo actually is.

```css
.gallery img {
    width: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
}
```

`aspect-ratio: 1 / 1` forces the image's box into a perfect square,
regardless of the photo's real proportions. Combined with
`object-fit: cover` (from Session 3), the image fills that square
completely, cropping off whatever doesn't fit, without ever looking
stretched or squished.

## Building a hover overlay effect

A common, polished gallery touch: hovering over a photo darkens it
slightly and reveals a caption on top. This combines `position` (Session
5), `opacity`, and `transition` (Session 3) - tools you already know,
just combined in a new way.

```css
.gallery-item {
    position: relative;
    overflow: hidden;
}

.overlay {
    position: absolute;
    inset: 0;
    background-color: rgba(0, 0, 0, 0.6);
    opacity: 0;
    transition: opacity 0.3s ease;
}

.gallery-item:hover .overlay {
    opacity: 1;
}
```

- **`overflow: hidden`** — without this, anything positioned even
  slightly outside an element's box would still show up; this clips
  content cleanly at the box's own edge, which also keeps the overlay
  respecting the gallery item's rounded corners.
- **`inset: 0`** — a shorthand meaning `top: 0; right: 0; bottom: 0; left: 0;`
  all at once. Here, it makes the overlay stretch to perfectly
  cover its entire parent box.
- **`opacity`** — controls transparency, from `0` (fully invisible) to `1`
  (fully visible). This is different from `rgba()`'s alpha value (Session
  3): `opacity` affects the WHOLE element, including any text or children
  inside it, while an `rgba()` color's alpha only affects that one
  specific color value.
- **`.gallery-item:hover .overlay`** — a new kind of selector: it targets
  `.overlay`, but ONLY when it sits INSIDE a `.gallery-item` that is
  currently being hovered. This is how you style one element based on the
  hover state of a DIFFERENT, surrounding element - genuinely useful, and
  worth recognizing as its own pattern.

## Quick self-check

If you wrote `.overlay:hover { opacity: 1; }` instead of
`.gallery-item:hover .overlay { opacity: 1; }`, what would go wrong?

<details>
<summary>Answer</summary>

Since the overlay starts at `opacity: 0`, it's effectively invisible and
can't be "hovered" directly in the first place - a mouse can't hover over
something it can't see or interact with underneath the photo. The overlay
only becomes hoverable once it's already visible, which defeats the whole
purpose. The correct version watches for the hover on the OUTER,
always-visible `.gallery-item` (the photo itself), and uses that to reveal
the overlay sitting on top of it - not the other way around.
</details>
