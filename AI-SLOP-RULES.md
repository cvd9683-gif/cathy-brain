# Universal anti-slop rules (for Cathy's AI tools)

Sources: reel #01 @aj.on.ai "30 reasons your site looks vibecoded" (transcript + on-screen list), reel #23 @charles.unemployed "How to unslop your designs" (transcript + caption), Kia's avoid-ai-writing skill (resources/kia-skills/conorbronsdon_avoid-ai-writing), heydamir/unslop signs.md (resources/from-videos/heydamir_unslop), and the Ohneis Side A guide (ohneis/SideA-3D-Website-Guide.pdf).

Creator lists are opinions, not laws. Treat each as: do not use by default; use only on purpose, when Cathy chooses it.

## How to read this list

- One of these patterns can be fine. A pile of them is what reads as AI-made.
- A project's own design system wins over this list. Use its overlapping motifs sparingly, and do not invent extras.
- Before designing, ask for or look at a real reference. Before finishing, check the work against this list.
- Also watch for: italic accent words in headlines, tight negative kerning on headings, long or repetitive copy, and many tints of one color.

## A. Visual / UI rules

1. No harsh or purple-to-blue / violet-to-pink gradients; no gradient text; no gradient backgrounds.
2. No purple-and-black default palette, no rainbow coloring, no neon colors, no generic pastel sets.
3. No radial orbs, glowing blobs, filler dot grids, dithering or ASCII art as decoration.
4. No drop shadow on everything, no colored glows, no liquid-glass cards.
5. Fonts: do not default to Inter, Geist, Space Grotesk or Instrument Serif. Cathy chooses fonts and colors herself.
6. No excessive italics, negative kerning on small text, all-caps subtitles, "eyebrow" labels above headings, or section numbering for decoration.
7. No tags or pills everywhere, no squircles or soft radius on everything. Radius by size; nested radius equals outer radius minus padding.
8. No overusing dividers or bordered containers; no colored left stripe on cards.
9. No 3-feature-cards-in-a-row, bento grids, terminal-window mockups, 3 pricing tiers, or checkmark bullet lists by default.
10. No Lucide-icon-for-everything, no sparkle icons for "AI", no emoji as icons, no animated arrows.
11. No hover animation on everything. Animate only with a purpose (Emil Kowalski frequency, purpose and speed gate).
12. No over-detailed UI or diagrams; no excessive monospace; no code breadcrumbs as decoration.
13. No fake testimonials or fake "trusted by 10,000+". Show real product demos instead.
14. Real-product hygiene: skeleton loaders, Terms of Service and Privacy Policy pages exist.
15. Copy: no periods on titles, labels or buttons; no hype words (supercharge, seamless, unlock, magic); no "Welcome back!" headlines with emoji.

## B. Writing rules

1. No em dashes (already Cathy's rule).
2. No "it's not X, it's Y" contrast constructions.
3. No chatbot artifacts ("Great question!", "I hope this helps!"), no cutoff disclaimers.
4. No AI vocabulary: delve, leverage, harness, robust, tapestry, utilize, "in order to".
5. No formulaic openers ("In the rapidly evolving world of..."), no "Let's" transition openers, no hedge stacks ("could potentially").
6. No vague attributions ("experts believe"), no significance inflation, no bold overuse.
7. Plain, specific sentences. Say what the thing does for whom.

## C. Process rules (from reel #23, Kia, and the Ohneis Side A guide)

1. Start every design from real references. Pick at least three sites or screens Cathy loves. For each one, write one line of what you take and what you leave out, before any build. Ask the AI to match or combine those choices, not its defaults.
2. Cathy picks fonts and colors. The AI may generate variants to mix and match. Lock the chosen typography, hex colors, weights and spacing into a Figma plan or DESIGN.md before any code. Without a plan, Claude copies its defaults.
3. Kia: "10% first prompt, 90% adjusting details." Tell the AI what you like and do not like. Generate several prototypes and choose.
4. Do not ask one prompt to build the whole site. Build named parts, then interactions, then covers. When something looks off, do not rewrite everything: name the part that causes it, fix only that part, and show the change.
5. For 3D or any object that has to move: never accept a single fused mesh or a generated "image to 3D" lump. Every object is built as separate, named parts (a lid that opens, a disc that spins, a cable that plugs in).
6. Before shipping UI, run an unslop pass (heydamir/unslop or erkamyaman/unslop-anything) and a writing pass (avoid-ai-writing).
