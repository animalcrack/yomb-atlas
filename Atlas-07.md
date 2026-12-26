# Interface design

## Prompt 1

### Liquid glass interface

#### Creative direction

Give a floating interface the optical weight of smoked crystal. Build one broad dark pane, a narrow top reflection, a cool inner rim and a faint displaced edge highlight. Text must remain still as the light moves.

#### Construction

Create a nine-slice rim and soft shadow with matching corner radii. Combine a dark readable base, clipped gradient glint and a narrow noise texture. Shift the glint a few pixels with pointer or selection focus. Keep any camera blur optional and shared. Simulate local refraction with pre-rendered edge art.

#### First experiment

Prototype a 16-pixel corner, a one-pixel top highlight, a darker lower edge and a shadow offset by 6 pixels at baseline scale. Keep the pointer glint within 4 pixels of rest. Compare a 30% and 65% dark underlay over the brightest scene and preserve the least opacity that keeps labels readable.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of the lightest text over a moving white scene. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are rim opacity, panel radius, glint travel. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Place over white snow, black sky and fast-moving water. Check all labels at small size with effects disabled and inspect corners for double alpha or stretched highlights.

#### Implementation and handoff

Implement the liquid glass interface pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Diegetic cockpit HUD

#### Creative direction

Make a dashboard that reads at a glance under acceleration. Put current gear and shift pressure above decorative telemetry, with one peripheral cue for the next shift.

#### Construction

Map calibrated engine speed onto a marked arc. Keep numeral positions fixed and interpolate a needle separately from the exact digital value. Vary warning cadence near the limit with hysteresis. Build a mirrored screen HUD for cameras where the physical dashboard is unreadable.

#### First experiment

Begin with a 240-degree tachometer arc and a fixed-width gear slot. Smooth only the needle over about 70 milliseconds. At the shift threshold, let a pair of angular notches close in symmetrically. Change the numeric value promptly and choose a separate lower threshold to clear the warning.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of a missed upshift in high contrast. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are needle response, warning band, hysteresis. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Sweep from idle past redline and back through a downshift. Verify units, stable digit widths, no contradictory gear frames and a color-independent warning under daylight glare.

#### Implementation and handoff

Implement the diegetic cockpit hud pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Inventory inspection stage

#### Creative direction

Let a player browse quickly and then study fine engravings on one item. Keep the selected item anchored while its details expand around it.

#### Construction

Reuse grid cells by stable item identity. Fit a preview camera from model bounds and field of view. Give the object a resting three-quarter pose and allow deliberate drag rotation with limited inertia. Load only the current preview and a cheap neighboring thumbnail. Keep stats in a fixed comparison column.

#### First experiment

Try a four-column desktop grid and two columns on a narrow phone. Fill 80% of the preview height with the item's longest meaningful dimension, then check all four rotated corners. Set drag inertia to halve within 180 milliseconds and remove inertia entirely for reduced motion.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of a tall item replacing a wide preview. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are preview margin, spin decay, visible rows. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Switch rapidly between a ring and a tall staff while assets load. Block late replies from replacing the current item. Test returning focus to the same grid position.

#### Implementation and handoff

Implement the inventory inspection stage pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Reward reveal choreography

#### Creative direction

Make a reward feel heavy as it settles into view. Hold a dark silhouette, reveal an identifying contour, then slide a single specular sweep over engraved detail before the name arrives.

#### Construction

Drive a normalized timeline from the confirmed result. Start with a small compression, overshoot scale once and let the foil band travel along a clipped mask. Give rarity a distinct border silhouette and sound interval. Reveal the skip action immediately and route skip to the exact final pose.

#### First experiment

Sketch a 0.9-second reveal with a dark hold to 0.15, a short rise to 0.33, a highlight crossing by 0.65 and a quiet final nameplate. Freeze the silhouette at 0.2. A rare object should already be distinguishable from its outline with the foil and text hidden.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of the last instant before the name resolves. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are hold length, scale peak, sweep speed. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Trigger skip on the first frame, during the sweep and after settlement. Confirm the same reward, a single acknowledgement and no concealed essential text.

#### Implementation and handoff

