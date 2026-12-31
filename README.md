<div align="center">
  <img src="./kairo/logo.svg" alt="KAIRO Logo" width="180" />

  <h1>KAIRO — Spatial Web &amp; 3D Interactive Engine</h1>

  <p>
    <strong>A 60 FPS spatial web portfolio combining a real-time GPU Navier-Stokes fluid simulation, procedural Perlin noise GLSL shaders, Rapier 3D WASM physics, and GSAP choreography inside a dual DOM + WebGL Next.js 14 architecture.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/kairo/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fkairo-FF5722?style=for-the-badge&labelColor=0B0C10" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/kairo">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fkairo-E5C17B?style=for-the-badge&labelColor=0B0C10" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-14-0B0C10?style=for-the-badge&logo=nextdotjs&logoColor=F2EFE9" alt="Next.js 14" />
    <img src="https://img.shields.io/badge/Three.js-WebGL%20%2F%20GLSL-0B0C10?style=for-the-badge&logo=threedotjs&logoColor=E5C17B" alt="Three.js" />
    <img src="https://img.shields.io/badge/Rapier%203D-WASM%20Physics-FF5722?style=for-the-badge&labelColor=0B0C10" alt="Rapier 3D" />
    <img src="https://img.shields.io/badge/Lenis%20%2B%20GSAP-60%20FPS-E5C17B?style=for-the-badge&labelColor=0B0C10" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/kairo/">
    <img src="./kairo/kairo-preview.gif" alt="KAIRO WebGL fluid simulation and spatial 3D preview" width="100%" />
  </a>
  <br />
  <sub><em>Live preview recorded at 60 FPS — <a href="https://annorisfdez.github.io/kairo/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**KAIRO** is a spatial web and creative-engineering showcase built with **Next.js 14**, **React Three Fiber**, **Three.js**, **Rapier 3D (WASM)**, and **GSAP**. It pairs an editorial Dark Luxury DOM layer with a persistent WebGL canvas running three real-time GPU systems: an incompressible **Navier-Stokes fluid overlay**, a procedural **Perlin noise GLSL shader** with Molten Vermilion (`#FF5722`) ridges, and interactive **Rapier 3D hanging badges and sliceable stickers**. Opening any of the 5 case studies dynamically morphs both CSS root tokens and live WebGL shader uniforms in sync.

---

## What Problem It Solves

Heavy 3D showcase websites often drown visitors in massive background videos, slow initial loads, and disconnected canvas overlays that clash with HTML typography. **KAIRO** solves this by replacing compressed videos with **lightweight procedural GLSL shaders**, unifying scroll and GPU ticks inside a single **`Tempus` RAF loop**, and synchronizing CSS design tokens with WebGL uniforms through **Zustand** so all **10 static routes** feel seamless at 60 FPS.

---

## Who It's For

- **Creative studios, spatial web agencies, and product labs** showcasing WebGL-native luxury experiences.
- **Technical artists and creative developers** studying **ping-pong FBO fluid solvers**, **procedural noise shaders**, and **Rapier 3D WASM** inside Next.js.
- **Frontend architects** exploring how to blend **Next.js static export (`10/10` routes)** with a persistent **React Three Fiber** canvas.

---

## Key Features

