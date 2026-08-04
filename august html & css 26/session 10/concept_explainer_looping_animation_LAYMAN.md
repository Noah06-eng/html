# Concept Explainer (Plain-Language Version): Looping Animations & Staggered Timing

## Multi-step animations with percentages

Last session's animations only had a start and an end. For anything more
elaborate - like a shape gently floating up and down, forever - we need
to describe MULTIPLE points along the way. Percentages let us do exactly
that.

```css
@keyframes float {
    0% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-15px);
    }
    100% {
        transform: translateY(0);
    }
}
```

`0%` is the same idea as `from`, and `100%` is the same idea as `to` -
but now you can add as many steps in between as needed. Here, `50%`
describes the MIDPOINT of the animation: the element has floated up by
15px, before coming back down to complete the loop.

## Making an animation loop forever

```css
.floating-shape {
    animation: float 3s ease-in-out infinite;
}
```

`infinite` is a new keyword (technically for the `animation-iteration-count`
property, but usable directly in the `animation` shorthand)
meaning "repeat this animation forever, without stopping." Combined with
the `float` keyframes above - which starts and ends at the EXACT same
position (`translateY(0)` at both `0%` and `100%`) - this creates a
smooth, continuous floating loop, because the end of each repetition
matches the start of the next one perfectly, with no visible jump or
snap.

`ease-in-out` (instead of `ease-out` from last session) smoothly speeds
up AND slows down at both ends of the animation - a natural fit for a
repeating loop, since there's no single "arrival" moment, just continuous,
ongoing motion.

## Staggering multiple elements with `animation-delay`

When several elements animate in together, having them all start at the
EXACT same instant can feel abrupt and mechanical. Staggering their start
times - each one beginning slightly after the previous - tends to feel
more polished and deliberate.

```css
.hero-content h1 {
    animation: fadeInUp 0.8s ease-out;
}

.hero-content p {
    animation: fadeInUp 0.8s ease-out;
    animation-delay: 0.2s;
}

.hero-content .cta-button {
    animation: fadeInUp 0.8s ease-out;
    animation-delay: 0.4s;
}
```

Each element uses the exact same `fadeInUp` animation from last session,
but with an increasing `animation-delay` - so the headline appears first,
the subtext follows shortly after, and the button follows after that.
This one small technique is responsible for a surprising amount of the
"polish" you notice on professionally designed landing pages.

**An important detail, easy to miss:** just like last session's bonus
button animation, each staggered element needs `opacity: 0` set as its
normal, un-animated starting state, PLUS `animation-fill-mode: forwards`
(or `forwards` written directly in the `animation` shorthand). Without
`forwards`, each element would briefly flash into view and then
immediately snap back to invisible the instant its animation finishes -
because by default, an animation's effects don't persist once it's
complete; the element just reverts to its normal CSS.

## Combining an entrance animation with a hover effect

`@keyframes` animations and `:hover` `transition`s aren't mutually
exclusive - the very same element can have BOTH: an entrance animation
that plays once on page load, and a completely separate hover effect that
responds to the user afterward.

```css
.cta-button {
    animation: fadeIn 0.6s ease-out 0.6s forwards;
    opacity: 0;
    transition: transform 0.2s ease;
}

.cta-button:hover {
    transform: scale(1.05);
}
```

These two systems - `animation` and `transition` - run independently and
don't interfere with each other here, because they're each controlling a
different property (`opacity`/entrance timing vs. `transform`/hover
response).

## Quick self-check

If you gave three floating shapes all the EXACT same
`animation-duration`, what would the overall effect likely look like, and
why might varying the duration slightly per shape look better?

<details>
<summary>Answer</summary>

If every shape floats up and down with the identical duration, they'd all
move in perfect, exact unison - reaching the top and bottom of their
float at precisely the same moments. This tends to look somewhat
mechanical or robotic, since real, organic motion rarely stays perfectly
synchronized like that. Giving each shape a slightly different
`animation-duration` (e.g. 3s, 3.5s, 4s) means they drift in and out of
sync with each other over time, which reads as more natural and less
obviously "on a loop" to the eye - a small detail, but one that
meaningfully affects how polished a design feels.
</details>
