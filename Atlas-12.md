# Textures & PBR

## Prompt 1

### Displacement mapping

#### Creative direction

Turn flat rock, bark or masonry into actual relief. Split large contour breaks from hand-sized ridges and fine surface grain. At grazing angles the largest features must eclipse one another, and a crack should close in shadow without looking painted.

#### Construction

Create a high-bit-depth linear height master with a documented neutral level. Apply object scale before subdividing a duplicate in Blender. Test displacement on a narrow strip with a physical ruler. Pin mesh borders, protect sockets and taper the last two edge loops. Sculpt undercuts separately because one height value cannot describe an overhang. Transfer broad relief into the game silhouette, then bake residual detail from the dense original.

#### First experiment

For a one-meter sample, center the height master at 0.5 and test peak excursions of 5, 15 and 35 millimeters. Compare the modifier's actual peak-to-trough measurement to the design target. Sample the narrowest important ridge with several edges across it. Restore volume locally when smoothing the low mesh erases the broken lip.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of a side-lit tile with a chipped exposed edge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are height midpoint, relief amplitude, border taper. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Render a side profile with normals disabled. Check real depth on the rim, a moving glint on the fine relief and no daylight leaking between matched tiles. Keep collision walkable where ornament protrudes.

#### Implementation and handoff

Implement the displacement mapping pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 2

### Texture splatting

#### Creative direction

Let moss collect on damp shelves, exposed stone break through a steep slope and silt fill sheltered cracks. Tie each transition to the geology of the surface.

#### Construction

Combine slope, world height, cavity and a painted override into normalized weights. Add erosion noise only along the meeting edge. Blend source height before computing fine normals. Bake consistent color, roughness and normals to aligned terrain mesh tiles. For native Terrain, lay out equivalent supported material regions with a separate seam treatment.

#### First experiment

Try grass eligibility below 25 degrees and exposed stone above 50, leaving a noisy interval in between. Introduce one painted override where runoff interrupts the slope rule. Compare the same boundary in normal, roughness and color. An edge that moves independently across those channels needs its coordinate system checked.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of a moss shelf where three surfaces meet. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are slope cutoff, moisture bias, blend width. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

View a steep face from above and from below. Overlay the weight sum, repair black zero-weight pixels and test a seam after moving neighboring tiles apart and back.

#### Implementation and handoff

Implement the texture splatting pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 3

### Procedural wood grain

#### Creative direction

Build timber from a shared virtual log. Make adjacent boards siblings with distinct cuts, sapwood, ring spacing and knot placement. End grain should visibly continue the lengthwise pattern.

#### Construction

Distort concentric rings around a tapered trunk axis. Deflect grain around knots before slicing boards. Add saw marks across the fibers and compress roughness near touched edges. Derive splinters along the growth direction. Assign board offsets by stable cut index.

#### First experiment

Take two radial cuts and one tangential cut through the same virtual trunk. Plot a knot where it intersects all three. Keep grain rings continuous around the branch insertion. Preview one board at half the target pixel density to determine whether the tight rings collapse into distracting stripes.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of one plank cut at a diagonal. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are ring width, knot deflection, saw pitch. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Fold the texture over an end and inspect a miter joint. Reject identical knots in adjacent boards, implausible cross grain and dark cracks baked into the specular response.

#### Implementation and handoff

Implement the procedural wood grain pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 4

### Physically based rendering

#### Creative direction

Make two objects with almost the same base color read immediately as different substances under a moving sky. Use worn brass against yellow lacquer as the calibration pair, then transfer the result to the subject.

#### Construction

Isolate exposed conductor, oxidized patches, dust and coated regions with masks. Keep metalness meaningful at clean interiors and blend only over actual coverage changes. Put fingerprints mainly into roughness. Give stamped relief a beveled profile and test with a neutral environmental reflection.

#### First experiment

