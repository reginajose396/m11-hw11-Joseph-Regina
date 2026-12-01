# m11-hw11-Joseph-Regina

This is my "About Me" page for MMC5277, Assignment 11: CSS Frameworks and JavaScript. I built it with [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/) to share a little about who I am, what I care about, and where I'm headed in my career.

**Live site:** https://reginajose396.github.io/m11-hw11-Joseph-Regina/

## Bootstrap Components I Used

1. **Navbar:** I wanted visitors to be able to jump straight to the section they care about, so the navbar links to About, Hobbies, Interests, and Career Goals. On smaller screens it collapses into a hamburger menu. I kept the `data-bs-toggle`, `data-bs-target`, and `id` attributes from Bootstrap's example exactly as they were, since those are what connect the button to Bootstrap's JavaScript and make the menu open and close.
2. **Cards:** I used four cards to break my hobbies and interests into short, readable pieces. As someone who works in communications, I know people skim, and cards make each topic easy to find at a glance.
3. **Buttons:** Two buttons in the About section link to my LinkedIn and GitHub. I used one solid button (`btn-primary`) and one outline button (`btn-outline-primary`) so the two links look connected but not identical.

## Layout and Spacing

- **Grid system:** The page uses Bootstrap's 12-column grid (`.container`, `.row`, and columns like `col-md-4` / `col-md-8` and `col-md-6`). On a phone, everything stacks into one column so nothing gets squeezed.
- **Spacing utilities:** I used classes like `py-5`, `p-4`, `mb-4`, and `me-2` to give each section room to breathe without writing any CSS of my own.
- **Other utilities:** `text-center`, `bg-light` (to alternate the section backgrounds), `rounded-4`, `img-fluid`, and `h-100` (to keep cards in the same row the same height).

## Custom CSS

None. Everything on the page is styled with Bootstrap's classes. That was my goal from the start: to see how far I could get with the framework alone.