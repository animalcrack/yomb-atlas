# Model creation

## Prompt 1

### Precision vehicle build

#### Creative direction

Reconstruct the requested vehicle around real axle centers, tire envelopes and seat position. A recognizable greenhouse, shoulder and taper should survive a flat black silhouette. Resolve the interior, working closures and mechanical response of this one vehicle.

#### Construction

Fit aligned side, front and rear views to the wheelbase before tracing cross sections. Flow highlight lines from fender to sill. Model return lips, vent tunnels, layered lamps, brake ducts, floating calipers and seals behind opening panels. Separate contact wheels from decorative rims. Rig hinge paths from observation and check clearance under load.

#### First experiment

Normalize the chosen side reference to a wheelbase of one. Tabulate front and rear overhang, roof height, tire diameter and cockpit opening as ratios. Match them on a neutral clay render before refining vents. Sweep front steering through both locks at 0%, 50% and 100% compression. Save the first point of interference.

#### Working chassis

Choose a physical wheel or sampled suspension architecture and document the choice. Build from sprung mass at each corner, target static sag and available compression. For a linear spring estimate stiffness from the supported weight divided by sag, then estimate damping from the square root of stiffness times supported mass multiplied by twice the target damping ratio. Keep units consistent and recalibrate against actual Studio gravity. Limit compression and rebound. Visual wheels should spin by traveled distance, align with the actual contact and steer without rotating their calipers around the axle.

Route drive torque through a configurable engine curve, ratios, final drive and tire radius. Keep braking, engine drag and resistance separate. Bound combined lateral and longitudinal grip so maximum braking costs some steering authority. Blend the tire response through near-zero speed to avoid chatter. Tie cockpit readouts, brake lamps, sound layers and optional tire effects to measured states. Include a seated camera, an exit path, touch and controller inputs, and a safe transfer of control when the driver leaves. Keep verified performance targets distinct from playable approximations. Provide a repeatable acceleration lane, braking marker, constant-radius bend and split-height bump.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of a curb strike under combined braking and steering. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are wheelbase, suspension travel, panel clearance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Compare matching lenses at curb height and in a slow orbit. Show front lock at full bump, entry clearance, a braking dive and a diagonal curb pass. List the five largest uncertainties.

#### Implementation and handoff

Implement the precision vehicle build pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Fractal tree growth

#### Creative direction

Generate a species with recognizable branch rhythm. Forks should respond to gravity, light, competition and prior breakage. Keep a few sweeping limbs visible through the crown.

#### Construction

Grow a tapered spline trunk. Split children at uneven azimuths with area-aware radius reduction. Reject crossings with larger limbs, bias tips toward open sky, retain dead stubs in shade and transition to leaf fans at the branch budget. Sculpt a swollen branch collar instead of a cylinder junction.

#### First experiment

Make a five-generation specimen with a dominant trunk fork and smaller later splits. Compare child lengths at 55% and 72% of parent span. Keep the longest branches toward unoccupied space. Track crown area per depth and stop adding levels once another generation changes only subpixel detail.

#### Grow forms from structural rules

Draw the contact footprint, the upward or outward growth direction and the empty shapes that must survive the first read. Establish one large rhythm, an interrupted middle rhythm and a set of rare fine exceptions. Build from a deterministic seed and provide a way to lock an approved specimen while regenerating its neighbors. Keep an authored override mask for paths, important silhouettes, sightlines and places where players interact.

Use curves, guide points or sculpted source masses to record the causes of shape. Store orientation, radius and a stable local frame at each sample. Thin details should attach to a load-bearing parent, point toward a plausible influence and taper before ending. When a surface is generated, check for reversed faces, self-intersections, degenerate slivers and implausible intersections with the supporting surface. When scattering imported elements, reuse carefully chosen source assets and vary their placement based on habitat and local shape.

Test the composition from the least flattering side. Remove thirty percent of the tiny detail in a comparison copy. If the essential form disappears, redistribute effort into the middle scale. If the simplified copy reads better, keep it and reserve the finer treatment for a close encounter. Bake static complexity offline where it does not need to react. Include a debug view of the guides, exclusions and seed so the layout can be reproduced.