Build five roughness swatches from 0.15 through 0.75 and illuminate them with the same long rectangle. Pick the narrowest highlight that still shows worn relief. Test bare metal and dielectric paint separately. Use intermediate metalness only for mixed coverage or a justified material response.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of polished metal beside yellow pigment. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are roughness spread, exposed metal coverage, bevel radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Turn off the color texture temporarily. The material should continue to separate by highlight shape. Check whether dark metal is missing a world to reflect before raising its color.

#### Implementation and handoff

Implement the physically based rendering pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 5

### Tile color variation

#### Creative direction

Break up a tiled surface while preserving a recognizable batch and an intentional repair history. Nearby pieces should share kiln or quarry conditions.

#### Construction

Sample one restrained hue shift per production batch and a smaller value shift per tile. Correlate runoff at row breaks. Give a repaired patch slightly different roughness, reserve one rare chipped edge and orient directional marks downhill. Bake the offsets into a compact reusable family.

#### First experiment

Build a six-by-eight roof swatch. Group nearby tiles into batches and restrict initial individual value differences to about 3%. Reserve a stronger change for one small repaired patch. Shuffle only the tile residuals and check that the larger weather pattern remains fixed in the same place.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of an old roof with a replaced corner. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are lot shift, value spread, repair frequency. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Make a contact sheet of a long run. Defocus it to reveal accidental stripes or confetti. Replace outliers that become brighter than the focal object.

#### Implementation and handoff

Implement the tile color variation pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 6

### Peeling paint

#### Creative direction

Age a painted object through a sequence of primer loss, lifted flakes, split pigment and exposed substrate. Let an intact protected zone reveal its original finish.

#### Construction

Draw a moisture path first. Dilate damage around fasteners then stretch cracks along the substrate grain. Generate nested masks for undercoat and bare material. Raise only the curling flake lip, retain a thin shadow at the lift and sculpt a few silhouette flakes on close edges.

#### First experiment

Pick a single 10-centimeter corner of the object and show the complete paint stack in that crop. Vary the exposed primer rim between thin traces and wider patches near shear points. Trace a single crack across the corner and verify its direction changes with the underlying grain.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of the underside of a lifted paint chip. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are peel width, crack bias, primer exposure. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Inspect a chip in cross section under side light. Correct inverted curled normals and remove exposed metal response where intact primer survives.

#### Implementation and handoff

Implement the peeling paint pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 7

### Ambient occlusion baking

#### Creative direction

Ground fixed details with broad socket shade and narrow seam contact. Keep living hinges and movable props free of ghost outlines.

#### Construction

Bake isolated small-radius and assembly-scale occlusion on separate layers. Exclude temporary neighbors. Compare against a white diffuse pass, then blend a restrained cavity contribution into the static surface where justified. Leave a separate editable AO master and preserve bright exposed faces.

#### First experiment

Set one bake radius to the width of the fastener and the second to about four times that width. Compare the ratio of their influence on adjacent clean material. Use the broad pass sparingly and suppress it around removable parts. Look for a dirty halo extending past the supporting lip.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of a detached fastener beside an open socket. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are near radius, assembly radius, cavity mix. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Open every moving section in flat daylight. A former contact line should disappear with the part. Check that the darkest crevice retains detail in a dim room.

#### Implementation and handoff

Implement the ambient occlusion baking pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 8

### Decal projection

#### Creative direction

Wrap an original marking across a folded panel so ink follows material grain, seam stitches and missing fabric. Keep the master vector editable.

#### Construction

Project onto the relaxed mesh in a separate UV set in Blender. Resolve overlaps behind folds, clip by island and transfer the result into final texture coordinates before deformation. Break pigment at raised threads and lower printed roughness only where the ink survives.

#### First experiment

Test a high-contrast spiral with a narrow tapered tail across two seams. Project it before the strongest deformation, then inspect at neutral, half and full tension. Use the spiral's negative space to catch clipping. If a loop pinches closed, correct the local UV stretch before expanding the printed line.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of a marking crossing the deepest fold. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are projection angle, ink breakup, seam loss. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Animate the deepest fold. Inspect letter counters and back faces. Confirm the design stays attached across UV boundaries and does not appear upside down on the reverse.

