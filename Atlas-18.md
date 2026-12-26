# Wind physics

## Prompt 1

### Spatial wind field

#### Creative direction

Give the scene one weather system you can track from a distant treeline through loose leaves to cloth on the player. A gust should reach separated objects in a visible order.

#### Construction

Define a prevailing vector, broad fronts traveling along its axis and smaller eddies sampled from world position and time. Expose a velocity sampler in studs per second. Use GlobalWind for the shared component where appropriate. Layer local fields only on systems that can consume them and account for engine drag already applied.

#### First experiment

Send a front at 12 studs per second through three poles spaced six studs apart along its path. The arrival should advance by roughly half a second per pole. Turn the row across the wind so all three see the main crest together. Let only the small eddies differ.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a gust crossing three reference points. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are front speed, gust width, curl strength. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Plant flags at three distances and plot arrival time. Rotate the prevailing wind through calm without dividing by zero or snapping phase. Compare a stationary viewer with one chasing a gust.

#### Implementation and handoff

Implement the spatial wind field pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Tree canopy bending

#### Creative direction

Make the crown yield before the trunk finishes moving. Keep rooted bark almost fixed, large limbs slow and the smallest exposed leaves restless.

#### Construction

Assign stiffness by branch radius and normalized path length. Filter gusts at the trunk, propagate residual motion outward and shorten the response time at the tips. Use local bend limits and apply transforms relative to the bind pose. Let shaded inner branches receive less motion.

#### First experiment

Use an initial 0.7-second response for the trunk, 0.35 for major limbs and 0.12 for leaf groups. Compare the first change of direction after a gust. Let the trunk carry a faint residual sway after the leaf flutter settles. Keep the branch junction planted while the tip moves.

#### Propagate a load through the rig

Mark the fixed region, a flexible middle span and the free edge. Record the undeformed pose in local space. Draw stiffness, effective mass and damping along the span as three curves. Never vary stiffness so aggressively that neighboring control points appear disconnected. Use a few well-placed controls for primary movement and put the higher frequency detail at visible edges.

Project local wind relative to the moving element. Convert the resulting load into a bounded target bend, then use a time-based damped response. For a chain, transport the parent orientation first and compute the child's additional displacement in its own basis. Account for the motion passed down from the parent before adding secondary oscillation. Apply offsets to a stable reference pose on every update. A constant input should settle into a stable deflection without accumulating rotation forever.

Keep a test function that injects a single gust followed by still air. Measure tip travel, time to peak and number of visible rebounds. Compare the result with a sequence of smaller gusts traveling across the rig. Apply local length limits or collision proxies where a span could invert. When the player moves away, blend to a reduced set of controls with the same low-frequency motion. Reinitialize velocities after a discontinuous position change to keep the rig from exploding on the next update.

#### Tuning study

Make a reproducible study of a crown recovering behind the main front. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are trunk stiffness, branch lag, tip amplitude. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Run a single strong gust through a grove, then pause. Verify the same front travels across trees while neighboring crowns recover at different frequencies without shearing bark.

#### Implementation and handoff

Implement the tree canopy bending pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Cloth in crosswind

#### Creative direction

Make a flag fill, develop a diagonal traveling fold, then briefly wrap toward its pole during a reversal. Keep the stitched edge taut.

#### Construction

Start from a sparse pinned grid. Estimate relative air velocity per patch and apply pressure according to signed normal flow and area. Limit edge extension with bounded constraint iterations. Transfer selected points to a supported bone rig. Add a coarse pole contact volume and a weighted free hem.

#### First experiment

Begin with a 9-by-5 control grid. Hold two leading corners and soften the rest of the leading edge only where lashings permit. Test four constraint iterations under steady flow, then a reversal. Increase resolution only where an important fold disappears, keeping the cloth's total mass consistent.

#### Propagate a load through the rig

Mark the fixed region, a flexible middle span and the free edge. Record the undeformed pose in local space. Draw stiffness, effective mass and damping along the span as three curves. Never vary stiffness so aggressively that neighboring control points appear disconnected. Use a few well-placed controls for primary movement and put the higher frequency detail at visible edges.

