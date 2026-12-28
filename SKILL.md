---
name: "Procedural WebGPU Faces"
description: "Build or adapt interactive, asset-free WebGPU + Web Audio procedural 3D character faces in a single HTML file with live soft-tissue, fluid, age, and costume simulation."
---
# Procedural WebGPU Faces

Build or adapt interactive, asset-free 3D character faces that run live in the browser using TypeScript, WebGPU, and Web Audio, compiled into a single self-contained HTML file with zero external 3D models, image files, audio files, or runtime libraries.

## When to use
- Creating an interactive 3D character showcase, portrait tech demo, or game landing-page centerpiece in the browser.
- Adapting an existing MIT-licensed procedural WebGPU head (such as Ediz Ege Mercan's [Nobody](https://github.com/EddizEge/nobody)) to a custom game character, setting, costume, and lighting mood.
- Shipping a zero-asset, single-file WebGPU + Web Audio experience with desktop and mobile touch interaction.

## Workflow

### 1. Start from a fixed-topology subdivided head
- Either fork/adapt an MIT-licensed procedural WebGPU head base (for example, `EddizEge/nobody`, ~17k LOC TypeScript + WGSL, zero runtime dependencies) or build a single control cage subdivided cleanly (e.g., 3 levels to ~165,000 vertices).
- Keep vertex order strictly invariant across ages and expressions so skin shading, pores, hair roots, cloth attachments, water films, and surface residue stay locked to the face.
- Keep measured parametric tables (crease/spot strokes, low-res color/shine/relief grids, age offsets, expression deltas) cleanly separated from procedural simulation code, and document transparently what was measured vs. purely simulated. When adapting an existing base, leave its measured face tables untouched.

### 2. Solve physics once, blend across ages
- Blend discrete keyframe ages (e.g., 8, 24, 58, 90) smoothly along one age slider.
- Solve soft-tissue deformation, cheek pulling, muscle/jaw contact, blinking, and splash flinch on one canonical reference age and transfer displacements to the active blended age so physics never explodes at extreme ages.
- Model eyes as a sphere plus refractive cornea (bending view rays before hitting iris relief, with caustic lookup, cursor gaze tracking, and natural blinks).

### 3. Isolate character, world, and tool adaptations in a theme module
Keep core head/physics files minimal and put character-specific layers in a dedicated folder (e.g., `src/<theme>/`):
- **Environment panorama:** Ray-march an SDF background scene once during startup into a panorama sampled through a slightly slower portrait lens every frame, paired with live animated light shafts, candles/lights, or drifting atmospheric motes.
- **Dynamic skin layers (ash, soot, mud, frost, sweat):** Store compact per-point surface channels coupled to the fluid/water-film shader and touch rubbing so water lifts residue into streaks/runs and residue gradually re-settles.
- **Age-responsive costume and cloth:** Trace armor, collars, or garments around the head's own neck and shoulder geometry, and simulate cloaks/mantles with position-based cloth in parallel web workers. Vary wear, material, and accessories across ages.
- **Unified air/fluid fields and themed tools:** Have hair, cloth, breath, particles, and water droplets read a shared air/wind field. Theme interactive tools (e.g., bellows, lantern, water vessel) and tune touch ergonomics (wait at screen edge on finger-up, return without spilling, throw only once positioned).
- **Procedural Web Audio:** Synthesize splashes, wind, drips, ambient ticks, and room reverb/echo live in Web Audio. Keep audio off until user interaction and verify offline headroom (no clipping, roughly -31 to -41 dBFS).

### 4. Pack into one HTTPS-ready HTML file with safe startup
- Use Vite plugins to inline WGSL shaders and 2–6 startup web workers into a single `dist/index.html` (~3–4 MB raw, ~2.5 MB gzipped).
- Render a silhouette and progress indicator within ~0.6 s while workers generate geometry, skin, hair, and background, then cache results in browser storage so repeat visits load in a few seconds.
- Detect constrained hardware (low RAM, few threads, integrated GPU, battery, or an interrupted prior load) and throttle startup concurrency automatically.
- Support a lighter mobile tier (`?hafif=1` / auto-detected) with smaller maps while keeping signature interactions (like water splashes) working on phones whenever possible.
- Deploy over HTTPS (browsers restrict WebGPU on plain HTTP outside localhost) and note the browser bar (WebGPU with 9 storage buffers per stage and `Float16Array`, Chrome 135+).

### 5. Run deterministic headless WebGPU QA and an outside-critic polish pass
- Expose a deterministic test-clock query parameter so automated scripts produce repeatable frames for identical inputs.
- Verify `tsc --noEmit` and production build pass with zero errors.
- Drive the built page in headless WebGPU Chrome (`playwright-core`) across:
  - Neutral, multi-age, close-up, cheek pull, water splash flinch, orbit, and all tools at desktop (`1280×800`).
  - Real touch sequences at phone viewport (`390×844`): one-finger pull, tool select, hold/pour, flick, and repeat throws.
  - Back-to-back frame flicker checks, cold vs. warm reload timing, frame time / 60 fps check, and zero uncaught page or console errors.
- Have a fresh, independent critic inspect side-by-side still frames (original base vs. adapted version) to catch lighting glints, blotchy residue, framing, or background flaws, then complete a full second polish pass and document any remaining weaknesses or untested hardware honestly.

### 6. Preserve attribution and licenses
- Retain MIT license headers and third-party notices for published graphics/math building blocks (e.g., LTC polygonal lights, PCG3D/IQ noise, OMLC blood/melanin absorption) and credit the base head author clearly in both the README and in-page credits.
