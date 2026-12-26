# Particles & dust

## Prompt 1

### Unique particle shapes

#### Creative direction

Design a burst where every readable particle has its own outline, scale and motion signature. Keep one recognizable family resemblance in the fracture angles while avoiding twin silhouettes even when the burst is paused.

#### Construction

Generate a seeded catalogue from perturbed radial profiles. Cut concavities, elongate selected tips and notch one edge according to the material. Rasterize and compare canonical silhouettes after compensating for rotation, reflection and scale. Reject near twins. Reserve a silhouette on spawn and release it only after its last visible trail expires.

#### First experiment

For a 48-particle peak, prepare at least 64 distinct outlines. Start with 30 small, 13 intermediate and five large forms. Audit normalized binary masks at a common resolution. Shuffle area inside each band and displace neighboring sizes that converge after projection. Stress the reserve with a second simultaneous burst.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of two overlapping bursts at the last free shape. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are outline separation, size percentile, active capacity. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Freeze at maximum overlap. Arrange all active shapes as black silhouettes on white, sorted by area. Show the smallest separation score, duplicate count and what happens when the catalogue is exhausted.

#### Implementation and handoff

Implement the unique particle shapes pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Sunlit dust motes

#### Creative direction

Make quiet air feel occupied. Catch a long lint fiber twisting once, a flat scale briefly flashing and scattered powder drifting in and out of focus.

#### Construction

Split the air into stable world cells. Drift the finest dust with a slow common curl. Add independent settling and a soft sinusoidal tumble to the larger flakes. Illuminate only near lit apertures. Give a small fraction a soft enlarged silhouette close to the lens and fade before clipping.

#### First experiment

Try a 6-stud air cell with six angular flecks, two curled fibers and one membrane. Offset cells by stable seed. Let a large fiber take at least five seconds to cross the brightest part of a beam. Add a brief brighter facet when it rotates broadside and let it drift dark again.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a large mote tumbling end over end. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fiber aspect ratio, settling speed, curl distance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Stand still for twenty seconds, then cross cells backward. Check that dust never teleports between cell centers, follows the camera like snow or shines inside dark corners.

#### Implementation and handoff

Implement the sunlit dust motes pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Footfall dust puffs

#### Creative direction

Show the heel compressing loose material, the sole sweeping it sideways and the toe snapping a few grains backward. Let wind catch only the suspended fraction.

#### Construction

Sample the actual foot at contact markers. Estimate the slip vector projected onto the ground. Emit a low crescent along the outside edge, delay a lighter torn veil until toe release and send heavier specks along shallow arcs. Modulate volume with surface dryness and landing speed.

#### First experiment

At heel strike, release three heavier pieces. Roughly 70 milliseconds later open a broken veil no wider than the sole. At toe release, use the measured push direction to send one longer chip out of the group. Verify first and last contacts against slow-motion frames of the planted foot.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a planted foot on a dry-to-wet seam. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are heel delay, contact width, grain speed. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Compare walking, sprinting, skidding and stepping onto wet stone. Check the inside foot during a sharp turn and suppress phantom contacts on airborne animation loops.

#### Implementation and handoff

Implement the footfall dust puffs pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Impact dust curtains

#### Creative direction

Make a heavy impact displace air ahead of the falling debris. Carve a radial hollow into the dust, then let the rim roll outward in unequal mushroom lobes.

#### Construction

Sample terrain in sectors from the contact point. Stagger lobes according to local height and material. Build a thin leading ground skirt, a heavier trailing curl and slow descending pockets. Redirect blocked sectors upward against walls. Keep two narrow sightline gaps near the player.

#### First experiment

Divide the first contact into twelve radial sectors. Reserve two as low-density gaps. Let a nearby obstruction split one lobe into two smaller upward curls. Compare an early image at 0.1 seconds against the settling edge at 1.4 seconds. Only the light veil should still be expanding at the latter point.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a dust front against a barrier. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are lobe count, skirt speed, sediment lifetime. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Repeat against a curb and halfway over a ledge. Stop the low skirt at discontinuities and ensure the upper cloud outlives the fast fragments.

#### Implementation and handoff

Implement the impact dust curtains pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Wheel-thrown grit

#### Creative direction

Build a rooster tail that starts at the contact patch, separates into dry dust and tumbling pebbles, then folds into the vehicle wake.

#### Construction