#### Tuning study

Make a reproducible study of a twin trunk reaching toward a clearing. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are fork probability, taper ratio, crown clearance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Render six seeds in silhouette. Remove any telltale repeated forks and test whether each root meets a sloped bank without a floating soil gap.

#### Implementation and handoff

Implement the fractal tree growth pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Poisson disk sampling

#### Creative direction

Scatter an uneven population that feels grown in place. Reserve breathing room around prominent specimens, then let small companions cluster near shelter.

#### Construction

Seed candidates in an annulus around an active sample and index accepted positions in a spatial grid. Compare exclusion distances against both species. Project to real terrain, reject steep or flooded hits and check projected spacing again. Extend generation into a padded border before trimming to the tile.

#### First experiment

Begin with radii of 6 studs for trunks and 1.3 for understory plants. Compare 12 and 30 attempts per active point, then inspect blank strips near obstacles. Use a neighbor search sized for the largest affected radius. Filter duplicate candidates consistently when adjacent padded tiles overlap.

#### Grow forms from structural rules

Draw the contact footprint, the upward or outward growth direction and the empty shapes that must survive the first read. Establish one large rhythm, an interrupted middle rhythm and a set of rare fine exceptions. Build from a deterministic seed and provide a way to lock an approved specimen while regenerating its neighbors. Keep an authored override mask for paths, important silhouettes, sightlines and places where players interact.

Use curves, guide points or sculpted source masses to record the causes of shape. Store orientation, radius and a stable local frame at each sample. Thin details should attach to a load-bearing parent, point toward a plausible influence and taper before ending. When a surface is generated, check for reversed faces, self-intersections, degenerate slivers and implausible intersections with the supporting surface. When scattering imported elements, reuse carefully chosen source assets and vary their placement based on habitat and local shape.

Test the composition from the least flattering side. Remove thirty percent of the tiny detail in a comparison copy. If the essential form disappears, redistribute effort into the middle scale. If the simplified copy reads better, keep it and reserve the finer treatment for a close encounter. Bake static complexity offline where it does not need to react. Include a debug view of the guides, exclusions and seed so the layout can be reproduced.

#### Tuning study

Make a reproducible study of an uninterrupted transition across a tile boundary. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are minimum radius, sample attempts, slope threshold. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Draw rejection reasons and a nearest-neighbor histogram. Regenerate tiles in reverse order. Fix borders with stable priorities and test a narrow strip beside a path.

#### Implementation and handoff

Implement the poisson disk sampling pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Celestial orrery

#### Creative direction

Build a working brass instrument with nested gimbals, engraved meridians and a readable eclipse line. Each orbit needs a plausible bearing and a clear empty arc.

#### Construction

Center a spindle stack, offset collars by thickness and clearance, then model swept bead rims and pierced spokes. Compute tooth counts from a consistent pitch. Parent planet arms to the correct frame. Use a single phase clock and signed gear ratios to avoid accumulated drift.

#### First experiment

Mock a 12-tooth pinion driving a 36-tooth outer wheel. One complete pinion revolution should move the wheel through one third of a revolution in the opposite direction for external gears. Put a temporary white index on each. Check phase after 300 revolutions and after seeking directly to the same time.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of a triple alignment of moving rings. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are gear ratio, orbit period, bearing clearance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Run the full alignment cycle accelerated. Check nested rings edge-on for hidden clashes, and freeze the device to verify the pointers agree with the orbit angles.

#### Implementation and handoff

Implement the celestial orrery pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Ship hull lofting

#### Creative direction

Make a seaworthy hull with a rising sheer, deep keel and stern that resolves into individual structural frames. Keep the waterline legible through broad reflections.

#### Construction

Loft transverse station curves over a keel profile. Fair their curvature in side and top views. Lay plank seams along the actual sweep. Carve only visible ports and add return depth behind the gunwale. Step the deck around real mast sockets. Reserve a simple walkable collision deck.

#### First experiment

