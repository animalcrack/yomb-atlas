# Sound & blast waves

## Prompt 1

### Blast wave propagation

#### Creative direction

Show a fast pressure front racing through the scene, lifting dust a fraction later and making loose props respond in order of distance. Leave an uneven void behind the front.

#### Construction

Use a monotonically expanding radius and test the annulus swept since the previous step. Sample cover per sector. Build a thin leading crescent, broader translucent wake and trailing debris line. Apply a capped, mass-aware impulse once per eligible assembly near front arrival. Keep any camera response optional and local.

#### First experiment

For a gameplay-scale test front moving 60 studs per second, place markers at 6, 18 and 30 studs. Expect passage at 0.1, 0.3 and 0.5 seconds. Put one blocker only in the middle lane. Record whether each eligible assembly receives at most one response at the correct crossing.

#### Solve the moving front

Build one source record with origin, orientation, timestamp, propagation law, effective extent and an event key. Define the radius or closest approach as a function of elapsed time. Give it a finite end. For expanding effects, query candidates in a bounded region and test the interval swept by the front. For inward effects, reverse the interval test and guard the singular center. Use an assembly identity for any one-time response. Multiple visual parts of the same object should never multiply an impulse.

Sample a limited set of directions. Record a first obstruction and local surface normal per sector. Blend only between compatible hits so a foreground wall does not bridge to a far slope. Decide which energy is blocked, which decorative material turns along a boundary and which cue may still be heard. Keep gameplay influence bounded, intentional and owned by the server. If the brief calls for presentation alone, use inert visual proxies and leave physics untouched.

Build the visible front from broken expanding strips, a small number of shaped meshes and isolated flecks. Avoid implying a screen-wide refraction shader. Put the strongest contrast along a narrow front with a quieter tail. Use irregular, individually reserved silhouettes for visible fragments and vary size with material. A local response may briefly suggest impact, but never seize control of the player camera. Chart activation time by range and distinguish front travel from aftereffects.

#### Tuning study

Make a reproducible study of a moving front partly blocked by pillars. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are front speed, cover fraction, impulse cap. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Put a row of crates behind alternating cover. Compare timestamps for front, motion, sound and settling. Test a frame longer than the time the front needs to pass one crate.

#### Implementation and handoff

Implement the blast wave propagation pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Sound wave visualization

#### Creative direction

Turn an audible pulse into moving pressure contours that read from the side as well as overhead. Let a low note swell the main ring and sharper attacks roughen only its edge.

#### Construction

Inspect the available audio source. Use measured band envelopes when supported or bake a time-coded amplitude track. Smooth attack and release separately. Emit one outward contour per accepted onset with radius tied to elapsed time. Modulate the rim with several low-order angular modes and persistent phase.

#### First experiment

Try a 30-millisecond attack, 180-millisecond release and 100-millisecond minimum interval between visually distinct onsets. Feed a kick followed by two quieter ticks. Let the first impulse own the major radius while separate ticks appear as small disturbances traveling through its rim. Avoid a brief silence spawning another ring.

#### Reconstruct the acoustic event

Mark the original trigger, audible attack, body crest, early reflection and final audible tail on a timing sheet. Build a dry reference first. Choose a short source signature that remains recognizable at low volume. Create a second pass for movement, resonance or environment only where the feature benefits. Keep source identity and spatial treatment separately adjustable. Use original or authorized audio and keep unprocessed masters. Provide sample lengths, intended loop points and gain relationships with clear units.

Follow the project's existing Studio audio path. A positional sound needs a suitable world emitter or spatial parent. A nonspatial cue belongs on the appropriate local bus. Document routing from source through gain, filtering and any analyzer to the listener. Confirm that the requested signal is measurable in the chosen setup. Where runtime analysis is unavailable, bake a timestamped envelope and interpolate it from actual playback position. A muted or unloaded signal must have a coherent fallback.

Allow only a finite number of simultaneous voices. Give a new essential attack priority over a distant decorative tail, fade stolen voices quietly and avoid replaying the same take twice in a row. Keep a little headroom for overlapping events. For repeated cues measure whether the largest peak masks dialogue or obscures the next attack. Compare dry, spatialized and full-mix recordings. If the visual response has drifted, verify clock, pre-roll and asset readiness before changing the animation itself.

#### Tuning study

Make a reproducible study of a quiet sustained note followed by a transient. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are onset threshold, radial speed, decay time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Play sustained bass, a dry click and a silent section. Count false rings, compare peaks to the waveform and ensure turning down local audio preserves any required gameplay cue.

#### Implementation and handoff

Implement the sound wave visualization pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Distant impact delay

