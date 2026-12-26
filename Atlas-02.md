# Animation & camera

## Prompt 1

### Curved swimming motion

#### Creative direction

Give an aquatic creature a calm glide, a tail-led acceleration and a turn that passes down its body. Let the head hold a target briefly while the tail catches up.

#### Construction

Sample the swim path by distance, ease speed into a coast and propagate curvature along the spine using delayed distance samples. Add a traveling body wave whose amplitude increases toward the tail. Feather the fins during braking and keep the eyes comparatively stable.

#### First experiment

Place five spine samples behind the head. Start each tail wave with a phase offset increasing by roughly one sixth of a cycle per section. Halve the tail amplitude during a glide and ease frequency down more slowly. Compare a quick turn near an obstacle with an open-water arc.

#### Build the animation curves

Measure the distance and duration of the primary motion. Draw the center of mass or leading pivot path before touching the extremities. Author a small number of unmistakable key poses with strong negative space. Record what is supporting the weight, what remains locked and what follows through at each pose. Put anticipation opposite the eventual travel only when the mechanics justify it. Reserve sharp changes of velocity for deliberate impacts.

Block the sequence in stepped poses. Then inspect spacing at even time intervals so acceleration is visible without a graph editor. Use smooth tangent continuity where a body carries momentum. Break the tangent at contact if the supporting surface changes the motion abruptly. Carry phase down a chain in distance or seconds according to its cause. Avoid identical easing on every bone. Prevent local offsets from accumulating on top of last frame's additive pose.

Identify the actual rig, rest axes and intended playback owner in Studio. For keyed animation, set a justified priority, use authored markers for visible contacts and handle track interruption and fade-out. For procedural movement, supply a stable update order and explicit blending with existing motion. Keep gameplay consequences independent of an untrusted cosmetic marker. Compare the result at one-quarter speed and normal speed. Include first and last pose overlays, particularly for any loop where a tiny discontinuity can repeat hundreds of times.

#### Tuning study

Make a reproducible study of a turn into a still resting pose. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are tail amplitude, glide time, phase delay. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Observe the same turn from above and at water level. Fix tail reversals at a pause, sideways drift and a rigid body sliding around the bend.

#### Implementation and handoff

Implement the curved swimming motion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Weighted sprint cycle

#### Creative direction

Give a blocky character a convincing sprint with an airborne interval, a compressed landing and a distinct drive through the trailing foot. Preserve the character's original proportions.

#### Construction

Identify the rig first. Block contact, lowest passing pose, toe-off and flight in side view. Counter-rotate shoulders against hips and keep a clear wrist silhouette. Match stride distance to root travel. Fit playback within a controlled range before changing to a different gait.

#### First experiment

Sketch one 0.64-second stride as a test cycle with two alternating contacts. For an intended speed of 16 studs per second that cycle covers 10.24 studs. Compare actual foot reach against the travel. Shorten the cycle or revise flight time if the rig cannot plausibly support that distance.

#### Build the animation curves

Measure the distance and duration of the primary motion. Draw the center of mass or leading pivot path before touching the extremities. Author a small number of unmistakable key poses with strong negative space. Record what is supporting the weight, what remains locked and what follows through at each pose. Put anticipation opposite the eventual travel only when the mechanics justify it. Reserve sharp changes of velocity for deliberate impacts.

Block the sequence in stepped poses. Then inspect spacing at even time intervals so acceleration is visible without a graph editor. Use smooth tangent continuity where a body carries momentum. Break the tangent at contact if the supporting surface changes the motion abruptly. Carry phase down a chain in distance or seconds according to its cause. Avoid identical easing on every bone. Prevent local offsets from accumulating on top of last frame's additive pose.

Identify the actual rig, rest axes and intended playback owner in Studio. For keyed animation, set a justified priority, use authored markers for visible contacts and handle track interruption and fade-out. For procedural movement, supply a stable update order and explicit blending with existing motion. Keep gameplay consequences independent of an untrusted cosmetic marker. Compare the result at one-quarter speed and normal speed. Include first and last pose overlays, particularly for any loop where a tiny discontinuity can repeat hundreds of times.

#### Tuning study

Make a reproducible study of the planted toe in a sprint start. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are stride length, contact duration, arm phase. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Track a planted foot relative to floor markings during acceleration. Check slopes, sudden stops and reverse input. Repair slip at the root cause before layering camera motion.

#### Implementation and handoff

Implement the weighted sprint cycle pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Segmented dragon flight