Sketch eleven cross sections at even fractions of the hull length and insert two more near the sharpest curvature. Use the reflected line from a single horizontal stripe to judge fairness. If it breaks before the bow, revise the station curve before adding a decorative rail to conceal the defect.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of a reflection along the bow waterline. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are station spacing, hull beam, loaded draft. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Float it at unloaded and loaded draft markers. Check bow highlights for pinch points and walk the rail to find hidden collision snags.

#### Implementation and handoff

Implement the ship hull lofting pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Tensioned rope bridge

#### Creative direction

Hang a traversable span between unequal banks. Convey the weight of each plank, the tension of the main line and slack in the secondary lashings.

#### Construction

Fit a catenary or sampled sag curve, distribute planks by arc length and derive their local frame from the line tangent. Use helical strands on close loops and a twist bake down the span. Wrap knots around posts with a small crush at load contact.

#### First experiment

Try center sag at 6% and 11% of the horizontal span. Measure walking slope at the upper entry. Keep the deck collision within a consistent small offset of the visible slats even if the hand ropes sway farther. Ensure a hanging lashing wraps around a beam instead of ending inside empty space.

#### Resolve tension and deformation

Create an undeformed source pose with named pinned regions, load direction and a drawn centerline through each flexible span. Choose where length should be conserved, where material may compress and where a rigid insert takes over. Build the broad form before adding seams or surface scales. Sketch the compression side and tension side in the most extreme pose. Route edge loops across the bend so one row does not carry the entire change in angle.

Bind a low-resolution test cage first. Use smooth weights through flexible zones and crisp ownership for hard fittings. Check influence assignments by coloring one control at a time. Turn on a checker material, bend through the full working range and compare area change. Redistribute geometry or weights where the grid pinches. Bake small wrinkles on the approved surface and keep only the folds that break silhouette in geometry.

Export a neutral pose and one extreme example into a separate Studio test model. Compare local axes and rest orientation against the source. Use simplified stable gameplay contact where a deforming visual has no matching collision surface. If dynamic motion is needed, separate authored pose from additive response. Reset the additive offsets on a hard state change and restore the designed rest shape wherever the controller is detached.

#### Tuning study

Make a reproducible study of a loaded center span in profile. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are deck sag, slat length, rope radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Look along the deck from both entries. Test slope transitions with a running avatar and verify a missing cosmetic plank cannot secretly create an invisible obstacle.

#### Implementation and handoff

Implement the tensioned rope bridge pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Eroded cliff arch

#### Creative direction

Carve a geological opening that feels excavated through continuous rock. Make one roof slab look heavy enough to need the visible buttress.

#### Construction

Lay continuous bedding planes before cutting the arch. Break the edge with a few shear cracks, widen water-worn seams at the base and add debris matching the missing volume. Separate outer chunks along faults so seams stay hidden from both sides.

#### First experiment

Use three distinct strata, one thick and resistant, one split by broad joints and one thin and friable. Cut away a section about a fifth of the arch depth from the weaker band. Verify the ledge above it has a readable underside and a matching talus pile below.

#### Grow forms from structural rules

Draw the contact footprint, the upward or outward growth direction and the empty shapes that must survive the first read. Establish one large rhythm, an interrupted middle rhythm and a set of rare fine exceptions. Build from a deterministic seed and provide a way to lock an approved specimen while regenerating its neighbors. Keep an authored override mask for paths, important silhouettes, sightlines and places where players interact.

Use curves, guide points or sculpted source masses to record the causes of shape. Store orientation, radius and a stable local frame at each sample. Thin details should attach to a load-bearing parent, point toward a plausible influence and taper before ending. When a surface is generated, check for reversed faces, self-intersections, degenerate slivers and implausible intersections with the supporting surface. When scattering imported elements, reuse carefully chosen source assets and vary their placement based on habitat and local shape.

Test the composition from the least flattering side. Remove thirty percent of the tiny detail in a comparison copy. If the essential form disappears, redistribute effort into the middle scale. If the simplified copy reads better, keep it and reserve the finer treatment for a close encounter. Bake static complexity offline where it does not need to react. Include a debug view of the guides, exclusions and seed so the layout can be reproduced.

#### Tuning study