#### Creative direction

Make a distant event read as light first, a delayed compact crack and then a heavier rolling body. Nearby listeners should hear a tight event.

#### Construction

Choose a world scale and a documented artistic propagation speed. Timestamp the source, compute listener travel delay and schedule against a shared clock. Remove elapsed network time. Crossfade attack and tail layers by range. Limit re-evaluation once a wave has passed a listener.

#### First experiment

Choose a deliberately easy calibration speed of 100 studs per second. Place receivers 10 and 70 studs away and expect a 0.6-second difference. Inject 150 milliseconds of delivery delay. A late nearby receiver should begin at the appropriate stage while the far one can still schedule its attack.

#### Reconstruct the acoustic event

Mark the original trigger, audible attack, body crest, early reflection and final audible tail on a timing sheet. Build a dry reference first. Choose a short source signature that remains recognizable at low volume. Create a second pass for movement, resonance or environment only where the feature benefits. Keep source identity and spatial treatment separately adjustable. Use original or authorized audio and keep unprocessed masters. Provide sample lengths, intended loop points and gain relationships with clear units.

Follow the project's existing Studio audio path. A positional sound needs a suitable world emitter or spatial parent. A nonspatial cue belongs on the appropriate local bus. Document routing from source through gain, filtering and any analyzer to the listener. Confirm that the requested signal is measurable in the chosen setup. Where runtime analysis is unavailable, bake a timestamped envelope and interpolate it from actual playback position. A muted or unloaded signal must have a coherent fallback.

Allow only a finite number of simultaneous voices. Give a new essential attack priority over a distant decorative tail, fade stolen voices quietly and avoid replaying the same take twice in a row. Keep a little headroom for overlapping events. For repeated cues measure whether the largest peak masks dialogue or obscures the next attack. Compare dry, spatialized and full-mix recordings. If the visual response has drifted, verify clock, pre-roll and asset readiness before changing the animation itself.

#### Tuning study

Make a reproducible study of two synchronized distant listener recordings. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are propagation speed, early offset, tail mix. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Compare two listeners on opposite sides of the map. Log arrival errors while moving toward the source, and ensure a respawn never replays an old transient.

#### Implementation and handoff

Implement the distant impact delay pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Ground fracture ring

#### Creative direction

Make a traveling ground shock split a brittle surface into a few major fractures, satellite chips and a tilted outer lip. Stop cleanly at material boundaries.

#### Construction

Grow a seeded branching graph over sampled walkable surfaces. Project crack segments onto local tangent planes and reserve negative spaces. Stagger rising plates by distance to the front, rotate each about its buried edge and settle with one diminishing bounce. Keep permanent collision separate.

#### First experiment

Start with seven major paths, each with its own stopping length. Branch only where an existing path crosses a weak material zone. Delay the raised lip by a few frames expressed in seconds, then let the far edge lift less than the near one. Compare the geometry against the still-clean surface.

#### Solve the moving front

Build one source record with origin, orientation, timestamp, propagation law, effective extent and an event key. Define the radius or closest approach as a function of elapsed time. Give it a finite end. For expanding effects, query candidates in a bounded region and test the interval swept by the front. For inward effects, reverse the interval test and guard the singular center. Use an assembly identity for any one-time response. Multiple visual parts of the same object should never multiply an impulse.

Sample a limited set of directions. Record a first obstruction and local surface normal per sector. Blend only between compatible hits so a foreground wall does not bridge to a far slope. Decide which energy is blocked, which decorative material turns along a boundary and which cue may still be heard. Keep gameplay influence bounded, intentional and owned by the server. If the brief calls for presentation alone, use inert visual proxies and leave physics untouched.

Build the visible front from broken expanding strips, a small number of shaped meshes and isolated flecks. Avoid implying a screen-wide refraction shader. Put the strongest contrast along a narrow front with a quieter tail. Use irregular, individually reserved silhouettes for visible fragments and vary size with material. A local response may briefly suggest impact, but never seize control of the player camera. Chart activation time by range and distinguish front travel from aftereffects.

#### Tuning study

Make a reproducible study of a crack arriving at a stair edge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are branch length, lift height, settling time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Trigger at the edge of a staircase. Inspect seams at the riser, reject unsupported floating plates and check that the player can move during recovery.

#### Implementation and handoff

Implement the ground fracture ring pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Acoustic occlusion

#### Creative direction

Make a sound change character as the listener walks behind a pillar, then through an opening into a hall. Preserve source identity behind cover.

#### Construction