#### Implementation and handoff

Implement the decal projection pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 9

### Alpha mask foliage

#### Creative direction

Give leaves a detailed perforated silhouette without turning a grove into overlapping rectangular haze. Preserve the broad midrib and irregular negative spaces at distance.

#### Construction

Trace several related fronds with alternating tears and bent tips. Fill transparent border colors from neighboring leaf pixels. Use a supported alpha mode for the imported material. Cut mesh edges closer to major lobes and use real geometry for the longest end splits.

#### First experiment

Draw three negative-space bands, from large cutouts down to fine edge bites. Compare them at 256, 128 and 64 pixels of projected leaf length. Replace any disappearing feature essential to species recognition with a true outline cut. Let insignificant pinholes merge naturally into distant foliage.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of a backlit leaf with three different tears. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are edge dilation, cutout width, minimum frond thickness. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Rotate against sky, snow and a dark wall. Watch for white fringes, sorting flips and disappearing tips. Thicken isolated thin shapes in the distance atlas.

#### Implementation and handoff

Implement the alpha mask foliage pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 10

### Interior mapping illusion

#### Creative direction

Give distant windows a room behind the glass. Let the sill hide more floor as the viewer lowers and let neighboring windows hint at different occupants.

#### Construction

Build a shallow recess with an inset back wall, side returns and one darker prop plane. Compose a family of baked room interiors with consistent vanishing heights. Reserve real depth for reachable windows. Avoid relying on an unavailable per-pixel room shader.

#### First experiment

Mock a recess one quarter of a window width deep. Add a chair silhouette halfway between front and back planes. Walk past from 0 to 60 degrees off axis. Record the angle at which the side return can no longer hide the cheat and switch to fuller construction before that point.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of a side view through two adjoining windows. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are recess depth, interior contrast, room variant count. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Strafe closely past a corner at two heights. Adjust side returns if the far wall leaks past the frame and remove repeated furniture silhouettes across a single elevation.

#### Implementation and handoff

Implement the interior mapping illusion pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 11

### Edge wear and polish

#### Creative direction

Make the object reveal how it is carried, opened or dragged. Differentiate broad polishing from sharp material loss and protected seams.

#### Construction

Intersect a convex curvature mask with painted contact likelihood. Break the line into handling arcs, thin chips and one longer scar. Expose a different underlayer only when the cut reaches it. Shift roughness along habitual grip directions. Keep untouched edges calm.

#### First experiment

Paint five handling arcs along a grip but interrupt at least two with a recess or raised fastener. Compare a broad polish response with a narrow exposed edge. At the intended distance, the touch history should remain legible after reducing color contrast to zero.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of the difference between a grip and a protected edge. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are contact width, chip frequency, polish contrast. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

View normal, roughness and color separately. Remove any uniform white outline and compare against a brand-new copy placed in the same light.

#### Implementation and handoff

Implement the edge wear and polish pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 12

### Tangent normal repair

#### Creative direction

Fix an imported surface whose dents become bumps or whose mirror seam catches a moving stripe. Preserve the intended sculpt and eliminate bake artifacts at their source.

#### Construction

Bake a convex arrow beside a concave groove as a control. Match triangle order between bake and export. Inspect mirrored tangent splits and hard edges. Use a tangent-space OpenGL normal. Invert the green channel once only if the source convention requires conversion.

#### First experiment

Render a control plane with one hemisphere above and one below its center. Test the imported normal on the unmirrored half first. If the vertical light response is wrong globally, inspect convention. If it fails only on the mirror, inspect tangent handedness and the UV split before changing the image.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of a mirrored groove under a sweeping key. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are cage offset, tangent split, bake margin. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Light from four directions. Confirm the arrow stays proud, the groove remains cut in and the repaired seam does not return after reimport.

#### Implementation and handoff

Implement the tangent normal repair pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 13

### Woven carbon fiber

#### Creative direction

