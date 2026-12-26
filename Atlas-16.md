# Volumetric lighting

## Prompt 1

### Volumetric god rays

#### Creative direction

Make sunlight feel thick enough to walk through. Let a single opening in the canopy throw a cold diagonal through darker air, catch two suspended islands of dust, then break against a root or ledge. Keep a narrow strip of untouched shadow between the brightest strands. Lead the eye toward the playable route.

#### Construction

Trace from a real gap along incoming sunlight to the first receiver. Start with one broad penumbra and two thinner broken ribbons, each with a different longitudinal falloff. Paint a grayscale shaft with a missing wedge, feather both sides and soften the terminal 15%. Let drifting leaf shadows erode the edge while the core stays still.

#### First experiment

Start with a 24-stud path. Compare source widths of 0.4, 0.9 and 1.6 studs while leaving the receiving patch unchanged. Put a narrow branch halfway down the middle ray. Show how the partial blockage changes the two side strands independently. If they both disappear, the occlusion model is too coarse.

#### Trace the light volume

In Studio, create a diagnostic rig with a source attachment, a far attachment and a marker at the first solid receiver. Compute the travel direction once in source space and transform it into the world. Exclude the rig from its own queries. With sunlight, distinguish the vector pointing toward the sun from the direction in which light travels. Move the origin slightly out of its mounting surface. Use a bounded range when the path reaches open sky. Draw the centerline and the first hit in a debug view and correct the geometry before adjusting any art.

Start with a feathered Beam between attachments. Map transparency along its length and preserve enough segments to represent the curve. Use a tapered authored mesh or sparse crossed ribbons for oblique visibility when the flat strip gives itself away. Keep the core aligned to the aperture, vary the width of the fringe and compensate where layers intersect. For a widening cone, derive end radius from start radius plus travel distance times the tangent of the half angle. Do a slow orbit while viewing the alpha contribution alone. Reduce the near-camera opacity over a small smooth distance band if the eye can enter a layer.

Treat a shaft as an approximation to participating media. Keep the real light, suspended component and receiver independently switchable. Allow the viewer to see a lit patch even where the air itself is clean. If the source moves, shorten a blocked path immediately and ease only its reopening. Cache stationary casts until the light, blocker or intersection zone changes.

#### Tuning study

Make a reproducible study of a shaft clipped by a moving limb. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are aperture width, core opacity, endpoint fade. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Walk uphill through the column, look along it and close the canopy. If light survives the obstruction, shorten the path before lowering brightness. Preserve one readable diagonal at low quality.

#### Implementation and handoff

Implement the volumetric god rays pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Cathedral window shafts

#### Creative direction

Cast long jewel-colored divisions from a tracery window onto worn steps. A dark lead seam should remain legible close to the opening, then dissolve into one warm patch at floor level.

#### Construction

Group panes into three color families. Project their centroids along a common direction, clip to the sill and floor, and hand-paint a foreshortened receiver insert. Reserve saturated color for the insert. Keep suspended haze almost neutral. Shift endpoints when the opening changes orientation.

#### First experiment

Draft one pointed window with five apertures. Test colored footprints at 1, 3 and 6 window heights. Widen blur with travel and desaturate the long projection. Preserve a single sharp dividing bar nearest the sill. Do a separate check on a stepped receiver where a flat decal would bridge air.

#### Trace the light volume

In Studio, create a diagnostic rig with a source attachment, a far attachment and a marker at the first solid receiver. Compute the travel direction once in source space and transform it into the world. Exclude the rig from its own queries. With sunlight, distinguish the vector pointing toward the sun from the direction in which light travels. Move the origin slightly out of its mounting surface. Use a bounded range when the path reaches open sky. Draw the centerline and the first hit in a debug view and correct the geometry before adjusting any art.

Start with a feathered Beam between attachments. Map transparency along its length and preserve enough segments to represent the curve. Use a tapered authored mesh or sparse crossed ribbons for oblique visibility when the flat strip gives itself away. Keep the core aligned to the aperture, vary the width of the fringe and compensate where layers intersect. For a widening cone, derive end radius from start radius plus travel distance times the tangent of the half angle. Do a slow orbit while viewing the alpha contribution alone. Reduce the near-camera opacity over a small smooth distance band if the eye can enter a layer.

