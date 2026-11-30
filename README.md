# Hatke UI

Everyday UI components, each rebuilt around a physical idea: jelly, ink, string, gravity.
*Hatke* is Hindi for "offbeat": standard controls, moved differently.

Copy one file, paste it into your React project, and it works. React 19 and Tailwind 4,
no animation library, no package to install.

## The ten

| Component | The idea |
| --- | --- |
| Jelly toggle | The knob squashes, stretches with its speed, and can be dragged and thrown. |
| Rubber-stamp checkbox | Each check is stamped at a new angle, with ink spatter. Unchecked, it falls off. |
| Scatter button | While saving, the label orbits as dots. A failure brings the letters back scrambled. |
| Lens tabs | A liquid lens slides under the labels and recolours letters exactly where it passes. |
| Balloon tooltip | A balloon on a string that bobs, swings between buttons and leans toward the pointer. |
| Toast pile | Toasts land crooked on a pile, each burning down a fuse that pauses while you read. |
| Pluck slider | The track is a guitar string that bends under the thumb and twangs on release. |
| Gravity field | Letters drop in with weight, deleted ones fall out, refused ones bounce off. |
| Spring drawers | Drawers open on springs so the ones below bump, and can be pulled open. |
| Squish stepper | The buttons squeeze the number; hold to speed up until the digits blur. |

## Rules every component keeps

- **Tap always works.** Drag, fling, hold and pluck are extras on top of a normal tap or keypress.
- **Never wait on the fun.** The state changes the moment you act; motion plays on top and can be interrupted.
- **Calm when asked.** With reduced motion on, everything still works and changes state, with the physics switched off.

Every component also has keyboard support, 44px hit targets and labels for screen readers.

## Where things are

```
react/   the components to copy (react/components/*.tsx) and a playground to try them
lab/     plain HTML prototypes, where each component's motion is designed first
```

- **To use a component**, open `react/components/`, copy the file you want, and follow `react/README.md` for the colour variables.
- **To try them all**, run the playground:

```bash
cd react
npm install
npm run dev
```

- **To see a prototype**, open `lab/index.html` in a browser.