Make a reproducible study of an angled view under the thinnest roof. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are bed thickness, cavity depth, opening clearance. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Backlight the hole from the far shore. Reject uniformly noisy edges or paper-thin overhangs. Sweep the passage with a collision capsule at the tightest corner.

#### Implementation and handoff

Implement the eroded cliff arch pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Serpentine creature sculpt

#### Creative direction

Build a long-bodied creature whose weight and taper stay convincing through a tight turn. Give its head an unmistakable profile and protect the flexible underside.

#### Construction

Sketch a spine, mark rib and jaw pivots and vary cross sections from chest to tail. Interlock large shield scales over the outer curve. Let belly plates slide over one another. Bake finer pores and retain independent silhouettes for horns, cheeks and whiskers.

#### First experiment

Fit seven sections along the first tight turn. Test the belly at 0.75 and 1.25 body diameters of bend radius. Leave room for plates to telescope under neighbors. Check the fore and aft edges of each plate separately before increasing the number of spine controls.

#### Resolve tension and deformation

Create an undeformed source pose with named pinned regions, load direction and a drawn centerline through each flexible span. Choose where length should be conserved, where material may compress and where a rigid insert takes over. Build the broad form before adding seams or surface scales. Sketch the compression side and tension side in the most extreme pose. Route edge loops across the bend so one row does not carry the entire change in angle.

Bind a low-resolution test cage first. Use smooth weights through flexible zones and crisp ownership for hard fittings. Check influence assignments by coloring one control at a time. Turn on a checker material, bend through the full working range and compare area change. Redistribute geometry or weights where the grid pinches. Bake small wrinkles on the approved surface and keep only the folds that break silhouette in geometry.

Export a neutral pose and one extreme example into a separate Studio test model. Compare local axes and rest orientation against the source. Use simplified stable gameplay contact where a deforming visual has no matching collision surface. If dynamic motion is needed, separate authored pose from additive response. Reset the additive offsets on a hard state change and restore the designed rest shape wherever the controller is detached.

#### Tuning study

Make a reproducible study of the tightest inside bend of the torso. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are spine taper, plate overlap, bend limit. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Bend through an S curve at maximum intended compression. Inspect inner arc collisions, texture stretch behind the jaw and normal continuity along the mirrored belly.

#### Implementation and handoff

Implement the serpentine creature sculpt pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Articulated treasure chest

#### Creative direction

Give a small opening container enough construction detail to hold a full-screen inspection. Let the lid close onto a recessed lip, with straps bending around its actual corners.

#### Construction

Block the inner cavity first. Cut the lid from the same profile to preserve grain continuity. Seat hinge knuckles on one shared pin, countersink screws and offset the clasp from the lock plate. Model a few relief pieces over a low-cost filled volume.

#### First experiment

Start with a lid travel near 105 degrees where the design permits. Examine the first 12 degrees in two-degree steps. If the inner corner clips, move the hinge axis back or ease the return cut. Resist widening the whole panel gap to solve one local interference.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of the frame where the latch releases. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are hinge setback, lid angle, latch travel. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Open slowly past vertical. Inspect the latch at the moment it clears and check that hidden bottom surfaces become finished when the item is tipped.

#### Implementation and handoff

Implement the articulated treasure chest pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Folded sail panels

#### Creative direction

Shape an inflated fabric surface with load lines radiating from its ties, deep belly between supports and a fluttering free edge.

#### Construction

Draft individual gores flat, mark warp direction and add narrow doubled seams. Use pinned corners and pressure in a source simulation. Retopologize along wrinkle flow. Bake small puckers, preserve the scalloped hem and transfer the approved inflated pose to a light rig.

#### First experiment

Shape the first study with belly depth near 12% of chord. Pull one corner inward by 5% of the span and trace the three largest creases back to the new tension point. Preserve a narrow calm region at a doubled seam and a slack pocket just beyond it.

#### Resolve tension and deformation

Create an undeformed source pose with named pinned regions, load direction and a drawn centerline through each flexible span. Choose where length should be conserved, where material may compress and where a rigid insert takes over. Build the broad form before adding seams or surface scales. Sketch the compression side and tension side in the most extreme pose. Route edge loops across the bend so one row does not carry the entire change in angle.