Treat a shaft as an approximation to participating media. Keep the real light, suspended component and receiver independently switchable. Allow the viewer to see a lit patch even where the air itself is clean. If the source moves, shorten a blocked path immediately and ease only its reopening. Cache stationary casts until the light, blocker or intersection zone changes.

#### Tuning study

Make a reproducible study of a mullion crossing a carved stair. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are pane separation, chroma loss, projection length. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Swing the doors, approach the wall from behind and change sun elevation. Remove any hovering floor paint or recognizable repeated window stamp.

#### Implementation and handoff

Implement the cathedral window shafts pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Moving searchlight volume

#### Creative direction

Sweep a machine-driven cone through fog. Build weight into its acceleration, a brief ease at reversal and a fleeting crescent as it brushes a pillar.

#### Construction

Separate housing yaw from lens pitch. Sample the cone center and its rim against world blockers. Divide only at a large depth discontinuity. Place a real SpotLight at the lens and fit the luminous envelope to its opening angle. A stopped motor should leave only the medium moving.

#### First experiment

Prototype a 6-second sweep across 80 degrees. Start with a 9-degree half-angle and five ray tests. Increase to nine near a strong depth break. Measure the time a bright panel remains visible after passing behind cover. If the end feels mechanical in the wrong way, alter the motor ramp before changing the light curve.

#### Trace the light volume

In Studio, create a diagnostic rig with a source attachment, a far attachment and a marker at the first solid receiver. Compute the travel direction once in source space and transform it into the world. Exclude the rig from its own queries. With sunlight, distinguish the vector pointing toward the sun from the direction in which light travels. Move the origin slightly out of its mounting surface. Use a bounded range when the path reaches open sky. Draw the centerline and the first hit in a debug view and correct the geometry before adjusting any art.

Start with a feathered Beam between attachments. Map transparency along its length and preserve enough segments to represent the curve. Use a tapered authored mesh or sparse crossed ribbons for oblique visibility when the flat strip gives itself away. Keep the core aligned to the aperture, vary the width of the fringe and compensate where layers intersect. For a widening cone, derive end radius from start radius plus travel distance times the tangent of the half angle. Do a slow orbit while viewing the alpha contribution alone. Reduce the near-camera opacity over a small smooth distance band if the eye can enter a layer.

Treat a shaft as an approximation to participating media. Keep the real light, suspended component and receiver independently switchable. Allow the viewer to see a lit patch even where the air itself is clean. If the source moves, shorten a blocked path immediately and ease only its reopening. Cache stationary casts until the light, blocker or intersection zone changes.

#### Tuning study

Make a reproducible study of the split cone on a corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are half angle, sweep acceleration, rim sample count. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Park a character halfway across the cone. Check for discontinuity when one rim ray hits a stair. Debounce switching between splits while keeping a newly blocked center responsive.

#### Implementation and handoff

Implement the moving searchlight volume pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Underwater light columns

#### Creative direction

Give the viewer a shifting ceiling of light above a quiet blue trench. Keep the brightest energy at the wave surface and soften the bottom into blue-green absorption.

#### Construction

Anchor four irregular aperture shapes under the surface. Derive their lateral drift from two crossing slow waves. Make the shafts gently diverge with depth. Attenuate red first, let sand retain a little warmth and keep the distant reef a single value group. Follow a moving tide with the anchors.

#### First experiment

At depths of 2, 8 and 20 studs, hang identical pale markers. Give the two surface waves periods of roughly 4 and 7 seconds. Freeze one component and inspect the moving fan. The brightest strand should have a plausible corresponding opening on the moving ceiling.

#### Trace the light volume

In Studio, create a diagnostic rig with a source attachment, a far attachment and a marker at the first solid receiver. Compute the travel direction once in source space and transform it into the world. Exclude the rig from its own queries. With sunlight, distinguish the vector pointing toward the sun from the direction in which light travels. Move the origin slightly out of its mounting surface. Use a bounded range when the path reaches open sky. Draw the centerline and the first hit in a debug view and correct the geometry before adjusting any art.

