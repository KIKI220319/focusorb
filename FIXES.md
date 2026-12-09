# FocusOrb stylesheet fixes

## 1. The page has no style at all

- Cause: the `<link>` pointed to `style/main.css`, but the folder is named `styles`, so the browser got a 404.
- Fix: set the `href` to `styles/main.css`.

## 2. The hero button has lost its label

- Cause: `.hero a` (one class + one element) is more specific than `.cta` (one class), so its violet text color won over the violet button background.
- Fix: remove `color: #7c3aed` from `.hero a`; links already get that color from the `a` rule.

## 3. The content runs from edge to edge

- Cause: `.container` had `margin: 0 auto` but no `max-width`, so the block took the full width and `auto` had no space left to share.
- Fix: add `max-width: 1100px` to `.container`.

## 4. The cards and the fields stick out on the right

- Cause: the reset did not set `box-sizing: border-box` (only its comment mentioned it), so `width: 100%` plus padding and border made the cards and fields 42px wider than their parent.
- Fix: add `box-sizing: border-box` to the reset rule.

## 5. The form card has the wrong frame

- Cause: `.waitlist-form fieldset` had a typo, `bordr`, which the browser ignores, so the fieldset kept its thick grey default border.
- Fix: rename the property to `border`.

## 6. The consent checkbox drifts away from its sentence

- Cause: `.waitlist-form input` also targeted the checkbox, so `width: 100%` stretched it across the whole card.
- Fix: narrow the selector to `.waitlist-form input:not([type="checkbox"])`.
