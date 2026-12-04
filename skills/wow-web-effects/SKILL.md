---
name: wow-web-effects
description: Use when building or upgrading a website, landing page or web UI that should look premium, cinematic and alive — 3D hero scenes, scroll-driven camera, smooth scroll, text reveals, liquid glass, shader gradients, post-processing (three.js, GSAP, Lenis, pmndrs/postprocessing).
---

# Wow web effects

Default stack and craft rules for websites that should feel like an Awwwards-level studio made them. Use these libraries by default for any site, landing or web UI, without asking.

## Quality bar (read first)

- Quality over speed. Plan the scenes and gather references before writing code.
- 3D means real models (Blender or properly licensed CC0 / CC-BY assets) built to real dimensions — never a "dome = cylinder + sphere" stand-in.
- Check every camera position and every scroll state with screenshots at desktop (1440) and phone (390) widths — not just a couple of frames.
- Before delivering, list honestly what is still weak.

## Core stack (self-host everything, no CDN)

Get builds from npm: `npm pack gsap lenis three postprocessing` → copy `package/dist/*` into `vendor/`. Pin the three.js version in an importmap.

| Library | Licence | Use it for |
|---|---|---|
| **GSAP** + ScrollTrigger + SplitText (all free now) | GSAP standard no-charge | timelines, scroll animation, split text |
| **Lenis** | MIT | smooth "luxury" scroll |
| **three.js** | MIT | 3D scenes in a plain HTML page |
| **pmndrs/postprocessing** | zlib | Bloom, DepthOfField, Vignette, Noise, ChromaticAberration, SMAA, GodRays — instant "cinematic" look, works without React |
| **react-three-fiber + drei** | MIT | only for React/Vite projects — don't pull React into a single-file site |
| **liquid-glass-js** | MIT | iOS-style glass over a *static* background (it snapshots the page). Over live animation use CSS glass: `backdrop-filter` + SVG `feDisplacementMap` |
| **shadergradient** | MIT | animated 3D gradients (port the GLSL to a three.js ShaderMaterial for plain HTML) |
| **liquid-logo** | MIT | liquid-metal logo intros |
| **Spline runtime** | MIT | ready Spline scenes: `new Application(canvas).load(url)` |
| **cloudai-x/threejs-skills** | MIT | up-to-date three.js reference — read the relevant `SKILL.md` (esp. *Common Mistakes*) before writing three.js code |

### Pro 3D pipeline

Blender → GLB → `gltf-transform optimize in.glb out.glb --compress meshopt --texture-compress webp` (5–10× smaller; keep node names with `--join false --flatten false --instance false`) → three.js + `MeshoptDecoder` → lights + SSAO (N8AO, CC0) + Bloom + SMAA → ACES tone mapping → camera on scroll (GSAP ScrollTrigger or Theatre.js) + Lenis → adaptive quality by FPS → test on a real phone.

Useful extras (licences checked):

| Repo | Licence | Use |
|---|---|---|
| `donmccurdy/glTF-Transform` | MIT | compress every GLB before shipping |
| `N8python/n8ao` | CC0 | high-quality SSAO |
| `gkjohnson/three-gpu-pathtracer` | MIT | photoreal in-browser renders |
| `gkjohnson/three-mesh-bvh` | MIT | fast raycasts on heavy models |
| `protectwise/troika` | MIT | crisp SDF text inside 3D (Cyrillic OK) |
| `FarazzShaikh/THREE-CustomShaderMaterial` | MIT | custom shader code on top of PBR materials |
| `yomotsu/camera-controls` | MIT | smooth camera flights for configurators |
| `stegu/webgl-noise` | MIT | simplex/perlin/cellular noise in GLSL |
| `PavelDoGreat/WebGL-Fluid-Simulation` | MIT | fluid/smoke under the cursor |
| `robin-dela/hover-effect` | MIT | WebGL image-distortion hovers |
| `mkkellogg/GaussianSplats3D`, `sparkjsdev/spark` | MIT | Gaussian splats (real interiors scanned with a phone) |
| `tsparticles/tsparticles` | MIT | snow, confetti, stars |
| `martinlaxenaire/curtainsjs` | MIT | images as WebGL planes, bend on scroll |
| `fand/vfx-js` | MIT | one-line WebGL effects on images/text |
| `swup/swup`, `barbajs/barba` | MIT | page transitions |
| `spite/ccapture.js` | MIT | frame-perfect video capture of WebGL for showreels |
| `GoogleChrome/lighthouse` | Apache-2.0 | audit before handing over |