Probe the direct path and a handful of offsets on a slow staggered schedule. Smooth the covered fraction. Fade toward a filtered layer with reduced high-frequency detail and more room return. Bias the return toward a visible doorway. Keep distance falloff independent from the occlusion multiplier.

#### First experiment

Probe center, left and right edges of a door. At one-third occlusion apply only mild damping. At complete closure keep a faint low component and stronger indirect return. Use about 150 milliseconds of initial smoothing and revise it based on the narrowest visible gap at the player's walking speed.

#### Reconstruct the acoustic event

Mark the original trigger, audible attack, body crest, early reflection and final audible tail on a timing sheet. Build a dry reference first. Choose a short source signature that remains recognizable at low volume. Create a second pass for movement, resonance or environment only where the feature benefits. Keep source identity and spatial treatment separately adjustable. Use original or authorized audio and keep unprocessed masters. Provide sample lengths, intended loop points and gain relationships with clear units.

Follow the project's existing Studio audio path. A positional sound needs a suitable world emitter or spatial parent. A nonspatial cue belongs on the appropriate local bus. Document routing from source through gain, filtering and any analyzer to the listener. Confirm that the requested signal is measurable in the chosen setup. Where runtime analysis is unavailable, bake a timestamped envelope and interpolate it from actual playback position. A muted or unloaded signal must have a coherent fallback.

Allow only a finite number of simultaneous voices. Give a new essential attack priority over a distant decorative tail, fade stolen voices quietly and avoid replaying the same take twice in a row. Keep a little headroom for overlapping events. For repeated cues measure whether the largest peak masks dialogue or obscures the next attack. Compare dry, spatialized and full-mix recordings. If the visual response has drifted, verify clock, pre-roll and asset readiness before changing the animation itself.

#### Tuning study

Make a reproducible study of a half-open door between two spaces. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are covered fraction, smoothing time, wet level. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Move along a fence, shut a heavy door and teleport between rooms. Remove zipper noise, strong pumping and any second attack introduced during a crossfade.

#### Implementation and handoff

Implement the acoustic occlusion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Layered VFX sound

#### Creative direction

Build a distinctive effect from an identifiable onset, tuned body, textured motion and environmental tail. Give each layer a precise job so the mix stays legible during repeated play.

#### Construction

Mark the hero visual contact on a timeline. Trim the transient to land there, start the anticipation earlier and duck the body around the sharpest attack. Create alternate takes from original recordings and synthesis. Tune the tail to the environment and leave a short gap before retriggering embellishments.

#### First experiment

Make a one-second proof with a 120-millisecond reversed intake leading into contact, a tight transient, a 250-millisecond pitched body and a residual hiss. Allow overlap but duck the hiss around the transient. Print stems individually. Recombine them at reference gain to verify the delivered master is reproducible.

#### Reconstruct the acoustic event

Mark the original trigger, audible attack, body crest, early reflection and final audible tail on a timing sheet. Build a dry reference first. Choose a short source signature that remains recognizable at low volume. Create a second pass for movement, resonance or environment only where the feature benefits. Keep source identity and spatial treatment separately adjustable. Use original or authorized audio and keep unprocessed masters. Provide sample lengths, intended loop points and gain relationships with clear units.

Follow the project's existing Studio audio path. A positional sound needs a suitable world emitter or spatial parent. A nonspatial cue belongs on the appropriate local bus. Document routing from source through gain, filtering and any analyzer to the listener. Confirm that the requested signal is measurable in the chosen setup. Where runtime analysis is unavailable, bake a timestamped envelope and interpolate it from actual playback position. A muted or unloaded signal must have a coherent fallback.

Allow only a finite number of simultaneous voices. Give a new essential attack priority over a distant decorative tail, fade stolen voices quietly and avoid replaying the same take twice in a row. Keep a little headroom for overlapping events. For repeated cues measure whether the largest peak masks dialogue or obscures the next attack. Compare dry, spatialized and full-mix recordings. If the visual response has drifted, verify clock, pre-roll and asset readiness before changing the animation itself.

#### Tuning study

Make a reproducible study of a quiet detail surviving a loud second hit. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are pre-roll, transient gain, tail release. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Mute each layer in turn. Cut layers with no audible contribution. Compare the loudest overlap on headphones and small speakers and protect speech from masking.

#### Implementation and handoff

Implement the layered vfx sound pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Directional air cannon

#### Creative direction

Launch a rolling donut of compressed-looking air. Let its center stay transparent and its rim shed small spinning eddies as the ring travels.

#### Construction

Transport an orthogonal frame along the launch direction. Roll the toroidal cross section and gradually increase major radius. Check a swept segment for obstacles, flatten the near edge at impact and redirect a short fan along the surface. Cap any physical push by angle and range.