Bind a low-resolution test cage first. Use smooth weights through flexible zones and crisp ownership for hard fittings. Check influence assignments by coloring one control at a time. Turn on a checker material, bend through the full working range and compare area change. Redistribute geometry or weights where the grid pinches. Bake small wrinkles on the approved surface and keep only the folds that break silhouette in geometry.

Export a neutral pose and one extreme example into a separate Studio test model. Compare local axes and rest orientation against the source. Use simplified stable gameplay contact where a deforming visual has no matching collision surface. If dynamic motion is needed, separate authored pose from additive response. Reset the additive offsets on a hard state change and restore the designed rest shape wherever the controller is detached.

#### Tuning study

Make a reproducible study of a backlit corner under load. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are belly depth, seam allowance, tie spacing. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Backlight the cloth and pull one corner inward. Inspect the fold tangent around every tied eyelet and keep printed details registered under deformation.

#### Implementation and handoff

Implement the folded sail panels pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### Modular waterfront architecture

#### Creative direction

Build a compact construction kit where posts carry beams, beams carry floors and roof edges protect openings. Let replacements and repairs reveal local history.

#### Construction

Choose a bay module from avatar scale. Snap the structural frame to that grid, then author inner and outer corners, floor ends, door thresholds and roof caps. Vary board ends within the trim depth. Add waterline braces with believable bolt access.

#### First experiment

Build a three-bay prototype using one module width. Replace the center opening twice without touching the end pieces. Inspect the exposed sockets after reversal, then turn the corner through 90 degrees. Keep architectural variations inside the snap footprint so dressing never narrows a planned doorway by accident.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of an inside corner against the sun. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are bay width, roof pitch, trim overlap. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Assemble a narrow alley and an isolated house with the same parts. Check inside corners in harsh side light and reject duplicate damage on adjacent walls.

#### Implementation and handoff

Implement the modular waterfront architecture pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Precision panel topology

#### Creative direction

Make a curved engineered shell catch long clean highlights over a cutout, return flange and a recessed switch without wobbles.

#### Construction

Place guide loops perpendicular to the main reflection. Cut the recess on a duplicate. Redirect support loops onto flat regions and tune bevel widths by manufacturing method. Separate a true moving seam from a shallow engraved line. Preview the final triangles before accepting normals.

#### First experiment

Compare edge radii at one, two and four percent of the feature width. Let a moving strip reveal when the bevel becomes a decorative roll. On the recess return, relocate one high-valence pole away from the highlight and demonstrate the difference on the same camera path.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of a reflected stripe crossing the vent return. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are primary radius, recess depth, flange thickness. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Move a narrow white reflection across the cutout at grazing incidence. Identify every kink by face index and repair the underlying flow before touching the roughness.

#### Implementation and handoff

Implement the precision panel topology pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Root networks and vines

#### Creative direction

Wrap a hard surface with branching roots that flatten at contact, bridge gaps and seek cracks. Place the heaviest mass uphill of the trunk.

#### Construction

March curves with a surface probe, carry an untwisted local frame and widen the cross section when pressed against stone. Branch smaller tendrils only where moisture gathers. Use an asymmetric section with a bark ridge and soft undercut.

#### First experiment

Anchor one curve at six contact points and release the middle pair for a short unsupported arch. Flatten the supported cross sections while preserving their apparent area. Route a smaller feeder along a crack visible beneath the arch. Check the gap from below before filling the scene with foliage.

#### Grow forms from structural rules

Draw the contact footprint, the upward or outward growth direction and the empty shapes that must survive the first read. Establish one large rhythm, an interrupted middle rhythm and a set of rare fine exceptions. Build from a deterministic seed and provide a way to lock an approved specimen while regenerating its neighbors. Keep an authored override mask for paths, important silhouettes, sightlines and places where players interact.

Use curves, guide points or sculpted source masses to record the causes of shape. Store orientation, radius and a stable local frame at each sample. Thin details should attach to a load-bearing parent, point toward a plausible influence and taper before ending. When a surface is generated, check for reversed faces, self-intersections, degenerate slivers and implausible intersections with the supporting surface. When scattering imported elements, reuse carefully chosen source assets and vary their placement based on habitat and local shape.