Start with a feathered Beam between attachments. Map transparency along its length and preserve enough segments to represent the curve. Use a tapered authored mesh or sparse crossed ribbons for oblique visibility when the flat strip gives itself away. Keep the core aligned to the aperture, vary the width of the fringe and compensate where layers intersect. For a widening cone, derive end radius from start radius plus travel distance times the tangent of the half angle. Do a slow orbit while viewing the alpha contribution alone. Reduce the near-camera opacity over a small smooth distance band if the eye can enter a layer.

Treat a shaft as an approximation to participating media. Keep the real light, suspended component and receiver independently switchable. Allow the viewer to see a lit patch even where the air itself is clean. If the source moves, shorten a blocked path immediately and ease only its reopening. Cache stationary casts until the light, blocker or intersection zone changes.

#### Tuning study

Make a reproducible study of a diver viewed from below. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are beam divergence, depth falloff, surface phase. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Cross the surface on a diagonal. Fade the submerged treatment independently of camera bob. Check for columns showing above the waterline and sudden hue flips.

#### Implementation and handoff

Implement the underwater light columns pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Atmospheric scattering

#### Creative direction

Separate a dark foreground arch, a middle skyline and a tiny warm horizon without bleaching the playable path. Give the sunward edge a peach veil and keep the opposite sky cool.

#### Construction

Build a depth ladder with identical charcoal markers. Tune Atmosphere density and offset together until each interval compresses visibly. Add haze and glare late, using the horizon slit to judge highlight width. Record one daylight and one dusk state with compatible sky colors.

#### First experiment

Space the ridge cards at 30, 90 and 270 studs. Set a soft target of half the near contrast by the middle card, then recover a distinct distant silhouette against the horizon. Move the foreground arch into the frame and check that it encloses the view without turning into a black cutout.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of three readable ridge lines. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are density, horizon contrast, sunward tint. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Pan away from the sun and face it again. If distant roofs disappear in both directions, restore silhouette separation before adding contrast in post.

#### Implementation and handoff

Implement the atmospheric scattering pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Ground fog pockets

#### Creative direction

Let pale air collect in hollows and spill over a lip like a shallow river. Leave the player's head above it most of the time.

#### Construction

Sketch a floor-height spline and widen the bank at low points. Stagger two slow torn-edge masks at different elevations. Break the back edge behind stones. Introduce a short-lived curl downstream of a moving ankle using its horizontal speed. Let the pocket settle after the player stops.

#### First experiment

Block a 12-stud gully with a 0.7-stud bank in its center. Hold one layer almost stationary. Let the other cross the gully over 18 seconds and peel away near the rim. Trigger a 0.6-second curl at an ankle contact and measure its travel before it merges.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of steps cut into a hollow. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fog height, drift velocity, ankle curl radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Cross at ankle height with a low camera and run upstairs. If planes turn into parallel bright bars, shorten their visible spans and hide the grazing view.

#### Implementation and handoff

Implement the ground fog pockets pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Point light halos

#### Creative direction

Suspend a saturated point in space with a tiny white-hot nucleus, a colored inner falloff and a dim uneven outer veil. Keep the dark room dark.

#### Construction

Build three independently tunable radii. Use a modest PointLight for wall response, a small visible emitter surface and a soft off-axis halo. Derive the halo mask from visibility to the lens plus two peripheral samples. Reduce the ring as the lens fills the screen.

#### First experiment

Mock a 0.2-stud source with a 1.5-stud haze core and a faint outer radius near 4 studs. Move a black card across it in ten increments. Compare apparent brightness against the visible lens fraction. Eliminate any halo jump larger than the occlusion step would explain.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of a glowing sphere grazing a column. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are core radius, falloff range, occlusion ramp. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Slide behind a narrow column at walking speed. The halo must vanish behind opaque cover without the nearby wall losing its legitimate illumination.

#### Implementation and handoff

Implement the point light halos pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Dust in a projector beam

#### Creative direction

Make a projector beam visible through a few sharply lit fibers near its aperture and a finer drifting cloud near the screen. Let passing players carve temporary dark notches.

#### Construction

Evaluate each featured mote in the local cone. Ramp visibility near its radial edge and modulate brightness by axial distance. Use a slow convection spiral plus a late downward drift. Select a unique torn contour for each visible fleck and pool them outside the frustum.

#### First experiment

