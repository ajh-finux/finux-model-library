# Finux asset development workflow — public distribution

This is the public-safe edition of the Finux model-building workflow. Its technical acceptance rules apply to contributions to this independent library. It replaces private checkout, review-transfer and deployment details with portable equivalents. Read [MODEL-REVIEW-PROCEDURE.md](MODEL-REVIEW-PROCEDURE.md) alongside it.

## Repository and editing workflow

Use focused revisions and stable asset IDs. Keep original inputs and full-resolution masters immutable; maintain sources, recipes, runtime exports, previews, manifest and evidence separately. Git is canonical for the manifest, procedure, source identity, contracts and approved versions. Store bulky released binaries with their immutable version and hashes in release assets. Keep stock resources needed for local building in the user's licensed game installation, not public downloads; never import another persistent world's cache.

Research physical scale and authentic construction before geometry. Establish the structural frame, show actual renders, then obtain explicit visual approval of the exact design before optimization. Apply only the narrow pre-approval, appearance-preserving reduction permitted below. After approval, optimize carefully, verify exports, collision and native client behavior, then package. Separate prepared, exported, rendered, packaged, installed and actually verified.

## Concept-to-model conversion: construction method and scale

**Mandatory first stage: establish scale and research the actual construction
method before generating model geometry.** The concept is a design
specification, not merely inspiration for a similarly styled asset. Complete
rules 1 and 2 before beginning geometry; research authentic construction
examples and documented techniques appropriate to the structure, materials,
period and culture. Record the sources actually consulted, scale targets,
construction findings and unresolved assumptions with the revision. A concept
image or contact sheet alone is not a substitute for construction research.
If essential scale or construction evidence is insufficient, resolve that
blocker before generating geometry. Then apply rules 3 and 4, and verify the
findings again whenever geometry changes:

1. **Establish scale.** Use the character depicted in the concept, an actual
   correctly scaled Finux character of the intended species, or another known
   dimension as the reference. Measure or estimate the intended overall width,
   length, height, footprint, roof proportions, floor heights, door clearances,
   and the relative sizes of the principal structural members. Record the
   reference and the target dimensions in metres, including any uncertainty
   caused by perspective or missing dimensions. Do not mistake image framing
   for physical scale or assume human proportions for every culture. Compare
   those targets with measurements from the actual exported model, using a
   correctly scaled reference character where relevant.
2. **Identify how the structure is built.** Examine the concept closely enough
   to reconstruct its construction method: the principal load-bearing frame,
   supporting members, their position, shape, cross-section, thickness, spacing,
   orientation and joints; how roof, walls, foundations and openings relate;
   and how coverings are supported, attached, tensioned, overlapped or allowed
   to hang under gravity. Follow the load path and use the construction
   materials and techniques appropriate to the depicted culture and purpose.
   Roundwood, split timber, sawn beams, bent greenwood, masonry and stretched
   hides are not interchangeable construction systems. Where the concept does
   not reveal a detail, use a plausible solution consistent with its visible
   structure and document the assumption.
3. **Build and check the underlying geometry first.** Establish the scaled
   footprint, massing, roofline, entrance and bare structural framework before
   adding coverings, fine materials or ornament. Inspect actual model renders
   of the framework and compare its proportions and visible structural members
   against the concept. Correct materially different dimensions, silhouettes,
   framing and joinery at this stage. Do not reuse another model's construction
   system merely because its materials or general appearance are similar.
4. **Preserve structural fidelity through subsequent passes.** Check actual
   exported geometry against the recorded scale and construction method at
   every substantive revision. Materials, lighting, decorations and additional
   details must not conceal or substitute for incorrect underlying geometry.
   If the scale or construction remains materially wrong, correct or rebuild
   the affected geometry rather than repeatedly polishing the wrong design.
   Explicit owner-approved departures take precedence and must be recorded.

These are mandatory builder checks, not additional owner-approval or optimisation
gates. Keep the evidence with the model revision. A model is not ready for
visual approval merely because its materials resemble the concept if its
physical scale or construction method does not.


## Shared Finux material library

Reuse available, versioned, compatible materials before creating a new one. Confirm actual bytes and hashes, licences and provenance, UV repeat, course and grain direction. Use appropriate materials for regional construction, not superficially similar screenshots. Authorized private archive access is not permission to redistribute. Store public materials as immutable versioned masters, working-size derivatives, and native-approved runtime derivatives; 512px long-edge default. Lossless transfer parts aren't a second revision. Don't silently overwrite a resource name or change another asset's materials.

## Grass, turf and soil on NWN:EE models

