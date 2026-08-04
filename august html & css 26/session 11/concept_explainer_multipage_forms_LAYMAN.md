# Concept Explainer (Plain-Language Version): Multi-Page Sites & Real Forms

## Linking multiple real pages together

Every project so far has been ONE HTML file. A real small business site
usually needs several: a Home page, an About page, a Services page, a
Contact page. This session builds several genuinely separate `.html`
files, linked together with real navigation.

```html
<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="contact.html">Contact</a>
</nav>
```

These are called **relative paths** - `about.html` means "look for a
file named `about.html`, in the SAME folder as the current page." As long
as all your `.html` files live in the same folder, a simple filename like
this is all you need to link between them. You'll also often see
`index.html` specifically used as the conventional name for a site's
homepage - many web servers automatically show `index.html` when someone
visits a folder without specifying an exact filename in the address.

## Keeping the header and footer consistent

Every page on a site should share the exact same nav and footer. Right
now, without a backend or a JavaScript framework, this genuinely means
COPY-PASTING the same header and footer HTML into every single page's
file. This is a real, known limitation of plain static HTML/CSS -
real-world projects normally solve this with templating systems or
JavaScript frameworks (a preview of things you might learn later, similar
in spirit to how Django's templates let one `base.html` serve many
pages). For now, in a plain HTML/CSS project, copy-pasting a consistent
header/footer block across every page is expected, completely normal
practice.

## Building a real HTML form

Every project so far has just DISPLAYED content. A form is the first
time you're building something for a visitor to actually SEND information
back.

```html
<form action="#" method="post">
    <div class="form-group">
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required>
    </div>

    <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required>
    </div>

    <div class="form-group">
        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>
    </div>

    <button type="submit">Send Message</button>
</form>
```

Breaking down every new piece:

- **`<form action="#" method="post">`** — `action` is WHERE the form's
  data actually gets sent (a real backend web address, in a real project
  - here we use `#` as a harmless placeholder, since this course doesn't
  cover backend code). `method="post"` means the data is being SUBMITTED
  (as opposed to `method="get"`, generally used for things like searches
  or filters, where the data shows up in the URL itself).
- **`<label for="name">`** — the `for` attribute must exactly match the
  matching input's `id`. This connection isn't just cosmetic: it means
  clicking the LABEL text also focuses the INPUT (try it - clicking
  "Name" should put your cursor directly in the name field), and screen
  readers correctly announce which label belongs to which field. Never
  skip this connection.
- **`<input type="text">` vs. `type="email"`** — the `type` attribute
  changes both behavior and, on mobile devices, even the on-screen
  keyboard that pops up (an `email`-type field conveniently shows a
  keyboard with a dedicated `@` key).
- **`required`** — a built-in HTML attribute that prevents the form from
  submitting at all if this field is left empty - and this works with
  zero JavaScript or CSS needed; the browser handles it entirely on its
  own.
- **`<textarea>`** — for multi-line text input, unlike the single-line
  `<input>`. `rows="5"` sets its starting visible height (a user can
  usually still resize it further, by default).
- **`name="..."`** — a separate attribute from `id`. This is specifically
  what a real backend would use to identify each piece of submitted
  data. It's worth setting BOTH `id` and `name` on every field, for two
  different reasons: `id` connects the label and enables CSS targeting,
  while `name` is what actually gets sent along when the form is
  submitted.

## Basic form styling

```css
label {
    display: block;
    margin-bottom: 0.4rem;
    font-weight: 600;
}

input, textarea {
    width: 100%;
    padding: 0.7rem;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-family: inherit;
    font-size: 1rem;
}
```

`font-family: inherit` is worth calling out specifically here: by
default, browsers apply their OWN plain, generic system font to form
elements, completely ignoring whatever `font-family` you've carefully set
on `body`. This one line fixes that mismatch, making form fields visually
match the rest of the page's typography instead of looking like a
different, unstyled piece bolted on.

## Quick self-check

If a `<label>`'s `for` attribute doesn't exactly match its input's `id`
(say, a small typo - `for="Name"` vs. `id="name"`, different
capitalization), what would break?

<details>
<summary>Answer</summary>

Clicking the label text would no longer focus the input field - the
visual connection would look identical, but the actual functional link
between them would be broken. Screen readers would also fail to correctly
announce which label belongs to which field, since that connection is
made purely through this exact `for`/`id` text match, not through visual
proximity on the page. This is a genuinely easy typo to make and easy to
miss, since the form still LOOKS correct - it's worth specifically
double-checking `for`/`id` pairs whenever a form's labels seem to not be
"connecting" the way you'd expect.
</details>
