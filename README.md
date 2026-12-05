# Home Studio — a Korean-language 3D interior studio for families

**Live app:** https://home.sonamooo.com

한국어 한 줄: 가족이 평면도 위에서 마감재·가구·조명을 골라 3D로 미리 보는 한국어 인테리어 스튜디오입니다.

Home Studio is a browser-based 2D/3D interior planner built by a family for planning the interior of their own new apartment. You sketch or import a floor plan, pick real Korean building materials and furniture, light the rooms, and walk through the result in 3D. It is a customized, Korean-localized fork of the MIT-licensed [open3dFloorplan / OpenPlan3D](https://github.com/theLodgeBots/open3dFloorplan) by theLodgeStudio. This repository is a **showcase only** (no source code); the app itself is live at the link above.

| Materials (3D) | Lighting & ceiling |
|---|---|
| ![Materials panel with a flooring SKU applied in 3D](screenshots/materials-3d.png) | ![Per-room lighting and ceiling panel](screenshots/lighting-ceiling.png) |

*Screenshots use the built-in sample room ("작은 작업실"), not a real home.*

## What it does

- **Plan in 2D, preview in 3D** — start from a blank room, a built-in sample, an uploaded floor-plan image (scaled to real size), or an imported project file. Orbit, top-down, and walk-through views.
- **Real Korean finishing materials** — floor (장판/마루), wallpaper, and tile catalogs with official product sizes, product photos, and source links. Flooring SKUs from brands such as LX Z:IN, Hansol Homedeco, Donghwa Natural Flooring, and Kujeong are included; compare and favorite materials per room.
- **Per-room lighting** — ceiling light, recessed downlights, pendant, and indirect cove lighting. Choosing real fixtures sets their size and lumens; the panel shows total lumens and an estimated average floor lux. Chosen fixtures are counted in the plan and in the request list.
- **Ceilings** — ceiling height, paint or wallpaper, recessed-tray (우물천장) ceilings, and molding options per room.
- **Furniture, appliances, and structure** — place and arrange items in the room; construction plan, budget, and material-selection sheet views.
- **Photo-quality mode** — a higher-quality render in which each light fixture is computed as a real light source.
- **Private by design** — projects are saved in the user's own browser (no account); full backup and restore through project files.

## Tech stack

Taken from the app's `package.json` and build setup:

- **App:** Svelte 5 + SvelteKit, TypeScript, Vite, Tailwind CSS 4
- **3D:** Three.js, three-gpu-pathtracer, three-mesh-bvh, oidn-webgpu
- **Quality:** Vitest unit tests, Playwright browser tests, `svelte-check`
- **Hosting:** Cloudflare Workers (auto-deployed with Workers Builds)

## Open-source credit

Home Studio is a customized, Korean-localized fork built on top of the MIT-licensed open-source floor-plan editor [open3dFloorplan / OpenPlan3D](https://github.com/theLodgeBots/open3dFloorplan) by theLodgeStudio. The Korean-market material catalogs, lighting and ceiling planning, and the family-focused workflow are the custom parts.

## Status

Actively developed — most recent work (Nov 2026): per-room lighting and ceilings, lux estimates, and more Korean flooring SKUs.

---
Maintainer: [@ruahpo8ino](https://github.com/ruahpo8ino) · App: https://home.sonamooo.com