- **Real-Time Navier-Stokes Fluid Overlay:** Solves Splat → Curl → Vorticity → Divergence → Jacobi Pressure → Gradient Subtract → Advection on GPU ping-pong FBOs, composited with `mix-blend-mode: difference` so cursor movement carves inverted ripples over typography.
- **Procedural Perlin Noise GLSL Background:** Generates Molten Vermilion (`#FF5722`) and Champagne Gold (`#E5C17B`) ridges over Obsidian (`#0B0C10`) with zero video bandwidth and sharp rendering on Retina/5K displays.
- **Rapier 3D WASM Physics Interactions:** Powers spring-jointed hanging 3D badges reactive to cursor velocity impulses plus mid-air sliceable stickers running off the main JS thread.
- **Synchronized DOM + WebGL Theme Morphing:** Transitions CSS variables (`--black`, `--white`, `--fillColor`, `--menuColor`) and the GPU `fluidColor` uniform simultaneously via Zustand whenever navigating between case studies.
- **Lenis + GSAP + `SplitType` Editorial Layer:** Smooth inertial scrolling and line-by-line typography reveals coordinated through a unified `Tempus` RAF loop.
- **Zero UI Framework Bloat:** 100% bespoke SCSS Modules and CSS Custom Properties—no Tailwind, MUI, or Chakra runtime overhead.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 14 (static export, 10/10 pre-rendered routes) |
| **3D & Shaders** | Three.js, React Three Fiber, custom GLSL (Perlin + Navier-Stokes FBOs) |
| **Physics Engine** | `@react-three/rapier` (Rust physics compiled to WebAssembly) |
| **State & Timing** | Zustand store + `Tempus` unified RAF loop |
| **Scroll & Motion** | Lenis Smooth Scroll, GSAP `ScrollTrigger`, `SplitType` |
| **Styling & Hosting** | Bespoke SCSS Modules & CSS Tokens · GitHub Pages (`gh-pages`) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/kairo/](https://annorisfdez.github.io/kairo/)**

**What to try:**
1. Sweep your pointer across the **hero display typography** to watch the real-time **Navier-Stokes fluid overlay** distort and invert text dynamically.
2. Open any of the **5 featured case studies** (`AURA ATELIER`, `SYNTHOS OS`, `MONOLITH CAD`, `VELOURA LABS`, `PULSAR ENGINE`) to watch both the DOM palette and WebGL fluid color morph together.
3. Interact with the **hanging 3D badges** and scroll through the **Zurich studio & portrait editorial sections** to experience the damped Lenis + `SplitType` choreography.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/kairo.git
cd kairo
npx serve .
```

### Option 2 — Run the Next.js 14 development environment (when working with full source)

```bash
npm install
npm run dev
```

For production static builds, run `npm run build` (which triggers `postbuild` sitemap generation via `next-sitemap`). See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for shader passes, GSAP cleanup patterns, and Lenis integration notes.

---

## Key Screenshots

### Editorial & Studio Imagery

| Portrait (`kairo/portrait.webp`) | Zurich Studio (`kairo/hero-studio.webp`) | OpenGraph Showcase (`kairo/og.png`) |
| :---: | :---: | :---: |
| <img src="./kairo/portrait.webp" alt="KAIRO Portrait" width="260" /> | <img src="./kairo/hero-studio.webp" alt="KAIRO Zurich Studio" width="260" /> | <img src="./kairo/og.png" alt="KAIRO OpenGraph Visual" width="260" /> |

### Featured Case Studies

| AURA ATELIER (`aura-atelier.webp`) | SYNTHOS OS (`synthos-os.webp`) | MONOLITH CAD (`monolith-cad.webp`) |
| :---: | :---: | :---: |
| <img src="./kairo/aura-atelier.webp" alt="Aura Atelier" width="260" /> | <img src="./kairo/synthos-os.webp" alt="Synthos OS" width="260" /> | <img src="./kairo/monolith-cad.webp" alt="Monolith CAD" width="260" /> |
| <sub>`#0B0C10` · `#E5C17B` · `#FF5722`</sub> | <sub>`#0E1017` · `#C4B5FD` · `#6366F1`</sub> | <sub>`#110E14` · `#FDE68A` · `#D97706`</sub> |

| VELOURA LABS (`veloura-labs.webp`) | PULSAR ENGINE (`pulsar-engine.webp`) |
| :---: | :---: |
| <img src="./kairo/veloura-labs.webp" alt="Veloura Labs" width="380" /> | <img src="./kairo/pulsar-engine.webp" alt="Pulsar Engine" width="380" /> |
| <sub>`#0A1112` · `#67E8F9` · `#06B6D4`</sub> | <sub>`#120E0D` · `#FDA4AF` · `#E11D48`</sub> |

---

## What I Learned Building It

- **Bridging DOM and WebGL color systems:** Updating CSS custom properties and GLSL shader uniforms from a single Zustand state action makes multi-palette route transitions feel completely cohesive.
- **Unifying animation loops:** Running Lenis, GSAP, and React Three Fiber rendering under a coordinated `Tempus` RAF tick eliminates frame jitter and competing timers.
- **GPU shader efficiency:** Implementing ping-pong FBO advection and procedural Perlin noise provides infinite sharpness at a fraction of the network cost of looping HD video files.
- **Physics offloading with WASM:** Delegating rigid-body badge impulses to Rapier 3D keeps heavy collision math off the JavaScript UI thread.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with 10/10 pre-rendered routes, visual vault assets in `./kairo/`, and full technical documentation in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

**Planned improvements:**
- Adaptive **GPU quality tiers** automatically reducing fluid FBO resolution on low-power mobile devices.
- Optional **WebGL off / reduced-motion accessibility toggle** preserving the full editorial reading experience.
- Expanded **post-processing bloom & grain controls** inside an optional developer debug drawer.
- Additional **interactive 3D case-study artifacts** tailored to each featured project palette.