Test the composition from the least flattering side. Remove thirty percent of the tiny detail in a comparison copy. If the essential form disappears, redistribute effort into the middle scale. If the simplified copy reads better, keep it and reserve the finer treatment for a close encounter. Bake static complexity offline where it does not need to react. Include a debug view of the guides, exclusions and seed so the layout can be reproduced.

#### Tuning study

Make a reproducible study of a thick root wrapped around a thin ledge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are tip radius, adhesion distance, branching interval. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Slide a camera below each bridge and check for buried loops. Thin overlapping strands in dense knots while retaining the silhouette from the main path.

#### Implementation and handoff

Implement the root networks and vines pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Feathered wing assembly

#### Creative direction

Design a foldable wing with an aerodynamic leading edge, overlapping coverts and a readable sweep of long primaries. Give each contour feather a different tip, shaft bend and notch pattern.

#### Construction

Fit shoulder, elbow and wrist arcs before fanning the feathers. Stagger rows along their actual insertion lines, overlap toward the tail and separate rigid quills from flexible vanes. Use asymmetric gaps that close at rest. Reserve cards for interior fluff.

#### First experiment

Draft three overlapping rows with different length progressions. At every quarter of the folding cycle measure visible gap area near the wrist. Use the smallest row to cover the joint before increasing feather width. Preserve the irregular gaps along the final outward sweep where daylight should show through.

#### Resolve tension and deformation

Create an undeformed source pose with named pinned regions, load direction and a drawn centerline through each flexible span. Choose where length should be conserved, where material may compress and where a rigid insert takes over. Build the broad form before adding seams or surface scales. Sketch the compression side and tension side in the most extreme pose. Route edge loops across the bend so one row does not carry the entire change in angle.

Bind a low-resolution test cage first. Use smooth weights through flexible zones and crisp ownership for hard fittings. Check influence assignments by coloring one control at a time. Turn on a checker material, bend through the full working range and compare area change. Redistribute geometry or weights where the grid pinches. Bake small wrinkles on the approved surface and keep only the folds that break silhouette in geometry.

Export a neutral pose and one extreme example into a separate Studio test model. Compare local axes and rest orientation against the source. Use simplified stable gameplay contact where a deforming visual has no matching collision surface. If dynamic motion is needed, separate authored pose from additive response. Reset the additive offsets on a hard state change and restore the designed rest shape wherever the controller is detached.

#### Tuning study

Make a reproducible study of the first frame where the folded tips separate. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are feather pitch, overlap fraction, wrist range. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Scrub from full tuck to upstroke. Watch the wrist transition for a bald wedge, mirrored copy artifacts and tips passing through the torso.

#### Implementation and handoff

Implement the feathered wing assembly pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 15

### Jewelry and cut gemstones

#### Creative direction

Make a small collectible read as precious through proportion, polished facets and fine mechanical joints. Keep one strong negative space within the ornament.

#### Construction

Revolve a stepped bezel, seat a cut stone below the prong tips and shape each claw around its nearest facet. Sweep tapered scrolls along asymmetric curves. Retain crisp facet boundaries and let bevels reveal changes in polish. Approximate depth with restrained interior color.

#### First experiment

Place four or six prongs at actual bearing points. Test shallow and deep pavilion profiles while rotating the model by 15-degree increments. Identify which geometry produces the largest flash. If the gem goes dark throughout a full quadrant, change the surrounding light structure before painting more sparkle.

#### Construct the working assembly

In Blender, establish named reference empties at the load path, contact plane and extreme moving positions. Make a blockout that can be operated with just a few transforms. Validate proportions against the same field of view as the strongest reference. Compare a straight-on view with a three-quarter view and mark perspective uncertainties. Freeze a copy of the approved cage. Keep mirrors, arrays, booleans and bevels editable on the source and test an evaluated duplicate for export.

