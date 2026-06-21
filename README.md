# Electric Border Cards ⚡

Animated electric-border card effect built with pure SVG filters (`feTurbulence` + `feDisplacementMap`) — no JavaScript required.

## Variants

- **Storm** — crawling turbulence, border looks like current moving continuously around the frame
- **Spectrum** — hue-cycling noise layers that shimmer and never quite repeat
- **Pulse** — a breathing displacement amount, like the border charging and discharging

## Demo

Open `electric-cards.html` in any modern browser (Chrome/Edge recommended for best `oklch()` and SVG filter support).

## How it works

Each card's edge is displaced using an SVG filter:

```html
<filter id="fx-storm">
  <feTurbulence type="turbulence" baseFrequency="0.02" numOctaves="10" />
  <feDisplacementMap in="SourceGraphic" scale="30" xChannelSelector="R" yChannelSelector="B" />
</filter>
```

The `feDisplacementMap` shifts pixels along the border based on a noise field, and animating the noise (or the `scale`) creates the "electric" jitter.

MIT