Put the screen 18 studs from the lens. Use an initial population of eight large fibers and 24 smaller irregular flecks. Make the long fibers turn once every 3 to 6 seconds. Temporarily overexpose the test so that unwanted rectangles, double-sided seams and dead texels become obvious.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of a mote entering and leaving the light. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fiber length, settling speed, cone margin. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Freeze the projector and leave the air moving. Rotate away from the screen. No glitter should stay pinned to the viewer or appear through the projector housing.

#### Implementation and handoff

Implement the dust in a projector beam pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Soft shadows

#### Creative direction

Give a contact edge a crisp dark foot that gradually opens into softer shade as the occluder lifts away. Keep canopy shadow patterns large enough to read on a running path.

#### Construction

Use an elevated slatted test cover and a second identical cover near the ground. Compare available engine shadow softness across both. Add restrained baked contact under immovable supports only. Use grouped geometry for leaf shadow masses and omit the smallest transparent slivers.

#### First experiment

Set one slat 0.2 studs above the receiver and another 5 studs above it. Compare the visible transition widths at equal camera distance. If the engine response stays too similar, shape the static indirect appearance around the first slat while leaving the raised slat free to move.

#### Separate illumination from surface color

Set up three identical test objects with matte middle gray, chalk white and dark satin finishes. Put one copy in the key, another just inside the shadow and another near the intended receiver. Lock the camera and record their separation with all grading disabled. Recreate the existing look from a small number of named contributions. Document what is native, what is baked into a static surface and what is an authored light or geometry approximation. Never present a rim, mask or fill light as a general-purpose rendering algorithm.

Give the effect a simple energy relationship. A change at the source should change the dependent contribution in an understandable direction. Make the affected region finite. Use a local offset, a short range and a blocker test where necessary. A static contact treatment can remain in the material only when the surfaces retain that relationship. Keep deep occlusion separate from strong albedo so dark wood and highly polished metal respond differently in the same corner.

Sweep the light from front to side to rear. Record the point at which the illusion first fails. If the surface looks self-lit, temporarily flatten its color map, reduce the auxiliary contribution and recheck the silhouette. If the response is too uniform, introduce real differences in thickness, distance or material before authoring another mask. Keep this diagnostic scene small enough to rerun after an import.

#### Tuning study

Make a reproducible study of shadow edges under a raised rail. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are caster height, penumbra width, contact strength. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Slide a crate away from a post. Verify it leaves no permanent dark outline. Measure whether branch shadows become distracting temporal noise during a sprint.

#### Implementation and handoff

Implement the soft shadows pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Global illumination study

#### Creative direction

Sell light bouncing off a colored floor into the shaded underside of a balcony. Preserve dark seams around columns and a cool ceiling several bounces away.

#### Construction

Measure the color family of the dominant receiver. Start a low-intensity, short-range fill just inside the open side, tint toward the receiver with reduced saturation and block spill through thin walls. Fade with the key source. Keep a second bounce only if it improves silhouette separation.

#### First experiment

Use a 6-stud square colored receiver under a white alcove. Compare the underside directly above it with a point one receiver width away. Fade the fill to a small fraction by the second location. Swap the receiver hue without altering the global lighting to show that the dependency is local.

#### Separate illumination from surface color

Set up three identical test objects with matte middle gray, chalk white and dark satin finishes. Put one copy in the key, another just inside the shadow and another near the intended receiver. Lock the camera and record their separation with all grading disabled. Recreate the existing look from a small number of named contributions. Document what is native, what is baked into a static surface and what is an authored light or geometry approximation. Never present a rim, mask or fill light as a general-purpose rendering algorithm.

Give the effect a simple energy relationship. A change at the source should change the dependent contribution in an understandable direction. Make the affected region finite. Use a local offset, a short range and a blocker test where necessary. A static contact treatment can remain in the material only when the surfaces retain that relationship. Keep deep occlusion separate from strong albedo so dark wood and highly polished metal respond differently in the same corner.

Sweep the light from front to side to rear. Record the point at which the illusion first fails. If the surface looks self-lit, temporarily flatten its color map, reduce the auxiliary contribution and recheck the silhouette. If the response is too uniform, introduce real differences in thickness, distance or material before authoring another mask. Keep this diagnostic scene small enough to rerun after an import.

#### Tuning study

