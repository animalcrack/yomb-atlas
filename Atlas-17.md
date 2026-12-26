# Water & oceans

## Prompt 1

### Ocean wave physics

#### Creative direction

Make a rolling body of water support convincing motion. Give the swell a long shoulder, a short crest and a crosswind ripple that never pitches a boat like a second storm.

#### Construction

Define three directional components with different wavelengths and a shared world origin. Derive angular frequency from length and the chosen simulation gravity. Bound summed steepness to prevent folding. For horizontal displacement, solve back toward the undisturbed coordinate when querying height at a fixed world point. Expose position, normal and velocity from one sampler.

#### First experiment

Try component wavelengths of 40, 17 and 6 studs with unequal directions. Use k = 2π divided by wavelength, angular frequency equal to the square root of gravity times k for a deep-water starting point and a modest total steepness. Plot a ten-second height trace before adding any decorative normals.

#### Implement a stable water solver

Write down the domain, unit scale, boundary behavior and the quantities that must remain bounded or conserved. Establish a still-water reference with every external input turned off. Specify the sign convention for vertical position and what a sample outside the valid region returns. Separate a pure sampling function from objects that receive forces. Give the function explicit position and time inputs so a recorded crossing can be replayed without the render loop.

Decide whether native Terrain water already supplies the required response. When adding a custom solution, identify what it replaces or augments and avoid two independent buoyancy or drag models acting on the same motion. Use a fixed integration step or an analytic solution with explicit elapsed time. Bound catch-up work and handle a long stall without applying the entire missing interval as one force spike. Apply continuous force through an appropriate simulation path. Treat an impulse as a one-time event. Keep physical force and visual displacement separately inspectable.

Construct a sparse visualizer with arrows for flow, points for contact and a short strip chart of the key state. Compare at rest, under a constant drive and after the drive is removed. Watch for positive feedback, discontinuities across tiles and visible disagreement between where a player sees water and where the simulation responds. Record an acceptable error in studs for the target camera and use that to choose the cheapest stable sampling density.

#### Tuning study

Make a reproducible study of a floating marker at a patch boundary. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are swell length, directional spread, steepness. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Follow a buoy through four crests and draw its sampled contact. Check tile edges, clock corrections and low frame rates for phase drift or double speed.

#### Implementation and handoff

Implement the ocean wave physics pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Water surface textures

#### Creative direction

Give the near surface a fine wind comb, larger overlapping ripple cells and a calm lee beneath structures. Even a still frame should show depth beneath the highlights.

#### Construction

For native water, compose color, transparency, reflectance and wave controls with the bottom material. For a custom skin, author two seamless height families at unequal scales, combine slopes and bake an OpenGL normal set. Use supported geometry or prebuilt visual states for movement. Avoid implying native Terrain accepts a custom normal input.

#### First experiment

Author one representative 8-stud water patch. Try six broad ripples across it with a second comb at an oblique angle. At four times the viewing distance the secondary comb should merge into a continuous highlight. Remove persistent white scratches that remain visible after the reflected sky changes.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of a submerged checker stone at grazing angle. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are ripple spacing, surface roughness, bottom visibility. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Test a shallow shelf at noon, dusk and a grazing camera angle. If streaks freeze to the viewer, move their reference into surface space. Keep the horizon free of aliasing.

#### Implementation and handoff

Implement the water surface textures pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Flow map distortion

#### Creative direction

Make current bend around a boulder, accelerate through a neck and curl back into an eddy. Keep a quiet wedge immediately behind the obstacle.

#### Construction

Paint horizontal flow directions and scalar speed in an offline field. Trace streamlines from evenly spaced upstream seeds. Bake two offset advection phases into an animation or map curves onto scrolling Beam strips. Cross-fade their reset away from the obstacle. Drive nearby foam from the same routes.

#### First experiment

Paint a known test vector pointing right, confirm the decoded downstream direction and add a second pointing uphill in texture space to catch a flipped axis. Test two advection layers offset by half a loop. Mark the time at which the visible surface becomes most stretched and shorten travel there.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of an eddy behind a split stream. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are current speed, curl radius, reset phase. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Float a marker through the bend. It should agree with the bright streaks. Inspect the loop boundary for stretching and inward motion through solid stone.

