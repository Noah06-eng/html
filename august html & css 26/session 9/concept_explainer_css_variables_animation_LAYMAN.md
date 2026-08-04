# Concept Explainer (Plain-Language Version): CSS Variables & Intro to Animation

## Why bother with CSS variables?

Look back at any earlier project - a specific color, like `#222`, is
probably typed out in five or six different places across the CSS file.
If you decided to change your brand's main color today, you'd need to
find and replace every single one of those occurrences, and it's
genuinely easy to miss one. **CSS variables** (their technical name is
"custom properties") solve this directly: define a value ONCE, give it a
name, and reuse that name everywhere. If it ever needs to change, you
change it in exactly one place.

## Defining and using variables

```css
:root {
    --main-color: #222;
    --accent-color: #ff6b6b;
    --spacing-unit: 1rem;
}

body {
    color: var(--main-color);
}

.cta-button {
    background-color: var(--accent-color);
    padding: var(--spacing-unit);
}
```

- **`:root`** — a special selector meaning "the very top of the entire
  document" (technically, it targets the `<html>` element). By
  convention, this is where variables get defined, so they're accessible
  from EVERYWHERE else on the page.
- **`--main-color`** — the double-dash prefix (`--`) is required; it's
  specifically what marks this as a custom variable name, rather than a
  real, built-in CSS property.
- **`var(--main-color)`** — this is how you actually USE a variable's
  value, anywhere a normal value would otherwise go.

A good habit: name variables after their PURPOSE (`--main-color`) rather
than their literal current value (`--dark-gray`). If you later change
`--main-color` to a shade of blue, the name `--main-color` still makes
perfect sense - but a name like `--dark-gray` would suddenly become
confusing and misleading.

## Overriding a variable in one specific section

```css
.dark-section {
    --main-color: white;
}
```

Redefining a variable INSIDE a specific selector only changes its value
for that selector and everything nested inside it - the rest of the page
keeps using the original `:root` value unaffected. This is genuinely how
many real websites build things like a dark-mode section or a
differently-themed area of a single page, all without duplicating a
single rule.

## A first `@keyframes` animation

Everything animated so far (`transition`, from Session 3) has needed some
STATE CHANGE to trigger it - like hovering with `:hover`. `@keyframes` is
different: it lets you define an animation that plays entirely on its
own, describing exactly what an element should look like at different
POINTS in time, with no trigger needed at all.

```css
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.hero-content {
    animation: fadeInUp 0.8s ease-out;
}
```

- **`@keyframes fadeInUp`** — defines a brand new, NAMED animation
  sequence. The name (`fadeInUp` here) is entirely up to you - it's not a
  built-in keyword, just a label you're inventing for your own animation.
- **`from { ... }` / `to { ... }`** — describe the STARTING appearance
  and the ENDING appearance of the animation. (For more than 2 steps,
  percentages like `0%`, `50%`, `100%` can be used instead - covered next
  session.)
- **`animation: fadeInUp 0.8s ease-out;`** — applies the named animation
  to an element: play `fadeInUp`, taking 0.8 seconds total, using
  `ease-out` timing (starts fast, then slows down toward the end - a
  natural-feeling motion for something arriving and settling into place).

Notice this combines two properties you already know well - `opacity`
(Session 7) and `transform: translateY()` (Session 5) - just now animated
automatically the moment the page loads, rather than triggered by
`:hover`. A large amount of impressive-looking web animation is really
just these same few basic building blocks, recombined in slightly
different ways.

## An important detail: animations play once, by default

By default, an `@keyframes` animation plays through exactly ONE time when
the page loads, then stops, remaining at its final (`to`) appearance.
Making an animation REPEAT, and staggering delays across multiple
elements, are both covered in the next session.

## Quick self-check

If you wrote this CSS:

```css
@keyframes slideIn {
    from { transform: translateX(-50px); }
    to { transform: translateX(0); }
}

.card {
    /* forgot to add an animation property here */
}
```

What would actually happen on the page?

<details>
<summary>Answer</summary>

Nothing - the `.card` element would show no animation at all. Defining an
`@keyframes` sequence by itself does nothing on its own; it's just a
named recipe sitting unused until some element's CSS actually references
it with an `animation` property (e.g. `animation: slideIn 0.5s ease-out;`).
This is a genuinely common early mistake - writing a
`@keyframes` block and expecting it to "just work" without applying it
anywhere.
</details>