Project local wind relative to the moving element. Convert the resulting load into a bounded target bend, then use a time-based damped response. For a chain, transport the parent orientation first and compute the child's additional displacement in its own basis. Account for the motion passed down from the parent before adding secondary oscillation. Apply offsets to a stable reference pose on every update. A constant input should settle into a stable deflection without accumulating rotation forever.

Keep a test function that injects a single gust followed by still air. Measure tip travel, time to peak and number of visible rebounds. Compare the result with a sequence of smaller gusts traveling across the rig. Apply local length limits or collision proxies where a span could invert. When the player moves away, blend to a reduced set of controls with the same low-frequency motion. Reinitialize velocities after a discontinuous position change to keep the rig from exploding on the next update.

#### Tuning study

Make a reproducible study of a diagonal fold traveling from pole to hem. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are pin spacing, area loading, damping. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Reverse the wind abruptly, then drop it to zero. Record maximum stretch and damping. Reject jitter at pins and folds passing through the pole on slow clients.

#### Implementation and handoff

Implement the cloth in crosswind pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Shelter and lee vortices

#### Creative direction

Create a readable wind shadow behind a building. Split approaching air around the corners, accelerate the flanks and let a quieter rotating pocket form downwind.

#### Construction

Cache upwind visibility on a coarse grid. Estimate distance from the nearest exposed corner. Blend a decaying transverse curl into the sheltered region and taper toward the roof height. Update only affected cells when large doors move. Interpolate continuously across cell edges.

#### First experiment

Place a six-stud-wide obstacle in a steady input. Probe a line at one, two and four widths downstream. Compare velocity at the center to the two exposed corners. Flip the obstacle through 45 degrees and inspect whether the wake follows the new silhouette at coarse grid resolution.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a ribbon wrapping around a sheltered corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are wake length, exposure fraction, grid spacing. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Release light ribbons on both sides of a corner. Confirm they bend into the wake without crossing the wall and that the pocket relocates after a wind shift.

#### Implementation and handoff

Implement the shelter and lee vortices pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Crosswind vehicle response

#### Creative direction

Make a tall vehicle need a slight correction when it leaves bridge cover. Give a low coupe a smaller and shorter disturbance.

#### Construction

Compute relative wind at the body, decompose onto local axes and use signed quadratic side drag with an exposed-area coefficient. Place the center of pressure deliberately relative to mass. Cap lateral force and moment independently. Feed a separate fine response to mirrors and airborne road grit.

#### First experiment

Use a bridge test with one open gap between two walls. Run it at 20 and 40 studs per second with fixed crosswind. Plot side slip and body roll separately. Verify the response changes with exposure duration and relative wind, and release the force promptly when the vehicle regains cover.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a tall van leaving an overpass. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are side area, pressure offset, force cap. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Run the same gust with a parked vehicle, two speeds and reversed heading. Compare yaw, recovery and tire contact. Remove oscillation caused by a sign error or duplicate force.

#### Implementation and handoff

Implement the crosswind vehicle response pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Grass wake interaction

#### Creative direction

Sweep broad waves across grass while a runner cuts a narrower track through them. Let flattened patches rebound from the outside inward.

#### Construction

Build tuft clusters with rooted bases and varied blade heights. Sample prevailing wind per patch and add a bounded field of recent moving capsules. Bend away from the nearest segment and recover with a slower time constant near the centerline. Separate authored meshes from native grass behavior.

#### First experiment

Try patch centers two studs apart with a narrower 0.8-stud interaction radius around the foot path. Ensure local deformation can cross a patch boundary without waiting for the next center to activate. Test a 0.5-second recovery at the edges and a slower one on the flattened centerline.

#### Propagate a load through the rig

Mark the fixed region, a flexible middle span and the free edge. Record the undeformed pose in local space. Draw stiffness, effective mass and damping along the span as three curves. Never vary stiffness so aggressively that neighboring control points appear disconnected. Use a few well-placed controls for primary movement and put the higher frequency detail at visible edges.