Implement the reward reveal choreography pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Seamless menu transitions

#### Creative direction

Make a selected tile become the destination header in one continuous motion. Nearby elements should make room without the whole page swimming.

#### Construction

Measure source and destination bounds after layout. Move a temporary duplicate in a dedicated overlay while the real elements reserve space. Animate position first, relax scale near arrival and stagger only secondary labels. Rebase an interrupted reverse from the visible pose.

#### First experiment

Move the main shape over roughly 230 milliseconds, then let the label settle in the last 70. Interrupt at 25%, 50% and 85%. Record the first position after each interruption and compare it to the prior frame. Focus should transfer once, with no duplicate being reachable during the handoff.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of a reversed transition at half travel. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are lift distance, reverse time, stagger. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Change screen orientation mid-transition and press back repeatedly. Check for one active focus target, restored scroll position and no orphan overlay intercepting clicks.

#### Implementation and handoff

Implement the seamless menu transitions pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Radial action wheel

#### Creative direction

Make a quick action wheel readable by muscle memory. Keep major actions aligned to the same sectors as the inventory changes.

#### Construction

Map pointer and stick vectors into polar coordinates around a clamped center. Use a neutral dead zone, angular hysteresis and separate commit on release. Expand a selected sector visually without changing the hit geometry. Provide a linear alternative for users who prefer tapping.

#### First experiment

Build eight 45-degree sectors with a small initial angular margin at the current selection. Place a dead zone at roughly one quarter of the active radius. Sweep across two boundaries repeatedly with slight thumb noise. Use vibration or sound only once per confirmed sector change.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of a selection crossing the starting angle. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are dead zone, sector angle, commit threshold. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Trace a slow circle across the wrap boundary, release in the center and disconnect the controller. Reject double commits and edge-of-screen labels clipped by the thumb.

#### Implementation and handoff

Implement the radial action wheel pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Tactical map layers

#### Creative direction

Reveal a clear route through a dense landscape while keeping nearby doors and distant objectives distinguishable. Let terrain texture recede beneath the live route.

#### Construction

Define a world-to-map transform with a named origin and north vector. Clamp offscreen pins to a padded boundary. Cluster markers by projected distance and keep the selected one above the cluster. Stabilize text during rotation and reveal minor landmarks only at close zoom.

#### First experiment

Cluster points closer than 24 display pixels at baseline scale and separate them again only after they clear a slightly wider threshold. Give the active marker a distinct outlined shape. While zooming in, keep the chosen world point beneath the same screen point and measure any drift.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of two pins separating beside the player. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are zoom, cluster radius, edge padding. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Test the four world corners, north crossing and two coincident quests. Check reciprocal coordinate transforms and avoid a label pileup at the player's position.

#### Implementation and handoff

Implement the tactical map layers pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Magnetic button motion

#### Creative direction

Make controls feel lightly suspended under a pointer, briefly compressed on contact and precisely seated at release. Give keyboard selection equal polish.

#### Construction

Keep the hit target fixed. Shift only its visual child by a capped fraction of pointer offset. Ease into a shallow press, use a short critically damped return and brighten one edge just before settling. Let focus override hover where inputs compete.

#### First experiment

Try a 2-pixel visual lift on hover, a press scale of 0.97 and a 130-millisecond return. Keep the baselines of nearby labels fixed. Test moving the pointer along the final pixel of the clickable region. Leave glints and jiggle off for the reduced-motion version.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of a canceled click at the hit-box edge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are pointer gain, press scale, release time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Drag out while pressed, cancel with a gamepad and click repeatedly. No shrinking hit zone, lingering scale, duplicated sound or stuck highlight may remain.

#### Implementation and handoff

Implement the magnetic button motion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Responsive settings studio

#### Creative direction

Build a settings screen that lets the player understand the cost of an option, preview a change and get back to play in seconds.

#### Construction

Group by player task. Reserve a preview area for the current option, expose a numeric value beside each slider and support precise step changes. Separate temporary changes from saved preferences. Show a clear dirty indicator and restore the exact prior config on cancel.

#### First experiment