Estimate tread slip relative to road speed. Launch larger grains opposite contact slip with a lateral component in a drift. Let fine stuff inherit a shallower lift and crosswind. Compute spawn distance from traveled ground with a separate burnout term when the chassis is still.

#### First experiment

Start with distance spacing of 0.6 studs per release and measure density over a fixed 30-stud lane at two speeds. For a stationary burnout, meter by slipping wheel travel instead. Prevent double counting at the changeover and check that a locked wheel can still scrape up a short burst.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a spinning wheel leaving a gravel patch. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are slip gain, departure angle, pebble spin. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Test a locked slide, spinning start, reverse and airborne wheel. Ensure the fan changes direction with slip and no airborne wheel keeps mining the road.

#### Implementation and handoff

Implement the wheel-thrown grit pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Ash and burnt paper

#### Creative direction

Carry torn ash through an updraft. Each fragment should rise with a hot thin edge, fold once in turbulent air and fall as a dead coal.

#### Construction

Build irregular paper silhouettes with missing corners and holes. Offset heat loss from altitude using fragment thickness. Flip a few bright edges away from the camera as they cool. Separate rising convection from downward terminal speed so heavy pieces break out first.

#### First experiment

Introduce three fragments of equal projected area but different thickness. Give the thinnest the fastest cooling and liveliest tumble. Over a two-second test observe their vertical separation. Compare the last illuminated frame against the surrounding soot and keep the cold fragment faintly visible after emission fades.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of an ash flake leaving the updraft. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are edge heat, cooling time, terminal fall speed. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Kill the heat source mid-rise. Check that the population separates by weight, the final flakes go dark and no ember turns into a glowing square against the sky.

#### Implementation and handoff

Implement the ash and burnt paper pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Metal spark cascade

#### Creative direction

Throw a fan of white-hot needles that cool through amber, fracture into tiny hooks and bounce once before dying. Keep the contact readable under the spray.

#### Construction

Build the fan from contact normal and sliding tangent. Assign each streak its own taper, break point and slight curvature. Integrate gravity with a short drag tail. Trace only prominent paths. At a hard impact reduce normal velocity sharply and spawn a shorter dim branch at a new angle.

#### First experiment

Try a 35-degree fan with six long hot needles and eleven shorter pieces. Let only the fastest two leave a second contact trace. Use a 40 to 90 millisecond trail for the first study. Length should change with actual speed, and a stopped fragment should never carry a rigid tail.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a spark colliding twice near a corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fan angle, streak length, restitution. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Slide along a wall into a floor corner. Look for backward streaks, identical parabolas and sparks visible deep inside the wall after impact.

#### Implementation and handoff

Implement the metal spark cascade pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Solar starburst

#### Creative direction

Stage a pinched violet center rupturing into long off-axis golden thorns. Let a few dark wedges and chipped bright plates emerge before the sparks.

#### Construction

Build a principal five-direction silhouette with a missing sector. Delay two secondary fans by different fractions of the attack. Scale the hot center down as the thorns accelerate. Send fractured tips beyond the dying flare with staggered rotation and warm-to-charcoal cooling.

#### First experiment

Set an initial beat sheet of 60 milliseconds of compression, an 80-millisecond asymmetric rupture and a 550-millisecond shard trail. Leave one quadrant comparatively dark. Give the longest thorn a forked broken tip and the shortest a broad wedge. Remove the center flash during one test to verify the composition.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a dark wedge separating two hot rays. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are thorn length, core hold, flare decay. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Read it at thumbnail size and in grayscale. Shorten the white plateau if the event becomes a featureless circle. Check that remnant shards carry the original direction.

#### Implementation and handoff

Implement the solar starburst pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Orbital energy ribbons

#### Creative direction

Wrap a moving character in a cyan orbit with deliberate gaps at the face and hands. Tighten one helix, break it loose and send fragments tangent to the final curve.

#### Construction

Compute a tilted local basis from the pose. Vary radius over phase and switch detached tips into world space at release. Give a second strand a narrower eccentric ellipse and a delayed flare. Add torn dash-shaped particles along curvature changes only.

#### First experiment

Place the first orbit at 1.2 shoulder widths. Tilt its axis about 25 degrees. Pin one gap to the line from the camera to the face. On the last half turn reduce radius and increase angular speed before release. Draw tangent arrows to check that fragments continue along their prior trajectory.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a ribbon peeling away from the wrist. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are orbit pitch, release phase, tangent speed. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Strafe while triggering the effect, then teleport during release. Verify detached tips do not snap back and long connecting lines clear when the source disappears.

