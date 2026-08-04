# Session 12: Project 8 (Part 2) - Form Validation Styling & Final Responsiveness Pass

**Duration:** ~2 hours
**Format:** Mini-lecture → live coding → guided project build → wrap-up

**Project 8 of 10 for the month (finishing this session).**

## Learning Objectives
By the end of this session, students will be able to:
- Style an input's focused state with `:focus`
- Style valid and invalid form fields using `:valid`/`:invalid`
- Style placeholder text with `::placeholder`
- Add a `services.html` page reusing card patterns from earlier sessions
- Do a full, deliberate responsiveness check across an entire multi-page
  site, rather than just one page at a time
- Finish a complete, polished, 4-page Small Business Site

## Prerequisites
Session 11 (multi-page linking, real HTML forms, `required`/`type="email"`).

---

## Part 1: Styling focus - `:focus` (20 min)

### Plain-language framing to open with
"When a visitor clicks into a form field (or tabs into it using the
keyboard), it becomes 'focused' - and by default, most browsers show a
plain blue outline to indicate this. That default outline works, but
rarely matches a site's actual design. `:focus` lets you replace it with
something more deliberate."

### Live coding demo
```css
input:focus, textarea:focus {
    outline: none;
    border-color: var(--accent-color);
    box-shadow: 0 0 0 3px rgba(42, 111, 91, 0.15);
}
```

Explain: setting `outline: none` removes the browser's default focus
ring - but ONLY do this if you're replacing it with something else
clearly visible (here, a colored border plus a soft glow using
`box-shadow`), never remove it with nothing in its place. A visible focus
state isn't just decoration - it's essential for anyone navigating the
page with a keyboard rather than a mouse, so they can always see exactly
which field they're currently in.

---

## Part 2: Styling valid/invalid fields (25 min)

### Plain-language framing
"Remember `required` and `type="email"` from last session, which gave us
free browser-level validation? `:valid` and `:invalid` let us visually
respond to that validation state with our own CSS."

### Live coding demo
```css
input:invalid {
    border-color: #e74c3c;
}

input:valid {
    border-color: #2ecc71;
}
```

**An important detail to flag:** "By default, EVERY empty required field
counts as `:invalid` from the very first moment the page loads -
including fields the visitor hasn't even touched yet. Showing a red
border immediately, before someone's even started typing, feels
accusatory and unhelpful. A common, better pattern:"

```css
input:invalid:not(:placeholder-shown) {
    border-color: #e74c3c;
}
```

"`:not(:placeholder-shown)` is a NEW combination: `:placeholder-shown` is
true only when a field is EMPTY (showing its placeholder text);
`:not(...)` flips a pseudo-class's meaning. Combined: 'apply this style
only when the field is invalid AND is no longer empty' - meaning the
visitor has actually started typing something, and THAT something turned
out to be invalid. This avoids shaming an untouched field."

---

## Part 3: Styling placeholder text (10 min)

### Live coding demo
```css
input::placeholder, textarea::placeholder {
    color: #999;
    font-style: italic;
}
```

"`::placeholder` is a pseudo-element (like `::before` from Session 5/6)
that lets you style the light gray placeholder text shown inside an empty
field, separately from the actual text a visitor types into it."

---

## Part 4: Building the Services page with familiar patterns (30 min)

### Plain-language framing
"No brand-new CSS concepts here - this page is specifically about
recognizing that a lot of what makes a page look 'new' is really just
combining tools you already have, in a fresh arrangement. A row of
service cards is genuinely the same underlying pattern as Session 5's
pricing cards or Session 7's gallery grid."

### Live coding demo
```html
<div class="services-grid">
    <div class="service-card">
        <h3>Service Name</h3>
        <p>A short description of this service.</p>
    </div>
    <!-- more .service-card elements -->
</div>
```

```css
.services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem;
}

.service-card {
    background-color: white;
    padding: 1.5rem;
    border-radius: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    transition: transform 0.2s ease;
}

.service-card:hover {
    transform: translateY(-5px);
}
```

"This is nearly identical to the gallery grid pattern from Session 7
(`auto-fit`/`minmax`) and the hover-lift pattern from Session 5 - just
applied to yet another kind of content."

---

## Part 5: A full responsiveness pass across the whole site (25 min)

### Plain-language framing
"With 4 real pages now, it's worth deliberately checking EVERY page at
multiple screen widths, rather than assuming that because one page looks
right, they all do. Different pages have different content, so they can
break responsively in different ways even while sharing the same CSS
file."

### Guided checklist to walk through together, per page
- Resize the browser down to roughly phone width - does the hamburger
  menu still work correctly on every page?
- Does any text or button overflow its container at narrow widths?
- Does the `services-grid` reflow to fewer columns smoothly, without any
  jarring popping/reflow when a browser is right at the threshold?
- Are form fields still comfortably usable (not too cramped) on the
  Contact page specifically, at a narrow width?

---

## Part 6: Guided Project Build - Part 2 (25 min)

**Project 8 (Part 2): Finishing the Small Business Site**

Students:
1. Add `:focus`, `:invalid:not(:placeholder-shown)`, and `::placeholder`
   styling to the shared CSS file (applies automatically to the Contact
   page's existing form)
2. Build `services.html`, with the same shared nav/footer, and a grid of
   at least 3 service cards
3. Add appropriate `placeholder` text to each form field on the Contact
   page (e.g. `placeholder="you@example.com"` on the email field)
4. Do a full responsiveness check across all 4 pages, fixing anything
   that doesn't reflow cleanly

Starter files: `starter_services.html`, `starter_site_v2.css` (extends
Session 11's shared CSS)
Solution files: `solution_services.html`, `solution_site_v2.css`, plus
updated versions of all 4 pages using the new shared CSS file

Walk the room; the most common stuck points are usually forgetting
`:not(:placeholder-shown)` (leading to an aggressive red border on every
untouched field, immediately on page load), and forgetting to add a
`placeholder` attribute to inputs (without one, `:placeholder-shown`
never applies, since there's no placeholder to show in the first place).

---

## Part 7: Wrap-Up & Preview (10 min)

### Recap
- `:focus` replaces the browser's default focus outline with something
  matching your design - but should never be removed with nothing in
  its place
- `:invalid`/`:valid` respond to built-in browser validation;
  `:not(:placeholder-shown)` avoids flagging untouched fields as invalid
  immediately on page load
- `::placeholder` styles a field's placeholder text specifically
- A lot of "new-looking" page layouts are really familiar patterns
  (Grid, hover-lift, `auto-fit`/`minmax`) applied to new content
- A multi-page site needs its OWN dedicated responsiveness check per
  page, since different content can break differently even under shared
  CSS

### Preview next session
"Project 9 next time: a Dashboard/Admin Layout - where we'll use more
advanced CSS Grid, specifically for building a sidebar + main content
area layout, a very different shape of page from anything built so far
this month."