Build one slider with eleven discrete stops and a second continuous control. Compare a 320-pixel phone width with a 1280-pixel desktop. When a translated description wraps, move its control to a second row. Keep save and cancel reachable without dragging through unrelated content.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of the longest value with largest text. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are slider step, preview size, label width. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Try large text, a missing preview asset, a failed save and return from a nested panel. Keep focus on the relevant control and explain recovery inline.

#### Implementation and handoff

Implement the responsive settings studio pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Loading screen handoff

#### Creative direction

Turn loading into a calm establishing shot that hands control to the actual camera. Use a moving highlight the player can follow into the scene.

#### Construction

Stage a local fallback poster, essential readiness checks and an independent atmospheric loop. Tie progress only to measurable work. Align the poster horizon with the spawn view, fade into the scene when the camera is stable and defer large optional assets.

#### First experiment

Test essential readiness at 0.1, 2 and 12 seconds. In the fastest case avoid a flash of the loading indicator. In the slowest, replace vague looping activity with the actual pending stage. Keep the last transition brief and prevent an optional thumbnail from blocking spawn control.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of a rapid transition into an already loaded scene. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are poster fade, readiness criteria, retry time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Simulate instant readiness, a delayed asset and a failed dependency. Verify a route forward, restored input and no blank frame or fake countdown.

#### Implementation and handoff

Implement the loading screen handoff pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### World-space interaction prompts

#### Creative direction

Place a readable interaction cue beside the actual handle, seat or latch. Avoid labels drifting over unrelated objects as the player moves.

#### Construction

Choose the best anchor using distance, facing and visibility. Add a small priority margin before switching between neighbors. Keep a stable icon slot for keyboard, touch and controller. Draw hold progress around the anchor and cancel clearly when ownership or range changes.

#### First experiment

Put two handles 0.7 studs apart and approach from an angle. Use a short dwell around 100 milliseconds before transferring a nearly tied selection. Remove the dwell on explicit direction input. If an interaction has already started, release the current hold before accepting a different anchor.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of a player turning between two handles. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are activation distance, switch margin, hold length. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Aim between two handles, walk behind a wall during a hold and change input devices. Only the indicated action should be requested.

#### Implementation and handoff

Implement the world-space interaction prompts pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Cinematic title sequence

#### Creative direction

Introduce a place with restrained moving typography. Build anticipation through spacing, align one moving highlight with a scene landmark and leave before play begins.

#### Construction

Author the title as readable text plus a removable accent layer. For complex scripts animate the complete shaped line. Use a wide reveal mask with soft leading edge, a brief legible hold and a directional exit that follows the camera. Give the subtitle a quieter rhythm.

#### First experiment

Try a 400-millisecond reveal, a reading interval based on the actual localized length and a 220-millisecond exit. Align the first accent with a doorway edge or skyline break. Test a two-line location name with diacritics to ensure the high and low glyphs survive clipping.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of a long translated title over a camera pan. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are mask softness, travel time, title dwell. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Test the longest translated line and a rapid area change. Cancel the old sequence cleanly. Inspect safe areas and instantaneous reduced-motion presentation.

#### Implementation and handoff

Implement the cinematic title sequence pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Audio reactive HUD

#### Creative direction

Translate a soundtrack into restrained interface motion. Let low frequencies move one broad shape while brief high notes light a few fine tick marks.

#### Construction

Use smoothed bands from an available analyzer or an authored timing track. Normalize against a rolling window with a floor. Clamp excursions away from text. Decay individual peaks at different speeds and provide a silent visual state independent of music volume.

#### First experiment

Begin with eight visual bars, a 40-millisecond attack and a 240-millisecond decay. Give the strongest band a separate short peak marker. Drive the display with a frequency sweep. Each highlighted region should correspond to the intended band and leave no frozen maximum when playback ends.

#### Build a working screen

Sketch the smallest supported screen with safe insets, the longest important label, the largest text setting and the actual controls a thumb needs. Establish a primary action and the information needed to make that decision. Set a spacing scale, two useful text weights, corner radii and a restrained hierarchy of surface opacity. Make disabled, selected, focused, busy and error states distinguishable without depending on hue alone. Keep secondary decoration out of the primary reading path.