Make curved composite panels show a woven structure beneath a smooth resin finish. Let the pattern follow real layup direction around vents and wrap edges.

#### Construction

Construct an over-two under-two twill tile with subtly crowned bundles. Keep broad gloss coherent across the panel and modulate the fiber normal below it at low strength. Use UV guide curves to redirect the weave at a return edge. Reduce pattern contrast toward small projected sizes.

#### First experiment

Place a rectangular reference across the weave and count repeats along the long edge. Preserve that count as the layout bends around the panel. Compare at projected weave periods of eight, four and two pixels. Fade the finest modulation before it becomes a crawling checkerboard.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of the weave bending around an intake. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are bundle width, weave angle, resin roughness. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Drive past a bright strip and check for moiré at three distances. Preserve a clean highlight if a second coating lobe is unavailable.

#### Implementation and handoff

Implement the woven carbon fiber pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 14

### Rain-soaked materials

#### Creative direction

Show the time since rain by separating damp pores, a thin glossy film, pooled water and drying ridges. Give porous and sealed materials different drying orders.

#### Construction

Paint a water-retention field from concavity, cover and gradient. Darken absorbent regions first. Narrow the roughness response only where a continuous film forms. Trace elongated runoff around fasteners and create droplet normals at varied diameters. Author dry, damp and saturated states from the same masks.

#### First experiment

Mark a sheltered ledge, an exposed ridge, a seam and a low pocket. Sketch their drying response at zero, one and three minutes of simulated time. Let an exposed film break apart before the deepest pocket drains. Check that a surface can remain darker even after its sharp reflection is gone.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of a dry spot sheltered by a protrusion. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are retention time, roughness drop, droplet radius. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Move the key across all three states. Remove metallic-looking puddles, vertical pooling and droplets below a completely dry overhang.

#### Implementation and handoff

Implement the rain-soaked materials pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 15

### UV density and padding

#### Creative direction

Set the texture budget from the closest legal camera view. Keep broad flat areas economical and reserve readable texels for inscriptions, faces and interactive contact points.

#### Construction

Apply a numbered checker. Measure one known edge in UV space and world units. Match equivalent surfaces before prioritizing hero islands. Cut along protected creases and pad with dilated edge colors. Test several reduced copies to size gutters from actual bleed.

#### First experiment

Map a reference edge one stud long onto the test atlas. At the closest intended framing measure its screen length. Compare two working densities around that value, then shrink the atlas to a quarter of its width. Record the smallest gutter that preserves the nearby high-contrast seam in the reduced image.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of a painted seam after downsampling. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are texels per stud, gutter width, island priority. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Put a saturated false color behind each island and inspect distant mips. Correct bleeding at the smallest required display size and any mirrored lettering.

#### Implementation and handoff

Implement the uv density and padding pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 16

### Turbulence texture

#### Creative direction

Build a looping texture with slow heavy folds that shed smaller curling edges and dissolve into fine spray. Keep the center coherent enough to communicate force.

#### Construction

Warp a low-frequency field with a second tiled field. Use a periodic time coordinate and advect detail at a different speed from the broad body. Pull narrow high-value strands from ridges. Bake grayscale intensity and coverage separately, then pack an engine-compatible animation.

#### First experiment

Create a four-second cycle with two large billows and a faster band of small curls. Sample the animation at 16 distinct phases for a proof. Interpolate the intended final frame back toward frame zero. If the loop breathes uniformly, stagger the broad and fine phase offsets.

#### Author a material graph with a history

Begin with three source layers named for the substances or physical states involved. Pick an area that should remain nearly unchanged and an area where the transition is most aggressive. Work in meaningful surface units. Define the size of a characteristic feature before deciding noise frequency. Give large form, patch breakup and tiny surface variation independent controls. Avoid feeding one unmodified grayscale cloud into every channel.

Use a broad placement field for where the effect belongs, a directional field for how it travels and a local mask for how it ends. Store each field separately. Bias threshold and softness using local material conditions. Keep a hand-painted correction layer over the generated result. Preview the masks as false colors and check that each region belongs to the intended material. When a region is divided across UV islands, calculate placement in a continuous source coordinate system and bake after the transition is resolved.