Make a reproducible study of a red floor under a neutral canopy. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are bounce tint, fill radius, receiver reflectivity. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Swap a red test floor for gray, then extinguish the source. Colored light lingering in sealed rooms signals a leaking proxy. Identify this as art-directed bounce.

#### Implementation and handoff

Implement the global illumination study pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### Subsurface scattering study

#### Creative direction

Make thin tissue or leaves carry transmitted warmth at their edges. Keep thick veins, folded overlaps and deep attachment points opaque.

#### Construction

Paint thickness from an offline paired-surface bake or measured reference. Transfer a restrained warm gradient to thin zones and build a second backlit variant where needed. For a hero leaf, drive a limited rim accent from the signed relationship between sun, surface and viewer. Preserve the vein silhouette.

#### First experiment

Paint a thickness wedge from paper thin to an opaque spine in eight steps. Limit the first test to the thinnest three. Turn the light from 30 to 160 degrees around the specimen while holding the camera still. Confirm the transmitted accent shifts gradually instead of merely appearing at a toggle angle.

#### Separate illumination from surface color

Set up three identical test objects with matte middle gray, chalk white and dark satin finishes. Put one copy in the key, another just inside the shadow and another near the intended receiver. Lock the camera and record their separation with all grading disabled. Recreate the existing look from a small number of named contributions. Document what is native, what is baked into a static surface and what is an authored light or geometry approximation. Never present a rim, mask or fill light as a general-purpose rendering algorithm.

Give the effect a simple energy relationship. A change at the source should change the dependent contribution in an understandable direction. Make the affected region finite. Use a local offset, a short range and a blocker test where necessary. A static contact treatment can remain in the material only when the surfaces retain that relationship. Keep deep occlusion separate from strong albedo so dark wood and highly polished metal respond differently in the same corner.

Sweep the light from front to side to rear. Record the point at which the illusion first fails. If the surface looks self-lit, temporarily flatten its color map, reduce the auxiliary contribution and recheck the silhouette. If the response is too uniform, introduce real differences in thickness, distance or material before authoring another mask. Keep this diagnostic scene small enough to rerun after an import.

#### Tuning study

Make a reproducible study of veins inside a leaf held toward sun. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are thin-edge width, transmission tint, backlight threshold. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Turn the asset through 180 degrees under one light. Warmth should retreat on the front. Inspect both faces against black and white before accepting the approximation.

#### Implementation and handoff

Implement the subsurface scattering study pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Emissive material lighting

#### Creative direction

Separate illuminated filaments, smoked covers and dimmer reflected edges so the prop looks powered even at noon. Build a readable silhouette with bloom disabled.

#### Construction

Paint grayscale emission islands with a little wear at the sockets. Check SurfaceAppearance emissive mask support for the target asset, then tune tint and strength on a neutral mesh. Fall back to thin shaped Neon inserts. Add local light only where a nearby wall would receive it.

#### First experiment

Paint the same filament at 25%, 55% and full mask coverage. Compare powered and unpowered stills against pale plaster. Stop increasing strength when thin separators become illegible. On a blackout, test a 120-millisecond afterglow only on the warm filament and leave the mounting hardware inert.

#### Separate illumination from surface color

Set up three identical test objects with matte middle gray, chalk white and dark satin finishes. Put one copy in the key, another just inside the shadow and another near the intended receiver. Lock the camera and record their separation with all grading disabled. Recreate the existing look from a small number of named contributions. Document what is native, what is baked into a static surface and what is an authored light or geometry approximation. Never present a rim, mask or fill light as a general-purpose rendering algorithm.

Give the effect a simple energy relationship. A change at the source should change the dependent contribution in an understandable direction. Make the affected region finite. Use a local offset, a short range and a blocker test where necessary. A static contact treatment can remain in the material only when the surfaces retain that relationship. Keep deep occlusion separate from strong albedo so dark wood and highly polished metal respond differently in the same corner.

Sweep the light from front to side to rear. Record the point at which the illusion first fails. If the surface looks self-lit, temporarily flatten its color map, reduce the auxiliary contribution and recheck the silhouette. If the response is too uniform, introduce real differences in thickness, distance or material before authoring another mask. Keep this diagnostic scene small enough to rerun after an import.

#### Tuning study

Make a reproducible study of a half-powered sign with worn strokes. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are mask threshold, emission strength, receiver distance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Dim the circuit in stages. Verify the glowing surface and cast pool die together while the unpowered housing still reads as a finished object.