#### Implementation and handoff

Implement the flow map distortion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Shallow water caustics

#### Creative direction

Paint the riverbed with moving nets of concentrated light. Keep the brightest nodes on sunlit sand, with broader softer traces on deeper stone.

#### Construction

Refract a parallel bundle through an offline rippled height field onto a receiver grid. Accumulate density and soften hot singularities. Bake a seamless sequence. Fit fragments to real submerged receivers, mask occluded patches and phase-offset adjacent shallows without opening seams.

#### First experiment

Begin with one patterned patch roughly twice the diameter of the receiver, so a small drift cannot expose an edge. Compare light concentration on a shallow step, a deep step and an upright post. Break up the network in deeper water and check that posts retain a continuous waterline.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of a sand ripple passing under a dock shadow. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are focus distance, cell spacing, pattern contrast. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Freeze the sun, move the waves and then close a roof over the pool. Caustics must fade in shade and end at the waterline without climbing dry walls.

#### Implementation and handoff

Implement the shallow water caustics pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Planar reflection illusion

#### Creative direction

Make tall shoreline shapes anchor to the waterline. Keep the strongest reflected landmark beneath its source and break it into horizontal streaks where the surface roughens.

#### Construction

Compare native water against a controlled scenic approximation. For a fixed hero vista bake a vertically mirrored shoreline mask, narrow it near occlusion and split into tapered disturbed bands. Blend out the baked layer as the camera leaves its designed angle. Document which moving objects cannot appear.

#### First experiment

Use a tall striped pole as the test landmark. Begin fading the scenic substitute around 12 degrees off its authored camera axis and finish before the apparent pole separates from its base. Repeat at two elevations and document the useful range where the illusion is convincing.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of a tall mast touching its broken reflection. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are view-angle limit, band width, reflection falloff. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Walk sideways beyond the shot and raise the camera. Remove doubled horizons, reflected undersides and any apparently intact object floating below the surface.

#### Implementation and handoff

Implement the planar reflection illusion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Bioluminescent wakes

#### Creative direction

Leave dark water almost untouched until a disturbance wakes thousands of tiny blue organisms. Let the wake brighten a beat after contact and dim in broken curls.

#### Construction

Emit world-space samples from submerged contact edges, weight by relative water speed and merge close samples into cells. Give cells a fast rise, drifting core and long low tail. Split a few hooked leading flecks into distinct smaller contours. Preserve gaps behind the moving object.

#### First experiment

For a medium-speed hull try an 80-millisecond delay, a 0.25-second bright bloom and a 2.8-second fade. Leave a darker seam between port and starboard. At idle keep only contact specks. Use the half-faded trail to reveal the curve of a turn after the hull has passed.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of a wake slowly dying after a sharp turn. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are onset lag, disturbance threshold, decay time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Stop, reverse through the trail and beach the craft. Watch for movement attached to the hull after release, infinite accumulation and luminous deposits on sand.

#### Implementation and handoff

Implement the bioluminescent wakes pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Boat buoyancy and trim

#### Creative direction

Make a floating hull settle naturally under asymmetrical weight. Pitch into long waves and recover slowly from a beam impact without a rigid upright correction.

#### Construction

Place paired samples near bow, stern and beam. Estimate submerged volume from local draft and hull section, then apply upward forces at weighted sample locations. Damp using point velocity relative to water. Calibrate total support against assembly weight at the intended still-water line. Account for native buoyancy first.

#### First experiment

Try six force points with the hull initially stationary. Divide the target supporting weight among the points by represented area. Shift a test load equal to 10% of the assembly mass toward one side. Compare roll angle before and after doubling the damping. Damping should change recovery more than final trim.

#### Implement a stable water solver

Write down the domain, unit scale, boundary behavior and the quantities that must remain bounded or conserved. Establish a still-water reference with every external input turned off. Specify the sign convention for vertical position and what a sample outside the valid region returns. Separate a pure sampling function from objects that receive forces. Give the function explicit position and time inputs so a recorded crossing can be replayed without the render loop.

