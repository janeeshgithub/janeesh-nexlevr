<h1 align="center"><a href="https://janeeshgithub.github.io/janeesh-nexlevr/"><img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/banners/janeesh-x-nexlevr.webp" alt="Janeesh x Nexlevr" width="100%"></a></h1>

A photo-real 3D website for [Janeesh Pemmasani](https://www.janeeshp.com) and [Nexlevr](https://nexlevr.janeeshp.com), built with Three.js.

<p align="center"><a href="https://janeeshgithub.github.io/janeesh-nexlevr/"><strong>Open the live site →</strong></a> &nbsp;|&nbsp; <a href="#run"><strong>Run it yourself</strong></a> &nbsp;|&nbsp; <a href="#change"><strong>Change it</strong></a></p>

<p align="center"><a href="https://janeeshgithub.github.io/janeesh-nexlevr/"><img src="share.jpg" alt="Janeesh on a retro computer beside the red Nexlevr robot" width="100%"></a></p>

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/29-tv-eye.webp" height="44" align="absmiddle" alt=""> What happens

1. Janeesh stands in front of his name. Move the cursor (or drag on a phone) and he turns into the Nexlevr robot.
2. Scroll and the camera pulls back to a real desk. The day passes from 9:00 am to 3:07 am.
3. Pull the lever at the end and the neon sign lights the room.

<a name="run"></a>

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/21-laptop.webp" height="44" align="absmiddle" alt=""> Run it on your computer

There is nothing to install or build. The page only needs a small local server, because browsers block 3D files opened by double-clicking.

```bash
git clone https://github.com/janeeshgithub/janeesh-nexlevr.git
cd janeesh-nexlevr
python3 -m http.server 8000
```

Then open http://localhost:8000

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/31-fountain-pen.webp" height="44" align="absmiddle" alt=""> Files

| File | What it is |
|---|---|
| `index.html` | All the words, links and styles. Edit text here |
| `app.js` | The 3D scene, camera stops, time of day and the liquid effect |
| `desk.glb.gz` | The 3D model, compressed: desk, robot, computer, lever and sign |
| `img/` | Photos, materials and the pre-calculated light |
| `share.jpg`, `icon.png` | The picture for shared links, and the tab icon |

<a name="change"></a>

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/19-dumbbell.webp" height="44" align="absmiddle" alt=""> Common changes

- **Words and links:** edit `index.html`. The headline painted on the wall is in `app.js`, in `paintWall`.
- **Camera positions:** `STOPS` at the top of `app.js`, one line for each section.
- **Light and clock:** `DAY`, just below it.
- **Speed:** `LEVELS` in `app.js`. The page tests the graphics chip while it loads and picks one of four quality levels.
- **Photos:** replace the file in `img/` and keep the same name and size.

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/12-rocket.webp" height="44" align="absmiddle" alt=""> Put it on another address

It is a plain static site, so any host works. On Vercel, import this repo, choose "Other" as the framework and leave the build command empty. If the address changes, update `og:image` in `index.html`.

## <img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/thumbs/80-thank-you-badge.webp" height="44" align="absmiddle" alt=""> Credits

[Three.js](https://threejs.org), [postprocessing](https://github.com/pmndrs/postprocessing), [GSAP](https://gsap.com) and [Lenis](https://github.com/darkroomengineering/lenis) load from jsDelivr. Font: [Satoshi](https://www.fontshare.com/fonts/satoshi) by Indian Type Foundry, loaded from Fontshare. Surface materials: [ambientCG](https://ambientcg.com) (CC0).

The Nexlevr name, logo and robot, and the photos of Janeesh Pemmasani, belong to their owner.

<!-- see-every-repo -->
<p align="center"><a href="https://github.com/Nexlevr"><img src="https://raw.githubusercontent.com/Nexlevr/Nexlevr-Assets/main/repos/section-all.webp" alt="See every Nexlevr repo" width="100%"></a></p>
