# Ohneis Side A guide

Source: Ohneis (Andries), "Side A 3D Website Guide" (14-page PDF). A public copy is at https://drive.google.com/file/d/1vLN-NM7K7XikORCcvEmPM_Hzk-JWitw4/view. Saved into this brain on Dec 1, 2026.

Andries's note: if you only read one page, read page 2. Start with Step 1 (three sites you love).

## The one rule (page 2)

Generated 3D models sit still. Built objects move.
An image-to-3D model is one fused shape with the light baked in. A site needs separate parts: a lid that opens, a disc that spins, a cable that plugs in.

Prompt:

```
Build a [object] in Blender as separate, named parts, not one mesh. List the parts first, then build them one by one.
```

## Five-step workflow (no 3D skills required)

Tools: Claude, Blender plus the free Blender MCP, Figma, Three.js, and an image model for covers.

Opening prompt:

```
Before we build anything, write me a five step plan for a 3D website about [your idea]: references, design plan, objects, interactions, covers. Ask me three questions first.
```

### Step 1. References

Pick a few sites you love. Say what each one gives you: animation from one, layout from another, type from a third. Side A started from a disc carousel where you click a disc and it flies into a player.

Follow-up:

```
Before you build, tell me in one line what you take from each site and what you leave out.
```

### Step 2. Figma

Plan the look before any code. Side A's own plan used a dot grid, dot matrix display type, mono labels, a palette for every device, and "OHNEIS652" hidden in the micro print. That is Side A's look, not a default for Cathy. The point is: Claude copies a plan. Without one, it copies its defaults.

Prompt:

```
Here are my Figma boards. Pull out every colour as hex, every font with size and weight, and the spacing. Use only these in the code.
```

### Step 3. Claude + Blender MCP

Blender MCP lets Claude drive Blender. Describe the object; Claude writes the Blender code, looks at it from different angles, and fixes what looks off. Side A had six objects, all in parts: CD player (SA-1), tape deck (TR-652), headphones, turntable (PS-652), cassette.

First test:

```
Connect to Blender and build a test cube with a brushed metal material. Render it from three angles so I can check the connection works.
```

Object prompt (the sentence that matters is "separate, named parts"):

```
Build a portable CD player in Blender as separate, named parts: body, lid, glass, disc, spindle, display, keys and volume wheel. Real size, simple shapes, slightly rounded edges. Brushed aluminium body, smoked see-through glass lid, a small black display, one red badge. Keep the front clean, the details small. Before you finish, look at it from the front, the side and from above and fix anything that looks off. Then export it as GLB and OBJ.
```

Follow-up:

```
Now open the lid 90 degrees and spin the disc, so I can check every part moves on its own.
```

The prompts for all six objects are only in the paid course (not obtained).

### Step 4. Three.js

Claude codes the interactions. Each part stays its own object, so the disc spins, the reels turn, and the cable plugs in. Four moves on one page: scroll the shelf, click a disc into the player, plug in the cable, scroll closer for close-ups.

Prompt:

```
Load my GLB files and keep every named part separate. On the shelf, scroll moves the row. Click the centre item and it flies into its player.
```

Shot list prompt:

```
For the CD player, make a list of six close ups: a camera position and a look at point for each. Scroll down goes to the next shot, scroll up goes back.
```

Example CD player shots: Overview, The disc spinning, Display, Micro print, Keys, Volume.

### Step 5. Covers

Generate real covers, not placeholders. Keep one art direction across all of them.

Image-model prompt:

```
Square album cover for a fictional record called [title]. [One sentence about the image]. Same art direction as the other covers: soft film grain, faded colours, one subject, no text.
```

### Export

Export every object as GLB (materials inside, ready for the web and Three.js) and OBJ (universal). Keep part names.

Prompt:

```
Export every object as GLB and OBJ into a folder called 3d, one file per object, with the part names kept.
```

## When it breaks (three failure modes)

1. One prompt for the whole site.
2. Objects built as one merged mesh.
3. No plan, so Claude falls back to its defaults.

Fix prompt:

```
Something looks off. Don't rewrite everything: tell me which part causes it, fix only that part and show me the change.
```

Detailed fixes are only in the paid course (not obtained).

## Free repos named in the guide

- https://github.com/ahujasid/blender-mcp (official repo is now https://github.com/ahujasid/mcp-for-blender). Install: `curl -LsSf https://www.mcp-for-blender.com/install.sh | sh`. Needs Blender 3.0+ and Claude Desktop or another MCP client.
- https://github.com/microsoft/TRELLIS.2 : one image to a detailed 3D model with real materials. Needs Linux and an NVIDIA GPU with 24 GB, or the free online demo. This is image-to-3D, so it conflicts with the "one rule" if you use the output as a movable site object; use it for still assets, not for parts that have to open or spin.
- https://github.com/nerfstudio-project/nerfstudio : turns photos or a video into a full 3D scene. Needs an NVIDIA GPU and COLMAP for your own photos.

Desk-scene test for Blender MCP:

```
Build a small desk scene in Blender: a desk, a lamp and my CD player on top. Soft daylight from the left. Render it from the front.
```

## Paywalled / not obtained

skool.com/ohneis652 and skool.com/ohneis652/about : Andries's course. The PDF says the course has the prompts for all six objects, step-by-step Blender MCP setup, the full site prompt (shelf, player, shots, scroll), materials (glass, metal, plastic), the cable and the sound, and fixes for when things break. That course was not opened or downloaded. Do not guess that content.