Project local wind relative to the moving element. Convert the resulting load into a bounded target bend, then use a time-based damped response. For a chain, transport the parent orientation first and compute the child's additional displacement in its own basis. Account for the motion passed down from the parent before adding secondary oscillation. Apply offsets to a stable reference pose on every update. A constant input should settle into a stable deflection without accumulating rotation forever.

Keep a test function that injects a single gust followed by still air. Measure tip travel, time to peak and number of visible rebounds. Compare the result with a sequence of smaller gusts traveling across the rig. Apply local length limits or collision proxies where a span could invert. When the player moves away, blend to a reduced set of controls with the same low-frequency motion. Reinitialize velocities after a discontinuous position change to keep the rig from exploding on the next update.

#### Tuning study

Make a reproducible study of a path closing after a fast turn. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are blade stiffness, track radius, return time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Sprint in a figure eight and then crouch. Check for a permanent crease, motion on buried roots and a hard circle marking the interaction radius.

#### Implementation and handoff

Implement the grass wake interaction pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Tornado debris lift

#### Creative direction

Show a rotating column gathering loose debris near the ground and shedding it at different heights. Leave a patchy, readable hollow core.

#### Construction

Resolve velocity into inward, tangential and upward components. Use a finite core radius to prevent extreme center speeds. Vary lift by projected area and mass. Release heavy fragments low, keep flat scraps aloft longer and bias the upper column downwind. Restrict physical response to designated props.

#### First experiment

Mark radii at half, one and three times the core size. Use a rising tangential response inside the core and a decaying response outside. Show continuity at the join. Start a heavy test piece at each radius to distinguish insufficient lift from lack of transport toward the center.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a heavy fragment escaping low. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are core radius, tangential speed, lift ceiling. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Pass a lightweight marker through the axis and across the outer falloff. Check for sudden reversals, infinite speeds and permanently captured pieces when the storm dissolves.

#### Implementation and handoff

Implement the tornado debris lift pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Wind-driven rain

#### Creative direction

Make rain bend in gusts, straighten in calm air and fall in a sheltered curtain downstream of a roof. Keep large drops more ballistic than mist.

#### Construction

Resolve drop speed toward wind with a size-dependent response time. Stagger changes across altitude bands. Sample overhead clearance and intercept prominent paths at roofs. Use separate edge runoff where direct rain is blocked. Orient streaks to the observed motion including camera travel.

#### First experiment

Apply a 90-degree wind change over one second. Let fine droplets turn much sooner than heavy streaks. Use an awning with a visible drip edge. Check that the last two inches of the visual streak disappear at the measured hit and that released runoff has its own initial velocity.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a roof edge in crosswind. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are wind response, fall speed, cover radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Move from outdoors to a covered deck while looking sideways. Remove rain crossing ceilings, sudden changes of angle at the screen edge and spray drifting upwind.

#### Implementation and handoff

Implement the wind-driven rain pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Wingtip airflow

#### Creative direction

Let an extended wing twist under load, fan its longest feathers during braking and shed a pair of counter-rotating trails in wet air.

#### Construction

Sample relative flow at root, midspan and tip. Convert load into capped feather pitch with progressively longer phase lag. Spawn thin wake segments only above a load and humidity threshold. Transfer released points to world space and let the pair broaden and descend.

#### First experiment

Record one bank at moderate load and another with a sharper direction change. Mark three samples per wing. Start trailing rotation at the tips about 0.08 seconds behind the load peak. Show the opposite curl sign in the paired vortices and gradually let them spread under the prevailing air.

#### Propagate a load through the rig

Mark the fixed region, a flexible middle span and the free edge. Record the undeformed pose in local space. Draw stiffness, effective mass and damping along the span as three curves. Never vary stiffness so aggressively that neighboring control points appear disconnected. Use a few well-placed controls for primary movement and put the higher frequency detail at visible edges.

