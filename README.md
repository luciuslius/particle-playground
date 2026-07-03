# Particle Playground

A tiny single-file particle simulation you can play with in the browser — no build step, no dependencies.

## Try it

Open [`index.html`](index.html) directly in a browser, or serve the folder locally:

```sh
npx serve .
```

## Controls

- **Move your mouse** — trail of particles follows the cursor
- **Click** — burst of particles at the click point
- **Drag** — paint a denser stream of particles
- **Touch** — tap and drag works the same way on mobile

## Panel

- **Gravity** — pulls particles up or down
- **Trail** — how quickly the canvas fades between frames (higher = shorter trails)
- **Burst size** — number of particles spawned per click
- **Color swatches** — pick a palette
- **Clear** — wipes the canvas and removes all particles