#### First experiment

Begin with a ring two studs wide and a tube radius of 0.12 studs. Over eight studs of travel, grow the main diameter while thinning the tube. Let a secondary curl fall behind one side only. Use a solid test wall at an angle to confirm the ring breaks progressively along contact.

#### Solve the moving front

Build one source record with origin, orientation, timestamp, propagation law, effective extent and an event key. Define the radius or closest approach as a function of elapsed time. Give it a finite end. For expanding effects, query candidates in a bounded region and test the interval swept by the front. For inward effects, reverse the interval test and guard the singular center. Use an assembly identity for any one-time response. Multiple visual parts of the same object should never multiply an impulse.

Sample a limited set of directions. Record a first obstruction and local surface normal per sector. Blend only between compatible hits so a foreground wall does not bridge to a far slope. Decide which energy is blocked, which decorative material turns along a boundary and which cue may still be heard. Keep gameplay influence bounded, intentional and owned by the server. If the brief calls for presentation alone, use inert visual proxies and leave physics untouched.

Build the visible front from broken expanding strips, a small number of shaped meshes and isolated flecks. Avoid implying a screen-wide refraction shader. Put the strongest contrast along a narrow front with a quieter tail. Use irregular, individually reserved silhouettes for visible fragments and vary size with material. A local response may briefly suggest impact, but never seize control of the player camera. Chart activation time by range and distinguish front travel from aftereffects.

#### Tuning study

Make a reproducible study of a lobe redirecting from a doorway. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are ring diameter, expansion speed, travel limit. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Pass the ring through a narrow doorway. Check rear-facing spectators, moving targets near the rim and the case where the muzzle begins beside a wall.

#### Implementation and handoff

Implement the directional air cannon pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Implosion and rebound

#### Creative direction

Pull surrounding dust into a tight silent center before releasing a much thinner outward rebound. Keep the inward acceleration readable at the last instant.

#### Construction

Place irregular streamers on separate approach curves. Clamp the radial speed near zero distance and remove each tip at a finite inner radius. Compress the remaining elements into a dark central pause. Release the rebound from the same timestamp with a single tapered arc and residual swirl.

#### First experiment

Try 0.42 seconds of contraction, a 70-millisecond quiet center and a 0.24-second rebound. Keep the last incoming slivers visible against the void until just before capture. Prevent them from being reused immediately by the outgoing front. Pitch the audible tail independently from the geometric reversal.

#### Solve the moving front

Build one source record with origin, orientation, timestamp, propagation law, effective extent and an event key. Define the radius or closest approach as a function of elapsed time. Give it a finite end. For expanding effects, query candidates in a bounded region and test the interval swept by the front. For inward effects, reverse the interval test and guard the singular center. Use an assembly identity for any one-time response. Multiple visual parts of the same object should never multiply an impulse.

Sample a limited set of directions. Record a first obstruction and local surface normal per sector. Blend only between compatible hits so a foreground wall does not bridge to a far slope. Decide which energy is blocked, which decorative material turns along a boundary and which cue may still be heard. Keep gameplay influence bounded, intentional and owned by the server. If the brief calls for presentation alone, use inert visual proxies and leave physics untouched.

Build the visible front from broken expanding strips, a small number of shaped meshes and isolated flecks. Avoid implying a screen-wide refraction shader. Put the strongest contrast along a narrow front with a quieter tail. Use irregular, individually reserved silhouettes for visible fragments and vary size with material. A local response may briefly suggest impact, but never seize control of the player camera. Chart activation time by range and distinguish front travel from aftereffects.

#### Tuning study

Make a reproducible study of the clean center on the last inward frame. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are capture speed, pause length, rebound radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Scrub through the pause at low speed. Fix division by zero at the center, trails crossing the origin and motion that reverses before the audience registers compression.

#### Implementation and handoff

Implement the implosion and rebound pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Resonance and room echoes

#### Creative direction

Make the room reveal its size after the source stops. Give a stone bay a clear early reflection and a deep chamber a diffuse late answer.

#### Construction

Estimate a few wall path lengths using marked room geometry. Convert excess distances to short delays and damp returns by boundary material. Keep a sparse early pattern distinct from the longer wash. Build an authored wet stem for clients where live routing is too expensive.

#### First experiment

Pick two opposite walls with a known separation. Place a listener close to one end. Compute the extra distance of each reflected path over the direct path. Convert that difference into a start-time offset. Remove the distant wall in the test fixture and verify only its corresponding early return disappears.

#### Reconstruct the acoustic event