Draw a section through the most visible joint. Give every exposed sheet thickness, a plausible termination, and either a gap for motion or a positive connection. Separate rotating and stationary pieces before detailing. Choose which edges came from machining, bending, casting or wear and assign different radii. A band of uninterrupted reflected light across a rolled surface is a stronger test than a dense wireframe. Fix narrow triangles on broad highlights and place poles where reflections change slowly.

Name the parent, local pivot axis, travel limits and rest transform of every independent part. Build Studio attachments from those reference axes. Use a dedicated simplified collision representation, test it against the full swept shape and keep cosmetic shells from silently changing the mass of an assembly. Where the subject moves, choose one owner for each degree of freedom. Never drive the same hinge with competing scripted transforms and physical constraints.

#### Tuning study

Make a reproducible study of a glint traveling along the gemstone seat. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are facet count, prong height, rim bevel. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Turn under a narrow strip light. Count distinct facet flashes and remove permanent painted sparkles. Confirm a distant icon still reads at inventory scale.

#### Implementation and handoff

Implement the jewelry and cut gemstones pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 16

### Hero rock retopology

#### Creative direction

Reduce a complex sculpt without losing the negative spaces or chipped outline that identify it. Make the high-detail and game meshes interchangeable from the intended camera.

#### Construction

Paint a protection mask along contour changes, arches and severe normal breaks. Collapse interior flats first. Rebuild triangles around concave silhouettes manually, then project the simplified surface back onto the sculpt without sealing tiny through-holes. Re-bake against the final topology.

#### First experiment

Compare reductions to 65%, 35% and 15% of the initial game mesh budget. Render each at the transition distance over the same bright background. Measure the largest outline drift in screen pixels. Prefer the leanest version that holds the negative spaces and the agreed silhouette tolerance.

#### Grow forms from structural rules

Draw the contact footprint, the upward or outward growth direction and the empty shapes that must survive the first read. Establish one large rhythm, an interrupted middle rhythm and a set of rare fine exceptions. Build from a deterministic seed and provide a way to lock an approved specimen while regenerating its neighbors. Keep an authored override mask for paths, important silhouettes, sightlines and places where players interact.

Use curves, guide points or sculpted source masses to record the causes of shape. Store orientation, radius and a stable local frame at each sample. Thin details should attach to a load-bearing parent, point toward a plausible influence and taper before ending. When a surface is generated, check for reversed faces, self-intersections, degenerate slivers and implausible intersections with the supporting surface. When scattering imported elements, reuse carefully chosen source assets and vary their placement based on habitat and local shape.

Test the composition from the least flattering side. Remove thirty percent of the tiny detail in a comparison copy. If the essential form disappears, redistribute effort into the middle scale. If the simplified copy reads better, keep it and reserve the finer treatment for a close encounter. Bake static complexity offline where it does not need to react. Include a debug view of the guides, exclusions and seed so the layout can be reproduced.

#### Tuning study

Make a reproducible study of the smallest surviving through-hole. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are edge screen error, reduction ratio, transition range. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Move from Blender to Studio

Work from authorized references and original construction. For a named product, identify its exact version, collect multiple views and separate verified dimensions from measurements inferred from photographs. Keep an evidence list. For a fictional object, derive a proportion sheet from one familiar scale anchor. Document the conversion from source units to studs. Import a simple dimensioned test with a forward marker before exporting the complete model.

Deliver a named, editable source collection and a clean export collection. Apply necessary modifiers to duplicates, preserve the intended shading splits and test the actual import in Studio. Check pivots, front direction, scale, material slots and any bone rest matrices before adding behavior. Distinguish surfaces that must remain separate from ones that can share a MeshPart or material. Do not hide an unfinished underside from an inspection camera.

Create original surface maps where needed. Use a consistent texel scale, lay out islands by visibility and bake only details that do not need to break the outline. Capture a turntable under broad neutral light and a second in the intended scene. Record triangle, material, collision and draw-cost observations at a typical simultaneous instance count. Preserve defining gaps and edge breaks in the distant representation.

#### Acceptance shot

Compare binary silhouettes in eight directions and flag the worst edge deviation. Walk slowly across each distance transition and correct any visible hole collapse.

#### Implementation and handoff

Implement the hero rock retopology pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