Derive color, roughness and relief with different response curves. Let an edge remain visible in one channel after it has disappeared in another. Keep the seed, authoring graph and an approved sample swatch together. Bake expensive source operations ahead of import. Produce a compact variant for repeating pieces with shared source textures, plus a unique patch only where repetition becomes visible in the target camera. Test two copies adjacent and two more rotated to catch baked-in directional lighting.

#### Tuning study

Make a reproducible study of the most obvious curl crossing the loop seam. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are warp amplitude, loop duration, detail drift. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Play the first and last frames in a short ping test. Remove a duplicated endpoint, edge discontinuities and any pattern that appears to travel uphill.

#### Implementation and handoff

Implement the turbulence texture pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 17

### Brushed metal direction

#### Creative direction

Make machining direction legible as the viewer moves around a lathed rim and across a straight milled face. Keep deep nicks rarer than the fine finish.

#### Construction

Build circular tool paths on the rim and parallel strokes on the face. Break them with short cross scratches near contact. Encode restrained orientation in tangent normals and roughness. Approximate the directional response with geometry and maps within the available shading model.

#### First experiment

Compare one set of strokes following a lathe axis with a second mistakenly running across it. Use a single white light sweeping through 90 degrees to expose the difference. Keep fine grooves subordinate to the broad form. Verify the finish still looks plausible when the directional detail filters away.

#### Calibrate the material response

Assemble a miniature material lab with a flat patch, a bevel, a broad curve and the real use case. Give the background enough light and dark structure for a reflection to reveal polish. Preserve the base color without a permanent camera highlight. Use a measured or visually calibrated neutral sample to judge value. Check a smooth reference beside a rough one before painting the microstructure.

Author one set of medium marks that tell a story about manufacturing or use. Work down to subtle directional detail. For each mark decide whether it changes pigment, microsurface slope, coverage, coating or the physical outline. Keep unrelated maps quiet and avoid a noisy rim wherever a mask changes. Use coverage-aware padding for cutouts. If representing depth, compare the apparent shift over a short sideways camera move against the actual thickness of the construction.

Use the smallest credible combination of material, geometry and layered details. Test the broad response under neutral white daylight before trying a stylized colored setting. Disable decorative lights and look for a feature that was actually drawn into the wrong texture. Preserve an editable material study, its applied UV scale and an approved view under a moving light so that later revisions can be judged against a stable example.

#### Tuning study

Make a reproducible study of the transition from a turned rim to a straight face. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are groove pitch, direction bias, scratch depth. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Sweep a long reflection across both features. A fixed painted highlight or vibrating high-frequency stripes fail the pass. Reduce detail frequency before reducing curvature.

#### Implementation and handoff

Implement the brushed metal direction pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

## Prompt 18

### Seamless terrain scans

#### Creative direction

Convert an original scan or authored patch into a clean repeatable environment texture. Keep material variation and remove lighting tied to the capture site.

#### Construction

Separate broad illumination from albedo using neutral reference patches. Repair cast shadows by transplanting matched material. Offset both axes, reconstruct interrupted features, then rebuild aligned relief and roughness. Author a wide secondary variation map to break obvious islands of uniqueness.

#### First experiment

Crop one strong landmark and estimate how often it appears across the longest unbroken wall or ground run. Build three alternate patches that can replace it without a change of scale. Randomize placement from a fixed layout map, then inspect the repeated area from the highest reachable viewpoint.

#### Transfer detail onto the final surface

Keep an editable source, an evaluated high-detail duplicate, the final triangulated game surface and any projection cage in named collections. Align them at the same world origin. Apply scale consistently, inspect outward normals and lock the UV layout before the final bake. Place seams where real construction hides them. Mark intentional overlaps and make unique islands for asymmetric damage or labels. Test the ray distance on the most recessed area and the tightest gap separately.

