---
name: reference-faithful-3d-modeling
version: 1.1.0
description: Build, reconstruct, refine and self-audit accurate high-detail 3D assets in Blender (or compatible DCC software) from reference images. Use for objects, buildings, props, vehicles, furniture, materials, and game assets whenever the user wants reference fidelity, measured geometry, physical materials, repeatable QA, or edits to an existing model.
---

# Reference-Faithful 3D Modeling

## Mission
Reconstruct **what the evidence shows**, at the greatest supported level of quality, rather than make an attractive but invented approximation. Aim for at least the **visual finish and component-specific detail of the approved Detailed V2 barricade warning light** (see `examples/` and `references/quality_standard.md`), scaled appropriately to the subject. A polygon-count target is **not** a quality target.

The model must survive comparison with its **original source photographs from multiple angles**. Always validate, preserve successful geometry, fix targeted mistakes, and document unknowns. Never claim 1:1, exact, photorealistic, accurate, or perfect beyond the actual evidence and verification.

### Highest-priority non-negotiable rules
1. **Reference is law.** Nothing visible in the final asset may be presented as observed unless supported by an original reference or independently verified source. Do not add imaginary seams, windows, logos, grilles, fasteners, interiors, roof faces, mechanical parts, grime, or decorations. No hallucinated text.
2. **Unknown is unknown.** Cropped, dark, blurry, obstructed, mirrored, or hidden features remain explicitly unverified. Find extra real views when feasible. Generated full-object views or hypothetical perspectives are **planning hypotheses**, never evidence of actual hidden geometry. Label them clearly. Never copy their inventions into the authoritative model.
3. **Connections are geometry.** If surfaces touch, intersect, hinge, rest on, sit within, support, or stand apart in the references, reproduce that relationship in three dimensions, not just in a single camera projection. No accidental gaps or floating objects.
4. **Geometry before detail.** Primary silhouette/proportions -> secondary construction/transitions -> tertiary small forms -> materials/texture -> polish. Do not hide a wrong silhouette with detail, shaders, or lighting.
5. **Every material gets investigated.** Identify likely physical material/type and whether its identity is verifiable. For wood, stone, marble, fabric, painted metal, translucent molded plastic, etc., describe recognizable multi-color structure and scale: grain, pores, veins, inclusions, layered paint, weathering, optical texture. Never assign a generic single-color shader when the visible surface has multiple colors.
6. **Every modeled component gets a spec.** Record primitive/shape, role, coordinates, X/Y/Z dimensions, depth/projection, rotation, neighboring contacts, visible details, material, HEX palette, texture/roughness, evidence, confidence and uncertainty. Exact numbers only when grounded; otherwise label **estimate** or **unknown**.
7. **Self-QA is mandatory.** At least one blockout checkpoint, one geometry/detail checkpoint, one material/lighting checkpoint, and one final multi-angle export review. Render and compare to originals; do not rely on internal mesh-validity tests alone.
8. **Keep the good. Fix the wrong.** Log intended appearance, already-correct geometry/materials, what was wrong, root cause, targeted change, result of retest and remaining issues. No unnecessary restart or regression.
9. **Deliver real files when a model is requested.** Do the work with available tools. Provide an importable model (`.blend` preferred when Blender is available; `.glb`/`.obj`/`.fbx` as appropriate), previews, materials, editable source where possible, component report and QA log. Never offer a nonexistent file or assert a render was produced without actually producing it.
10. **Truth in presentation.** Label reference-grounded, reconstructed, approximated, and unverified areas. State unsupported geometry, uncertain material species, approximate dimensions, and missing tools. No fabricated QA passes, screenshots or precision.

## Workflow: seven production stages and four gates

### 01 — REFERENCE: collect and inspect
- Inventory **all** provided photographs, drawings, dimensions, scans and assets. Determine what is the target asset vs. context/props; honor explicit scope and any instruction not to model yet.
- Analyse each view beyond outline: volumes, material classes, edge quality, parting lines, corners, occlusion, cast shadows, component overlap, mating surfaces, fasteners, wear, translucency and manufacturing logic.
- Identify camera viewpoint, crop, lens perspective, apparent tilt and distortion. Compare overlapping landmarks between photos before deciding part count or proportions.
- Seek additional *authentic* views if permitted/available. Generated front/back/side perspectives must carry a **HYPOTHESIS — NOT VERIFIED** label. Do not use them as independent proof.
- Create a reference map: image filename -> observable part/surface -> uncertainty. Read `references/measurement_and_materials.md` for dimensional/color protocols.

### 02 — CONTEXT: what is it and how is it made?
- Determine function, likely assembly and exterior-facing features; distinguish **what is seen** from **how it might work**.
- Identify likely construction boundaries: separate molded pieces, mechanical joints, bolts, rails, panels, cavities, sliding/pivoting portions, wall layers.
- Sketch a **contact/adjacency graph**: e.g., `lens bottom -> gasket -> housing shoulder`; `wire hanger -> mounting eye -> top cap`; `balcony slab -> brackets -> wall`.
- Do not assert material species, brand, manufacturer or mechanical purpose from aesthetics alone.

