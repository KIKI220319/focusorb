# FocusOrb stylesheet fixes

1. The page has no style at all
   Cause: the `<link>` in the `<head>` pointed to `style/main.css`, but the folder is named `styles`, so the browser got a 404 and rendered the page with its default styles.
   Fix: set the `href` to `styles/main.css`.
   Before (`index.html`):

```html
<link rel="stylesheet" href="style/main.css" />
```

After:

```html
<link rel="stylesheet" href="styles/main.css" />
```

2. The hero button has lost its label
   Cause: `.hero a` (one class + one element) is more specific than `.cta` (one class), so its `color: #7c3aed` won and painted the text violet on a violet background; only `.cta:hover` (two classes) was strong enough to bring the white back.
   Fix: remove `color: #7c3aed` from `.hero a`; links already get that color from the `a` rule.
   Before:

```css
.hero a {
  color: #7c3aed;
  font-weight: 600;
}
```

After:

```css
.hero a {
  font-weight: 600;
}
```

3. The content runs from edge to edge
   Cause: `.container` had `margin: 0 auto` but no `max-width`, so the block took the full width and there was no space left for `auto` to share.
   Fix: add `max-width: 1100px` to `.container`.
   Before:

```css
.container {
  margin: 0 auto;
  padding: 2rem 1.5rem;
}
```

After:

```css
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}
```

4. The cards and the fields stick out on the right
   Cause: the reset did not set `box-sizing: border-box` (only its comment mentioned it), so `width: 100%` plus padding and border made the feature cards and the form fields wider than their parent.
   Fix: add `box-sizing: border-box` to the reset rule.
   Before:

```css
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
}
```

After:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

5. The form card has the wrong frame
   Cause: `.waitlist-form fieldset` had a typo, `bordr`, which the browser ignores, so the fieldset kept its thick grey default border.
   Fix: rename the property to `border`.
   Before:

```css
.waitlist-form fieldset {
  bordr: 1px solid #e3e4ef;
}
```

After:

```css
.waitlist-form fieldset {
  border: 1px solid #e3e4ef;
}
```

6. The consent checkbox drifts away from its sentence
   Cause: `.waitlist-form input` also targeted the checkbox, so `width: 100%` stretched it across the card and centered the tiny box in a large empty area.
   Fix: narrow the selector to `.waitlist-form input:not([type="checkbox"])`.
   Before:

```css
.waitlist-form input,
.waitlist-form select,
.waitlist-form textarea {
  width: 100%;
}
```

After:

```css
.waitlist-form input:not([type="checkbox"]),
.waitlist-form select,
.waitlist-form textarea {
  width: 100%;
}
```

7. The keyboard focus is invisible
   Cause: `*:focus { outline: none; }` removed the focus outline from every element, so keyboard users could not see where they were.
   Fix: replace it with a `:focus-visible` rule that shows a violet outline on keyboard focus only.
   Before:

```css
*:focus {
  outline: none;
}
```

After:

```css
:focus-visible {
  outline: 2px solid #7c3aed;
  outline-offset: 2px;
}
```