Decide whether native Terrain water already supplies the required response. When adding a custom solution, identify what it replaces or augments and avoid two independent buoyancy or drag models acting on the same motion. Use a fixed integration step or an analytic solution with explicit elapsed time. Bound catch-up work and handle a long stall without applying the entire missing interval as one force spike. Apply continuous force through an appropriate simulation path. Treat an impulse as a one-time event. Keep physical force and visual displacement separately inspectable.

Construct a sparse visualizer with arrows for flow, points for contact and a short strip chart of the key state. Compare at rest, under a constant drive and after the drive is removed. Watch for positive feedback, discontinuities across tiles and visible disagreement between where a player sees water and where the simulation responds. Record an acceptable error in studs for the target camera and use that to choose the cheapest stable sampling density.

#### Tuning study

Make a reproducible study of a floating platform with one loaded corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are draft, sample spacing, damping. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Move cargo from port to starboard, unload it and record heel recovery. Plot overshoot and check that a single submerged sample cannot launch the boat.

#### Implementation and handoff

Implement the boat buoyancy and trim pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### River current forces

#### Creative direction

Let a swimmer paddle across a current, drift downstream when idle and find a calm pocket behind a pier. Keep lateral control discoverable.

#### Construction

Construct a continuous centerline with bank distances and downstream speed curves. Blend overlapping channel tangents near confluences. Attenuate flow behind obstacles and near the bed. Apply capped acceleration toward local flow only to the submerged fraction, accounting for existing character motion.

#### First experiment

Set a gentle 3-stud-per-second lane beside an 8-stud-per-second neck. Track sideways displacement over a five-second crossing. Add a floating log with two separated force samples. Its nose should start turning before the rear enters the faster current, without a sudden jump in speed.

#### Implement a stable water solver

Write down the domain, unit scale, boundary behavior and the quantities that must remain bounded or conserved. Establish a still-water reference with every external input turned off. Specify the sign convention for vertical position and what a sample outside the valid region returns. Separate a pure sampling function from objects that receive forces. Give the function explicit position and time inputs so a recorded crossing can be replayed without the render loop.

Decide whether native Terrain water already supplies the required response. When adding a custom solution, identify what it replaces or augments and avoid two independent buoyancy or drag models acting on the same motion. Use a fixed integration step or an analytic solution with explicit elapsed time. Bound catch-up work and handle a long stall without applying the entire missing interval as one force spike. Apply continuous force through an appropriate simulation path. Treat an impulse as a one-time event. Keep physical force and visual displacement separately inspectable.

Construct a sparse visualizer with arrows for flow, points for contact and a short strip chart of the key state. Compare at rest, under a constant drive and after the drive is removed. Watch for positive feedback, discontinuities across tiles and visible disagreement between where a player sees water and where the simulation responds. Record an acceptable error in studs for the target camera and use that to choose the cheapest stable sampling density.

#### Tuning study

Make a reproducible study of a swimmer crossing a sheltered channel. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are flow gradient, entry depth, drag coefficient. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Release identical floating markers at the center and both banks. Test a player jumping clear at the fastest point. No force should follow them onto dry ground.

#### Implementation and handoff

Implement the river current forces pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Breaking shoreline foam

#### Creative direction

Stage a wave that shoals, folds, spreads in a ragged sheet and drains through channels in the beach. Retain a thin damp line above the retreat.

#### Construction

Mark beach transects with different slopes. Delay arrival along the coast, shorten the front on steeper sections and curl the lip at local break depth. Leave isolated lace pockets behind rocks. Reuse the previous high-water contour to place a fading damp band.

#### First experiment

Mark the highest wet line at three points along shore. Let the crest take roughly 1.2 seconds to spread and twice as long to retreat. Offset neighboring arrival by a small fraction of the rise. Leave scattered foam islands where drainage slows and pull thin strands into low channels.

#### Follow the water through contact

Build one contact record with position, normal, tangent, local depth, relative velocity, source width, time and a stable variation seed. Use it to coordinate the displaced shape, secondary spray and fading residue. Keep collision queries separate from the cosmetic drawing code. Water level can come from a designated surface sampler or an explicit authored boundary. Never assume every horizontal plane near the player is water.