Mark the original trigger, audible attack, body crest, early reflection and final audible tail on a timing sheet. Build a dry reference first. Choose a short source signature that remains recognizable at low volume. Create a second pass for movement, resonance or environment only where the feature benefits. Keep source identity and spatial treatment separately adjustable. Use original or authorized audio and keep unprocessed masters. Provide sample lengths, intended loop points and gain relationships with clear units.

Follow the project's existing Studio audio path. A positional sound needs a suitable world emitter or spatial parent. A nonspatial cue belongs on the appropriate local bus. Document routing from source through gain, filtering and any analyzer to the listener. Confirm that the requested signal is measurable in the chosen setup. Where runtime analysis is unavailable, bake a timestamped envelope and interpolate it from actual playback position. A muted or unloaded signal must have a coherent fallback.

Allow only a finite number of simultaneous voices. Give a new essential attack priority over a distant decorative tail, fade stolen voices quietly and avoid replaying the same take twice in a row. Keep a little headroom for overlapping events. For repeated cues measure whether the largest peak masks dialogue or obscures the next attack. Compare dry, spatialized and full-mix recordings. If the visual response has drifted, verify clock, pre-roll and asset readiness before changing the animation itself.

#### Tuning study

Make a reproducible study of a clap near a hard boundary. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are first return, damping, room transition time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Clap once near a wall, in the chamber center and outside the exit. Verify the direct transient stays stable and that tails fade naturally across room changes.

#### Implementation and handoff

Implement the resonance and room echoes pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Sonic boom front

#### Creative direction

Give a fast-moving object a trailing compression cone, a fleeting condensation collar and a delayed passing crack. Make speed legible without relying on full-screen shake.

#### Construction

Derive a visual cone angle from the chosen propagation speed and object speed only above threshold. Smooth entry near the threshold, pin the apex behind the leading edge and let released mist stay in world space. Compute passage for each listener with segment interpolation.

#### First experiment

Compare speeds at 0.95, 1.1 and 2 times the chosen propagation speed. For a straight supersonic run use a cone half-angle derived from arcsine of wave speed divided by travel speed. Keep a visual fade band near one and avoid evaluating the expression below its valid range.

#### Solve the moving front

Build one source record with origin, orientation, timestamp, propagation law, effective extent and an event key. Define the radius or closest approach as a function of elapsed time. Give it a finite end. For expanding effects, query candidates in a bounded region and test the interval swept by the front. For inward effects, reverse the interval test and guard the singular center. Use an assembly identity for any one-time response. Multiple visual parts of the same object should never multiply an impulse.

Sample a limited set of directions. Record a first obstruction and local surface normal per sector. Blend only between compatible hits so a foreground wall does not bridge to a far slope. Decide which energy is blocked, which decorative material turns along a boundary and which cue may still be heard. Keep gameplay influence bounded, intentional and owned by the server. If the brief calls for presentation alone, use inert visual proxies and leave physics untouched.

Build the visible front from broken expanding strips, a small number of shaped meshes and isolated flecks. Avoid implying a screen-wide refraction shader. Put the strongest contrast along a narrow front with a quieter tail. Use irregular, individually reserved silhouettes for visible fragments and vary size with material. A local response may briefly suggest impact, but never seize control of the player camera. Chart activation time by range and distinguish front travel from aftereffects.

#### Tuning study

Make a reproducible study of a flyby during acceleration. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are threshold speed, cone length, wake decay. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Synchronize what reaches the player

Choose one authoritative start time for the event and write down which features are local presentation. Give a source a stable identity, scale and lifetime. A late update should reconstruct its current stage or expire it cleanly. Preserve the separation between predictive local feedback and any confirmed world consequence. Draw a simple timing table with rows for the source, a nearby observer, an observer behind cover and one at the edge of range.

Give the intended listener a readable cue in a busy multiplayer scene. Keep motion and sound intensity independently controllable. Provide a quiet or motion-reduced alternative that preserves critical timing and a non-audio indication for any information required to play. Avoid escalating the mix or continuously flashing the screen to make a stronger impression. Build contrast through silence, negative space and a deliberate release.

Run a repeated trigger test, including events started on the same tick from different sources. Track peak concurrent voices, active visual controllers, late arrivals and allocations. Decide which secondary tails can be thinned. Keep priority tied to relevance and distance. Show that all scheduled work and temporary world objects go away after the longest permitted tail.

#### Acceptance shot

Cross the threshold repeatedly, bank tightly and stop. Check for backward collars, duplicate cracks and a cone that persists after the source slows.

#### Implementation and handoff

Implement the sonic boom front pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