#### Implementation and handoff

Implement the orbital energy ribbons pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Glass splinter fan

#### Creative direction

Create a brittle spray of thin irregular plates with an identifiable origin and a few razor-bright edge glints. Keep the center less cluttered than the expanding rim.

#### Construction

Use a seeded planar fracture layout with long radial cells near the rim and small crushed shapes at the contact. Extrude minimal thickness, vary edge bevels and impart angular velocity from off-center force. Flash narrow opaque edge accents when they catch light.

#### First experiment

Start with four long wedges, nine intermediate pieces and a few tiny crushed fragments. Reserve one broad area of almost intact glass. Check area coverage before separation. Deliberately vary edge thickness within the design tolerance so rotating shards produce isolated flashes instead of a synchronized white band.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a tumbling glint seen edge-on. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are cell eccentricity, plate thickness, spin spread. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Pause from the side to find paper-thin disappearing pieces. Verify that every visible piece has a distinct outline and a plausible place in the unbroken pattern.

#### Implementation and handoff

Implement the glass splinter fan pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### Pollen and seed drift

#### Creative direction

Let an occasional seed sail through a shaft of sun with a feathery crown and suspended kernel. Smaller pollen should gather in pockets behind leaves.

#### Construction

Anchor release to a source plant. Bias lift by crown area and kernel mass. Slowly pendulate the lower weight under the crown. Let a narrow gust dislodge a few seeds, then hold the next release until the plant has recovered.

#### First experiment

Let a single plant release between two and five distinct seeds on a gust. Give one seed a missing tuft and another an offset kernel. Keep the group together for a quarter second before separating their response. Measure settling time from the same height in calm and moderate wind.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a seed snagged at one corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are crown radius, kernel mass, release threshold. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Reverse wind near a fence. Check that a caught seed settles, distant pollen merges gently and silhouettes do not appear as identical miniature stars.

#### Implementation and handoff

Implement the pollen and seed drift pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Plasma arc branches

#### Creative direction

Build a searching discharge that probes for a destination, locks into a bright trunk and leaves dim violet veins after the main flash.

#### Construction

Choose endpoints first. Recursively subdivide a polyline with diminishing offsets perpendicular to its path. Bias secondary forks toward the receiver and terminate most early. Keep the trunk shape across a short sequence of pulses. Scatter tiny irregular ion flecks at junctions.

#### First experiment

Start with four trunk subdivision passes. At each pass reduce perpendicular excursion to about half the prior value. Branch at only a few high-curvature junctions. Keep a short dim interval between the exploratory path and the brighter return to make the same crooked route readable twice.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a secondary branch fading before the trunk. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fork depth, path jitter, pulse spacing. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Compare three strikes on the same anchors. New strikes should have different trees while subpulses preserve identity. Ensure a moving target cannot stretch the discharge across a teleport.

#### Implementation and handoff

Implement the plasma arc branches pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Sand skimming the ground

#### Creative direction

Show sand traveling in short bouncing hops beneath a thin pale veil. Let ridges shed intermittent streamers and sheltered troughs remain darker.

#### Construction

Probe ground slope along the wind. Launch grains only above a local threshold and lower their bounce after each contact. Align streaks with the terrain tangent. Divide the airborne fraction into small irregular wisps with different lengths and short-lived holes.

#### First experiment

Test a 10-stud dune transect. Keep most hops below 0.15 studs with rare grains rising twice as high at the exposed ridge. Slope the hop direction along the sampled surface. A pocket immediately downwind should hold a small recirculating veil without spawning new heavy grains.

#### Separate transport from appearance

Give each physical family an aerodynamic story. Start with a size band, a density class, launch velocity and a local air-velocity sample. Resolve initial speed into a component inherited from the source and a relative component. The smallest particles can approach the moving air quickly while a heavier grain carries its old motion. For an exponential response, compute the blend from elapsed seconds and a response time, then apply settling once. Avoid applying engine wind and a duplicate hand-authored acceleration to the same class.