Stage a broad readable silhouette before using fine spray. Let the rim travel continuously even if its foam pattern is replaced. Keep the dense root close to the surface and the highest detached droplets comparatively rare. Use a lobed mesh or a curved strip for a coherent front and small masked elements for disconnected texture. Give every prominent suspended fragment its own contour from a nonrepeating set, vary its scale and release it to world motion once detached. A narrow shadow or dark gap under the brightest edge can make the crest read without overexposure.

Estimate how much of the frame is covered by stacked transparency from a low angle. Collapse distant droplets into the larger silhouette first. Break a straight band with a few persistent islands that drain away at different rates. Check the leading edge against hard shores, moving hulls and very shallow water. When contact ends, close the source while allowing its existing tail to finish naturally.

#### Tuning study

Make a reproducible study of a retreating sheet around a rock. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are run-up length, lace scale, drain time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Follow the same crest from cliff view to knee height. Prevent foam advancing uphill past the crest or reversing as an intact white stripe.

#### Implementation and handoff

Implement the breaking shoreline foam pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Waterfall impact basin

#### Creative direction

Divide a falling sheet into a dense core, torn ribbons and a plunge that churns outward. Show rock contact redirecting part of the flow.

#### Construction

Trace ballistic samples from uneven lip heights and stagger exit speeds. Thin the ribbons as they accelerate. At each receiver place a depressed dark center, a rolling foam collar and a spray fan aligned to the local normal. Keep the outer plume drifting far slower than the falling core.

#### First experiment

Start a strand with known horizontal speed at the lip and estimate flight time from drop height and the chosen acceleration. Place one bright marker at the predicted landing point. Move the exit speed up 20% and verify the impact moves downstream. Bind plume arrival to that measured flight interval.

#### Follow the water through contact

Build one contact record with position, normal, tangent, local depth, relative velocity, source width, time and a stable variation seed. Use it to coordinate the displaced shape, secondary spray and fading residue. Keep collision queries separate from the cosmetic drawing code. Water level can come from a designated surface sampler or an explicit authored boundary. Never assume every horizontal plane near the player is water.

Stage a broad readable silhouette before using fine spray. Let the rim travel continuously even if its foam pattern is replaced. Keep the dense root close to the surface and the highest detached droplets comparatively rare. Use a lobed mesh or a curved strip for a coherent front and small masked elements for disconnected texture. Give every prominent suspended fragment its own contour from a nonrepeating set, vary its scale and release it to world motion once detached. A narrow shadow or dark gap under the brightest edge can make the crest read without overexposure.

Estimate how much of the frame is covered by stacked transparency from a low angle. Collapse distant droplets into the larger silhouette first. Break a straight band with a few persistent islands that drain away at different rates. Check the leading edge against hard shores, moving hulls and very shallow water. When contact ends, close the source while allowing its existing tail to finish naturally.

#### Tuning study

Make a reproducible study of the last ribbon hitting after flow stops. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are lip width, exit speed, spray height. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Reduce flow to a trickle and restore it. Check that the bottom reacts after travel time and spray cannot climb back into the lip.

#### Implementation and handoff

Implement the waterfall impact basin pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### Rain ripple interference

#### Creative direction

Make a pond record a storm through tiny ring intersections, brief crowns and rare heavier impacts from leaves. Preserve patches of smooth reflection.

#### Construction

Seed impacts per visible patch, accounting for roof cover. Each sample drives a fast rim, a weaker secondary ring and a subtle center dimming. Use a bounded local height grid or authored ring meshes with fading edges. Give leaf drips a different interval distribution.

#### First experiment

Study a square patch with two drops 1.5 studs apart and a third delayed by 0.18 seconds. Observe whether rings actually interfere or simply overlap. Label an overlay approximation honestly. Keep a grid solver within a stable wave-speed to cell-size ratio and show decay after input stops.

#### Follow the water through contact

Build one contact record with position, normal, tangent, local depth, relative velocity, source width, time and a stable variation seed. Use it to coordinate the displaced shape, secondary spray and fading residue. Keep collision queries separate from the cosmetic drawing code. Water level can come from a designated surface sampler or an explicit authored boundary. Never assume every horizontal plane near the player is water.

