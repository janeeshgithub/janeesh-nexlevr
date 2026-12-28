# Janeesh x Nexlevr

A photo-real 3D website for [Janeesh Pemmasani](https://www.janeeshp.com) and [Nexlevr](https://nexlevr.janeeshp.com), built with Three.js.

**Live:** https://janeeshgithub.github.io/janeesh-nexlevr/

![Janeesh on a retro computer beside the red Nexlevr robot](share.jpg)

## What happens

1. Janeesh stands in front of his name. Move the cursor (or drag on a phone) and he turns into the Nexlevr robot.
2. Scroll and the camera pulls back to a real desk. The day passes from 9:00 am to 3:07 am.
3. Pull the lever at the end and the neon sign lights the room.

## Run it on your computer

There is nothing to install or build. The page only needs a small local server, because browsers block 3D files opened by double-clicking.

```bash
git clone https://github.com/janeeshgithub/janeesh-nexlevr.git
cd janeesh-nexlevr
python3 -m http.server 8000
```

Then open http://localhost:8000

## Files

| File | What it is |
|---|---|
| `index.html` | All the words, links and styles. Edit text here |
| `app.js` | The 3D scene, camera stops, time of day and the liquid effect |
| `desk.glb.gz` | The 3D model, compressed: desk, robot, computer, lever and sign |
| `img/` | Photos, materials and the pre-calculated light |
| `share.jpg`, `icon.png` | The picture for shared links, and the tab icon |

## Common changes

- **Words and links:** edit `index.html`. The headline painted on the wall is in `app.js`, in `paintWall`.
- **Camera positions:** `STOPS` at the top of `app.js`, one line for each section.
- **Light and clock:** `DAY`, just below it.
- **Speed:** `LEVELS` in `app.js`. The page tests the graphics chip while it loads and picks one of four quality levels.
- **Photos:** replace the file in `img/` and keep the same name and size.

## Put it on another address

It is a plain static site, so any host works. On Vercel, import this repo, choose "Other" as the framework and leave the build command empty. If the address changes, update `og:image` in `index.html`.

## Credits

[Three.js](https://threejs.org), [postprocessing](https://github.com/pmndrs/postprocessing), [GSAP](https://gsap.com) and [Lenis](https://github.com/darkroomengineering/lenis) load from jsDelivr. Fonts: [Bodoni Moda](https://fonts.google.com/specimen/Bodoni+Moda) for Janeesh and the headlines, [Archivo](https://fonts.google.com/specimen/Archivo) for the robot and the computer, and [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) for reading. Surface materials: [ambientCG](https://ambientcg.com) (CC0).

The Nexlevr name, logo and robot, and the photos of Janeesh Pemmasani, belong to their owner.