Project local wind relative to the moving element. Convert the resulting load into a bounded target bend, then use a time-based damped response. For a chain, transport the parent orientation first and compute the child's additional displacement in its own basis. Account for the motion passed down from the parent before adding secondary oscillation. Apply offsets to a stable reference pose on every update. A constant input should settle into a stable deflection without accumulating rotation forever.

Keep a test function that injects a single gust followed by still air. Measure tip travel, time to peak and number of visible rebounds. Compare the result with a sequence of smaller gusts traveling across the rig. Apply local length limits or collision proxies where a span could invert. When the player moves away, blend to a reduced set of controls with the same low-frequency motion. Reinitialize velocities after a discontinuous position change to keep the rig from exploding on the next update.

#### Tuning study

Make a reproducible study of the outside tip of a banking wing. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are load threshold, twist angle, wake separation. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Bank rapidly, fold one wing and land. Check that old wake segments stay behind, the correct side compresses and no trail bridges across a teleport.

#### Implementation and handoff

Implement the wingtip airflow pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Rotor downwash

#### Creative direction

Push a column of air down onto the surface and redirect it into a sweeping skirt of disturbed material. Differentiate grass, dust, water and loose paper by response time.

#### Construction

Cast several probes around a rotor disc. Weight surface response by height, speed and angle to the rotor. Blend the downward flow into outward ground tangents at nearby hits. Offset the center under forward motion. Fade blocked sectors and delay the heaviest response until spool-up.

#### First experiment

Compare hover heights at half, one and two disc diameters. Track the radius of the first disturbed grass and the last visible dry grit. As height increases, spread the influence while reducing intensity. Test over a stepped surface where each radial sector must find its own receiving plane.

#### Build the vector field

Define how local air velocity is sampled at a world position and time. Store direction as a vector instead of interpolating across a wrapped compass angle. Keep a stable fallback direction near zero speed. A broad gust can use a phase based on projected distance minus propagation speed times time. Add a smooth arrival, a shorter turbulent crest and a slower decay. Smaller disturbances must share enough neighborhood motion that a viewer can follow the air through space.

For a moving receiver subtract its point velocity from local air velocity before determining pressure. Use a signed projected speed along each relevant axis. An area-scaled quadratic response is a useful starting model if units and caps are documented. Estimate coefficients with a controlled test object rather than assuming real-world density works directly in game units. Decide whether the force acts at the center of mass or an offset center of pressure. Check unexpected torque with a visible lever arm and a direction arrow.

Where physical response belongs, choose an appropriate supported force mechanism and update it at a simulation cadence. Where only a visual cue belongs, consume the same sampled velocity in a client controller. Keep a map of shelters and exposed regions at the scale that matters for the shot. Interpolate across cell boundaries, throttle expensive probes, and preserve a shared large-scale phase even when a distant client disables small eddies.

#### Tuning study

Make a reproducible study of a rotor crossing from dirt to water. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are disc radius, ground distance, spool-up delay. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Connect the scene without double forces

Choose one owner for global weather and separate it from per-region influences. Document whether each receiver uses native wind behavior, a custom force, a visual pose or a mix with clearly separated responsibilities. Preserve prior environment settings. Never assume changing Workspace.GlobalWind will automatically move every mesh and assembly. Check the active setup per receiver. For a ParticleEmitter that should follow wind, verify its drag configuration, WindAffectsDrag and the result in the target Studio version.

Stage a test lane with an open area, a narrow passage and a solid shelter. Add lightweight direction markers and one stationary reference. Start with no wind, run a steady input, inject one traveling front and then return to stillness. Record a sample at each location and explain the measured differences. Test both a moving and a stationary observer.

Share coarse samples among nearby receivers. Stagger expensive environmental probes and keep response curves continuous between updates. Deactivate distant fine detail without resetting the phase of the broad gust. Measure worst-case receiver counts and time per update. Ensure an object leaving its region or returning to a pool loses the old force, attachment or pose influence and can re-enter safely.

#### Acceptance shot

Hover over a shoreline and lift away. Mark where the skirt changes medium. Fix any ring hanging in midair or dust continuing at full intensity with the rotor stopped.

#### Implementation and handoff

Implement the rotor downwash pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

