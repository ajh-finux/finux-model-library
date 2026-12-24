# Model-library building contracts

Status: public distribution of relevant draft suite rules for negotiation. This is not a claim of implementation or an approval to publish an asset. Accepted RFCs have precedence; an individual tool's guidance specializes them. The public library is independent of the suite. The originating draft covers other editor tools as well; this edition only carries applicable asset-development rules and the proposed public library additions.

## Shared rules

### research-first
When: New or materially changed physical object, material, landscape, process or cultural practice, including generators, texture-only features and prototypes.

Requirement: Research real-world analogues before choosing physical defaults. Record sources, units, dimensions, materials, construction, weathering, variation, fantasy departures and uncertainty. Reuse accepted research. Pure UI/infrastructure fixes do not require unrelated physical research.

### authority
When: Reading, editing, importing or exporting suite state.

Requirement: Respect accepted RFCs, Git identity, revisioned assets, original provenance, explicit scope and reversible edits. Do not silently replace private sources, authored work or checkpoints.

### verify
When: Claiming implementation or readiness.

Requirement: Pin matching web/engine/assets, verify ordinary interaction on representative disposable data, and distinguish prototype, visual acceptance, native/runtime readback and release. No incomplete or known-blocked PR or rollout.

### ui
When: Adding or modifying controls.

Requirement: Use the suite UI standard, shared zoom, dockable windowshade panes, edge collapse, clear pending Apply/Undo, appropriate input dimensions and compact numeric controls. Keep progress and errors visible.

## Domain rules

### NWN Architect (Building editor)
**architect-domain** — Developing or authoring in this tool.

Research physical construction, player dimensions, support, access, materials, joints, weathering, roofs and grades before choosing defaults. Verify actual model, openings, placement and round-trip.

### NWN Texture Foundry (Material and texture editor/catalog)
**texture-foundry-domain** — Developing or authoring in this tool.

Research size, density, physical materials/palettes, construction, grout, edge, weathering and environment before choosing recipes. Keep individual tessera material colour uniform; use stage review from source, scale and palette to pieces, finish/wear and export. Preserve immutable masters, recipes and versioned assets. Default runtime long edge 512px; justify departures, show actual output at physical scale.

### NWN Placeables Browser (Asset catalog and management)
**placeables-domain** — Developing or authoring in this tool.

Reuse before creating. Require tags and provenance for automatic finished import; route incomplete entries to manual correction. Preserve version and usage dependencies. Culling and export must not silently remove referenced assets. New physical designs inherit research and actual model verification.

## Public asset publication contract (proposed)

- **stableIdentity:** Asset ID and immutable version; per-file SHA-256; native resrefs are case-insensitive and collision-audited.
- **approval:** Only explicit release-authorized redistributable assets. No private references, source history, secrets, stock dependencies or live maps.
- **degradation:** Declare only verified states with separate resources, footprint, anchor, supported collision, and transitions where validated. A viewer may ignore unknown optional extensions.
- **metadata:** Tags and provenance required for automatic finished import. Incomplete imports require manual correction; missing rights prevents public distribution.
- **native:** Provide standalone NWN packages plus per-model dependency metadata and 2DA merge rows; no Landscaper runtime dependency.
- **source:** Editable source/master archive when redistributable; runtime artifacts pinned and checksummed, separately versioned.

## Origin and distribution

The public-safe model procedure and workflow derive from the maintained Finux source. Manifest rules and readable copies are distributed with exact revisions; generated views must mirror the canonical rules without introducing new permissions. Consumer imports must pin immutable releases, respect existing asset provenance and reject missing/corrupt files. See [machine-readable contract](../contracts/model-library-v1.json). Future upstream negotiations may extend this contract, not silently mutate an accepted released version.

## Catalog asset manifests

The minimum draft JSON shape is in [asset manifest schema](../contracts/asset-manifest-v1.schema.json). Stable identity, nonempty tags, dimensions in metres, a declared pivot, provenance and per-resource checksum/license, separate visual/native verification, and explicit degradation states are required. Additional fields are allowed; readers should ignore unknown optional extensions. Schema validity alone does not prove geometry, rights, dependency closure, or native behavior.

## AI translation

The following machine-readable section reproduces the complete human-readable document above, not additional permissions.