Use a broad slowly changing flow field shared by neighbors with a smaller persistent curl per visible item. Never pick a fresh random direction on every frame. Select a preferred tumbling axis and individual angular speed. Let the projected area of a thin piece change with orientation. A broadside flake can drift while the same piece edge-on falls more quickly. Reserve expensive contacts for the silhouettes a player can follow. Use a shallow slide, short bounce, adhesion or dissolution according to the receiver.

Compose a test shot in three depth bands. Near particles should cross the view rarely and reveal a convincing edge. The middle band carries the main motion. The distant band suggests a density gradient with quiet gaps. Thin candidates by projected area and brightness, keeping the strongest silhouettes stable as the camera moves. Show the same seed once in calm air and once with a lateral gust to verify the difference comes from transport.

#### Tuning study

Make a reproducible study of a sand streamer separating at a crest. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are hop length, surface friction, lift threshold. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

Walk across a dune crest at ankle height. Correct grains skipping through the ridge, straight repetitive lines and dense emission in the wind shadow.

#### Implementation and handoff

Implement the sand skimming the ground pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Portal edge erosion

#### Creative direction

Make the edge of a rift look as if curved slivers are being chipped away and pulled around a moving boundary. Preserve a clean opening in the middle.

#### Construction

Sample an irregular closed spline by arc length. Select damaged intervals and detach crescent fragments with individual missing teeth. Give them initial tangent speed, a brief outward kick and accelerating inward curl. Fade the last sliver just before it crosses the center.

#### First experiment

Make three visibly damaged intervals at different angular spans around the rim. Emit one large crescent first, smaller paired chips next and a long narrow sliver last. Turn the portal edge-on at release. Watch that the central hole stays continuous and the dark gap moves with the chipped interval.

#### Design a moving silhouette

Draw the event in three frozen poses. The first identifies the source and direction. The second carries the widest negative space and the visual accent. The last preserves only the paths that explain where the energy went. Pick one uninterrupted line of action and let short accents depart from it at unequal angles. Reserve a dark corridor beside the brightest arc. Use a short-lived opaque edge or mesh where an entirely transparent stack would dissolve into a white blob.

Author a curve with explicit tangent, width and intensity along normalized age. Re-sample by traveled length where speed changes sharply. Keep the local basis continuous around vertical turns to prevent a width flip. Use a Beam between controlled attachments for a continuously shaped segment, a Trail for actual history or a tapered mesh for a distinctive silhouette. Close the old segment before reusing an attachment to avoid a long diagonal across the map. Keep a detached fragment in the correct coordinate space when its parent stops.

Choose attack, hold, release and residue durations in seconds. Put the narrowest high-value accent close to the main contact and let the secondary light lose intensity before it loses all area. Capture the widest frame against white, black and a busy scene. Tone down overlap before adding bloom. Check the phase on a slow frame that jumps over the exact accent time and preserve essential event information with a bounded minimum presentation.

#### Tuning study

Make a reproducible study of a sliver crossing the spline seam. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are rim damage, tangent speed, capture radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Enforce silhouette uniqueness

Treat the no-duplicates rule as a testable requirement for every individual visible particle. A rotated copy, different tint or different scale of an existing silhouette is still a duplicate. Author a seeded contour library with unequal aspect ratios, cutouts, edge breaks and different mass centers. Keep an occupancy set keyed by contour identity across overlapping bursts. Use a shuffled free list, reserve on spawn and release only after disappearance. Grow the offline catalogue or reduce concurrent count when the free list empties. Never silently recycle a living silhouette.

Use explicitly controlled pooled meshes or individually addressed cutouts for strict mode. A standard ParticleEmitter with a shared texture cannot certify shape uniqueness per live particle. Keep any optional repeated background treatment separate and disabled under strict mode. Draw sizes from a weighted distribution with a dense small band, a less frequent middle and rare large anchors. Guarantee visible separation between neighboring sizes at the intended camera distance. Preserve the family shape even after texture filtering.

Provide a debug toggle for IDs, projected area, lifetime and contour conflicts. Capture a peak-density still over a contrasting background and a low-speed playback. Count duplicates across the full active population. Test exhaustion and simultaneous events deliberately. If reduced quality is needed, keep the distinctive large and middle shapes and spend fewer transparent pixels on the rest.

#### Acceptance shot

View from behind and approach the edge slowly. Fix ribbon flips where curvature changes sign and remove a visible seam where the first sample meets the last.

#### Implementation and handoff

Implement the portal edge erosion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