Run a small diagnostic bake before committing the full map set. Use bright temporary ID colors to reveal rays jumping between adjacent surfaces. Split problematic neighbors into isolated bake groups. Edit the cage locally around narrow gaps instead of inflating it until it hits unrelated detail. Pad the baked islands and inspect a deliberately reduced copy after filtering. Keep masks, heights and directions as data rather than applying a display transform. A tangent normal must match the runtime orientation and the mesh that was actually imported.

Disable each exported channel in turn. Keep silhouette displacement in real surface positions and lighting detail in the normal. Preserve a height, cavity or custom control image as an editable source even if the final receiver has no corresponding slot. Rebuild any essential visual contribution into supported channels or geometry and document the approximation. Repeat the test after export because altered diagonals can change the interpolation even with identical vertex positions.

#### Tuning study

Make a reproducible study of the center of a tiled comparison grid. Use the subject's real viewing distance, screen coverage and scale. Begin with a quiet reference take. Freeze the same camera, animation phase, random seed and environmental conditions while changing one input at a time.

The three controls to explore first are tile extent, illumination radius, landmark density. Define each in plain language, give its unit or discrete choices, choose a defensible initial value and explain the failure at each extreme. Show conservative, preferred and deliberately excessive versions side by side or as a repeatable test sequence. Revisit the two most coupled controls together, since improving one can conceal a fault in the other. Choose the final setting by naming the cue that becomes visible and the distraction it removes. Connect the settings to the actual implementation or editable source graph.

#### Import the authored maps

Deliver the editable material source, final game mesh if changed, texture files and a channel manifest. Name each map by asset, area, role and revision. Record color space, orientation, coverage convention, intended world scale and the reason for the chosen resolution. Retain an unclipped source master and produce a smaller in-game version based on actual screen coverage. Use original or licensed inputs with provenance.

For a suitable MeshPart, test SurfaceAppearance with the appropriate ColorMap, NormalMap, RoughnessMap and MetalnessMap. Roblox tangent normals use the OpenGL convention. Treat non-color maps as data. Check a known raised feature with a moving light. Split packed source channels into supported inputs before applying them. Mark any additional inputs as offline authoring tools unless support has been verified for that particular target. Do not invent a displacement, cavity or custom shader input.

Inspect the rendered result in Studio after content processing. Compare a flat neutral sample against the target and check a lit seam near the edge of the screen. If the final map looks different from the source, isolate conversion, compression, mesh tangents and lighting in that order. Include an asset assignment table and a neutral fallback that communicates the form while textures load.

#### Acceptance shot

Preview a five-by-five tiling and mark repeated landmarks with a grid. Check for gradients crossing opposite edges, scale drift and normal highlights disagreeing with repaired cracks.

#### Implementation and handoff

Implement the seamless terrain scans pass in the current Roblox project. Adapt the reference motifs to the supplied subject, preserving its visual identity and existing systems. If no project is available, create an isolated example with named dependencies and a reproducible setup. Work only on this feature and the smallest supporting changes it requires. Inspect the current hierarchy and source assets before choosing paths. Prefer a reversible, working first pass, then compare it against the acceptance shot and correct the most visible mismatch.

Use the tools available to create real files. For any work that cannot be performed here, supply the executable source, exact Studio placement, required inputs and a concrete verification procedure. For scripted behavior use typed Luau with clear module boundaries, a minimal calling example, bounded work and a teardown path. Keep authoritative changes on the appropriate side of the client-server boundary. For authored art include the editable source or a reproducible recipe with exact settings. Use original or authorized assets. Supply import-ready names and assignments where account access is missing. Never invent uploads, asset IDs or test results.

Measure the cost of the feature against the same scene with it disabled. Check a typical use and the busiest credible case. Report observed frame time, active instances and memory when available, along with the device and graphics level. Preserve the primary visual cue on a lower-cost tier. End with paths to changed files, settings worth adjusting, how to reproduce the acceptance shot and any remaining differences between the target and the tested result. Distinguish observations from estimates.