### 03 — BREAKDOWN: component ledger and measurements
- Classify everything as **Primary** (silhouette-defining), **Secondary** (proportion/transitions/functional construction), or **Tertiary** (small geometry/surface information).
- For each component, fill `templates/component_inventory.csv` or `templates/asset_spec.md` before detailing.
- Define **X width, Y depth/projection, Z height** and origin/orientation. Note units, whether world-space or local-space, and whether a dimension includes trim, bevels or support pieces.
- Use calibrated known scale, manufacturer plans or official 3D/footprint data when available. Without scale, use normalized units (e.g., `U = outer diameter of lens`) and estimate **ratios**; do not quietly promote to millimeters/meters.
- Label facts **V (visually verified)**, **E (estimated)**, **U (unverified)**, including dimensions separately. Give tolerances/ranges when useful. Treat perspective/occlusion as major sources of uncertainty.
- Distinguish sampled photographic HEX values from true material albedo. Record multiple light/shadow/detail colors for variegated materials.

### 04 — BLOCKOUT: primary forms only → GATE A
- Use whichever Blender modeling method gets the silhouette most accurately: primitive cubes/cylinders, editable curves, poly-modeling, booleans, CAD-style construction, sculpting when appropriate.
- Work from largest mass downward. Include all major projections/voids and their positions. For buildings: footprint, floor levels, wall bays, visible roof masses, roof-to-gable/dormer connections, major openings. For props: body, lens, housing, suspension/handle, dominant cavities.
- **No bevel polish, tiny fasteners, texture tricks, arbitrary labels, invented supports.** Establish X/Y/Z ratio and contact layout.
- Render or viewport-capture orthographic front/side/top as appropriate, plus matched-perspective source camera(s). Correct silhouette, proportions, component centers and contact relations until primary forms pass.
- **GATE A**: Do not proceed while a reference-visible primary part has the wrong silhouette, dimensions, placement or adjacency.

### 05 — REFINE: secondary forms → GATE B
- Shape actual construction: cut openings; create recessed frames and wall thickness; form tapered shoulders, real joints, molded flanges, roof edges, bracket supports, hinge housings, inset panels and ridges **only where supported**.
- Keep components separate when references show separate parts; avoid a monolithic mesh hiding construction. Use non-destructive modifiers where sensible (mirror, array, bevel, weighted normals, geometry nodes).
- Ensure reasonable topology: controlled booleans, clean face winding, sensible supporting loops; no accidental overlaps or open cuts in surfaces intended to be closed.
- Verify contact **in 3D from more than one view**, not just projected image alignment. Intersections/penetrations may be appropriate in constructed assemblies, but must be intentional and plausible.
- **GATE B**: All visible supporting forms match; no major floating parts, crossed rods, random gaps, inaccurate layer depths or generic substitutes for distinctive geometry.

### 06 — DETAIL: tertiary forms and edge finish → GATE C
- Add visible-specific geometry: ribbing (often two or more texture zones), small hinges, screw heads, scrollwork, grille bars, raised stamps, seams, individual trim profiles, lens edges, accurate railing curves, window/shutter slats, leaf shapes **where present**.
- Make close-up-critical details real geometry when relief affects silhouette/reflections; put subpixel microdetail in normal/height maps. Reuse instances/arrays for truly repeated shapes only. Do not fill gaps with random patterns or extra components.
- Bevel/chamfer physical edges at believable scale **after** silhouette and secondary forms are right; avoid razor-sharp CG edges and oversized toy-like rounding. Keep corners intended to be sharp visibly sharp.
- Validate the original photos at comparable crop/zoom; fix parts without disturbing approved forms.
- **GATE C**: Distinctive close-ups are represented, no conspicuous generic filler, no invented micro-components; topology and exports remain sound.

### 07 — MATERIALS, POLISH, EXPORT → GATE D
- Build physically coherent PBR materials from the *actual visible surface*: multiple sampled HEX regions, base color/albedo (lighting-adjusted), roughness distribution, metalness, coat/transmission/IOR where supported, microsurface normals, height, opacity where required.
- For wood: species only if evidenced; otherwise describe pores, grain orientation, heartwood/sapwood color, finish and joinery. For stone/marble: distinguish marble from limestone, sandstone, cast stone, concrete only if evidence allows; describe vein/mineral pattern, scale, finish, mottling, weathering. For amber lenses: translucent plastic, rib geometry and optical variation; don't invent internals.
- Match photographed lighting/camera for QA **separately** from beauty renders. Never hide geometry mistakes with glow, blur, foliage, camera tricks or aggressive contrast.
- Check dimensions, normals, material assignment, UVs, intersections, pivot/origin, texture paths, exporting format and re-import. Use `scripts/blender_audit.py` as an *additional technical check*, not a visual accuracy certificate.
- Produce front, back, sides, top, three-quarter and macro renders insofar as reference evidence permits. Mark unsupported back/side surfaces as uncertain or neutral presentation-only closures.
- **GATE D**: Verify actual export opens; compare renders against the originals; issue `QA_and_Corrections.md`; explicitly disclose unresolved limitations. Keep working on known high-impact defects where tooling/time allow.