#### Creative direction

Make a long airborne body coil around a target with a deliberate gaze and a tail that traces the earlier route. Give the chest a clear leading mass.

#### Construction

Record the lead path in an arc-length buffer. Sample each joint by rest distance. Carry a parallel-transport frame to resist flips, blend bank from curvature and cap the rate at the horns. Let trailing ornaments overshoot on recovery.

#### First experiment

Set initial sample spacing at a quarter of the smallest visible bend radius, then halve it around the tightest coil. Plot the angle between successive tangent frames. Add a controlled bank that peaks just after entry, keeping the eye line stable while the body rolls beneath it.

#### Build the animation curves

Measure the distance and duration of the primary motion. Draw the center of mass or leading pivot path before touching the extremities. Author a small number of unmistakable key poses with strong negative space. Record what is supporting the weight, what remains locked and what follows through at each pose. Put anticipation opposite the eventual travel only when the mechanics justify it. Reserve sharp changes of velocity for deliberate impacts.

Block the sequence in stepped poses. Then inspect spacing at even time intervals so acceleration is visible without a graph editor. Use smooth tangent continuity where a body carries momentum. Break the tangent at contact if the supporting surface changes the motion abruptly. Carry phase down a chain in distance or seconds according to its cause. Avoid identical easing on every bone. Prevent local offsets from accumulating on top of last frame's additive pose.

Identify the actual rig, rest axes and intended playback owner in Studio. For keyed animation, set a justified priority, use authored markers for visible contacts and handle track interruption and fade-out. For procedural movement, supply a stable update order and explicit blending with existing motion. Keep gameplay consequences independent of an untrusted cosmetic marker. Compare the result at one-quarter speed and normal speed. Include first and last pose overlays, particularly for any loop where a tiny discontinuity can repeat hundreds of times.

#### Tuning study

Make a reproducible study of a coil turning through vertical. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are sample spacing, bank limit, tail lag. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Fly through a near-vertical loop and come to rest. Inspect frame continuity at the apex, spine length and collisions between adjacent coils.

#### Implementation and handoff

Implement the segmented dragon flight pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Mechanical unfolding

#### Creative direction

Give a transforming prop a readable mechanical order. Release a latch, clear a guide, drive the main travel and take up slack before the lock seats.

#### Construction

Map each part to a constrained axis and mark clearance windows along a master normalized timeline. Start secondary motion only after the relevant edge clears. Add backlash to decorative linkages and time small sounds to actual contact crossings.

#### First experiment

Use the first 15% of travel to release a locking tooth, clear the guide by 30%, advance the main carriage by 85% and spend the remainder seating the lock. Confirm those boundaries against visible clearances. Let a small spring oscillate after the strong masses have stopped.

#### Build the animation curves

Measure the distance and duration of the primary motion. Draw the center of mass or leading pivot path before touching the extremities. Author a small number of unmistakable key poses with strong negative space. Record what is supporting the weight, what remains locked and what follows through at each pose. Put anticipation opposite the eventual travel only when the mechanics justify it. Reserve sharp changes of velocity for deliberate impacts.

Block the sequence in stepped poses. Then inspect spacing at even time intervals so acceleration is visible without a graph editor. Use smooth tangent continuity where a body carries momentum. Break the tangent at contact if the supporting surface changes the motion abruptly. Carry phase down a chain in distance or seconds according to its cause. Avoid identical easing on every bone. Prevent local offsets from accumulating on top of last frame's additive pose.

Identify the actual rig, rest axes and intended playback owner in Studio. For keyed animation, set a justified priority, use authored markers for visible contacts and handle track interruption and fade-out. For procedural movement, supply a stable update order and explicit blending with existing motion. Keep gameplay consequences independent of an untrusted cosmetic marker. Compare the result at one-quarter speed and normal speed. Include first and last pose overlays, particularly for any loop where a tiny discontinuity can repeat hundreds of times.

#### Tuning study

Make a reproducible study of a mechanism reversing at the clearance point. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are latch release, rail travel, backlash. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Scrub in reverse and interrupt halfway. Inspect exposed internal faces and catch-up behavior after a slow frame crosses multiple timing markers.

#### Implementation and handoff

Implement the mechanical unfolding pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Chase camera suspension

#### Creative direction

Make speed readable from road motion while keeping the horizon stable over bumps. Reveal a corner just before turn-in and settle gently after a drift.

#### Construction

