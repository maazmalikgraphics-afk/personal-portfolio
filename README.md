# Muhammad Maaz — Portfolio

Single self-contained HTML file. No build step, no dependencies.

## Run it in VS Code

1. Put `index.html` in a folder, e.g. `maaz-portfolio/`.
2. VS Code → File → Open Folder → pick that folder.
3. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel.
4. Right-click `index.html` → **Open with Live Server**.
   It opens at http://127.0.0.1:5500 and reloads on save.

No extension? Just double-click `index.html` — it runs fine straight from the file
system. Or from a terminal in the folder:

    python -m http.server 5500      # then open http://localhost:5500

## Folder layout

    maaz-portfolio/
    ├─ index.html
    ├─ styles.css       <- all CSS lives here now (external stylesheet)
    ├─ README.md
    └─ images/          <- put your real photos here

## Replacing the placeholder images

Every image slot looks like this:

    <div class="ph ph-4x5" data-label="Profile photo — replace with your picture"></div>

Swap the whole div for:

    <img class="ph ph-4x5" src="images/profile.jpg" alt="Muhammad Maaz">

The `.ph` class already sets the aspect ratio, rounded corners and object-fit,
so there is no layout shift. Ratio classes available:
`ph-1x1  ph-4x5  ph-3x4  ph-4x3  ph-3x2  ph-16x9  ph-tall`

Search the file for `data-label` to find all 17 slots.

## Editing tips

- All CSS is in `styles.css`, linked from `index.html` via `<link rel="stylesheet" href="styles.css">`.
- All colours, spacing and radii are CSS variables in the `:root` block at the top of `styles.css`.
- Each page lives in a `PAGES['route']` template string in the script near the bottom
  (`''` is Home, then `about`, `education`, `skills`, `projects`, `design`,
  `services`, `journey`, `interests`, `contact`).
- The nav and footer are generated once by `navBar()` and `footer()`.
- Routing is hash-based: `#/about`, `#/skills`, etc.

## Contact form

The form validates in the browser but does not send anything yet. To make it work,
sign up for a form service (Formspree, Web3Forms, Getform) and post the values in
the `sendBtn` click handler, or replace the block with a real `<form action="...">`.

## Moving to Next.js later

Each `PAGES['x']` string becomes `app/x/page.jsx`. `styles.css` moves as-is (or
close to it) into `app/globals.css`. `navBar()` and `footer()` become components
used in `app/layout.jsx`. The hash router is then replaced by Next's file routing.