```json
{
  "formatVersion": 1,
  "semanticAuthority": "The readable Markdown above is canonical; this exact mirror adds no requirements or permissions.",
  "markdown": "# Model-library building contracts\n\nStatus: public distribution of relevant draft suite rules for negotiation. This is not a claim of implementation or an approval to publish an asset. Accepted RFCs have precedence; an individual tool's guidance specializes them. The public library is independent of the suite. The originating draft covers other editor tools as well; this edition only carries applicable asset-development rules and the proposed public library additions.\n\n## Shared rules\n\n### research-first\nWhen: New or materially changed physical object, material, landscape, process or cultural practice, including generators, texture-only features and prototypes.\n\nRequirement: Research real-world analogues before choosing physical defaults. Record sources, units, dimensions, materials, construction, weathering, variation, fantasy departures and uncertainty. Reuse accepted research. Pure UI/infrastructure fixes do not require unrelated physical research.\n\n### authority\nWhen: Reading, editing, importing or exporting suite state.\n\nRequirement: Respect accepted RFCs, Git identity, revisioned assets, original provenance, explicit scope and reversible edits. Do not silently replace private sources, authored work or checkpoints.\n\n### verify\nWhen: Claiming implementation or readiness.\n\nRequirement: Pin matching web/engine/assets, verify ordinary interaction on representative disposable data, and distinguish prototype, visual acceptance, native/runtime readback and release. No incomplete or known-blocked PR or rollout.\n\n### ui\nWhen: Adding or modifying controls.\n\nRequirement: Use the suite UI standard, shared zoom, dockable windowshade panes, edge collapse, clear pending Apply/Undo, appropriate input dimensions and compact numeric controls. Keep progress and errors visible.\n\n## Domain rules\n\n### NWN Architect (Building editor)\n**architect-domain** — Developing or authoring in this tool.\n\nResearch physical construction, player dimensions, support, access, materials, joints, weathering, roofs and grades before choosing defaults. Verify actual model, openings, placement and round-trip.\n\n### NWN Texture Foundry (Material and texture editor/catalog)\n**texture-foundry-domain** — Developing or authoring in this tool.\n\nResearch size, density, physical materials/palettes, construction, grout, edge, weathering and environment before choosing recipes. Keep individual tessera material colour uniform; use stage review from source, scale and palette to pieces, finish/wear and export. Preserve immutable masters, recipes and versioned assets. Default runtime long edge 512px; justify departures, show actual output at physical scale.\n\n### NWN Placeables Browser (Asset catalog and management)\n**placeables-domain** — Developing or authoring in this tool.\n\nReuse before creating. Require tags and provenance for automatic finished import; route incomplete entries to manual correction. Preserve version and usage dependencies. Culling and export must not silently remove referenced assets. New physical designs inherit research and actual model verification.\n\n## Public asset publication contract (proposed)\n\n- **stableIdentity:** Asset ID and immutable version; per-file SHA-256; native resrefs are case-insensitive and collision-audited.\n- **approval:** Only explicit release-authorized redistributable assets. No private references, source history, secrets, stock dependencies or live maps.\n- **degradation:** Declare only verified states with separate resources, footprint, anchor, supported collision, and transitions where validated. A viewer may ignore unknown optional extensions.\n- **metadata:** Tags and provenance required for automatic finished import. Incomplete imports require manual correction; missing rights prevents public distribution.\n- **native:** Provide standalone NWN packages plus per-model dependency metadata and 2DA merge rows; no Landscaper runtime dependency.\n- **source:** Editable source/master archive when redistributable; runtime artifacts pinned and checksummed, separately versioned.\n\n## Origin and distribution\n\nThe public-safe model procedure and workflow derive from the maintained Finux source. Manifest rules and readable copies are distributed with exact revisions; generated views must mirror the canonical rules without introducing new permissions. Consumer imports must pin immutable releases, respect existing asset provenance and reject missing/corrupt files. See [machine-readable contract](../contracts/model-library-v1.json). Future upstream negotiations may extend this contract, not silently mutate an accepted released version.\n\n## Catalog asset manifests\n\nThe minimum draft JSON shape is in [asset manifest schema](../contracts/asset-manifest-v1.schema.json). Stable identity, nonempty tags, dimensions in metres, a declared pivot, provenance and per-resource checksum/license, separate visual/native verification, and explicit degradation states are required. Additional fields are allowed; readers should ignore unknown optional extensions. Schema validity alone does not prove geometry, rights, dependency closure, or native behavior.\n"
}
```
