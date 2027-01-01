<div align="center">

<img src="docs/banner.svg" width="100%" alt="Mancave. A walkable neon garage in your browser.">

# 🏎️ Mancave

**A walkable neon garage that doubles as my taste profile.**

<p>
<img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL">
<br>
<img src="https://img.shields.io/badge/GLSL-custom%20shaders-5586A4?style=for-the-badge" alt="Custom GLSL shaders">
<img src="https://img.shields.io/badge/Stockfish%2019-chess%20opponent-3a2e0f?style=for-the-badge" alt="Stockfish 19">
<img src="https://img.shields.io/badge/Web%20Audio-synthesized%20lift-143120?style=for-the-badge" alt="Web Audio">
<img src="https://img.shields.io/badge/Draco-compressed%20models-1e3a5f?style=for-the-badge" alt="Draco">
</p>

Walk around in first person, swap the car on the platform, pull a record off the wall, or sit down to a game of chess. It runs in the browser, on desktop and on phones.

**[Try it now](https://mancave-tan.vercel.app)** (beta, still in development)

</div>

<img src="docs/screenshots/car-swap.gif" width="100%" alt="A white sports car lifts out through the garage ceiling while the next one rises from the floor">

---

## What You Can Do

| Spot | What happens |
|---|---|
| **The car platform** | Press the console and the ceiling opens, the car lifts out, and the next one rises from a pit in the floor. Four cars, one 4.6 second sequence. |
| **The record wall** | Pick one of six albums. The record spins, the tonearm swings over and the track plays. |
| **The chessboard** | Play White against Stockfish at four levels: Easy, Medium, Hard and Max. |
| **The computer** | Will open my portfolio site, once that exists. |

---

## Previews

| The garage | The record wall |
|:---:|:---:|
| <img src="docs/screenshots/garage.jpg" width="100%" alt="The garage with an Acura NSX on a glowing platform, neon signs and a desk" /> | <img src="docs/screenshots/records.jpg" width="100%" alt="Six albums above a turntable on a wooden console" /> |

| Chess against Stockfish | The chess corner |
|:---:|:---:|
| <img src="docs/screenshots/chess.jpg" width="100%" alt="The chess overlay in the middle of a game" /> | <img src="docs/screenshots/chess-corner.jpg" width="100%" alt="A chessboard on a small table under a warm lamp, beside an LED sign" /> |

### The cars

| Acura NSX (2017) | McLaren P1 (2013) | Willys Jeep (1941) | Chevrolet Impala (1967) |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/car-nsx.jpg" width="100%" alt="Acura NSX on the platform" /> | <img src="docs/screenshots/car-p1.jpg" width="100%" alt="McLaren P1 on the platform" /> | <img src="docs/screenshots/car-jeep.jpg" width="100%" alt="Willys Jeep on the platform" /> | <img src="docs/screenshots/car-impala.jpg" width="100%" alt="Chevrolet Impala on the platform" /> |

---

## Controls

| Action | Desktop | Phone or tablet |
|---|---|---|
| Move | `W` `A` `S` `D` or arrow keys | Left thumb |
| Look | Mouse | Drag with the right thumb |
| Use something | `E` or click | Tap it |
| Run | Hold left `Shift` | |
| Release the mouse or leave chess | `Esc` | ☰ button, or Close in chess |

---

## How It Works

```mermaid
flowchart LR
    M["main.js<br/>loading and frame loop"] --> P["Player<br/>walking, collision, touch"]
    M --> I["Interaction<br/>ray from the crosshair"]
    M --> R["Room<br/>floor, walls, lights, props"]

    I --> C["Car swap"]
    I --> V["Vinyl"]
    I --> K["Chess"]
    I --> D["Computer"]

    K <--> S["Stockfish<br/>in a Web Worker"]
    C --> A["Web Audio<br/>hatch and lift sounds"]
    R --> X["Post-processing<br/>bloom, vignette, grain"]
    C --> X

    classDef core fill:#1e3a5f,stroke:#3b82f6,color:#f2f4f8;
    classDef spot fill:#3b1539,stroke:#ff4fd8,color:#f2f4f8;
    classDef out fill:#0f3337,stroke:#00e5ff,color:#f2f4f8;

    class M,P,I,R core;
    class C,V,K,D spot;
    class S,A,X out;
```

- **Reflections:** the floor is a planar reflection whose blur follows a roughness map, so puddles are sharp and dry concrete is soft.
- **Models:** ten of the 3D models were cut from about 1.8 million triangles to about 264,000. The mouse on the desk alone was 530,000.
- **Budget:** the room with the NSX in it is 147,458 triangles, against a limit of 150,000 I set for the scene. The reflections draw some of it again.
- **Two quality tiers:** High adds the reflections, light shafts and antialiasing. Phones start on Low, and the start screen has a switch.
- **Sound:** the hatch and lift noises are generated in code, with no audio files.

---

## What's Real vs. Planned

| Component | Status |
|---|:---:|
| Walking, collision and touch controls | ✅ **Working** |
| Car swap with four cars | ✅ **Working** |
| Turntable, record and tonearm | ✅ **Working** |
| Chess against Stockfish | ✅ **Working** |
| Music and album covers | 🟡 **Placeholders.** Six synthesized loops and generated covers for now |
| Portfolio link on the computer | 🟡 **Planned.** It points to a placeholder address |
| Model credits | 🟡 **In progress.** Several authors and licences still need to be recorded |
| [Live site](https://mancave-tan.vercel.app) | 🟡 **Beta** |

---

## Getting Started

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static build in dist/
npm run preview  # serve the build locally
```

Needs Node.js 20.19+ or 22.12+ and a browser with WebGL 2. Hosting notes are in [`DEPLOY.md`](DEPLOY.md).

<details>
<summary><b>Handy URL options</b></summary>
<br>

| Option | What it does |
|---|---|
| `?q=low` or `?q=high` | Force a quality tier |
| `?car=0` to `?car=3` | Start with a specific car |
| `?touch=1` | Use the touch controls on a desktop |
| `?fps` | Show frame rate, triangles and draw calls |
| `?cam=x,y,z,tx,ty,tz` | Place the camera, for screenshots |

</details>

### Add a car

Put a `.glb` in `public/models/cars/`, add an entry to [`src/cars.js`](src/cars.js) and record its credit. The comments at the top of that file explain each field, and `scripts/optimize-scene-glb.mjs` shrinks heavy models.

---

## Project Structure

```text
src/
  main.js            loading, frame loop, start screen
  cars.js            the car roster
  assets.js          every model, track and cover, with its position
  interactables/     car platform and swap, vinyl, chess, computer
  floor.js  walls.js  ceiling.js  lighting.js  props.js   the room
  post.js            bloom, vignette and film grain
  quality.js         High and Low tiers, URL flags
  player.js  touch.js  interaction.js   movement and input
public/              models, audio, Stockfish, Draco decoder
scripts/             model optimisers and the audio generator
source-models/       some of the original models
```

---

## Credits

Full list with sources and licences: [`CREDITS.md`](CREDITS.md).

- The NSX model is [2017 Honda NSX](https://sketchfab.com/3d-models/2017-honda-nsx-e9411dfa29f745d6a69021d8ce19d2e7) by Ddiaz Design, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), modified. **Non-commercial use only.**
- [Stockfish.js](https://github.com/nmrugg/stockfish.js) is GPL-3.0. [three.js](https://threejs.org) is MIT and [chess.js](https://github.com/jhlywa/chess.js) is BSD-2-Clause.
- Car names belong to their makers. This is a personal fan project with no connection to them.

Built by [Atomiicradius](https://github.com/Atomiicradius).