Stage a broad readable silhouette before using fine spray. Let the rim travel continuously even if its foam pattern is replaced. Keep the dense root close to the surface and the highest detached droplets comparatively rare. Use a lobed mesh or a curved strip for a coherent front and small masked elements for disconnected texture. Give every prominent suspended fragment its own contour from a nonrepeating set, vary its scale and release it to world motion once detached. A narrow shadow or dark gap under the brightest edge can make the crest read without overexposure.

Estimate how much of the frame is covered by stacked transparency from a low angle. Collapse distant droplets into the larger silhouette first. Break a straight band with a few persistent islands that drain away at different rates. Check the leading edge against hard shores, moving hulls and very shallow water. When contact ends, close the source while allowing its existing tail to finish naturally.

#### Tuning study

Make a reproducible study of a leaf drip interrupting a fine shower. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are drop density, ring speed, damping. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Stop rainfall instantly. Existing waves should continue to decay. Count active rings near the camera and test a full roof moving across the pond.

#### Implementation and handoff

Implement the rain ripple interference pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Flood rise and drainage

#### Creative direction

Make connected spaces fill at different rates. Let water reach a sill, spill through an opening and equalize between rooms while upper balconies stay dry.

#### Construction

Represent rooms with height-to-volume curves. Calculate signed transfer from head difference and opening area. Limit outflow to available volume, update all transfers from the previous state, then invert volume to level. Use client surface tiles aligned to the resulting heights.

#### First experiment

Use two equal tanks of floor area 100 square studs with unequal starting depths of 2 and 6 studs. Open a floor-level connection with no external flow. Both should converge toward 4 studs. Repeat with a raised sill to verify transfer stops at the physically accessible threshold.

#### Implement a stable water solver

Write down the domain, unit scale, boundary behavior and the quantities that must remain bounded or conserved. Establish a still-water reference with every external input turned off. Specify the sign convention for vertical position and what a sample outside the valid region returns. Separate a pure sampling function from objects that receive forces. Give the function explicit position and time inputs so a recorded crossing can be replayed without the render loop.

Decide whether native Terrain water already supplies the required response. When adding a custom solution, identify what it replaces or augments and avoid two independent buoyancy or drag models acting on the same motion. Use a fixed integration step or an analytic solution with explicit elapsed time. Bound catch-up work and handle a long stall without applying the entire missing interval as one force spike. Apply continuous force through an appropriate simulation path. Treat an impulse as a one-time event. Keep physical force and visual displacement separately inspectable.

Construct a sparse visualizer with arrows for flow, points for contact and a short strip chart of the key state. Compare at rest, under a constant drive and after the drive is removed. Watch for positive feedback, discontinuities across tiles and visible disagreement between where a player sees water and where the simulation responds. Record an acceptable error in studs for the target camera and use that to choose the cheapest stable sampling density.

#### Tuning study

Make a reproducible study of an outlet closing while two levels equalize. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are opening area, head difference, integration interval. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Close a gate halfway through filling. Track the total volume across rooms, sources and drains. Test a near-empty cell with two outlets and a long simulation step.

#### Implementation and handoff

Implement the flood rise and drainage pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Water entry crowns

#### Creative direction

Turn one object crossing the surface into a cavity, a crenellated crown and a delayed returning jet. Shape the splash around the contact footprint.

#### Construction

Resolve normal and tangential entry speed against the moving surface. Stretch the leading rim downrange, shorten the trailing wall and delay collapse by cavity scale. Emit separate large clear lobes and smaller torn beads from selected peaks. Sample once per crossing with hysteresis.

#### First experiment

Test a round contact shape one stud across. Shape the first rim with seven unequal lobes and let just three throw distinct droplets. Compare a vertical impact against the same speed at an oblique angle. Use a shorter near-side lip and a longer forward plume where momentum carries the water.

#### Follow the water through contact

Build one contact record with position, normal, tangent, local depth, relative velocity, source width, time and a stable variation seed. Use it to coordinate the displaced shape, secondary spray and fading residue. Keep collision queries separate from the cosmetic drawing code. Water level can come from a designated surface sampler or an explicit authored boundary. Never assume every horizontal plane near the player is water.

