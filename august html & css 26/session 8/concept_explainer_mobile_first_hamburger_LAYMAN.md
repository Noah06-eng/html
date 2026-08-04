# Concept Explainer (Plain-Language Version): Mobile-First Design & the CSS-Only Hamburger Menu

## Mobile-first: starting small, then enhancing

Back in Session 2, our media queries used `max-width` - meaning "apply
this rule when the screen is AT MOST this wide." That approach starts by
assuming a big screen, then shrinks things down for smaller ones.
**Mobile-first** design flips this around entirely: write your base CSS
for the smallest, simplest case (a phone) FIRST, then use `min-width`
media queries to ADD complexity as the screen grows larger.

```css
/* Mobile-first: base styles are for the SMALLEST screen */
.nav-links {
    display: none;
}

/* Then ADD complexity as the screen grows */
@media (min-width: 768px) {
    .nav-links {
        display: flex;
    }
}
```

Read `@media (min-width: 768px)` as: "apply this rule once the screen is
AT LEAST this wide." You're building UP from something simple, rather
than tearing DOWN from something complex. This has become the standard,
recommended default in modern web design - partly because more web
traffic now comes from phones than desktops, and partly because it's
genuinely easier to progressively ADD complexity than to constantly work
around REMOVING it.

## A navbar that sticks while scrolling

```css
.navbar {
    position: sticky;
    top: 0;
    z-index: 100;
}
```

- **`position: sticky`** — behaves like `position: relative` (staying in
  its normal place in the page) UNTIL the page scrolls far enough that it
  WOULD scroll out of view - at that exact point, it "sticks" in place
  instead, becoming fixed to the top of the visible window.
- **`top: 0`** — required alongside `sticky`; tells it exactly how close
  to the top edge it should stick once that happens.
- **`z-index`** — a new property controlling STACKING order when
  elements visually overlap. A higher `z-index` sits ON TOP of elements
  with a lower one. This matters here because a sticky navbar needs to
  stay visually above the page content that scrolls underneath it,
  rather than content poking through on top of it.

## The pure-CSS hamburger menu (the "checkbox hack")

On a narrow screen, a full row of nav links usually doesn't comfortably
fit - the standard solution is a "hamburger" icon (☰) that reveals the
links when tapped. This normally needs JavaScript - but there's a
well-known, clever pure-CSS technique using a hidden checkbox.

### Step 1: a hidden checkbox, plus a label styled as the icon

```html
<input type="checkbox" id="menu-toggle" class="menu-toggle-checkbox">
<label for="menu-toggle" class="hamburger-icon">&#9776;</label>
```

A `<label for="menu-toggle">` is linked to the checkbox by its matching
`id`. Clicking the LABEL toggles the CHECKBOX - even though the checkbox
itself is completely invisible. `&#9776;` is an HTML entity (a special
code representing a character) for the ☰ hamburger icon symbol.

### Step 2: hide the checkbox, but keep it fully functional

```css
.menu-toggle-checkbox {
    display: none;
}
```

### Step 3: the nav links, hidden by default (mobile-first)

```css
.nav-links {
    display: none;
}
```

### Step 4: the key trick - reveal the links when the checkbox is checked

```css
.menu-toggle-checkbox:checked ~ .nav-links {
    display: flex;
}
```

This is the trickiest new idea in this session, so let's take it apart
carefully:

- **`:checked`** — a pseudo-class (a relative of `:hover`) that matches a
  checkbox specifically when it's currently ticked
- **`~`** — a brand new selector symbol called the "general sibling
  combinator." It means "any element that comes AFTER this one, sitting
  at the same level in the HTML" (a "sibling," in the same sense as
  siblings in a family - elements that share the same parent). This is
  exactly why the checkbox, the label, and `.nav-links` all need to sit
  next to each other in the HTML as direct children of the same parent,
  rather than nested inside one another.

Put together: "when `.menu-toggle-checkbox` becomes checked, find the
`.nav-links` sibling that comes after it in the HTML, and switch its
`display` to `flex`." Since checkboxes remember their own checked/unchecked
state automatically, purely built into the browser, this gives you a
fully working toggle menu with zero JavaScript.

### Step 5: show links automatically, hide the icon, on wider screens

```css
@media (min-width: 768px) {
    .nav-links {
        display: flex;
    }

    .hamburger-icon {
        display: none;
    }
}
```

Once the screen is wide enough, the nav links show automatically
regardless of the checkbox's state, and the hamburger icon disappears
entirely, since it's no longer needed.

## Quick self-check

If your HTML structure looked like this instead:

```html
<nav>
    <div class="menu-wrapper">
        <input type="checkbox" id="menu-toggle" class="menu-toggle-checkbox">
        <label for="menu-toggle" class="hamburger-icon">&#9776;</label>
    </div>
    <ul class="nav-links">...</ul>
</nav>
```

Would `.menu-toggle-checkbox:checked ~ .nav-links` still work correctly?

<details>
<summary>Answer</summary>

**No.** In this structure, the checkbox is nested INSIDE `.menu-wrapper`,
while `.nav-links` sits OUTSIDE `.menu-wrapper`, as a sibling of
`.menu-wrapper` itself - not a sibling of the checkbox. The `~` combinator
only looks at siblings sharing the SAME direct parent. Here, the
checkbox's parent is `.menu-wrapper`, but `.nav-links`'s parent is `<nav>`
- they're at different levels, so the selector wouldn't find a match.
This is exactly the kind of structural detail worth double-checking first
whenever the checkbox hack doesn't seem to be working.
</details>
