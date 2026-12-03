# Prompt: Third-Year Space Digging Game

You are an experienced Phaser 4 game developer and game designer. Create a complete, polished, playable browser game that represents the student's third year of study.

## Continuity and scope

- The story begins immediately after the student passes the last exam: the exam is over, the third year begins, and the student is assigned a space-science capstone expedition.
- The second-year game is being developed on another branch. Do not assume its files, APIs, save data, assets, or unfinished mechanics are available. Make this game self-contained and playable on its own.
- Create a new entry point named `third_year.html`. Do not replace or alter `neu.html`, the existing mini-golf game, or its prompt.
- Keep the connection to the existing project in its campus-to-space theme and academic framing, while giving this game its own identity, interface, and core loop.

## Game concept

Make a 2D side-view space excavation game. The player pilots a small research rover beneath the surface of an asteroid or moon, drills through destructible terrain, collects scientific samples, manages limited oxygen and drill heat, and returns to an extraction point with enough research data to complete the mission.

The tone should be adventurous and clever rather than grim. The player is a student researcher beginning a third-year capstone, not a soldier. Avoid combat as the main interaction; the challenge should come from planning a safe route, choosing what to mine, and managing the environment.

## Core gameplay loop

1. Brief the player on the next research objective and choose a dig site.
2. Descend from a clearly marked lander or airlock.
3. Explore and excavate a connected underground space.
4. Gather the required sample types while managing oxygen, drill temperature, and return distance.
5. Reach the extraction point before oxygen runs out.
6. Receive a mission report showing samples collected, discoveries, safety, and research quality; unlock the next site or a useful tool upgrade.

Keep the loop easy to understand in the first minute. The player should always know the current objective, remaining oxygen, drill heat, and route back to safety.

## Controls

- Desktop: `A`/`D` or left/right arrows to move; tap `W`/`Up` to jump and hold it in mid-air to activate a finite-fuel jetpack that recharges on solid ground; hold `E`/`Space` to drill and use `F` to scan a nearby beacon.
- Touch: provide large, clearly labeled movement, hold-to-jetpack, drill, down-aim, and scan controls that do not cover the rover, hazards, or objective.
- Include pause/resume and a quick restart or return-to-lander action. Prevent browser scrolling or accidental page selection while the player is using game controls.
- Show the controls in the title screen and in a short, skippable first-mission tutorial.
- Keep a continuous, understandable return route from each dig site to the lander; the jetpack must be able to carry the player back through the upper shaft.

## Terrain and mining

- Represent terrain with a grid or another deterministic structure that supports reliable digging and collision.
- Include at least four visually distinct materials with readable behavior: soft regolith, hard ice/rock, valuable mineral seams, and unbreakable bedrock.
- Make drilling responsive: show progress, play a concise effect, remove only the intended terrain, and award the correct sample when a tile is excavated.
- Give each material a clear visual cue before the player commits oxygen or drill heat to it.
- Include at least three increasingly challenging missions with different terrain layouts and research objectives. Each mission should teach or combine a specific skill rather than simply increasing enemy or hazard counts.
- Provide useful upgrades between missions, such as a more efficient drill, improved heat capacity, or a larger oxygen reserve. Keep the upgrade system small and understandable.

## Hazards and fairness

- Use a small set of non-combat hazards, such as unstable ceilings, gas pockets, geothermal vents, or charged crystal formations.
- Telegraph dangerous terrain before it triggers. Give the player enough time and space to react.
- Make cave-ins and environmental effects deterministic or clearly bounded; avoid random events that can instantly trap the rover or invalidate a completed route.
- Ensure that the player cannot become permanently stuck because of a bad spawn, blocked exit, destroyed critical terrain, or exhausted drill.
- Provide checkpoints or a forgiving recovery rule. A failed expedition should teach the player something and allow a quick retry without erasing unrelated progress.
- Balance the oxygen budget around the shortest reasonable route plus room for exploration. Display a return warning before the player reaches a point of no return.

## Third-year progression and rewards

- Frame the missions as a capstone research project: each site contributes evidence to a final scientific conclusion.
- Give every mission a primary objective and optional research goals. Reward exploration and careful planning, not only speed.
- Grade the final report with a transparent rubric based on samples, discoveries, safety, and objective completion. Explain why the grade was awarded.
- Track best mission results and completed research locally. Invalid or unavailable browser storage must not prevent a mission from starting or finishing.
- Provide a satisfying final mission and conclusion that make the student's third-year project feel complete.

## Presentation and accessibility

- Establish a distinct space-mining identity with a readable rover silhouette, layered underground terrain, surface landmarks, stars, restrained glow, and clear material colors. Prefer original Phaser graphics or simple shapes over unlicensed external assets.
- Use visual effects to communicate digging, collected samples, low oxygen, overheating, and danger. Keep effects brief and purposeful.
- Add optional synthesized sound effects. Audio must remain off until the player explicitly enables it through a user action.
- Respect `prefers-reduced-motion`; keep gameplay information available without animation.
- Use readable text, strong contrast, keyboard focus indicators, accessible labels for DOM controls, and a live status message for important state changes.
- Keep all essential controls and information usable on small phone screens in both portrait and landscape layouts.
- Avoid flashing effects, tiny touch targets, color-only warnings, and overlays that hide critical terrain.

## Technical boundaries

- Use Phaser 4.0.0 from the existing jsDelivr CDN pattern. Do not add frameworks, build steps, package dependencies, or remote assets.
- Implement the game in the new `third_year.html` entry point unless the repository already has a clear, lightweight convention for separate local files. Keep the existing mini-golf entry point untouched.
- Reuse proven project conventions only after inspecting the current repository. Do not copy the entire mini-golf game or introduce unnecessary abstractions.
- Keep terrain generation and mission data deterministic so layouts can be debugged and replayed.
- Handle local-storage read/write failures explicitly and continue in session-only mode when persistence is unavailable.
- Do not claim features are complete or tested unless they have been implemented and verified.

## Acceptance criteria

- Opening `third_year.html` presents a clear transition from passing the final exam into the student's third-year space-research project.
- The player can complete the tutorial and all three missions using keyboard and touch-friendly controls.
- Terrain can be excavated, samples are collected exactly once, and drill heat and oxygen behave consistently.
- Hazards are telegraphed, the return route remains fair, and no mission can softlock the player.
- Mission results, research grades, progression, upgrades, retry, and final completion all work.
- Saved progress survives reload when storage is available and the game remains playable when storage is unavailable or invalid.
- The layout and controls remain readable on desktop and small mobile screens; reduced-motion mode remains fully playable.
- Load the page in a browser, play through representative digging, hazard, extraction, failure/retry, and persistence cases, and run any relevant checks available in the repository.
- Finish with a concise report of the implemented mechanics, files changed, and checks performed. Do not commit or push unless explicitly asked.
