# Personal Website — Johnel Murray

**Assignment:** Personal Website Redesign Using HTML, CSS and GitHub

## Submission Links

| Submission item | Value |
| --- | --- |
| GitHub repository URL | https://github.com/473nel/personal-website-redesign |
| Redesign branch | `redesign/personal-website-redesign` |
| GitHub Pages URL | https://473nel.github.io/personal-website-redesign/ |
| Pull Request into `main` | [#1 — merged](https://github.com/473nel/personal-website-redesign/pull/1) |

## Description

A personal website for Johnel Murray with a hero, About, Projects and Contact
sections. It started as a plain HTML page, became responsive in the CSS
assignment, gained five JavaScript features in the JavaScript assignment, and
was then rebuilt with a calmer, Apple-inspired interface and gentle animation.

## Summary of the Redesign

- Replaced the old stacked layout with an editorial structure: a large hero,
  numbered section labels (01, 02, 03), rules between sections and a footer row.
- Added a sticky "glass" navigation bar that blurs the content behind it and
  keeps the links reachable on every screen size.
- Reworked every colour into a CSS custom property so the whole page can switch
  to a dark theme by changing one attribute on `<html>`.
- Replaced the stock project images with custom SVG artwork stored in the
  repository, and added one photograph hosted online (credited below).
- Added motion that respects the visitor: scroll reveal, counting statistics,
  drifting hero glow and a light parallax, all disabled under
  `prefers-reduced-motion: reduce`.
- Added five JavaScript features (theme toggle, live clock, project filter,
  form validation with a character counter, back to top) plus scroll spy,
  draft autosave and a copy email button.

## Technologies Used

- HTML5 (semantic elements and ARIA attributes)
- CSS3 (custom properties, grid, flexbox, media queries, transitions, keyframes)
- JavaScript (external file, DOM, events, `IntersectionObserver`,
  `requestAnimationFrame`, `localStorage`, Clipboard API)
- Git and GitHub (feature branches, commits, Pull Requests, merging)

## Local and Online Images

The brief asks for images stored locally **and** at least one image hosted
externally.

**Local images** — stored in `images/` and referenced with relative paths:
`favicon.svg`, `profile.svg`, `project-website.svg`,
`project-javascript.svg`, `project-css.svg`.

**Online image** — the photograph in the About section is *not* in this
repository. It is requested by absolute URL from StockSnap:

`https://cdn.stocksnap.io/img-thumbs/960w/LN6R5UCTUE.jpg`

**Credit / licence:** "Office Work" by **Markus Spiske**, StockSnap.io,
released under **CC0 1.0** (public domain dedication), so attribution is not
required but is given in the caption and here.
Source page: https://stocksnap.io/photo/office-work-LN6R5UCTUE

The SVG artwork, the favicon and the profile illustration were drawn for this
project, so they need no third-party credit.

## Directory Structure

```
personal-website-redesign/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── favicon.svg
│   ├── profile.svg
│   ├── project-css.svg
│   ├── project-javascript.svg
│   └── project-website.svg
└── screenshots/
    ├── desktop-1440.png
    ├── tablet-768.png
    └── mobile-390.png
```

CSS lives in one external stylesheet, JavaScript in one external file, all
local images in `images/`, and every path is relative so the site works from a
folder, from GitHub Pages or from a local file.

## How to Run

1. Clone the repository: `git clone https://github.com/473nel/personal-website-redesign.git`
2. Open `index.html` in any modern browser, **or** visit the GitHub Pages URL.
3. There is no build step. One photograph is loaded from the internet, so the
   About section needs a connection; everything else works offline.

## Responsive Design Approach

The layout is mobile-first. The base styles describe a single column, then two
breakpoints add width: 600px for tablets and 1024px for laptops and desktops.
Spacing and type scale use `clamp()` so headings breathe on large screens
without a separate rule for every width. The About grid goes from one column to
two, the project cards from one column to three, and the navigation shrinks to
the monogram plus the theme button on phones. Images are fluid (`width: 100%`
with an intrinsic `aspect-ratio`), so nothing overflows and no horizontal
scrollbar appears.

Checked at 390px (mobile), 768px (tablet) and 1440px (desktop) in the browser
devices toolbar, with screenshots included in the submission.

## Screenshots

Full-page captures of the live GitHub Pages site, taken on 8 December 2026 at
the three screen widths the brief asks for:

- [Desktop — 1440 px](screenshots/desktop-1440.png)
- [Tablet — 768 px](screenshots/tablet-768.png)
- [Mobile — 390 px](screenshots/mobile-390.png)

They are stored in `screenshots/` so they can be opened from the repository
without downloading anything.

## JavaScript Enhancements

1. **Dark / light mode toggle** — a button in the navigation switches the site
   between a light and a dark theme. The choice is saved in `localStorage` and
   the first visit follows the operating system setting.
2. **Live clock and greeting** — the hero shows the current time, updated every
   second, with a greeting that changes with the hour.
3. **Project search filter** — typing in the search box filters the project
   cards by keyword, with a live result count and a "no results" message.
4. **Contact form with validation and character counter** — the message box
   counts down from 300 characters, invalid fields get an error message, and a
   valid message is added to a list below the form (nothing is sent anywhere).
5. **Back to top button** — created by JavaScript, faded in after 250 pixels of
   scrolling and scrolls smoothly to the top.
6. **Scroll spy** — an `IntersectionObserver` marks the nav link for the section
   currently being read, using `aria-current`.
7. **Draft autosave** — the contact form is stored in `localStorage` while you
   type (debounced by 350ms) and restored after a reload.
8. **Copy email button** — copies the address with the Clipboard API and an
   `execCommand("copy")` fallback.

## Reflection

The redesign taught me that structure comes before decoration. My first attempt
was a `div` for every block, so I rewrote the page with `header`, `nav`, `main`,
`section`, `article`, `figure` and `footer`, and the CSS became shorter because
each element already said what it was. The hardest part was the theme toggle:
getting the dark colours consistent meant moving every colour into a custom
property, which felt like extra work until I saw that the whole palette changes
by setting one attribute on `<html>`. Responsiveness was the other lesson. My
cards fitted my laptop but overflowed at 390px, and fixing it with `clamp()`,
`grid` and fluid images was more reliable than writing a rule per element.

GitHub changed how I worked. Instead of editing `main`, I created the branch
`redesign/personal-website-redesign`, committed in small steps with messages
that describe the change, and opened a Pull Request to `main`. Reading the diff
in the Pull Request showed problems I had missed in the editor, and merging put
the work on `main` in one clear step. I now check out a branch before starting
any change.

## Git Workflow Used

1. `git checkout -b redesign/personal-website-redesign`
2. Small commits grouped by purpose, for example
   `feat: rebuild page with hero, glass navigation and card layout`,
   `style: restyle site with theme variables, cards and motion`,
   `feat: add scroll reveal and animated statistics`,
   `docs: document the new design and animations`.
3. `git push -u origin redesign/personal-website-redesign`
4. Pull Request #1 opened against `main`, reviewed, and **merged**.
