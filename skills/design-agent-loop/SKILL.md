---
name: design-agent-loop
description: Use when a designer wants to explore an interaction or concept idea as a few different working prototypes, tune motion by feel against a real product asset in a live playground, or hand off repetitive design production (populating cards, portraits, logos, or attributes across many instances). Triggers on - "explore this idea", "make a few versions", "prototype how this should feel", "build a playground to tune the animation", "fill in the rest of these cards", "populate this component", design agents, experiments, motion playground, repetitive Figma production.
---

# Design Agent Loop

A workflow for designing with AI agents: turn an idea into something real early, react to it, and change it until it feels right. The goal is a tighter loop between making and judging. The designer keeps the judgment between versions; the agent does the making.

Pick the mode that matches the request. A single idea can move through more than one mode.

| Mode | Use when | Output |
|---|---|---|
| 1. Explore | The idea is not yet defined and the designer wants to see directions | Several working prototypes of different directions, at whatever fidelity is needed to judge them |
| 2. Motion playground | The designer wants to tune how something moves by feel, using a real product asset | A localhost playground built on the real asset, with controls plus a replay |
| 3. Repetitive production | One template exists and many instances need to be filled in | All instances populated from the template, with exact values from the source file |

## Inputs

- The idea or behavior, in the designer's own words.
- The real assets: product files, animation spec files, characters, Figma frames or components, lists of content.
- Any locked design rules for the project (a `DESIGN.md`, a Figma plan, style rules).
- For repeats: the one finished template or component the designer built.

## Outputs

- Working prototypes or a playground the designer can try, not static mockups.
- A short video or recording of each prototype or motion sequence, so the designer can review it away from the desk or on a phone.
- A short note per version: what direction it is and what was learned from it.

## Mode 1. Explore: make it tangible before judging it

1. Restate the idea in one sentence: what it is and what behavior the designer wants to see.
2. Do not screen the idea for feasibility, sensibility, or roadmap fit before building. The point is to make it real enough to judge.
3. Choose several directions (default 3). Each direction should be a different interaction model or behavior, not a recolor of the same one. Name each direction by what it does.
4. Build each direction as a working prototype the designer can try. Fidelity can vary between directions; use what is needed to judge the behavior.
5. Split the work if other agents or tools are better at a part: character movement and transitions to a motion-focused agent, platform or implementation questions to an engineering-focused agent. Bring the parts back together into one prototype per direction.
6. Record a short video of each prototype.
7. Hand back all directions side by side with one line each on what it shows. Let the designer decide. Expect that none may ship exactly as explored; each one still teaches something.

Example from the source article: exploring "ambient" ways to reach an agent produced three prototypes: the agent living in the Mac notch and expanding into a small workspace, the agent peeking in from a desktop corner on hover, and the agent following the cursor as a companion.

## Mode 2. Motion playground: work with the real thing

1. Get the real production asset (the animation spec file, component, or character that already lives in the product). Do not recreate it from a screenshot or generate an approximation.
2. Build a playground on localhost around that asset that plays the whole sequence on a loop.
3. Add deterministic controls for the parameters that shape the feel: timing, springs, distance, scale, easing. The designer can drag these while it runs.
4. Accept short, comparative feedback in plain language, such as "hold the look down-left longer" or "bounce is too exaggerated". Make the change and replay the whole sequence right away.
5. Treat both paths as equal: tuning the controls directly, or directing the agent in the language the designer would use with a human collaborator.
6. When a version feels right, report the final values from the controls so they can go back into the product spec.

Tip: designers often cannot say "280 ms or 340 ms" up front, but they can describe the feel and recognize when it is right. Make each round fast to watch.

## Mode 3. Repetitive production: handle the repetition precisely

1. Start from the one template, component, or page layout the designer built. That existing frame or component is the source of truth.
2. Collect the content to fill in (descriptions, names, attributes) and the list of assets needed (portraits, logos, icons).
3. Find the correct assets from the approved sources. Check variants: the right logo variant, current component version, portraits from the right source.
4. Populate every instance through the design tool's API or MCP (for example the Figma MCP), reading exact x and y positions, width, height, spacing, typography, fills, strokes, and component structure from the source. Do not eyeball.
5. If an order is specified (such as by usage likelihood), apply it consistently.
6. Check the last instance against the first for drift in spacing, type, and assets before handing back.

## Tools and connectors

- A code environment with a local server, to build prototypes and the motion playground.
- Screen recording or video export, to show each version.
- The design tool's MCP (such as Figma) for inspecting files and placing exact values.
- Other agents, if available, for motion or engineering questions. One agent can also do all modes itself.

## Pitfalls

- Judging an idea before making it real, and skipping explorations that might teach something.
- Producing one version only, or several versions that are the same idea with small styling changes.
- Recreating or approximating a production asset instead of using the real file.
- Handing back still images when the designer needs to feel motion or interaction.
- Eyeballing placement in production work, which lets small inconsistencies multiply (wrong logo variant, outdated component, uneven spacing).
- Treating the agent's output as final. The designer decides between versions.

## Source

Adapted from John Bai, "Designing Grok Bot with Grok Bot": https://x.com/johnbai/article/2092019324797989023