Separate target position, smoothed heading, velocity look-ahead and collision shortening. Follow yaw more readily than body roll. Ease field of view over a filtered speed band. Cast from the target toward the proposed lens and return gradually after obstructions clear.

#### First experiment

Try a look-ahead of 0.28 seconds of velocity with a distance cap. Let a temporary obstruction shorten the boom quickly and recover over roughly 0.4 seconds. Plot the error between camera heading and velocity during a slide. Limit the contribution of sideways velocity when the vehicle is nearly stationary.

#### Own the camera path

Draw a screen-space guide for horizon, primary target and maximum acceptable occlusion. Record a clean playthrough using the existing camera. Identify the exact interval when a custom contribution is required. Store the prior camera state and update through one coordinated camera owner. Where an additive contribution is enough, compute it from the current clean base pose rather than applying a new delta to the already displaced frame.

Separate where the camera travels from the direction it looks. Smooth only the components that need it. Give position, aim and lens independent timing, with a stable up vector near vertical travel. Shorten a blocked path quickly and allow the lens to move back gradually when clear. Check the near plane as well as the center ray. A camera placed just outside a wall can still show a clipped corner on a wide display.

Define a continuous exit into the default player view. Handle an interrupted sequence, a missing target, a replaced camera and character respawn. Keep an accessible low-motion option and avoid hiding the player's input response. Draw the proposed camera path in a temporary Studio view with marked positions sampled at even intervals. Compare motion at different aspect ratios. Verify that the controlled point of interest stays visible even when a narrow display removes the lateral margins.

#### Tuning study

Make a reproducible study of a chase camera emerging under a bridge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are look-ahead, yaw response, obstruction radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Drive under a low bridge, reverse up a slope and reset the vehicle. Remove wall clips, snap-through turns and camera motion that doubles suspension travel.

#### Implementation and handoff

Implement the chase camera suspension pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Impact camera impulse

#### Creative direction

Make a hit register through one directional displacement and a smaller rotational echo. Keep the point of contact readable and return exactly to the aiming frame.

#### Construction

Convert impact direction into camera space. Apply a short envelope to a separately tracked camera offset. Filter low and high frequencies independently, cap simultaneous contributions and avoid accumulating transforms. Provide a no-motion option that retains the timing cue.

#### First experiment

Test an initial rotational peak of 0.4 degrees, an opposite lobe below one third of that magnitude and a return within 0.25 seconds. Record the maximum screen-space movement at the intended field of view. During scoped views reduce amplitude further or omit rotation entirely.

#### Own the camera path

Draw a screen-space guide for horizon, primary target and maximum acceptable occlusion. Record a clean playthrough using the existing camera. Identify the exact interval when a custom contribution is required. Store the prior camera state and update through one coordinated camera owner. Where an additive contribution is enough, compute it from the current clean base pose rather than applying a new delta to the already displaced frame.

Separate where the camera travels from the direction it looks. Smooth only the components that need it. Give position, aim and lens independent timing, with a stable up vector near vertical travel. Shorten a blocked path quickly and allow the lens to move back gradually when clear. Check the near plane as well as the center ray. A camera placed just outside a wall can still show a clipped corner on a wide display.

Define a continuous exit into the default player view. Handle an interrupted sequence, a missing target, a replaced camera and character respawn. Keep an accessible low-motion option and avoid hiding the player's input response. Draw the proposed camera path in a temporary Studio view with marked positions sampled at even intervals. Compare motion at different aspect ratios. Verify that the controlled point of interest stays visible even when a narrow display removes the lateral margins.

#### Tuning study

Make a reproducible study of a reticle returning to a fixed target. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are peak rotation, recovery time, stacking limit. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Stack three impacts while aiming at a fixed marker. Compare final aim and screen position to a clean run. Remove any residual roll or drift after the decay.

#### Implementation and handoff

Implement the impact camera impulse pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Cinematic reveal path

#### Creative direction

Move from an intimate foreground texture through a dark opening into a layered vista. Let a distant landmark appear in fragments before the full reveal.

#### Construction

Design lens path and gaze path separately. Time travel by arc length and reserve a quiet stretch at the widest silhouette. Place naturally occluding leaves or masonry near the lens to create parallax. Plan an alternate safe camera if a streamed section is unavailable.

#### First experiment

Block a five-second path with a near occluder in the first second, a middle landmark before halfway and the horizon unobstructed for the last 1.5 seconds. Compare constant-speed and eased passes. Keep target tracking smooth through the exact frame where the foreground stops hiding the vista.