Stage a broad readable silhouette before using fine spray. Let the rim travel continuously even if its foam pattern is replaced. Keep the dense root close to the surface and the highest detached droplets comparatively rare. Use a lobed mesh or a curved strip for a coherent front and small masked elements for disconnected texture. Give every prominent suspended fragment its own contour from a nonrepeating set, vary its scale and release it to world motion once detached. A narrow shadow or dark gap under the brightest edge can make the crest read without overexposure.

Estimate how much of the frame is covered by stacked transparency from a low angle. Collapse distant droplets into the larger silhouette first. Break a straight band with a few persistent islands that drain away at different rates. Check the leading edge against hard shores, moving hulls and very shallow water. When contact ends, close the source while allowing its existing tail to finish naturally.

#### Tuning study

Make a reproducible study of a shallow skipping contact. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are rim height, collapse delay, tangential shear. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Compare a slow tiptoe, a dropped sphere and a glancing entry. Check for repeated bursts while floating and a jet firing through a newly occupied surface.

#### Implementation and handoff

Implement the water entry crowns pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Underwater depth color

#### Creative direction

Make depth readable with warm shallows, softened midwater contrast and a cool silhouette in the trench. Keep near props recognizable without a permanent blue wash.

#### Construction

Sample the camera against local water height and estimate path through water for representative landmarks. Prepare a restrained depth-dependent grade. Use tinted material families and local veils for distance separation. Smooth near-surface sloshing and prevent stacked effects during camera swaps.

#### First experiment

Create a ladder with warm, white and blue swatches at depths of 1, 5 and 15 studs. Inspect the increased path length on an oblique view. Preserve the ordering of swatch brightness through the surface transition and prevent a cyan overlay from tinting the interface.

#### Choose the water representation

Identify what the player can see through, what can be touched and what needs to reflect the sky. Compare a native Terrain water sample with a separate authored visual patch. Native appearance controls such as WaterColor, WaterTransparency, WaterReflectance, WaterWaveSize and WaterWaveSpeed operate on the Terrain object. Preserve the previous settings and avoid a local detail that unexpectedly retunes an entire sea. Where custom UVs are essential, select a dedicated mesh treatment and document how swimming or contact is provided beneath it.

Create a quiet control surface. Introduce the large directional cue first, then add the smallest moving detail that explains scale. Keep surface features referenced to the world, the local stream coordinate or the moving source as appropriate. Reset animation phase only across an intentionally concealed boundary. A baked effect can use a short sequence, a moving texture on a supported object or a carefully clipped mesh layer. Choose according to perspective and cost, and identify the limits of the illusion when the player moves away from the intended viewpoint.

Walk along the shore at eye level. Move to a steep overhead view and repeat while looking back toward the sky. Check for doubled planes, sorting seams, a bright underwater horizon and abrupt changes in surface velocity. Add a near-to-far handoff with hysteresis only after showing that the two versions share scale and dominant direction.

#### Tuning study

Make a reproducible study of a submerged view toward a sunlit exit. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are depth gradient, transition band, color loss. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Join surface and gameplay

Mark the region where the illusion needs to hold. Define a water datum, a consistent normal convention, how the shoreline is sampled and which layer decides whether something is submerged. Use one named time source for related movement. A cosmetic disturbance must not silently become the authoritative swim boundary. If gameplay and surface differ, record the maximum visible discrepancy and place checks at the most obvious contact points.

Build one narrow test lane with a submerged slope, a sharp edge, a moving probe and a fixed depth marker. Use a shallow camera, a standing player's view and an elevated view. Make a quiet version first, then apply the strongest intended disturbance. Let surface movement guide the eye without hiding a reachable ledge. Inspect the transition between sky reflection, underwater color and the actual contact edge.

Expose update frequency, active patch radius, maximum active contacts and the distance at which fine detail is merged. Keep expensive work close to the player, preserve the same broad timing in the far view and reconstruct a newly visible area from current time. Report any dependency on imported surfaces, custom swimming, decorative layers or pre-rendered motion separately.

#### Acceptance shot

Dive under a low roof and look toward daylight. Recover the exit shape, maintain legible HUD colors and restore the exact dry grade on respawn.

#### Implementation and handoff

Implement the underwater depth color pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