#### Implementation and handoff

Implement the emissive material lighting pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Waterfall spray lighting

#### Creative direction

Backlight the spray above a plunge pool. Show the white falling core, a short burst of droplets and a broad cool cloud drifting toward open water.

#### Construction

Place the key slightly behind the impact. Build a dense low root with gaps around boulders and a translucent upper veil. Tie cloud height to drop energy. Color the far edge from sky fill and let the near side fall into shadow. Give individual near droplets distinct asymmetrical tails.

#### First experiment

Test a 12-stud drop with a narrow lit region rising one quarter of that height. Move the light through a 30-degree arc. The outer veil should catch a brief warm edge while deep spray retains the color of the pool. Prevent waterline flicker where the lit layer grazes the ground.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of a silhouette crossing the foam. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are veil thickness, plume reach, spray brightness. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Approach behind the falls and turn toward daylight. Recover the entrance silhouette if spray turns into an opaque wall. Confirm the plume shrinks when the flow stops.

#### Implementation and handoff

Implement the waterfall spray lighting pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Headlights in rain

#### Creative direction

Carve two different lobes through fine suspended rain. Make a wet shoulder catch the outside beam on a turn while the road center remains readable.

#### Construction

Use separate lens anchors, a low cutoff mask and a shallower peripheral lobe. Aim using body pitch with restrained damping. Intersect the front with the road slope before placing splash highlights. Modulate airborne glints by beam entry and streak orientation.

#### First experiment

Fit the near lobe to the road with markers at 8, 20 and 45 studs. Drive over a 6-degree ramp at two speeds. Allow short visual damping on the airborne haze, but keep the real cutoff registered to the lens. Compare the left and right verge brightness during steering.

#### Trace the light volume

In Studio, create a diagnostic rig with a source attachment, a far attachment and a marker at the first solid receiver. Compute the travel direction once in source space and transform it into the world. Exclude the rig from its own queries. With sunlight, distinguish the vector pointing toward the sun from the direction in which light travels. Move the origin slightly out of its mounting surface. Use a bounded range when the path reaches open sky. Draw the centerline and the first hit in a debug view and correct the geometry before adjusting any art.

Start with a feathered Beam between attachments. Map transparency along its length and preserve enough segments to represent the curve. Use a tapered authored mesh or sparse crossed ribbons for oblique visibility when the flat strip gives itself away. Keep the core aligned to the aperture, vary the width of the fringe and compensate where layers intersect. For a widening cone, derive end radius from start radius plus travel distance times the tangent of the half angle. Do a slow orbit while viewing the alpha contribution alone. Reduce the near-camera opacity over a small smooth distance band if the eye can enter a layer.

Treat a shaft as an approximation to participating media. Keep the real light, suspended component and receiver independently switchable. Allow the viewer to see a lit patch even where the air itself is clean. If the source moves, shorten a blocked path immediately and ease only its reopening. Cache stationary casts until the light, blocker or intersection zone changes.

#### Tuning study

Make a reproducible study of a low driver approaching a hill. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are cutoff height, lens spacing, pitch lag. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Crest a ridge, meet an oncoming driver and reverse into a wall. Suppress the dazzling eye-level layer for nearby viewers without extinguishing the light pool.

#### Implementation and handoff

Implement the headlights in rain pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 15

### Storm cloud silver lining

#### Creative direction

Reveal a bright rim on one side of heavy storm banks while the underside casts a broad cool mood over the terrain.

#### Construction

Design three nested cloud silhouettes with unequal scallops. Shift the high bank at a fraction of the nearer drift. Coordinate the rim exposure with sun altitude and soften the terrain key when the gap closes. Budget a distant skyline representation for long sightlines.

#### First experiment

Try one bank crossing the sun in 15 seconds and a second moving at 40% of its apparent speed. Keep a single irregular slit open for two beats. Let the scene key respond to the area of that opening. Check for a sudden brightness spike at the last tiny gap.

#### Build an air-density study

Place a dark and a light object at the nearest interaction, the middle landmark and the furthest navigation cue. Inspect them through the target medium before adding more objects. Estimate how much contrast each interval should lose. Sketch a transmission curve on paper or in a tiny debug graph. A starting model is an exponential decay by distance through the medium. Use the relation to choose a visual target, without assuming a direct conversion from a physical extinction coefficient into a Studio property.