Use Roblox GUI objects that fit the behavior. Let layouts and padding own sibling flow. Give custom animation a child it can transform independently. Use constraints to bound both unusually narrow and wide screens. For repeating items choose a stable key and keep selection independent of the visible cell instance. Give the player one predictable route back. Model the screen as explicit states and update only the elements affected by a transition. Avoid rebuilding the GUI for every change to a number.

Make pointer activation, touch release and controller confirmation converge on the same intent. Design a visible focus trail and restore the last meaningful control when returning from an overlay. Keep the active hit region still during ornament motion. Prevent a click passing through a closing panel. Confirm destructive or consequential state through the project's normal authority and show a useful recoverable message if it fails. Provide a compact component demo where every state can be inspected without a full play session.

#### Tuning study

Make a reproducible study of a sparse melody with one heavy downbeat. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are noise floor, peak hold, maximum excursion. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Compare a quiet intro, a dense chorus and a paused track. Eliminate pumping on silence and verify essential information remains legible with the motion disabled.

#### Implementation and handoff

Implement the audio reactive hud pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Notification choreography

#### Creative direction

Let a cluster of updates arrive without pushing the active objective out of sight. Give one important message weight and collapse repetitions into a readable count.

#### Construction

Queue by event identity and urgency. Reserve a fixed edge region, animate new rows from measured positions and extend dwell time only for a meaningful change. Keep interactive messages available in a history view. Return dismissed rows to a pool after focus moves.

#### First experiment

Try three visible rows and queue further distinct messages. Merge identical updates arriving within 0.8 seconds and preserve the accumulated value in history. Keep the most urgent item seated while the stack shifts below it. Test a very long reward name beside a changing quantity.

#### Author interruptible motion

Create a cue sheet in milliseconds with input, first response, main travel, readable hold and settled state. Give the most important action an immediate acknowledgement. Test a short travel in the 140 to 240 millisecond range as an initial study, then tune from the actual distance and reading task. Use a single emphasis peak. Let peripheral layers lag slightly, and give the reverse action its own shorter path when appropriate.

Represent the visual state independently from the command that requested it. A new command should begin from the currently displayed position, opacity and scale. Use a single owner for each property. Cancel an obsolete TweenService tween and guard its completion handler with the active transition identity and completion state. Where the player interrupts continuously, use a damped, time-based response. Animate a wrapper inside a layout so the layout cannot fight the animation. Reset every reused element to a known state before displaying it again.

Separate visual completion from gameplay confirmation. Trigger an essential action exactly once through the appropriate state path, even if the animation is skipped or motion is disabled. Make decorative audio optional, keep the important text available for reading and land on the same accessible final state with a direct cut or a brief opacity change. Document the focus destination at every interruption point and test it with a controller as well as a pointer.

#### Tuning study

Make a reproducible study of a stack interrupted by a menu opening. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are queue size, merge interval, dwell time. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Make the visual system survive play

Build the feature using the project's UI framework or native Studio UI and typed Luau. Keep it isolated enough to mount in a test ScreenGui or the intended world-space host. Document the data contract, named components, events and cleanup. Use original scalable accents and nine-slice panels where suitable. Do not assume a browser backdrop filter, arbitrary screen sampling or CSS shaders are available in Roblox. Emulate the material with art that is readable over changing gameplay.

Test a bright high-detail scene, a dark scene and a fast cut between them. Draw a clear order of information from the most important action to the least important label. Reserve clean space around text. Use an actual long localization sample and an enlarged text setting. Verify hit areas with a real pointer, focus with directional navigation and reach on touch. Never encode an important status through color alone.

Check a narrow phone, a tablet and a wide desktop, including inset changes and input switching. Capture inactive, focused, activated and interrupted states. Ensure a second opening does not double-connect listeners, replay stale sounds or recreate large assets. Include a visual comparison with animation reduced, plus a meaningful usable state for missing artwork or slow data.

#### Acceptance shot

Send twenty updates during a menu transition. Verify order, merged counts, expiry while hidden and zero overlap with mobile controls.

#### Implementation and handoff

Implement the notification choreography pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

