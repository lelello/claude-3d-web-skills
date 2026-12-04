---
name: video-to-effect-prompt
description: Use when someone sends a video, screenshots or a link of a website or web effect and wants a detailed prompt so a coding agent can rebuild the style and effects (not the content or brand) for any business.
---

# Website / effect video → build prompt

Goal: from a screen recording or screenshots of someone else's site, write a detailed prompt that lets a coding agent recreate the **style and effects** — never the texts, brand, characters or artwork — and save it with reference frames.

## Steps

1. **Split the video into frames** with ffmpeg: an overview grid at `fps=1.5`, then denser `fps=4` and two close sheets of 8 frames. Study the transitions: what turns into what, what moves the boundary, is there a cursor or scroll.
2. **Pick 6–12 key frames** in scene order → `frame_1.jpg … frame_N.jpg` (quality ~88).
3. **Write `prompt.md`:**
   - `# Name — one-line essence of the effect`
   - a line pointing to the `frames/` folder + 1–2 sentences on style, palette, mood;
   - **"Works for any business"** block with 3–5 examples (café, hotel, barber, car service, portfolio) of how the effect would look there — texts, brand, palette and scene objects come from a config, the code doesn't depend on the industry;
   - **Stack:** plain HTML/JS (no React unless the project already uses it), three.js + shaders, GSAP + ScrollTrigger + SplitText, Lenis. If the original is React/R3F/Webflow, translate to plain three.js;
   - explicit ban on copying the reference's texts, brand, characters or artwork — own copy and config placeholders;
   - **Scenes in order** — each with frame numbers: what's visible, how it appears, timings and easing;
   - **How to build it** — concrete technique (noise threshold for torn edges, rims, particles, post-processing), HEX palette; noise from `stegu/webgl-noise` (MIT), not LYGIA (non-commercial licence);
   - **Phones & accessibility:** fewer particles, half-res shaders, 30 fps cap, `prefers-reduced-motion`, IntersectionObserver, DPR ≤ 2, non-WebGL fallback where sensible;
   - **One config object** with all parameters;
   - **Verification:** screenshots at 1440 and 390 px for every scene, no console errors, stable FPS, phone scrolling.
4. **Save** as `prompts/<Short name>/prompt.md` + `prompts/<Short name>/frames/frame_*.jpg`.

## Notes

- Describe transitions as concretely as possible — that's why people send videos.
- If a link is given (Codrops etc.), read the article in a browser and grab frames from its video via canvas (`drawImage` → `toDataURL('image/jpeg')`); put the link at the top of the prompt.
- Don't invent what isn't visible; if a scene is unclear, say so in the prompt.
- If the video shows a single block's effect rather than a whole site, use one "What the user sees" section instead of scenes.
