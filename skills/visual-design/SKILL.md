---
name: visual-design
description: Use when the artifact is something the user looks at — UI, page, chart, render, video, demo, or diagram — before it ships. Sets the taste bar, the design plan, the default tells to avoid, and the visual critic checklist.
---

# Visual design

## The bar

- **The bar is the best in the category.** Name the reference outside the repo the user can point at — a film, a product, the category leader — open it at full size, and say in one line what makes it good. Iterate while the critic says the artifact does not compete. "Childish" means the bar was missed.
- **Taste is a requirement, not a polish pass.** Every visible choice — type, colour, spacing, motion, imagery — is deliberate and you can say why it is there.
- **Photorealism when the genre demands it, style when it does not, and always the best of that kind.**
- **Ambition matches the surface.** Things that persuade or immerse (landing, marketing, showcase, gallery) get a committed point of view; things that operate or are read (app, dashboard, docs, article) win by precision and restraint, and the patterns the reader already knows earn their place.
- **The brief wins.** A pinned era, material, typeface, palette or look is followed exactly, even when it lands on one of the tells below.

## Plan before you build (interfaces)

- **Ground it in the subject.** What it is, who uses it, what it must do. Colour, type, imagery and copy come from that subject's world and vocabulary, not from a template for similar pages.
- Write a short plan: colour (4–6 named hex), type (families and roles), layout (one sentence, alignment, ASCII wireframe), principles (what makes this one specific).
- Read the plan back against the brief. Any part that is the default you would reach for on any similar page gets revised, and you say what changed.

## Default tells to avoid

- Palettes: warm cream + high-contrast serif + terracotta; near-black + one acid accent; broadsheet hairlines and dense columns; gradient washes.
- The SaaS-card kit: identical rounded cards, one corner radius at every level, the same soft grey shadow.
- Chrome that appears regardless of subject: a tracked all-caps eyebrow over every heading, meta strings joined by middle dots, "WORD — fragment" labels, tinted near-black instead of black, monospace for small data labels, a "→" on links.
- Type tells: one word in a headline coloured or italicised, all-caps labels, labels that say nothing.
- Structure that is decoration: numbered 01 / 02 markers when the content is not a sequence; dividers, borders and badges that carry no information.
- Motion on everything: fade-and-slide-up on every section, hover on every card. One orchestrated entrance, or motion that answers a person's action.

## Lint the tells

- When a tell shows up twice — from any agent, any model — move it down the trust pyramid: add a lint, not another reminder. A custom stylelint or eslint rule, a grep check that runs in ci, or a restriction to design tokens that rejects a hard-coded colour, radius, shadow or font.
- Borrow a detector before writing one: Impeccable ships a deterministic slop detector for the tells above. A clean scan is evidence, not proof — still look at the result at real sizes.
- Each rule names the pattern it rejects and the replacement to use instead (the token or component), and its failure message prints the file and line.

## Restraint and the quality floor

- Spend boldness in one place: one memorable element, everything around it quiet. Cut any decoration that does not serve the brief, and take one accessory off before shipping.
- The floor, held without announcing it: responsive to the target device, visible keyboard focus, reduced motion respected, accessible contrast, a harmonious palette, and copy in plain active words — a button names what happens, an error says what went wrong and how to fix it, an empty screen invites the next action.

## Look at it

- At full resolution, at the size the user will see it: a full-res still, a contact sheet of every scene and state, a screenshot at the delivery size. Judge the frame, never the code or a thumbnail. A screenshot is the cheapest evidence you have.
- Show the user what you saw — a full-res still, a contact sheet, or the running preview.

## Visual critic checklist (a late pass)

- Taste is the user's call: when two looks both work, show the options and let them pick. A critic reports defects, not preference.
- Does it compete with the reference — what would the category leader do that this does not?
- Which of the default tells above can you find?
- Elements clipped, cramped, or off-screen at the delivery size; nothing important below the fold on the target device.
- Labels or badges that carry no meaning; decoration that competes with content.
- Mismatched boundary layers: hard edges, seams, harsh transitions between composed parts.
- Type too small to read; motion that hides content or fights it.

## Loop

Make the cheapest thing that shows the defect in full resolution first — one frame, one still — look at it, change what you saw, then look again. A change nobody looked at is not done.
