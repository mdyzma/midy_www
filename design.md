# Design: Michal Dyzma, personal site

The locked system. Every page shares it. Change it on purpose; the file is the rule.

## System
- Genre: modern-minimal
- Theme: Console, graphite colourway
- Axes: dark/grotesk-sans/chromatic-amber. Posture: restrained
- Shapes: home and project pages open on a Ledge (work above, title below), Homelab on a Stage (text beside the screen), 404 on a Settled screen

## Tokens
`src/styles/tokens.css` is the source of truth for colour, type, space, radius and motion. Component styles are in `src/styles/global.css`, base rules in `src/styles/base.css`.

## Meaning of colour
- Amber is a person: the one primary action, the current page, the focus ring, a pressed filter.
- Cool blue is an instrument: container IDs, response times, counts. Always in Atkinson Hyperlegible Mono.
- Green and red are service status and the edition table only, always beside a word or a labelled icon.

## Type
- Host Grotesk 400 and 500 for everything a person reads. No bold, no capitals, no tracked labels.
- Atkinson Hyperlegible Mono for measured values only, never a label, heading or button.

## Surfaces
- Three lightness steps, 1px rules, 10px radius on panels and 6px on controls. No shadows, glows, gradients or dot grids.
- Panels that belong together are one surface divided by 1px seams (`.panel.seams`).
- Screenshots keep their colours inside a 1px edge (`.shot`). Illustrations go greyscale (`.shot--mono`).

## Controls
- Primary: amber fill, 6px, 48px tall (`.btn.btn--primary`)
- Secondary: 1px outline, same radius and height (`.btn`)

## Motion
- Still. Colour changes over 220ms; no reveals, lifts or typewriter.

## Exports
`src/styles/tokens.css`, a Tailwind 4 `@theme` block.