Use authorized opaque tileable material references for soil or grass; broad ground belongs to terrain, not model geometry.
- **Do not model broad grass coverage.** Use the area’s terrain for ordinary outdoor ground and the engine’s native tile grass where appropriate. For integral turf roofs, banks and sod caps, use a coarse textured shell that follows the actual silhouette and grade. Do not attach an ornamental lawn to the building or change gameplay walkmesh surface types to make a placeable look grassy. Native tile grass is a separate feature ([Beamdog release notes](https://www.beamdog.com/news/patch-819315-neverwinter-nights-enhanced-edition/)).
- **Start with zero grass triangles.** Put blade-scale variation, worn ground, soil and damp patches in opaque diffuse textures. Use slope-following UVs on steep faces and a distinct soil treatment on exposed cuts. Change the surface texture before adding polygons. The Storehouse R20 audit measured 23,085 grass triangles alone from 4,617 tufts; do not use per-blade or per-tuft scatter for broad cover.
- **Add silhouette accents only where visible at play distance.** Use a few deliberate cards or pairs only if the cutout and silhouette make a visible difference. One card is two triangles; a crossed pair is four. Keep these out of collision, and verify native alpha, mip shimmer, shadows and overdraw before using them in-game. The shared pack is opaque, not an alpha-card or native-grass-override pack.
- **Review exported evidence.** Reopen the asset and report separate triangle counts for the exposed ground/turf shell, any vegetation and the walkmesh, plus UV scale and texture size. Show actual close and normal play-distance views, and inspect both material seams and terrain seating. Keep the previous approved revision; this guidance does not authorize retroactive optimization or deployment.

### Grass-bearing assets: release check

Before a release, verify **every changed or newly shipped grass-bearing asset** in the final representative area export, not just an isolated model preview. Record the exact asset revision, area or fixture and client build. With native grass enabled, compare calm and windy conditions on and around the bake. Confirm where the engine actually spawns and moves grass, where the surface intentionally remains textured only, and that no grass appears through doors, walls or under the model. A visual bake alone does not turn a roof into a native grass surface.

Check navigation and collision separately: intended paths and doors still work, and a roof or bank that was not meant to be walkable stays that way. Do not reclassify a blocked surface just to get moving grass. If the intended motion or safe placement fails, repair or hold that asset out of the release; a textured-only result is acceptable only where it is the intended, recorded treatment. Keep the zero-blade model baseline and retain actual client evidence. This is a release check, not a barrier to isolated modelling drafts or provisional handoff.

For the **Hill Dwarf Earth-Sheltered Storehouse**, the turf roof is intentionally walkable. Its baked roof surface must join the intended approach from the surrounding bank. In the native client, walk onto the roof and back down from that approach, check roof edges and nearby walls for unintended shortcuts, and verify the entrance and interior route remain usable. Confirm where native grass moves on the same tile export. This model decision is not a default for other roofs.


## Provisional handoff

A provisional handoff is permission to preserve and refine the exact editable revision, not visual approval or permission to optimize/install. Record concept ID, model and revision, native exports, source, material slots and hashes, relevant door and collision resources, actual preview files and checks, limitations and previous approved checkpoint. Submit on a focused branch or licensed artifact; one model per manifest. Coordinator independently verifies package bytes and actual evidence; changes to geometry or materials require review. Keep private inputs out of public branches.

## Automated model-review evidence check

Use the read-only Finux model-review evidence checker when distributed, or the exact authorized source where available. Its checks are evidence integrity, not a substitute for actual visual/native approval. Record its revision, independent expected IDs, prior revision, report and exit status; fix every FAIL. Missing evidence, inaccessible checker or untested behavior must be marked pending, not passed. Run from first geometry export and after every changed export/texture/render set. Keep actual files, renderer/camera/lighting/scale provenance, truecolour lossless previews, source and texture SHA-256, concept and previous-revision matched pairs, and observed inline delivery receipts. An UNVERIFIED result (exit 2 in the existing checker, with valid report) never implies native or owner approval. Use actual artifacts, not synthetic evidence fixtures.

## Mandatory inline visual review (2026-11-29)

Every visual asset revision must include actual preview image(s) displayed inline
in the user-facing chat response, including intermediate iterations, requested
revision comparisons and the final runtime handoff. This is a mandatory
acceptance requirement, not an optional supplement. The owner must be able to
inspect the result directly on desktop or mobile without opening a repository,
download, external page or another application.

- Render the actual current model, textures and relevant posed/animated states
  from the revision being discussed. Label the asset revision, view and whether
  the render is offline or native. Distinguish concept art from model renders;
  never substitute a generated illustration for an actual model preview.
- Present the principal view inline and any additional views necessary to inspect
  the changes (e.g. rear, detail, overhead, open/closed doors or animation).
  Render each individual model view and requested close-up natively at a minimum
  of 1024 x 1024 pixels (1280 x 1280 or higher preferred), with full RGB colour
  and lossless PNG output. Frame the subject to occupy most of the image and
  use matched cameras, lighting and scale for comparisons. Do not substitute
  upscaled thumbnails, reduced colour palettes, lossy compression, screenshots
  of small previews or artificial sharpening for native-resolution rendering.
  Preserve the original full-resolution output. Inline presentation must use
  that full-quality image; normal client-side display scaling is acceptable.
  Verify dimensions, colour mode and fidelity before presenting a revision.
- Persist the original preview files under the asset's previews directory and
  record their hashes with the revision. Links to full-size images, source and
  ZIP files are supplementary; links alone are not a visual review.
- **Send the files, not the paths.** Render and preserve the full-resolution
  PNGs, then put the primary view and required details in the same chat as
  native image attachments or an inline image output that actually renders
  there. Use actual image attachments or the review surface's supported image output if it
  really displays the pixels. Markdown syntax, local or sandbox paths,
  temporary download links, ZIPs, repository links, and assistant-only tool
  images do not prove delivery. Source and archive links may follow as extras.
- **Check what was delivered.** Check that the sent review message includes
  the intended individual image files or visibly rendered images. Where the
  surface exposes an attachment result, match filenames and sizes to the exact
  PNGs; an accepted attachment does not prove inline display. If you cannot
  inspect inline playback, say so. Do not label a model ready for visual
  approval or ask the reviewer to approve images that did not display.
- **Recover a missing or broken preview before moving on.** Reuse the exact
  saved PNGs; do not rerender or rebuild just to fix delivery. Resend only
  missing views as individual native PNG attachments. If the current chat
  cannot deliver or display them, hand the same exact PNGs to an authorized review coordinator. State the exact blocker and
  mark visual review incomplete until the previews are visible. Never make a
  private asset public to get an image to load.
- Apply this gate to every iteration, before/after comparison and final
  handoff without waiting for the reviewer to request the renders again.



### Review image baseline: Finux Neutral v1

Use this preset for new **offline model-review images**. It is a comparison
baseline, not a target brightness for all materials, and not a replacement
for a native NWN appearance check. Keep an existing matched review series on
its original preset, or rerender both sides under Finux Neutral v1 before
comparing them. Never regrade an old preview to make it match.

| Property | Neutral baseline |
| --- | --- |
| File | 1280 × 1280 at 100%, lossless PNG, truecolour RGB, 8 bits per channel, opaque, SDR sRGB. No upscale or sharpening. The existing review minimum remains 1024 × 1024. |
| Colour management (Blender) | Display **sRGB**, view **Standard**, look **None**, exposure **0.0 EV**, additional gamma **1.0**. Disable white-balance overrides, curves, LUTs, bloom, vignettes and auto-exposure. No per-image brightness, contrast or saturation adjustments. |
| Backdrop and lights | Matte, neutral grey backdrop (linear RGB 0.18 per channel). Neutral white key and softer fill (linear RGB 1,1,1); no tinted HDRI or coloured rim. Retain contact shadows so grounding and joinery remain legible. |
| Camera | Orthographic, level roll, no depth of field or motion blur. Use matched front, rear, detail and play-distance presets. Frame the principal model to occupy roughly 75–85% of the longer image dimension. Size the camera from the baseline once, then lock position, orientation, projection, scale and crop for both revisions. |
| Render | Cycles is the reference; start at 64 samples with the same denoiser and fixed seed in each comparison. Raise samples in both renders if noise obscures detail. In another renderer, match the SDR colour transform and use the separate calibration check below; record the actual renderer and settings. |

**Repeatable starting rig for buildings and placeables.** Use local +Z up and
−Y toward the front. Let `D` be the longest physical dimension of the baseline
subject, excluding ground and props not under review, and `C` its bounds centre.
Aim two white square area lights at `C`. Relative to `C`, put the key at
`D × (0.55, −0.75, 1.00)`, size `0.75D`, and the fill at
`D × (−0.70, 0.35, 0.70)`, size `0.90D`. In Blender start with
`2500 × (D / 10 m)² W` and `1000 × (D / 10 m)² W`, respectively, plus a
neutral world (linear RGB 0.50 per channel, strength 0.35). Those are starting
values, not universal pass limits. Record actual world-space light transforms,
sizes, powers and exposure. Do not recompute the rig from changed model
bounds for a before/after pair.

**Check the colour pipeline separately.** When setting up a renderer or
changing its colour configuration, render an unlit, unit-emission RGB chart
through the same output transform. Linear neutral patches at 0.02, 0.18 and
0.90 should produce centre medians of about **39, 118 and 243** on each 8-bit
sRGB channel (within three code values). This verifies the file encoding and
exposure, not the scene lighting or an individual’s display. Keep the chart
out of the model previews. Inspect those previews for clipped non-emissive
highlights, lost shadow detail and colour casts; do not force every asset to
the same average brightness or flatten intentional soot, slate or glazing.

**Tune one thing at a time.** Keep the neutral render. If the model itself is
too bright or flat, test a separate material revision under the unchanged rig.
If adjusting the rig, make and label a separate lighting trial using the
same unchanged export. Record the affected property and before/after value
and units (for example, exposure +0.25 EV, not “15% brighter”). Adopt a new
named preset only after comparing both renders; use that same preset for
subsequent revision comparisons. Record the preset ID, actual colour settings,
camera, light settings and PNG hash in the render evidence. For **native NWN**
comparisons, instead keep the map, time, weather, client graphics, camera and
capture size fixed, and label those frames separately.

Reference: [Blender 4.0 colour-management settings](https://docs.blender.org/manual/en/4.0/render/color_management.html).



## Cultural design profiles

These are Finux design directions, not stock game lore or automatic approval of a particular asset; follow the selected brief and research actual construction, physical scale, materials and their variation before using a profile.

- **Orc:** semi-nomadic, Neolithic-inspired camps, credible load-bearing poles, tied skins and hides, stretched cover and visible hide fastening; entrances and portable furnishings reflect use. Distinct tent flaps, no generic human cottages.
- **Goblin:** emergent scavenged shantytown, simple salvage and opportunistic bracing, reused boards and crude joints, wear and tied repairs consistent with the structure. Avoid elaborate chimney stacks without a design brief.
- **Bugbear:** woodland hunting settlements, organic bent/round timber, secured hide, visible timber joints, elevated access where appropriate. Do not assume masonry foundations unless the design specifically requires them.
- **Hill Dwarf:** low broad earth-sheltered foothill settlement, bonded local stone, properly seated timber, slope-responsive retaining walls and entrances, credible roof and working front, restrained decoration. Heavy stone/slate roofs use individually fitted substantial overlapping slabs, not painted grooves or miniature human-scale slate.
- **Mountain Dwarf:** bedrock/stone construction, substantial piers, credible spans and deep reveals, carefully fitted stone and little timber unless structurally justified. Worn working surfaces and precision coexist.

When reproducing a named reference, use the actual approved bytes and dimensional evidence if accessible. Otherwise mark an independently researched interoperable variant as a new design; never claim exact use of an unpublished reference.

### Heavy stone/slate roof construction reference

The following construction dimensions, based on the Finux R16 design, are a technical reference, not a claim that the original reference assets have been published. Use verified texture bytes for exact reproductions; for independently researched variants, record the new references and material scale.

**Exact slab proportions.** All dimensions below are in metres, and
horizontal roof run means plan distance, not distance along the sloping face.

| Feature | R16 design dimension / method |
| --- | --- |
| Nominal width along eave/ridge | 0.590–0.920; vary per slab, not per roof scale |
| Joint between adjacent slab sides | 0.006 total (0.003 inset at each side); usual solid width 0.584–0.914; cut ends to fit |
| Course advance up horizontal roof run | 0.500 |
| Nominal slab depth along horizontal run | 0.620; head clipped to fit at ridge |
| Nominal headlap | 0.120 in horizontal plan |
| Small butt-edge variation | ±0.018 in horizontal run, clipped at eave; keep reliable coverage |
| Exposed lower-edge lip above deck | 0.105–0.145 vertically |
| Tapered hidden head above deck | 0.063–0.085 vertically |
| Lower face of the reference blank | deck datum minus 0.002; not the installed bearing elevation for every course |
| Dressed bevel at upper perimeter | 0.010–0.021, narrow and restrained |
| Ridge coping | Separate solid saddle cap, 0.780 nominal module along ridge, 0.006 joint (0.774 solid), 0.440 total horizontal saddle width; profile below |
| Texture repeat on slab faces | 0.780 × 0.650 in the reference planar projection; not one stretched texture per roof |

Reference roof pitch is 0.44 rise/run (23.75 degrees), with a 3.0 m horizontal
run per side. At that pitch, 0.620 m projected tile depth is about 0.677 m
along the deck; 0.500 m advance is about 0.546 m along the deck. Adapt the
roof pitch, bay width, eave/rake fit, structural support and edge-cut tiles
to each building; **do not uniformly scale the entire R16 roof or shrink
the individual slabs to fit a smaller building.**

**How to construct the same solid slab shape.** Use roof-local axes x along
the course, y along horizontal upslope run, and z vertical. With the local
deck datum D(y), build the individual reference blank with four lower
corners at D(y)−0.002 and
four upper corners at D(y)+lip on the exposed butt edge and D(y)+head at
the overlapped upslope edge. Use the width, run, lip and head above. The
upper surface tapers continuously from the thick butt to the thinner head.
Create a third ring of four vertices by moving the four original upper
corners down vertically by the bevel distance (the shoulder). Inset the
original upper ring by the bevel distance on each plan edge, recomputing z
on the original sloped top plane (not flattening the top). Triangulate
the closed convex hull of lower ring, shoulder ring and inset top ring;
retain the full bearing perimeter and outward face winding. This is the
actual 12-vertex dressed R15/R16 slab method, not a thin plate or an
extruded cube. The original uses seed 907 for the width/lip/head variation
and hash-derived bevels: for `stoneslab{side}_{row}_{k}`, let key be the
integer represented by the first eight hex characters of SHA-256(name);
bevel = 0.010 + 0.011*(key % 11)/10. Assign one of three approved versioned regional stone variants using `key % 3`.
Maintain staggered side joints, genuine upslope overlap and fitted edges.

**Lay the courses on their actual bearings.** The common lower plane above
specifies the R16 blank, not its assembled position. Placing every slab's
underside on that same plane puts solid stone inside solid stone throughout
the headlap. Fit the first course to an eave starter support. For each higher
course, seat the butt on the actual upper face of the preceding course and
the upslope head on its support. Keep the stepped surface and intended
headlap without floating the butt, crushing the bevel, or changing the stock
scale or runtime texture bytes. Fit to the actual pitch, joints and edge cuts.

For the saddle cap, use a six-point cross-section in the roof-local
horizontal run/height plane centred on the ridge. At run offsets −0.220,
0 and +0.220, use a lower surface following the two deck slopes +0.075
and an upper surface following the two slopes +0.188. Extrude this bent
section along the ridge for the 0.774 m solid module, with outward-facing
triangulation and separate ends. Fit over both top courses. Adapt the
saddle angle to the building's actual pitch. Check for an open ridge,
intersecting coping, unseated headlap and end cuts before export.


Check signed clearance over the headlap for all intersecting plan footprints, measure intended butt and head seating, fitted cuts, and ridge cap clearance. Compare actual reopened export and native behavior; do not claim exact reference materials until their bytes are verified.

## Pre-approval model quality

Before asking the owner to approve a building or placeable, inspect the approved
concept and at least one finished Finux asset of comparable purpose, period or
construction. Use the concept for identity, proportions and distinctive details;
use the Finux asset for material scale, construction and how it reads in game.
Name the exact reference revision and the cues borrowed. Use the
[public asset catalog](../catalog/index.json) to find candidates.
A stock reference or unfinished trial is not a finished Finux benchmark. If the
closest reference is unavailable, state specifically what you could not inspect
and proceed with what is available; do not pretend to have compared it.

Review the actual exported mesh against these criteria:

- **Recognisable at play distance.** Match the approved footprint, height,
  roofline, entrance position, massing and landmarks from comparable angles
  before adding fine detail. Make the intended use legible: a bank should not
  read as a fortress, and a smithy should have a plausible forge, chimney and
  shelter. Do not replace the concept's character with generic ornament.
- **Plausible construction and human scale.** Roofs need convincing thickness,
  eaves, ridge treatment and support. Beams, braces, joints and masonry should
  make structural sense on every visible side. Compare doors, steps, seating,
  openings and approach space against a character or a measured existing model.
  Avoid floating details, gaps, exposed reverse faces and inaccessible hardware.
- **Materials hold up close and at game distance.** Make stone, slate, iron,
  timber, thatch and sod distinct by scale, colour, detail and weathering, not
  just brightness. Align wood grain with structural members; do not stretch
  mapping or hide seams in dark renders. Use the [Granary R13 thatch cues](#thatch-design-reference-2026-11-29)
  for weathered straw, but keep the roof geometry correct for the building:
  e.g. a roundhouse needs a natural flared skirt and a soft crown, not a pinched
  tip or a gabled-roof copy. Check harsh shimmer, tiling and noisy texture in
  a scaled-down view as well as a close view; mark native lighting unverified
  unless checked in game.
- **Complete as a 3D object.** Inspect the back and sides, and the top, underside
  or interior where relevant. A hill-house that must work standalone and
  half-embedded needs a complete sod dome without baked-in terrain. A door that
  opens needs a separate full leaf and a finished opening in closed, intermediate
  and open views. Show a cutaway for stairs or other geometry the exterior hides.
  Check intended separate pieces, scale, fit and motion against the actual mesh;
  distinguish geometry checks from native interaction and pathfinding.
- **Evidence and self-review before handoff.** Show the actual model inline next
  to the approved concept at matching scale, angle and neutral lighting. Include
  front and rear three-quarter views plus close-ups that prove the defining
  details. List the largest differences, fix them in the mesh, then render and
  compare again. Repeat while meaningful differences remain; do not ask the
  owner to find obvious defects in a first pass. Present the specific revision,
  comparison and remaining limitations, or state the exact blocker and the
  best verified intermediate result.

These are design and fit checks, not an optimisation gate. The limited
pre-optimisation pass below is allowed before approval; save standard
optimisation for the owner-approved visual revision. A render, packaged ZIP or supervisor
recommendation does not imply owner approval or native verification.

### Timber and materials audit

Run this audit on the reopened export before requesting visual approval for a
building or constructed placeable. Repeat the affected checks after a
provisional material handoff or any later joinery or materials change.

1. **Trace the structure.** Follow the visible load path from roof and upper
   floors through posts, beams, braces and masonry to the foundation. Check all
   sides, eaves, corners and the underside of any jetty. Beams and braces should
   bear on or join another member; nothing should float, stop against plaster
   without a credible support, or interfere with a door or window. Distinguish
   decorative from load-bearing timbers. Flag purposeless trim and fix or omit
   it as a design decision; do not use this audit to cull hidden faces.
2. **Check openings and material transitions.** Inspect how jambs, lintels,
   sills and frames fit the timber and infill. Close unintended daylight gaps;
   keep intentional reveals, and seat glazing in the frame or sash rather
   than floating behind the opening. Check believable headroom above doors and
   beneath upper floors. On masonry where the reference calls for quoins, use
   larger, bonded corner stones that turn the corner. Check roof edges, end
   grain, exposed faces and foundation returns for believable material changes.
3. **Check scale and weathering.** Compare against the verified, comparable
   Finux material family and record the reference revision. Check material slot
   assignments, UV scale, grain along each timber, end grain on exposed cuts,
   roof course direction, seams and obvious repeats. Keep regional roof
   materials consistent where appropriate. Place wear where use and exposure
   explain it (sills, thresholds, runoff, ground contact); avoid uniform noise
   or darkening the whole model to hide a joint. Inspect close and at intended
   play distance. Record texture dimensions and note any obvious waste or
   unreadable detail. Test compression or resolution reductions as separate
   post-approval optimisation candidates, not as part of this visual gate.

Record the references, what was checked and corrected, and any unresolved
material or native-rendering limits in the revision review. Show inline renders
of the actual export: front and rear, a joinery/opening close-up and a play-scale
view, plus an underside or corner detail where it proves the fix. Resolve
visible defects before requesting approval. Where a needed approved texture is
inaccessible, list it explicitly as provisional for the finishing coordinator
rather than passing it as final.

### Shingle overhang at roof edges

Model the exposed shingle ends a few inches beyond the outer face of the
fascia at the eaves and the bargeboard at the gable rakes. As a Finux visual
default, aim for **50–100 mm (2–4 inches)** of visible projection, measured
in plan from the outside of the finished trim, unless the reference or
design calls for a different detail. The shingles, not the fascia or
soffit, should form the drip edge. Continue the course and its thickness
around exposed corners; keep valleys, abutments and flashing tight rather
than projecting free edges into them.

Reopen the actual export and measure representative eaves and rakes on
each roof section, including dormers and lean-tos. Inspect a close view
from below or edge-on for flush edges, floating strips and gaps, then check
the silhouette at play distance. Record any intentional exceptions before
visual approval.

### Foundation coverage on rolling ground

Ground-set exterior buildings must have a continuous, textured foundation under the exposed outer walls, below the intended front threshold datum. Set the model’s placement origin/zero line and door threshold against the intended access height. Extend only the foundation below that line; do not sink the whole building, lower a doorway, move its pivot or use points, or make the foundation into a walkable floor. Blend the exposed masonry into the wall courses and model the returns so a downhill view never sees an open edge or the underside of the shell.

- For ordinary gently rolling sites, model **at least 0.40 m of continuous visible foundation coverage** below the threshold around ground-contact perimeter walls, unless a specific site or asset approved in the brief requires another treatment. For a known location, use the largest downward drop along those walls at the intended rotation, plus overlap margin, if that exceeds 0.40 m. Use a stepped/deeper foundation or grade the site when a uniform skirt would look wrong. Docks, stilt structures and deliberately suspended assets need their own support design, not a generic solid skirt.
- In the review record give the local threshold height, depth by wall, and any intentional gaps such as a functional doorway. The deepest single vertex is not a foundation measurement. Check all corners and intermediate wall samples. Reopen the actual export and show the rear and at least one side on representative sloped or rolling ground, including a dip between corners. Test the real approach height, collision and door clearance separately from the visible base when evaluating in game. Pre-approval geometry checks do not certify native behavior.

## Thatch design reference (2026-11-29)

Use the Finux Granary R13 roof material as the preferred Finux visual
reference for new and revised thatched assets. The owner preferred its
photographic straw detail and more muted coloration to the procedural
Roundhouse R06 thatch. Consult the actual Granary material, including its
separate exposed cut-stem material, before developing another thatched roof.

- Reuse or adapt the Granary material where appropriate, retaining source
  provenance and licence (the documented Poly Haven CC0 source is
  https://polyhaven.com/a/thatch_roof_angled). Record the exact selected
  texture hashes and UV scale; do not overwrite existing shared resources.
- Default established buildings to weathered, desaturated brown-grey straw,
  with natural silver-grey variation and darker sheltered areas. Reserve
  straw-yellow or golden colouring for explicitly newly thatched buildings.
- Keep strand and bundle scales credible across assets. Avoid uniform
  procedural stripes, conspicuous repeating courses and texture stretching.
  Distinguish packed cut ends at eaves from the main roof field.
- Adapt roof shape, thickness, eaves and ridge construction to the building
  type and regional thatching tradition; do not copy the Granary's gabled
  geometry onto roundhouses or other unrelated designs.
- Compare actual full-resolution model renders against the Granary reference
  under comparable lighting before requesting visual approval. If its
  material is unavailable, report the missing reference rather than silently
  replacing it with an unrelated texture.

## Pre-optimisation: low-impact polygon reduction

Before visual approval, audit the largest geometry contributors in the actual
export and make one bounded, reversible pass where the visual impact is minimal.
Use this on new candidates and when rechecking existing models. Finding no safe
worthwhile reduction is an acceptable result. Do not chase a universal budget.

- Retain the exact original and record before/after triangle counts by model and
  by affected part. Prioritise duplicate or degenerate geometry, proven permanently
  buried faces and overly subdivided small details whose silhouette and shading
  remain effectively unchanged. Where a surface might become visible from below,
  inside, on a slope, or with a door, flap or animation in another state, keep it.
- Preserve scale, construction, silhouette, readable materials, UVs, normals,
  openings, anchors, contacts, collision, walkmeshes and interactions. Do not
  blanket-decimate, resize or compress textures, rewrite collision, or remove
  anything that materially changes the model. More visible simplification is a
  separate design revision, not cleanup.
- Compare reopened before/after exports at matched close and intended play
  distances, including rear/underside views where needed. Record what changed
  and why, actual counts, relevant fit checks and the independent evidence-checker
  result; show the actual renders inline. Restore any reduction that introduces
  a visible flaw or changes function. If something cannot be verified, label it
  incomplete rather than calling it a finished handoff.
- Review deployed models on scratch copies and leave the running resources
  unchanged until separately authorised. This pass does not grant final visual
  approval, broad optimisation, installation or deployment.

## Standard model optimisation pass

Begin the documented optimisation pass only after the owner has explicitly
approved the visual design of that model revision, and complete it before
runtime handoff. Apply this to buildings, placeables, creatures, equipment and
associated meshes. Approval of the concept art is not approval of the model.

Before visual approval, build and refine the model, check basic mesh validity,
check fit and function relevant to the design, and render the actual mesh.
Outside the limited pre-optimisation pass above, do not run vertex/UV
reduction, hidden-face culling, or other optimisation passes on unapproved
preview revisions. A reviewable low-impact reduction does not replace this
post-approval pass. After approval, preserve the approved
baseline and compare the optimised result against it. Return any perceptible
change for visual reapproval before runtime handoff.

1. Preserve an immutable pre-optimisation revision and record the baseline:
   triangle and vertex counts, texture-coordinate counts, material/mesh groups,
   texture dimensions and source/runtime file sizes. Include separate doors,
   furnishings and other dependencies; distinguish per-instance and shared costs.
2. Audit the largest geometry and material contributors first. Prefer deterministic
   tooling: remove proven redundant, degenerate and permanently buried faces;
   weld equivalent vertices and consolidate UV records where the native format
   permits. Preserve winding, hard edges, normals, UV seams, material boundaries,
   transparency, animation/skin weights, node hierarchy and resource names.
   Do not remove faces that can become visible through animation, doors, alternate
   states or viewing angles.
3. Review expensive ornamentation, curves and repeated details for unnecessary
   subdivisions. Prefer sharing compatible textures and materials where it does
   not introduce global asset changes or dependency conflicts. Do not reduce
   texture resolution, alter visible geometry or change the approved design merely
   to meet an arbitrary triangle budget. Treat perceptible simplification as a
   separate reviewable candidate. Prioritise assets repeated across many areas.
4. Preserve origins, hooks, door swing clearance, walkmeshes, collision, animation,
   placement and interaction behaviour. Revalidate any deliberately changed
   collision or attachment geometry. Check mesh indices, finite coordinates,
   degeneracy, dependency closure and native-format compatibility.
5. Render the pre/post meshes with matching cameras, lighting, resolution and
   fixed scale, including relevant detail, rear, overhead and animated-state
   views. Use pixel comparison where feasible; report actual differences and
   inspect them. Do not claim visual equivalence from a count reduction alone.
6. Include an optimisation report with before/after counts, sizes and reductions,
   methods used, visual comparisons, retained dependencies, checks performed,
   unresolved limitations and rollback revision. Keep reusable optimisation tools
   with the source so exports cannot silently undo the pass. Keep runtime payloads
   separate from bulky editable sources and review imagery.
7. Compile and examine in a disposable native NWN:EE review module: measure compiled MDL and texture sizes,
   actual NWSync payload and, where practical, client rendering performance under
   representative repeated placement. Check lighting, shadows, animation,
   collision and interactions. ASCII size and offline renders are not evidence
   of runtime performance gains. Record unavailable native checks as pending,
   not passed; preserve the authorized review and release workflow.

This is a standard asset production step, not a reason to delay authorized native testing. A simple asset with no safe worthwhile reduction may pass
with a documented audit and reason. Retain the approved original for rollback.
Use Smithy R05/R06 (appearance-preserving deduplication) and Bank R06/R07
(reviewable geometry simplification) as examples of the two optimisation tiers;
neither offline result establishes native performance.

### Runtime texture size and installed-model retrofit

Use the size- and status-explicit material directories in this workflow for derived textures. Authoring master versions remain immutable; working candidates, native-approved runtime copies and connector parts use distinct paths.

Use 512 × 512 as the default for ordinary model surface textures, with 512
texels on the long edge for rectangular maps. Keep genuinely small maps at
their existing size. Preserve full-resolution editable masters and the
approved regional material library; this applies to runtime copies, not
source or review deliverables.

- Apply this to new models and to the existing installed catalogue. Start
  the retrofit with the largest runtime textures and the models that use
  them most. Inventory by resource name, provider and content hash so a
  shared texture is counted once, with every known consumer recorded.
- Resize and encode with the correct colour space, alpha semantics and
  mipmaps for the supported NWN format. Keep texture roles and bindings
  intact. Compare the actual model against the full-size baseline at matching
  lighting, camera and scale, both close and at play distance. Keep a larger
  map when comparison shows a meaningful need, such as readable signage,
  intricate focal details or an atlas that serves several distinct surfaces.
  Record why each higher-resolution exception is needed.
- Preserve the approved visual baseline and stage replacements through the
  existing asset install workflow. Check affected consumers, including
  doors, tiles and other modules if they share the resource. Record size
  savings, hashes and rollback inputs; verify native texture rendering,
  transparency and shimmer in a disposable native review module before publishing a batch.
  Source work and staging do not imply a live install or restart.


## Independent native release and integration

Publish only dependency-closed, checksum-verified, legally redistributable artifacts. Record release version separately from native model resrefs, and preserve prior assets/packs. A native pack contains only declared approved resources; provide mergeable appearance rows rather than overwriting a module's full 2DA tables. Validate collision, door transitions, render, and resource lookup in a clean module against the exact archive. Report scope and remaining native limitations; do not label a partial candidate supported. No model release authorizes altering any live module.

## AI translation

The following machine-readable section reproduces the complete human-readable document above, not additional permissions.

```json
{
  "formatVersion": 1,
  "semanticAuthority": "The readable Markdown above is canonical; this exact mirror adds no requirements or permissions.",
  "markdown": "# Finux asset development workflow — public distribution\n\nThis is the public-safe edition of the Finux model-building workflow. Its technical acceptance rules apply to contributions to this independent library. It replaces private checkout, review-transfer and deployment details with portable equivalents. Read [MODEL-REVIEW-PROCEDURE.md](MODEL-REVIEW-PROCEDURE.md) alongside it.\n\n## Repository and editing workflow\n\nUse focused revisions and stable asset IDs. Keep original inputs and full-resolution masters immutable; maintain sources, recipes, runtime exports, previews, manifest and evidence separately. Git is canonical for the manifest, procedure, source identity, contracts and approved versions. Store bulky released binaries with their immutable version and hashes in release assets. Keep stock resources needed for local building in the user's licensed game installation, not public downloads; never import another persistent world's cache.\n\nResearch physical scale and authentic construction before geometry. Establish the structural frame, show actual renders, then obtain explicit visual approval of the exact design before optimization. Apply only the narrow pre-approval, appearance-preserving reduction permitted below. After approval, optimize carefully, verify exports, collision and native client behavior, then package. Separate prepared, exported, rendered, packaged, installed and actually verified.\n\n## Concept-to-model conversion: construction method and scale\n\n**Mandatory first stage: establish scale and research the actual construction\nmethod before generating model geometry.** The concept is a design\nspecification, not merely inspiration for a similarly styled asset. Complete\nrules 1 and 2 before beginning geometry; research authentic construction\nexamples and documented techniques appropriate to the structure, materials,\nperiod and culture. Record the sources actually consulted, scale targets,\nconstruction findings and unresolved assumptions with the revision. A concept\nimage or contact sheet alone is not a substitute for construction research.\nIf essential scale or construction evidence is insufficient, resolve that\nblocker before generating geometry. Then apply rules 3 and 4, and verify the\nfindings again whenever geometry changes:\n\n1. **Establish scale.** Use the character depicted in the concept, an actual\n   correctly scaled Finux character of the intended species, or another known\n   dimension as the reference. Measure or estimate the intended overall width,\n   length, height, footprint, roof proportions, floor heights, door clearances,\n   and the relative sizes of the principal structural members. Record the\n   reference and the target dimensions in metres, including any uncertainty\n   caused by perspective or missing dimensions. Do not mistake image framing\n   for physical scale or assume human proportions for every culture. Compare\n   those targets with measurements from the actual exported model, using a\n   correctly scaled reference character where relevant.\n2. **Identify how the structure is built.** Examine the concept closely enough\n   to reconstruct its construction method: the principal load-bearing frame,\n   supporting members, their position, shape, cross-section, thickness, spacing,\n   orientation and joints; how roof, walls, foundations and openings relate;\n   and how coverings are supported, attached, tensioned, overlapped or allowed\n   to hang under gravity. Follow the load path and use the construction\n   materials and techniques appropriate to the depicted culture and purpose.\n   Roundwood, split timber, sawn beams, bent greenwood, masonry and stretched\n   hides are not interchangeable construction systems. Where the concept does\n   not reveal a detail, use a plausible solution consistent with its visible\n   structure and document the assumption.\n3. **Build and check the underlying geometry first.** Establish the scaled\n   footprint, massing, roofline, entrance and bare structural framework before\n   adding coverings, fine materials or ornament. Inspect actual model renders\n   of the framework and compare its proportions and visible structural members\n   against the concept. Correct materially different dimensions, silhouettes,\n   framing and joinery at this stage. Do not reuse another model's construction\n   system merely because its materials or general appearance are similar.\n4. **Preserve structural fidelity through subsequent passes.** Check actual\n   exported geometry against the recorded scale and construction method at\n   every substantive revision. Materials, lighting, decorations and additional\n   details must not conceal or substitute for incorrect underlying geometry.\n   If the scale or construction remains materially wrong, correct or rebuild\n   the affected geometry rather than repeatedly polishing the wrong design.\n   Explicit owner-approved departures take precedence and must be recorded.\n\nThese are mandatory builder checks, not additional owner-approval or optimisation\ngates. Keep the evidence with the model revision. A model is not ready for\nvisual approval merely because its materials resemble the concept if its\nphysical scale or construction method does not.\n\n\n## Shared Finux material library\n\nReuse available, versioned, compatible materials before creating a new one. Confirm actual bytes and hashes, licences and provenance, UV repeat, course and grain direction. Use appropriate materials for regional construction, not superficially similar screenshots. Authorized private archive access is not permission to redistribute. Store public materials as immutable versioned masters, working-size derivatives, and native-approved runtime derivatives; 512px long-edge default. Lossless transfer parts aren't a second revision. Don't silently overwrite a resource name or change another asset's materials.\n\n## Grass, turf and soil on NWN:EE models\n\nUse authorized opaque tileable material references for soil or grass; broad ground belongs to terrain, not model geometry.\n- **Do not model broad grass coverage.** Use the area’s terrain for ordinary outdoor ground and the engine’s native tile grass where appropriate. For integral turf roofs, banks and sod caps, use a coarse textured shell that follows the actual silhouette and grade. Do not attach an ornamental lawn to the building or change gameplay walkmesh surface types to make a placeable look grassy. Native tile grass is a separate feature ([Beamdog release notes](https://www.beamdog.com/news/patch-819315-neverwinter-nights-enhanced-edition/)).\n- **Start with zero grass triangles.** Put blade-scale variation, worn ground, soil and damp patches in opaque diffuse textures. Use slope-following UVs on steep faces and a distinct soil treatment on exposed cuts. Change the surface texture before adding polygons. The Storehouse R20 audit measured 23,085 grass triangles alone from 4,617 tufts; do not use per-blade or per-tuft scatter for broad cover.\n- **Add silhouette accents only where visible at play distance.** Use a few deliberate cards or pairs only if the cutout and silhouette make a visible difference. One card is two triangles; a crossed pair is four. Keep these out of collision, and verify native alpha, mip shimmer, shadows and overdraw before using them in-game. The shared pack is opaque, not an alpha-card or native-grass-override pack.\n- **Review exported evidence.** Reopen the asset and report separate triangle counts for the exposed ground/turf shell, any vegetation and the walkmesh, plus UV scale and texture size. Show actual close and normal play-distance views, and inspect both material seams and terrain seating. Keep the previous approved revision; this guidance does not authorize retroactive optimization or deployment.\n\n### Grass-bearing assets: release check\n\nBefore a release, verify **every changed or newly shipped grass-bearing asset** in the final representative area export, not just an isolated model preview. Record the exact asset revision, area or fixture and client build. With native grass enabled, compare calm and windy conditions on and around the bake. Confirm where the engine actually spawns and moves grass, where the surface intentionally remains textured only, and that no grass appears through doors, walls or under the model. A visual bake alone does not turn a roof into a native grass surface.\n\nCheck navigation and collision separately: intended paths and doors still work, and a roof or bank that was not meant to be walkable stays that way. Do not reclassify a blocked surface just to get moving grass. If the intended motion or safe placement fails, repair or hold that asset out of the release; a textured-only result is acceptable only where it is the intended, recorded treatment. Keep the zero-blade model baseline and retain actual client evidence. This is a release check, not a barrier to isolated modelling drafts or provisional handoff.\n\nFor the **Hill Dwarf Earth-Sheltered Storehouse**, the turf roof is intentionally walkable. Its baked roof surface must join the intended approach from the surrounding bank. In the native client, walk onto the roof and back down from that approach, check roof edges and nearby walls for unintended shortcuts, and verify the entrance and interior route remain usable. Confirm where native grass moves on the same tile export. This model decision is not a default for other roofs.\n\n\n## Provisional handoff\n\nA provisional handoff is permission to preserve and refine the exact editable revision, not visual approval or permission to optimize/install. Record concept ID, model and revision, native exports, source, material slots and hashes, relevant door and collision resources, actual preview files and checks, limitations and previous approved checkpoint. Submit on a focused branch or licensed artifact; one model per manifest. Coordinator independently verifies package bytes and actual evidence; changes to geometry or materials require review. Keep private inputs out of public branches.\n\n## Automated model-review evidence check\n\nUse the read-only Finux model-review evidence checker when distributed, or the exact authorized source where available. Its checks are evidence integrity, not a substitute for actual visual/native approval. Record its revision, independent expected IDs, prior revision, report and exit status; fix every FAIL. Missing evidence, inaccessible checker or untested behavior must be marked pending, not passed. Run from first geometry export and after every changed export/texture/render set. Keep actual files, renderer/camera/lighting/scale provenance, truecolour lossless previews, source and texture SHA-256, concept and previous-revision matched pairs, and observed inline delivery receipts. An UNVERIFIED result (exit 2 in the existing checker, with valid report) never implies native or owner approval. Use actual artifacts, not synthetic evidence fixtures.\n\n## Mandatory inline visual review (2026-11-29)\n\nEvery visual asset revision must include actual preview image(s) displayed inline\nin the user-facing chat response, including intermediate iterations, requested\nrevision comparisons and the final runtime handoff. This is a mandatory\nacceptance requirement, not an optional supplement. The owner must be able to\ninspect the result directly on desktop or mobile without opening a repository,\ndownload, external page or another application.\n\n- Render the actual current model, textures and relevant posed/animated states\n  from the revision being discussed. Label the asset revision, view and whether\n  the render is offline or native. Distinguish concept art from model renders;\n  never substitute a generated illustration for an actual model preview.\n- Present the principal view inline and any additional views necessary to inspect\n  the changes (e.g. rear, detail, overhead, open/closed doors or animation).\n  Render each individual model view and requested close-up natively at a minimum\n  of 1024 x 1024 pixels (1280 x 1280 or higher preferred), with full RGB colour\n  and lossless PNG output. Frame the subject to occupy most of the image and\n  use matched cameras, lighting and scale for comparisons. Do not substitute\n  upscaled thumbnails, reduced colour palettes, lossy compression, screenshots\n  of small previews or artificial sharpening for native-resolution rendering.\n  Preserve the original full-resolution output. Inline presentation must use\n  that full-quality image; normal client-side display scaling is acceptable.\n  Verify dimensions, colour mode and fidelity before presenting a revision.\n- Persist the original preview files under the asset's previews directory and\n  record their hashes with the revision. Links to full-size images, source and\n  ZIP files are supplementary; links alone are not a visual review.\n- **Send the files, not the paths.** Render and preserve the full-resolution\n  PNGs, then put the primary view and required details in the same chat as\n  native image attachments or an inline image output that actually renders\n  there. Use actual image attachments or the review surface's supported image output if it\n  really displays the pixels. Markdown syntax, local or sandbox paths,\n  temporary download links, ZIPs, repository links, and assistant-only tool\n  images do not prove delivery. Source and archive links may follow as extras.\n- **Check what was delivered.** Check that the sent review message includes\n  the intended individual image files or visibly rendered images. Where the\n  surface exposes an attachment result, match filenames and sizes to the exact\n  PNGs; an accepted attachment does not prove inline display. If you cannot\n  inspect inline playback, say so. Do not label a model ready for visual\n  approval or ask the reviewer to approve images that did not display.\n- **Recover a missing or broken preview before moving on.** Reuse the exact\n  saved PNGs; do not rerender or rebuild just to fix delivery. Resend only\n  missing views as individual native PNG attachments. If the current chat\n  cannot deliver or display them, hand the same exact PNGs to an authorized review coordinator. State the exact blocker and\n  mark visual review incomplete until the previews are visible. Never make a\n  private asset public to get an image to load.\n- Apply this gate to every iteration, before/after comparison and final\n  handoff without waiting for the reviewer to request the renders again.\n\n\n\n### Review image baseline: Finux Neutral v1\n\nUse this preset for new **offline model-review images**. It is a comparison\nbaseline, not a target brightness for all materials, and not a replacement\nfor a native NWN appearance check. Keep an existing matched review series on\nits original preset, or rerender both sides under Finux Neutral v1 before\ncomparing them. Never regrade an old preview to make it match.\n\n| Property | Neutral baseline |\n| --- | --- |\n| File | 1280 × 1280 at 100%, lossless PNG, truecolour RGB, 8 bits per channel, opaque, SDR sRGB. No upscale or sharpening. The existing review minimum remains 1024 × 1024. |\n| Colour management (Blender) | Display **sRGB**, view **Standard**, look **None**, exposure **0.0 EV**, additional gamma **1.0**. Disable white-balance overrides, curves, LUTs, bloom, vignettes and auto-exposure. No per-image brightness, contrast or saturation adjustments. |\n| Backdrop and lights | Matte, neutral grey backdrop (linear RGB 0.18 per channel). Neutral white key and softer fill (linear RGB 1,1,1); no tinted HDRI or coloured rim. Retain contact shadows so grounding and joinery remain legible. |\n| Camera | Orthographic, level roll, no depth of field or motion blur. Use matched front, rear, detail and play-distance presets. Frame the principal model to occupy roughly 75–85% of the longer image dimension. Size the camera from the baseline once, then lock position, orientation, projection, scale and crop for both revisions. |\n| Render | Cycles is the reference; start at 64 samples with the same denoiser and fixed seed in each comparison. Raise samples in both renders if noise obscures detail. In another renderer, match the SDR colour transform and use the separate calibration check below; record the actual renderer and settings. |\n\n**Repeatable starting rig for buildings and placeables.** Use local +Z up and\n−Y toward the front. Let `D` be the longest physical dimension of the baseline\nsubject, excluding ground and props not under review, and `C` its bounds centre.\nAim two white square area lights at `C`. Relative to `C`, put the key at\n`D × (0.55, −0.75, 1.00)`, size `0.75D`, and the fill at\n`D × (−0.70, 0.35, 0.70)`, size `0.90D`. In Blender start with\n`2500 × (D / 10 m)² W` and `1000 × (D / 10 m)² W`, respectively, plus a\nneutral world (linear RGB 0.50 per channel, strength 0.35). Those are starting\nvalues, not universal pass limits. Record actual world-space light transforms,\nsizes, powers and exposure. Do not recompute the rig from changed model\nbounds for a before/after pair.\n\n**Check the colour pipeline separately.** When setting up a renderer or\nchanging its colour configuration, render an unlit, unit-emission RGB chart\nthrough the same output transform. Linear neutral patches at 0.02, 0.18 and\n0.90 should produce centre medians of about **39, 118 and 243** on each 8-bit\nsRGB channel (within three code values). This verifies the file encoding and\nexposure, not the scene lighting or an individual’s display. Keep the chart\nout of the model previews. Inspect those previews for clipped non-emissive\nhighlights, lost shadow detail and colour casts; do not force every asset to\nthe same average brightness or flatten intentional soot, slate or glazing.\n\n**Tune one thing at a time.** Keep the neutral render. If the model itself is\ntoo bright or flat, test a separate material revision under the unchanged rig.\nIf adjusting the rig, make and label a separate lighting trial using the\nsame unchanged export. Record the affected property and before/after value\nand units (for example, exposure +0.25 EV, not “15% brighter”). Adopt a new\nnamed preset only after comparing both renders; use that same preset for\nsubsequent revision comparisons. Record the preset ID, actual colour settings,\ncamera, light settings and PNG hash in the render evidence. For **native NWN**\ncomparisons, instead keep the map, time, weather, client graphics, camera and\ncapture size fixed, and label those frames separately.\n\nReference: [Blender 4.0 colour-management settings](https://docs.blender.org/manual/en/4.0/render/color_management.html).\n\n\n\n## Cultural design profiles\n\nThese are Finux design directions, not stock game lore or automatic approval of a particular asset; follow the selected brief and research actual construction, physical scale, materials and their variation before using a profile.\n\n- **Orc:** semi-nomadic, Neolithic-inspired camps, credible load-bearing poles, tied skins and hides, stretched cover and visible hide fastening; entrances and portable furnishings reflect use. Distinct tent flaps, no generic human cottages.\n- **Goblin:** emergent scavenged shantytown, simple salvage and opportunistic bracing, reused boards and crude joints, wear and tied repairs consistent with the structure. Avoid elaborate chimney stacks without a design brief.\n- **Bugbear:** woodland hunting settlements, organic bent/round timber, secured hide, visible timber joints, elevated access where appropriate. Do not assume masonry foundations unless the design specifically requires them.\n- **Hill Dwarf:** low broad earth-sheltered foothill settlement, bonded local stone, properly seated timber, slope-responsive retaining walls and entrances, credible roof and working front, restrained decoration. Heavy stone/slate roofs use individually fitted substantial overlapping slabs, not painted grooves or miniature human-scale slate.\n- **Mountain Dwarf:** bedrock/stone construction, substantial piers, credible spans and deep reveals, carefully fitted stone and little timber unless structurally justified. Worn working surfaces and precision coexist.\n\nWhen reproducing a named reference, use the actual approved bytes and dimensional evidence if accessible. Otherwise mark an independently researched interoperable variant as a new design; never claim exact use of an unpublished reference.\n\n### Heavy stone/slate roof construction reference\n\nThe following construction dimensions, based on the Finux R16 design, are a technical reference, not a claim that the original reference assets have been published. Use verified texture bytes for exact reproductions; for independently researched variants, record the new references and material scale.\n\n**Exact slab proportions.** All dimensions below are in metres, and\nhorizontal roof run means plan distance, not distance along the sloping face.\n\n| Feature | R16 design dimension / method |\n| --- | --- |\n| Nominal width along eave/ridge | 0.590–0.920; vary per slab, not per roof scale |\n| Joint between adjacent slab sides | 0.006 total (0.003 inset at each side); usual solid width 0.584–0.914; cut ends to fit |\n| Course advance up horizontal roof run | 0.500 |\n| Nominal slab depth along horizontal run | 0.620; head clipped to fit at ridge |\n| Nominal headlap | 0.120 in horizontal plan |\n| Small butt-edge variation | ±0.018 in horizontal run, clipped at eave; keep reliable coverage |\n| Exposed lower-edge lip above deck | 0.105–0.145 vertically |\n| Tapered hidden head above deck | 0.063–0.085 vertically |\n| Lower face of the reference blank | deck datum minus 0.002; not the installed bearing elevation for every course |\n| Dressed bevel at upper perimeter | 0.010–0.021, narrow and restrained |\n| Ridge coping | Separate solid saddle cap, 0.780 nominal module along ridge, 0.006 joint (0.774 solid), 0.440 total horizontal saddle width; profile below |\n| Texture repeat on slab faces | 0.780 × 0.650 in the reference planar projection; not one stretched texture per roof |\n\nReference roof pitch is 0.44 rise/run (23.75 degrees), with a 3.0 m horizontal\nrun per side. At that pitch, 0.620 m projected tile depth is about 0.677 m\nalong the deck; 0.500 m advance is about 0.546 m along the deck. Adapt the\nroof pitch, bay width, eave/rake fit, structural support and edge-cut tiles\nto each building; **do not uniformly scale the entire R16 roof or shrink\nthe individual slabs to fit a smaller building.**\n\n**How to construct the same solid slab shape.** Use roof-local axes x along\nthe course, y along horizontal upslope run, and z vertical. With the local\ndeck datum D(y), build the individual reference blank with four lower\ncorners at D(y)−0.002 and\nfour upper corners at D(y)+lip on the exposed butt edge and D(y)+head at\nthe overlapped upslope edge. Use the width, run, lip and head above. The\nupper surface tapers continuously from the thick butt to the thinner head.\nCreate a third ring of four vertices by moving the four original upper\ncorners down vertically by the bevel distance (the shoulder). Inset the\noriginal upper ring by the bevel distance on each plan edge, recomputing z\non the original sloped top plane (not flattening the top). Triangulate\nthe closed convex hull of lower ring, shoulder ring and inset top ring;\nretain the full bearing perimeter and outward face winding. This is the\nactual 12-vertex dressed R15/R16 slab method, not a thin plate or an\nextruded cube. The original uses seed 907 for the width/lip/head variation\nand hash-derived bevels: for `stoneslab{side}_{row}_{k}`, let key be the\ninteger represented by the first eight hex characters of SHA-256(name);\nbevel = 0.010 + 0.011*(key % 11)/10. Assign one of three approved versioned regional stone variants using `key % 3`.\nMaintain staggered side joints, genuine upslope overlap and fitted edges.\n\n**Lay the courses on their actual bearings.** The common lower plane above\nspecifies the R16 blank, not its assembled position. Placing every slab's\nunderside on that same plane puts solid stone inside solid stone throughout\nthe headlap. Fit the first course to an eave starter support. For each higher\ncourse, seat the butt on the actual upper face of the preceding course and\nthe upslope head on its support. Keep the stepped surface and intended\nheadlap without floating the butt, crushing the bevel, or changing the stock\nscale or runtime texture bytes. Fit to the actual pitch, joints and edge cuts.\n\nFor the saddle cap, use a six-point cross-section in the roof-local\nhorizontal run/height plane centred on the ridge. At run offsets −0.220,\n0 and +0.220, use a lower surface following the two deck slopes +0.075\nand an upper surface following the two slopes +0.188. Extrude this bent\nsection along the ridge for the 0.774 m solid module, with outward-facing\ntriangulation and separate ends. Fit over both top courses. Adapt the\nsaddle angle to the building's actual pitch. Check for an open ridge,\nintersecting coping, unseated headlap and end cuts before export.\n\n\nCheck signed clearance over the headlap for all intersecting plan footprints, measure intended butt and head seating, fitted cuts, and ridge cap clearance. Compare actual reopened export and native behavior; do not claim exact reference materials until their bytes are verified.\n\n## Pre-approval model quality\n\nBefore asking the owner to approve a building or placeable, inspect the approved\nconcept and at least one finished Finux asset of comparable purpose, period or\nconstruction. Use the concept for identity, proportions and distinctive details;\nuse the Finux asset for material scale, construction and how it reads in game.\nName the exact reference revision and the cues borrowed. Use the\n[public asset catalog](../catalog/index.json) to find candidates.\nA stock reference or unfinished trial is not a finished Finux benchmark. If the\nclosest reference is unavailable, state specifically what you could not inspect\nand proceed with what is available; do not pretend to have compared it.\n\nReview the actual exported mesh against these criteria:\n\n- **Recognisable at play distance.** Match the approved footprint, height,\n  roofline, entrance position, massing and landmarks from comparable angles\n  before adding fine detail. Make the intended use legible: a bank should not\n  read as a fortress, and a smithy should have a plausible forge, chimney and\n  shelter. Do not replace the concept's character with generic ornament.\n- **Plausible construction and human scale.** Roofs need convincing thickness,\n  eaves, ridge treatment and support. Beams, braces, joints and masonry should\n  make structural sense on every visible side. Compare doors, steps, seating,\n  openings and approach space against a character or a measured existing model.\n  Avoid floating details, gaps, exposed reverse faces and inaccessible hardware.\n- **Materials hold up close and at game distance.** Make stone, slate, iron,\n  timber, thatch and sod distinct by scale, colour, detail and weathering, not\n  just brightness. Align wood grain with structural members; do not stretch\n  mapping or hide seams in dark renders. Use the [Granary R13 thatch cues](#thatch-design-reference-2026-11-29)\n  for weathered straw, but keep the roof geometry correct for the building:\n  e.g. a roundhouse needs a natural flared skirt and a soft crown, not a pinched\n  tip or a gabled-roof copy. Check harsh shimmer, tiling and noisy texture in\n  a scaled-down view as well as a close view; mark native lighting unverified\n  unless checked in game.\n- **Complete as a 3D object.** Inspect the back and sides, and the top, underside\n  or interior where relevant. A hill-house that must work standalone and\n  half-embedded needs a complete sod dome without baked-in terrain. A door that\n  opens needs a separate full leaf and a finished opening in closed, intermediate\n  and open views. Show a cutaway for stairs or other geometry the exterior hides.\n  Check intended separate pieces, scale, fit and motion against the actual mesh;\n  distinguish geometry checks from native interaction and pathfinding.\n- **Evidence and self-review before handoff.** Show the actual model inline next\n  to the approved concept at matching scale, angle and neutral lighting. Include\n  front and rear three-quarter views plus close-ups that prove the defining\n  details. List the largest differences, fix them in the mesh, then render and\n  compare again. Repeat while meaningful differences remain; do not ask the\n  owner to find obvious defects in a first pass. Present the specific revision,\n  comparison and remaining limitations, or state the exact blocker and the\n  best verified intermediate result.\n\nThese are design and fit checks, not an optimisation gate. The limited\npre-optimisation pass below is allowed before approval; save standard\noptimisation for the owner-approved visual revision. A render, packaged ZIP or supervisor\nrecommendation does not imply owner approval or native verification.\n\n### Timber and materials audit\n\nRun this audit on the reopened export before requesting visual approval for a\nbuilding or constructed placeable. Repeat the affected checks after a\nprovisional material handoff or any later joinery or materials change.\n\n1. **Trace the structure.** Follow the visible load path from roof and upper\n   floors through posts, beams, braces and masonry to the foundation. Check all\n   sides, eaves, corners and the underside of any jetty. Beams and braces should\n   bear on or join another member; nothing should float, stop against plaster\n   without a credible support, or interfere with a door or window. Distinguish\n   decorative from load-bearing timbers. Flag purposeless trim and fix or omit\n   it as a design decision; do not use this audit to cull hidden faces.\n2. **Check openings and material transitions.** Inspect how jambs, lintels,\n   sills and frames fit the timber and infill. Close unintended daylight gaps;\n   keep intentional reveals, and seat glazing in the frame or sash rather\n   than floating behind the opening. Check believable headroom above doors and\n   beneath upper floors. On masonry where the reference calls for quoins, use\n   larger, bonded corner stones that turn the corner. Check roof edges, end\n   grain, exposed faces and foundation returns for believable material changes.\n3. **Check scale and weathering.** Compare against the verified, comparable\n   Finux material family and record the reference revision. Check material slot\n   assignments, UV scale, grain along each timber, end grain on exposed cuts,\n   roof course direction, seams and obvious repeats. Keep regional roof\n   materials consistent where appropriate. Place wear where use and exposure\n   explain it (sills, thresholds, runoff, ground contact); avoid uniform noise\n   or darkening the whole model to hide a joint. Inspect close and at intended\n   play distance. Record texture dimensions and note any obvious waste or\n   unreadable detail. Test compression or resolution reductions as separate\n   post-approval optimisation candidates, not as part of this visual gate.\n\nRecord the references, what was checked and corrected, and any unresolved\nmaterial or native-rendering limits in the revision review. Show inline renders\nof the actual export: front and rear, a joinery/opening close-up and a play-scale\nview, plus an underside or corner detail where it proves the fix. Resolve\nvisible defects before requesting approval. Where a needed approved texture is\ninaccessible, list it explicitly as provisional for the finishing coordinator\nrather than passing it as final.\n\n### Shingle overhang at roof edges\n\nModel the exposed shingle ends a few inches beyond the outer face of the\nfascia at the eaves and the bargeboard at the gable rakes. As a Finux visual\ndefault, aim for **50–100 mm (2–4 inches)** of visible projection, measured\nin plan from the outside of the finished trim, unless the reference or\ndesign calls for a different detail. The shingles, not the fascia or\nsoffit, should form the drip edge. Continue the course and its thickness\naround exposed corners; keep valleys, abutments and flashing tight rather\nthan projecting free edges into them.\n\nReopen the actual export and measure representative eaves and rakes on\neach roof section, including dormers and lean-tos. Inspect a close view\nfrom below or edge-on for flush edges, floating strips and gaps, then check\nthe silhouette at play distance. Record any intentional exceptions before\nvisual approval.\n\n### Foundation coverage on rolling ground\n\nGround-set exterior buildings must have a continuous, textured foundation under the exposed outer walls, below the intended front threshold datum. Set the model’s placement origin/zero line and door threshold against the intended access height. Extend only the foundation below that line; do not sink the whole building, lower a doorway, move its pivot or use points, or make the foundation into a walkable floor. Blend the exposed masonry into the wall courses and model the returns so a downhill view never sees an open edge or the underside of the shell.\n\n- For ordinary gently rolling sites, model **at least 0.40 m of continuous visible foundation coverage** below the threshold around ground-contact perimeter walls, unless a specific site or asset approved in the brief requires another treatment. For a known location, use the largest downward drop along those walls at the intended rotation, plus overlap margin, if that exceeds 0.40 m. Use a stepped/deeper foundation or grade the site when a uniform skirt would look wrong. Docks, stilt structures and deliberately suspended assets need their own support design, not a generic solid skirt.\n- In the review record give the local threshold height, depth by wall, and any intentional gaps such as a functional doorway. The deepest single vertex is not a foundation measurement. Check all corners and intermediate wall samples. Reopen the actual export and show the rear and at least one side on representative sloped or rolling ground, including a dip between corners. Test the real approach height, collision and door clearance separately from the visible base when evaluating in game. Pre-approval geometry checks do not certify native behavior.\n\n## Thatch design reference (2026-11-29)\n\nUse the Finux Granary R13 roof material as the preferred Finux visual\nreference for new and revised thatched assets. The owner preferred its\nphotographic straw detail and more muted coloration to the procedural\nRoundhouse R06 thatch. Consult the actual Granary material, including its\nseparate exposed cut-stem material, before developing another thatched roof.\n\n- Reuse or adapt the Granary material where appropriate, retaining source\n  provenance and licence (the documented Poly Haven CC0 source is\n  https://polyhaven.com/a/thatch_roof_angled). Record the exact selected\n  texture hashes and UV scale; do not overwrite existing shared resources.\n- Default established buildings to weathered, desaturated brown-grey straw,\n  with natural silver-grey variation and darker sheltered areas. Reserve\n  straw-yellow or golden colouring for explicitly newly thatched buildings.\n- Keep strand and bundle scales credible across assets. Avoid uniform\n  procedural stripes, conspicuous repeating courses and texture stretching.\n  Distinguish packed cut ends at eaves from the main roof field.\n- Adapt roof shape, thickness, eaves and ridge construction to the building\n  type and regional thatching tradition; do not copy the Granary's gabled\n  geometry onto roundhouses or other unrelated designs.\n- Compare actual full-resolution model renders against the Granary reference\n  under comparable lighting before requesting visual approval. If its\n  material is unavailable, report the missing reference rather than silently\n  replacing it with an unrelated texture.\n\n## Pre-optimisation: low-impact polygon reduction\n\nBefore visual approval, audit the largest geometry contributors in the actual\nexport and make one bounded, reversible pass where the visual impact is minimal.\nUse this on new candidates and when rechecking existing models. Finding no safe\nworthwhile reduction is an acceptable result. Do not chase a universal budget.\n\n- Retain the exact original and record before/after triangle counts by model and\n  by affected part. Prioritise duplicate or degenerate geometry, proven permanently\n  buried faces and overly subdivided small details whose silhouette and shading\n  remain effectively unchanged. Where a surface might become visible from below,\n  inside, on a slope, or with a door, flap or animation in another state, keep it.\n- Preserve scale, construction, silhouette, readable materials, UVs, normals,\n  openings, anchors, contacts, collision, walkmeshes and interactions. Do not\n  blanket-decimate, resize or compress textures, rewrite collision, or remove\n  anything that materially changes the model. More visible simplification is a\n  separate design revision, not cleanup.\n- Compare reopened before/after exports at matched close and intended play\n  distances, including rear/underside views where needed. Record what changed\n  and why, actual counts, relevant fit checks and the independent evidence-checker\n  result; show the actual renders inline. Restore any reduction that introduces\n  a visible flaw or changes function. If something cannot be verified, label it\n  incomplete rather than calling it a finished handoff.\n- Review deployed models on scratch copies and leave the running resources\n  unchanged until separately authorised. This pass does not grant final visual\n  approval, broad optimisation, installation or deployment.\n\n## Standard model optimisation pass\n\nBegin the documented optimisation pass only after the owner has explicitly\napproved the visual design of that model revision, and complete it before\nruntime handoff. Apply this to buildings, placeables, creatures, equipment and\nassociated meshes. Approval of the concept art is not approval of the model.\n\nBefore visual approval, build and refine the model, check basic mesh validity,\ncheck fit and function relevant to the design, and render the actual mesh.\nOutside the limited pre-optimisation pass above, do not run vertex/UV\nreduction, hidden-face culling, or other optimisation passes on unapproved\npreview revisions. A reviewable low-impact reduction does not replace this\npost-approval pass. After approval, preserve the approved\nbaseline and compare the optimised result against it. Return any perceptible\nchange for visual reapproval before runtime handoff.\n\n1. Preserve an immutable pre-optimisation revision and record the baseline:\n   triangle and vertex counts, texture-coordinate counts, material/mesh groups,\n   texture dimensions and source/runtime file sizes. Include separate doors,\n   furnishings and other dependencies; distinguish per-instance and shared costs.\n2. Audit the largest geometry and material contributors first. Prefer deterministic\n   tooling: remove proven redundant, degenerate and permanently buried faces;\n   weld equivalent vertices and consolidate UV records where the native format\n   permits. Preserve winding, hard edges, normals, UV seams, material boundaries,\n   transparency, animation/skin weights, node hierarchy and resource names.\n   Do not remove faces that can become visible through animation, doors, alternate\n   states or viewing angles.\n3. Review expensive ornamentation, curves and repeated details for unnecessary\n   subdivisions. Prefer sharing compatible textures and materials where it does\n   not introduce global asset changes or dependency conflicts. Do not reduce\n   texture resolution, alter visible geometry or change the approved design merely\n   to meet an arbitrary triangle budget. Treat perceptible simplification as a\n   separate reviewable candidate. Prioritise assets repeated across many areas.\n4. Preserve origins, hooks, door swing clearance, walkmeshes, collision, animation,\n   placement and interaction behaviour. Revalidate any deliberately changed\n   collision or attachment geometry. Check mesh indices, finite coordinates,\n   degeneracy, dependency closure and native-format compatibility.\n5. Render the pre/post meshes with matching cameras, lighting, resolution and\n   fixed scale, including relevant detail, rear, overhead and animated-state\n   views. Use pixel comparison where feasible; report actual differences and\n   inspect them. Do not claim visual equivalence from a count reduction alone.\n6. Include an optimisation report with before/after counts, sizes and reductions,\n   methods used, visual comparisons, retained dependencies, checks performed,\n   unresolved limitations and rollback revision. Keep reusable optimisation tools\n   with the source so exports cannot silently undo the pass. Keep runtime payloads\n   separate from bulky editable sources and review imagery.\n7. Compile and examine in a disposable native NWN:EE review module: measure compiled MDL and texture sizes,\n   actual NWSync payload and, where practical, client rendering performance under\n   representative repeated placement. Check lighting, shadows, animation,\n   collision and interactions. ASCII size and offline renders are not evidence\n   of runtime performance gains. Record unavailable native checks as pending,\n   not passed; preserve the authorized review and release workflow.\n\nThis is a standard asset production step, not a reason to delay authorized native testing. A simple asset with no safe worthwhile reduction may pass\nwith a documented audit and reason. Retain the approved original for rollback.\nUse Smithy R05/R06 (appearance-preserving deduplication) and Bank R06/R07\n(reviewable geometry simplification) as examples of the two optimisation tiers;\nneither offline result establishes native performance.\n\n### Runtime texture size and installed-model retrofit\n\nUse the size- and status-explicit material directories in this workflow for derived textures. Authoring master versions remain immutable; working candidates, native-approved runtime copies and connector parts use distinct paths.\n\nUse 512 × 512 as the default for ordinary model surface textures, with 512\ntexels on the long edge for rectangular maps. Keep genuinely small maps at\ntheir existing size. Preserve full-resolution editable masters and the\napproved regional material library; this applies to runtime copies, not\nsource or review deliverables.\n\n- Apply this to new models and to the existing installed catalogue. Start\n  the retrofit with the largest runtime textures and the models that use\n  them most. Inventory by resource name, provider and content hash so a\n  shared texture is counted once, with every known consumer recorded.\n- Resize and encode with the correct colour space, alpha semantics and\n  mipmaps for the supported NWN format. Keep texture roles and bindings\n  intact. Compare the actual model against the full-size baseline at matching\n  lighting, camera and scale, both close and at play distance. Keep a larger\n  map when comparison shows a meaningful need, such as readable signage,\n  intricate focal details or an atlas that serves several distinct surfaces.\n  Record why each higher-resolution exception is needed.\n- Preserve the approved visual baseline and stage replacements through the\n  existing asset install workflow. Check affected consumers, including\n  doors, tiles and other modules if they share the resource. Record size\n  savings, hashes and rollback inputs; verify native texture rendering,\n  transparency and shimmer in a disposable native review module before publishing a batch.\n  Source work and staging do not imply a live install or restart.\n\n\n## Independent native release and integration\n\nPublish only dependency-closed, checksum-verified, legally redistributable artifacts. Record release version separately from native model resrefs, and preserve prior assets/packs. A native pack contains only declared approved resources; provide mergeable appearance rows rather than overwriting a module's full 2DA tables. Validate collision, door transitions, render, and resource lookup in a clean module against the exact archive. Report scope and remaining native limitations; do not label a partial candidate supported. No model release authorizes altering any live module.\n"
}
```
