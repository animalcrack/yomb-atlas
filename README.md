# YOMB Atlas

Search and customize **230 prompts** for Roblox Studio, from lighting a forest canopy to timing a camera move. The standalone app works offline without an API key.

[Open Atlas online](https://yomb-atlas.dualsnow64.chatgpt.site) · [Browse prompts](#catalog) · [Explore the forest example](Forest%20breakdown.md) · [Contribute](CONTRIBUTING.md)

## Run locally

Open **index.html** in a current browser. It includes the interface, artwork, matching logic and every prompt. The standalone file works by itself without installing anything.

## Catalog

- [Animation](Atlas-01.md) · 10
- [Animation & camera](Atlas-02.md) · 8
- [Audio](Atlas-03.md) · 10
- [Detail](Atlas-04.md) · 10
- [Engineering](Atlas-05.md) · 15
- [Gameplay](Atlas-06.md) · 10
- [Interface design](Atlas-07.md) · 14
- [Materials](Atlas-08.md) · 10
- [Model creation](Atlas-09.md) · 16
- [Particles & dust](Atlas-10.md) · 14
- [Sound & blast waves](Atlas-11.md) · 10
- [Textures & PBR](Atlas-12.md) · 18
- [UI](Atlas-13.md) · 10
- [VFX](Atlas-14.md) · 15
- [Vehicles](Atlas-15.md) · 10
- [Volumetric lighting](Atlas-16.md) · 16
- [Water & oceans](Atlas-17.md) · 14
- [Wind physics](Atlas-18.md) · 10
- [World](Atlas-19.md) · 10

[Download individual Markdown files](YOMB-Atlas.zip) or [browse the JSON catalog](library.json).

## Start with one technique

1. Open **Forest breakdown** for 16 techniques from the jungle reference or **Pirate cove** for 15 from the harbor reference. The collections link to individual prompts. Shared techniques appear in both.
2. Pick a prompt. **Copy prompt** copies that one brief. The download icon exports it as Markdown. The corners icon opens a wider reader on desktop.
3. To apply it to a particular subject, choose **Customize**. The technique stays selected. Enter your idea, explain what already works and describe any reference files or limits. Choose a target and press **Generate prompt**.
4. Paste the result into Claude, Codex or your preferred assistant. Attach your reference images, clips or project files in that assistant. Atlas only receives text you enter.
5. For the next change, choose another technique. Keep the approved result as context and specify what must stay untouched.

The top-level **Generator** can match your subject by local keywords. For example, “I want a Koenigsegg Jesko” selects Precision vehicle build. If the match misses your intent, select a technique from the dropdown. The generator is local and rule-based. It does not send requests to an AI, create meshes, upload anything to Roblox or turn a typed filename into an attachment. A faithful real-world reconstruction requires evidence and a working art pipeline.

Use **/** to search and the arrow keys to move through the list. On small screens, the menu beside Prompt library opens the categories. The bookmark saves the base technique in the current browser when storage is available. Use Markdown export to keep customized text. A different browser, file location or privacy setting can change the availability of bookmarks. The pause button stops decorative motion.

## What is in the pack

- **120 new prompts** across nine categories. Each has an individual direction, build method, initial experiment, three tuning controls and acceptance shot. Related techniques share production, testing and handoff guidance so a single copied prompt stands on its own.
- **110 Classic Atlas prompts** preserved from the original pack in ten categories.
- **prompts/** inside the ZIP contains one Markdown file for each prompt. **library.json** contains all records, with title, category, keywords, prompt text and indexing fields. **Forest breakdown.md** and **Pirate cove.md** are linked indexes.
- The illustrations are category artwork. The prompts adapt techniques from the references, and their test values are starting points for experimentation. They are not measurements taken from those clips. The results still require implementation and validation in Roblox Studio.

## Example sessions

### Jungle stream

Use **Displacement mapping** on the rock silhouette first. Give the next assistant a screenshot of that result and use **Texture splatting** for the moss boundary. Test **Flow map distortion** just around one rock, then use **Volumetric god rays** to direct attention toward the crossing. Each step uses one prompt.

### Moving blast

Start with **Blast wave propagation** so the front has a measured arrival time. Save the event origin and timestamps. Then use **Impact dust curtains** and **Distant impact delay** separately, supplying the same event information to each. Use **Unique particle shapes** to check the visible silhouettes at peak overlap.

### Visual fidelity

Keep heavy source detail in Blender where appropriate. Use the matching Studio workflow described in each brief. A baked normal changes shading. Real relief at a silhouette needs geometry. A visual approximation has a limited range of angles or lighting conditions. Ship an effect only after checking the intended camera, performance and actual target devices.

## Roblox Creator Hub references

The app runs offline. The following optional links need internet access.

- [PBR textures and SurfaceAppearance](https://create.roblox.com/docs/art/modeling/surface-appearance)
- [Atmospheric effects](https://create.roblox.com/docs/environment/atmosphere)
- [Beams](https://create.roblox.com/docs/effects/beams)
- [Particle emitters](https://create.roblox.com/docs/effects/particle-emitters)
- [Terrain and water properties](https://create.roblox.com/docs/reference/engine/classes/Terrain)
- [Workspace and GlobalWind](https://create.roblox.com/docs/reference/engine/classes/Workspace)
- [VectorForce](https://create.roblox.com/docs/physics/constraints/vector-force)
