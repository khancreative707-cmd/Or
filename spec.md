# MURMURATION

An interactive 3D starling murmuration at dusk, built as a single HTML file.
Thousands of birds flock as one living shape over a still lake while the sky slowly changes. The visitor can disturb the flock with a predator, and the flock reacts convincingly.

This brief is identical for every agent. Build exactly what is described here, in your own worktree, and touch nothing outside the deliverable.

## Deliverable

- One file: `index.html` in the repo root. HTML, CSS and JS all inline in that file.
- Three.js loaded from a CDN, pinned to one specific version, through an import map. No build step, no npm, no bundler, no other files.
- Must run by double-clicking the file or from any static server, in current Chrome and Safari, on desktop and phone.

## The experience

### Flock
- At least 6,000 birds on desktop and 2,500 on mobile, chosen automatically from device capability.
- Boids behavior (separation, alignment, cohesion) plus a roaming attractor path, so the flock stretches, twists, splits and re-merges the way real murmurations do. It must never collapse into a ball or scatter into noise.
- Simulation must be efficient: spatial hashing or a GPU approach. A naive O(n^2) loop is not acceptable at this count.
- Birds are rendered as instanced geometry with a simple wing-flap, not as dots. Each bird has slight individual variation in size and flap phase.
- Birds face their direction of travel and bank into turns.

### Predator
- Pointer or touch position casts a ray into the scene. Holding the pointer down spawns a hawk that chases the flock from that point.
- The flock flees, forming a visible dark shockwave ripple of density that travels through the flock, then regroups after the hawk leaves.
- The hawk is a distinct, larger shape with its own flight animation.

### Environment
- A dusk sky gradient that slowly drifts from amber to violet to deep blue over about 90 seconds, then loops smoothly.
- A calm lake with reflection of the sky and a soft reflection of the flock (a cheap mirrored pass or a fake is fine, but it must read as a reflection).
- Distant reed silhouettes or a treeline at the horizon for scale.
- Gentle fog and a low sun glow. Flock silhouettes should read dark against the bright sky.
- Camera drifts slowly on its own, and the visitor can orbit by dragging (when not holding to summon the hawk, use two-finger drag or right-drag for orbit). Camera must never clip into the water or lose the flock.

### Interface
- Minimal. A tiny title in the corner, and a collapsible panel with: bird count, flock tightness, flock speed, time of day (auto or manual slider), and a reset button.
- A one-line hint on first load that fades out: how to summon the hawk.
- No placeholder text, no lorem ipsum, no emoji used as interface decoration.

### Audio (optional, off by default)
- A sound toggle that plays a soft synthesized ambience with Web Audio (wind and water). No external audio files. Skip entirely if it risks the core experience.

## Quality bar

- Holds 60 fps on a mid-range laptop at default settings, and at least 30 fps on a mid-range phone.
- Handles window resize and device pixel ratio correctly, caps pixel ratio at 2.
- Pauses simulation when the tab is hidden.
- No console errors or warnings on load.
- Code is readable: sections clearly separated (config, simulation, rendering, environment, input, UI), named constants instead of magic numbers, short comments explaining the non-obvious parts.
- Looks designed: restrained palette, deliberate typography, no default-looking UI controls.

## Rules for the agent

- Do only what this spec asks. If you notice something outside the spec, mention it in one line at the end of your report and leave it alone.
- Make no changes outside `index.html`. Do not rename files, add files, restructure the repo, or install packages.
- No placeholder content.
- Check your own work before reporting: load the page, confirm it renders, check the console, check the layout at a phone-sized viewport, and test the hawk interaction.

## Final report format

When finished, reply with:
1. Files changed and what changed in each.
2. Technique used for the flock simulation and the reflection, in two sentences each.
3. Measured or estimated frame rate and bird count at default settings.
4. Anything the reviewer should check by hand.

## How the results will be judged

Each branch is scored 1 to 5 on:
- Flock realism (does it move like a murmuration)
- Visual beauty (sky, lake, silhouettes, atmosphere)
- Predator interaction (does the flock react convincingly)
- Performance and smoothness
- Code quality and readability
- Polish of the interface