Separate broad atmospheric perspective from local volumes. Give the former one owner and blend toward its approved state. Shape the latter with a small number of world-anchored patches whose density peaks away from their boundaries. For each patch record its source, extent, dominant velocity, blocker and exit condition. Use broad negative space to let the eye judge scale. For animated masks, offset both phase and speed within a narrow range. A moving pattern must explain air motion, while change in camera angle should explain parallax.

Inspect the brightest overlap from above. A small stack of translucent surfaces can saturate before an individual card looks convincing. Remove hidden layers, compress the far family to a quieter mass and precompose distant texture whenever it saves screen coverage. A player passing out of a zone, resetting or taking over a different camera should bring the previous state back intact.

#### Tuning study

Make a reproducible study of an opening breaking through cloud. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are rim thickness, cloud drift, key attenuation. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Time-lapse a complete crossing and then halt the clock. Fix any stationary glowing border left on the dark side or abrupt jump at the loop seam.

#### Implementation and handoff

Implement the storm cloud silver lining pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 16

### Cave exposure transition

#### Creative direction

Give a bright cave mouth a believable adaptation delay. Preserve a visible foothold in shadow and a bright exit landmark throughout the transition.

#### Construction

Mark entrance, overhang and interior zones. Blend two curated grades using signed depth into the entrance and a smoothed view of the opening. Start with a faster move into bright daylight and a slower recovery into darkness. Respect existing camera effects with a single blend owner.

#### First experiment

Lay a 7-stud transition band across the mouth. Compare a 0.35-second recovery toward daylight with 1.3 seconds into shade. Cross repeatedly at one step per second. Add a small depth dead band before increasing the time constants if the color keeps reversing on footfalls.

#### Separate illumination from surface color

Set up three identical test objects with matte middle gray, chalk white and dark satin finishes. Put one copy in the key, another just inside the shadow and another near the intended receiver. Lock the camera and record their separation with all grading disabled. Recreate the existing look from a small number of named contributions. Document what is native, what is baked into a static surface and what is an authored light or geometry approximation. Never present a rim, mask or fill light as a general-purpose rendering algorithm.

Give the effect a simple energy relationship. A change at the source should change the dependent contribution in an understandable direction. Make the affected region finite. Use a local offset, a short range and a blocker test where necessary. A static contact treatment can remain in the material only when the surfaces retain that relationship. Keep deep occlusion separate from strong albedo so dark wood and highly polished metal respond differently in the same corner.

Sweep the light from front to side to rear. Record the point at which the illusion first fails. If the surface looks self-lit, temporarily flatten its color map, reduce the auxiliary contribution and recheck the silhouette. If the response is too uniform, introduce real differences in thickness, distance or material before authoring another mask. Keep this diagnostic scene small enough to rerun after an import.

#### Tuning study

Make a reproducible study of a sunlit ledge from deep shade. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are entrance depth, adaptation time, recovery time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Protect contrast in Studio

Start by preserving the existing Lighting children, camera effects and any day-cycle controller. Save a reversible baseline. Decide how this local treatment will coexist with global time, weather and indoor volumes. Do not replace global lighting for a single prop. If editing a shared preset, record the exact changed properties and the conditions under which the change should be restored.

Use a comparison view with source only, source plus medium and the final grade. Examine luminance in grayscale at each step. The brightest continuous shape should belong to the intended focal subject. Keep some true dark separation around the light. Bloom can soften a highlight but should never be the only evidence of the effect. If shadow or post settings differ by device, keep the direction and shape readable through material and value grouping.

Instrument active lights, shadowed lights, visible translucent layers, occupied screen area and blocker queries per second. At distance, remove small moving accents before losing the broad value pattern. Cull hidden groups with a short grace interval and keep slow phase advancing analytically while culled. For any visible particulate accents, reserve different contours and sizes for simultaneous hero motes. Have a clean fallback if a requested texture is unavailable.

#### Acceptance shot

Pace back and forth at the threshold and respawn inside. Eliminate rapid pumping, stacking post effects and a white first frame.

#### Implementation and handoff

Implement the cave exposure transition pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

