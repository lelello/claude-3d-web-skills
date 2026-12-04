# Claude 3D Web Skills

Free, open skills that teach Claude (Claude Code, Claude apps, any agent that reads `SKILL.md`) to build **cinematic, Awwwards-style websites with real 3D** — and to do it to a high quality bar instead of shipping cube-and-sphere placeholders.

Made by **quazo** — portfolio: **https://lelello.github.io/quazo/**

| Skill | What it gives your agent |
|---|---|
| [`wow-web-effects`](skills/wow-web-effects/SKILL.md) | The full stack and craft rules for premium sites: three.js + pmndrs/postprocessing, GSAP + ScrollTrigger + SplitText, Lenis, liquid glass, exploded product views, adaptive quality, testing and the pitfalls that silently break GSAP. All libraries with checked licences. |
| [`blender-3d-assets`](skills/blender-3d-assets/SKILL.md) | How to model real-scale assets in Blender (via mcp-for-blender or headless bpy), match a photo or drawing layer by layer, batch-render on a GPU with one script, and export compressed GLB for the web. |
| [`video-to-effect-prompt`](skills/video-to-effect-prompt/SKILL.md) | Turn a screen recording of any site you love into a precise build prompt — scenes, timings, techniques — reusable for any business, without copying anyone's content. |

## The quality bar these skills enforce

- Plan and gather references first; quality over speed.
- Real models at real dimensions — nothing floating, nothing intersecting.
- Every camera position and scroll state screenshotted on desktop **and** phone.
- An honest list of weak spots before anything is called done.

## Install

**Claude Code** — copy the folders into your skills directory:

```bash
git clone https://github.com/lelello/claude-3d-web-skills
cp -r claude-3d-web-skills/skills/* ~/.claude/skills/
```

**Claude apps** — zip a skill folder (with `SKILL.md` at the top level) and upload it as a custom skill in your settings, if your plan allows custom skills.

**Other agents** — each `SKILL.md` is plain Markdown with a short front-matter header; paste it into your agent's instructions.

## Licence

MIT — use it for personal and commercial work. The third-party libraries listed inside the skills keep their own licences (noted next to each one).

If these skills helped you ship something, a ⭐ and a link back are appreciated.
