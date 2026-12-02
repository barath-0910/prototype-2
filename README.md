# Prototype 2: Assemble Build Portfolio

A portfolio site that **builds itself from a black screen** when it opens.

## Build sequence
| Step | What happens |
|---|---|
| b1 | Black screen |
| b2 | Power-on (CRT doors + glowing line) |
| b3 | Blueprint grid with element boxes and dimensions |
| b4 | Eyebrow text types in |
| b5 | Name assembles from particles |
| b6 | Tagline appears word by word |
| b7–b8 | Blue light, then warm light grading |
| b9 | 3D "B" monogram scans in |
| b10–b11 | Details, cursor and particle sweep |
| b12 | Full site |
| b13–b17 | Each section (About, Work, Approach, Prototypes, Contact) builds with its own blueprint as you scroll |

**Skip** button or the `Esc` key jumps to the finished site. Open `index.html#done` to see it already built.

## Tech
Vanilla HTML, CSS and JS in one file: a hand-rolled 3D canvas monogram, a particle system, SVG blueprint overlays, IntersectionObserver section builds, and Lenis smooth scroll.

## Run
Just open `index.html` in a browser, or enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).