#### Own the camera path

Draw a screen-space guide for horizon, primary target and maximum acceptable occlusion. Record a clean playthrough using the existing camera. Identify the exact interval when a custom contribution is required. Store the prior camera state and update through one coordinated camera owner. Where an additive contribution is enough, compute it from the current clean base pose rather than applying a new delta to the already displaced frame.

Separate where the camera travels from the direction it looks. Smooth only the components that need it. Give position, aim and lens independent timing, with a stable up vector near vertical travel. Shorten a blocked path quickly and allow the lens to move back gradually when clear. Check the near plane as well as the center ray. A camera placed just outside a wall can still show a clipped corner on a wide display.

Define a continuous exit into the default player view. Handle an interrupted sequence, a missing target, a replaced camera and character respawn. Keep an accessible low-motion option and avoid hiding the player's input response. Draw the proposed camera path in a temporary Studio view with marked positions sampled at even intervals. Compare motion at different aspect ratios. Verify that the controlled point of interest stays visible even when a narrow display removes the lateral margins.

#### Tuning study

Make a reproducible study of a landmark emerging from behind cover. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are lens speed, reveal point, gaze lead. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Watch at half speed and on a narrow display. Reject collisions, late asset pops and framing that crops the landmark. Return control without a final viewpoint jump.

#### Implementation and handoff

Implement the cinematic reveal path pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Secondary accessory motion

#### Creative direction

Show the weight of a pendant, strap or chain as a character turns. Let the anchor arrive first, the low point overshoot and the links settle in sequence.

#### Construction

Model a short chain of constrained points or rotational springs in anchor space. Apply gravity, velocity change and bounded distance correction. Use a small body proxy for contact and fade solver detail toward a baked rest pose with distance.

#### First experiment

Start with three linked segments of unequal length. Apply a single 90-degree body turn over 0.35 seconds. Count the pendant's centerline crossings after the turn. Aim for a visible swing and one quieter return, then increase damping if the object continues vibrating at rest.

#### Build the animation curves

Measure the distance and duration of the primary motion. Draw the center of mass or leading pivot path before touching the extremities. Author a small number of unmistakable key poses with strong negative space. Record what is supporting the weight, what remains locked and what follows through at each pose. Put anticipation opposite the eventual travel only when the mechanics justify it. Reserve sharp changes of velocity for deliberate impacts.

Block the sequence in stepped poses. Then inspect spacing at even time intervals so acceleration is visible without a graph editor. Use smooth tangent continuity where a body carries momentum. Break the tangent at contact if the supporting surface changes the motion abruptly. Carry phase down a chain in distance or seconds according to its cause. Avoid identical easing on every bone. Prevent local offsets from accumulating on top of last frame's additive pose.

Identify the actual rig, rest axes and intended playback owner in Studio. For keyed animation, set a justified priority, use authored markers for visible contacts and handle track interruption and fade-out. For procedural movement, supply a stable update order and explicit blending with existing motion. Keep gameplay consequences independent of an untrusted cosmetic marker. Compare the result at one-quarter speed and normal speed. Include first and last pose overlays, particularly for any loop where a tiny discontinuity can repeat hundreds of times.

#### Tuning study

Make a reproducible study of a pendant returning after abrupt braking. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are link length, stiffness, decay time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Preserve player intent

Identify whether the sequence is continuously driven by input, follows a moving target or plays once from a timestamp. Give the controller an explicit start, update, interrupt and cleanup path. Preserve the incoming pose or camera owner. For a shared event, replicate the minimum state needed for observers to reconstruct the correct phase. Keep high-frequency visual sampling local where possible and avoid per-frame network requests.

Create an overlay with the main path, current phase, desired point and actual result. Draw a second path for one distinctive secondary feature. Check the silhouette without texture or glow. The movement should remain readable through spacing, overlap and acceleration alone. Add supporting effects only if they occur at a real contact or materially improve the sense of scale.

Record a normal take, a slowed take and an interruption at the point of greatest displacement. Include a low-frame-rate run and a character or camera reset. Confirm the controller safely resolves missing parts, has a sensible degraded pose and releases every temporary override. State how to adjust timing without stretching contact physics or desynchronizing an existing sound.

#### Acceptance shot

Run, stop, crouch and respawn. Check stretching under a long frame, clipping at the collar and explosive velocity after a teleport.

#### Implementation and handoff

Implement the secondary accessory motion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