⚠️ `patriciogonzalezvivo/lygia` is under the Prosperity licence (free only non-commercially) — don't ship it in client sites; use `webgl-noise` or your own shaders. `imgly/background-removal-js` is AGPL — tool for yourself only.

## GSAP + Lenis boilerplate

```js
if (!matchMedia('(prefers-reduced-motion: reduce)').matches) {
  document.documentElement.classList.add('gs');
  gsap.registerPlugin(ScrollTrigger, SplitText);
  const lenis = new Lenis({ lerp: 0.09, anchors: { offset: -76 } });
  lenis.on('scroll', ScrollTrigger.update);
  gsap.ticker.add(t => lenis.raf(t * 1000));
  gsap.ticker.lagSmoothing(0);
  // modal/menu open: lenis.stop(); close: lenis.start()
  document.fonts.ready.then(() => { /* SplitText only after fonts load */ });
}
```
CSS: `html.lenis, html.lenis body{height:auto} .lenis.lenis-stopped{overflow:clip} .lenis.lenis-smooth{scroll-behavior:auto!important}`

## Moves that look expensive

- **Headline from under a mask:** `new SplitText(h1,{type:'lines,chars',mask:'lines'})` → `from(chars,{yPercent:115,stagger:.035,ease:'expo.out'})`.
- **Section titles line by line** on enter (`mask:'lines'`, `yPercent:110`, `start:'top 85%'`).
- **Curtain image reveal:** `fromTo(el,{clipPath:'inset(100% 0 0 0)'},{clipPath:'inset(0)',ease:'expo.inOut',clearProps:'clipPath'})` + inner `from(img,{scale:1.35})`.
- **Quote appears word by word** with `scrub:true` (opacity .12 → 1).
- **Parallax** section backgrounds (`yPercent -8 → 8`, scrub); hero lifts away with a fade.
- **Magnetic buttons:** `gsap.quickTo(btn,'x'/'y')` on pointermove (`pointer:fine` only).
- **Hero intro timeline:** scene scale 1.18 → 1, letters, subtitle, side labels, bottom bar.
- **Exploded product view:** named GLB nodes separated along an axis on scroll, thin leader lines to labels.
- **Liquid-glass headings:** per-heading SVG filter — `feGaussianBlur(SourceAlpha)` → light `feDisplacementMap` → `feSpecularLighting` with a point light that follows the cursor; body at ~11% alpha; soft white rim = alpha minus blurred alpha; update only visible headings at ~30 fps.

## three.js notes

APIs changed by r18x: `RGBELoader` → `HDRLoader`, `Clock` → `Timer`, WebGL1 removed. For plain sites default to `WebGLRenderer({antialias:false})` + pmndrs `EffectComposer`. Opaque canvas (`alpha:false` + clear colour) if you use additive sprites — otherwise they punch holes. Use `camera.setViewOffset` to shift the subject off-centre without breaking the framing math. Adaptive quality: sample FPS over ~2 s and step DPR/effects down; DPR ≤ 2.

## Pitfalls we already hit

- A CSS `transition` on `transform`/`opacity` breaks GSAP `from()` — the element stays invisible. Under `.gs` set `transition:none` on anything GSAP animates; hide via `opacity/visibility !important`, not `transform`.
- SplitText `mask:'lines'` wraps each line in `overflow:hidden` and **clips descenders, accents and italic overhangs** (the "g" in a big serif loses its tail). Give the mask wrappers `padding-block: .14em .2em` with an equal negative margin, keep display line-height ≥ 1.08, add a little `padding-inline` for italics, and zoom-check every heading at 1440 and 390 — after and during the animation.
- Provide a no-JS / reduced-motion fallback (plain CSS reveals), disabled under `.gs`.
- `clip-path` on a wrapper clips decorative `::before` frames → `clearProps:'clipPath'` after the animation.
- Always respect `prefers-reduced-motion`.
- Test in Playwright: scroll with `mouse.wheel` (Lenis captures the wheel), screenshot every state, fail on `pageerror` and 4xx/5xx.
- Some previews can't serve `.glb`: ship a `.gltf.json` fallback (embedded base64 buffers) and try `.glb` first.

## Deploy

Static hosting from a clean folder: GitHub Pages, or a Cloudflare Worker with static assets (`wrangler.toml`: `name`, `compatibility_date`, `[assets] directory = "./public"` → `wrangler deploy`).