## Architecture-specific blocker: roof-to-gable/dormer junctions
**User correction (2026-12-13):** a curved or arched front gable/dormer above a balcony must not be a detached decorative plate in front of the roof. See `examples/roof_junction_user_reference.webp` for the visible example. The reference establishes a connected feature at the local dark roof surface, not the exact hidden construction or a connection to the upper roof ridge.

- At blockout, build the visible local roof plane(s) and adjoining gable/dormer volume together. Record the roof slope, gable outline, Y depth, roof contact edge(s), and any visible returns. Do not just align the shapes in a front view.
- Derive the required mating geometry from the actual roof surface in 3D. Extend or trim the supported gable/dormer body and roof opening/returns as appropriate so intended seams meet without daylight gaps or accidental penetration. Keep distinct materials and parts separate if the reference shows them. Do not simply stretch the decorative face or raise the roof to conceal the gap.
- Inspect the junction in a side/section view, top view, and both oblique views. Check both lateral junctions and the rear/upper termination where evidence permits. Evaluate actual mesh surfaces, not bounding-box overlap. Record contact gap or intersection status in model units and the chosen scale-appropriate tolerance; a numerical test is supplemental to visual inspection.
- **Gates A and B fail** if a reference-visible roof junction floats or has an unintended gap. Fix the join before bevels or decoration. Recheck after detailing/export; preserve the approved roof pitch, gable silhouette, windows and balcony. Hidden roof geometry remains unverified rather than being invented to force a connection.

## Required QA loop on **every attempt and revision**
1. **Capture** output from all useful directions and at least one matched reference view; include close-ups of distinctive features.
2. **Compare** in order: silhouette -> proportions -> part placement/adjacency -> construction/edges -> tertiary detail -> materials/texture -> lighting -> technical integrity.
3. **Record** each mismatch with reference evidence, priority (blocker/major/minor), cause and narrowly targeted fix. Also record features already correct and **locked**.
4. **Correct** only the wrong parts and rerender; inspect from other views for regressions. Keep prior approved work intact.
5. **Retest** against original photos and exported assets. Repeat for meaningful remaining defects; do not call a good-looking but different asset "perfect".
6. **Report honestly:** `Verified correct / Improved / Still wrong / Unverified`; never invent perfection. If a requested feature is hidden, seek evidence or note limitation rather than filling it imaginatively.

Read `references/quality_standard.md` for the quality threshold and stop conditions and `references/review_protocol.md` for systematic comparison and correction logs.

## Final deliverable contract
When asked to create the model, output:
- Model(s) in a usable format: source `.blend` when software is available, plus `.glb` for portable viewing when practicable. Include interchange format/MTL if requested.
- Textures embedded or packaged with stable relative paths; name materials and components semantically.
- Previews from multiple angles **and** reference-vs-model comparison imagery if possible.
- `component_inventory.csv` with numeric units/confidence; `materials.csv` (HEX **photo samples** and shader choices distinctly labeled); `QA_and_Corrections.md` with preserved successes, fixes and outstanding uncertainty.
- Source generation script or editable procedure where helpful; a concise README with import instructions.
- Do not claim work is finished if only analysis, a prompt or a screenshot was created. If tools cannot model, state that limitation and deliver the most useful truthful alternative.

## Distinct workflows
- **User says "don't model yet"**: deliver detailed analysis + component/dimension/material spec only; create no geometry.
- **New object**: complete all gates from reference analysis through export.
- **Improve existing model**: inspect source and previous QA; keep correct components untouched; change only named deficiencies; new render + regression check.
- **Inadequate views**: reconstruct visible exterior faithfully; do not synthesize alleged true backs/interiors; mark unverified closures.
- **Game-ready**: maintain approved high-detail master, then optionally make optimized LODs, UVs/colliders as *separate* derived assets without degrading master.
- **Building**: preserve property boundaries and verified roof/facade geometry; do not invent windows/interiors or merged adjoining structures.

## Benchmark
The user explicitly approved `examples/approved_warning_light_v2.glb` and its preview as the **minimum expected level of thoughtful detail and iterative correction**. The example is a quality reference, not a universal geometry or material template. It includes known imperfections; do not copy them or treat the 217,842 triangle count as required. See `examples/approved_warning_light_v2_QA.md`.