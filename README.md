# Finux Model Library

A standalone library of original, redistributable Neverwinter Nights: Enhanced Edition models, material references and building guidance for any module builder. Landscaper, Architect and other tools may consume the same catalog without a runtime dependency.

## Getting started

- [Catalog](catalog/index.json): versioned assets, dependency metadata, checksums and download URLs.
- [Asset workflow](docs/ASSET-WORKFLOW.md) and [model-review procedure](docs/MODEL-REVIEW-PROCEDURE.md).
- [Building contracts](docs/BUILDING-CONTRACTS.md) and [machine-readable contract](contracts/model-library-v1.json).
- [GitHub Releases](https://github.com/ajh-finux/finux-model-library/releases): approved native packages, editable source packages where licensed, checksums and notes.
- [License and provenance policy](LICENSE.md).

This public release repository is not the private development workspace. No stock game assets, private world maps, unapproved references, or private development history are included.

## Consumption

Read each asset manifest and check hashes, resource-name and appearance-table collisions before use. Pin the exact version rather than automatically upgrading. For NWN:EE builders, use native packages and mergeable appearance records, not a complete replacement of your module's tables. For Landscaper or other editors, use catalog metadata, dimensions, anchors and supported lifecycle states as declared. Missing degradation capability means not supported, not an instruction to infer new geometry.

## First preview release

These original assets are published as explicitly authorized previews. Final visual acceptance and untested native behavior remain distinct. They do not require Landscaper. Use the ZIP instructions and merge appearance rows into your own module; the optional HAK contains only the native resources and is not a self-installing pack. Cedar fixture UTPs use numeric appearance rows that must be remapped; the Ranger cabin relies on a user-owned stock texture. Occupied-row Toolset merge and graphical stock-texture resolution are not tested by this preview release.

### Cedar rail fence (four-piece preview kit)

[Download ZIP](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/cedar-rail-fence-R03-preview.zip) · [Optional native HAK](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/fx_cedarr03.hak) · [Manifest](catalog/assets/finux.cedar-rail-fence/R03-preview/manifest.json) · [Installation and limits](catalog/assets/finux.cedar-rail-fence/R03-preview/README.md)

![Actual model preview](catalog/assets/finux.cedar-rail-fence/R03-preview/preview.png)

### Ranger log cabin (native-qualified prototype preview)

[Download ZIP](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/ranger-log-cabin-prototype-1-preview.zip) · [Optional native HAK](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/fx_rangerp1.hak) · [Manifest](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/manifest.json) · [Installation and limits](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/README.md)

![Actual model preview](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/preview.png)

## Contributing

Follow the physical research, visual approval, native evidence and licensing gates in the linked building procedure. A contribution should include its actual source where distributable, compiled runtime output, textures/dependencies, preview renders, stable IDs and hashes, and validation evidence. Unknown rights or an incomplete automatic-import manifest must not be treated as a released asset.

## AI translation

The following machine-readable section reproduces the complete human-readable document above, not additional permissions.

```json
{
  "formatVersion": 1,
  "semanticAuthority": "The readable Markdown above is canonical; this exact mirror adds no requirements or permissions.",
  "markdown": "# Finux Model Library\n\nA standalone library of original, redistributable Neverwinter Nights: Enhanced Edition models, material references and building guidance for any module builder. Landscaper, Architect and other tools may consume the same catalog without a runtime dependency.\n\n## Getting started\n\n- [Catalog](catalog/index.json): versioned assets, dependency metadata, checksums and download URLs.\n- [Asset workflow](docs/ASSET-WORKFLOW.md) and [model-review procedure](docs/MODEL-REVIEW-PROCEDURE.md).\n- [Building contracts](docs/BUILDING-CONTRACTS.md) and [machine-readable contract](contracts/model-library-v1.json).\n- [GitHub Releases](https://github.com/ajh-finux/finux-model-library/releases): approved native packages, editable source packages where licensed, checksums and notes.\n- [License and provenance policy](LICENSE.md).\n\nThis public release repository is not the private development workspace. No stock game assets, private world maps, unapproved references, or private development history are included.\n\n## Consumption\n\nRead each asset manifest and check hashes, resource-name and appearance-table collisions before use. Pin the exact version rather than automatically upgrading. For NWN:EE builders, use native packages and mergeable appearance records, not a complete replacement of your module's tables. For Landscaper or other editors, use catalog metadata, dimensions, anchors and supported lifecycle states as declared. Missing degradation capability means not supported, not an instruction to infer new geometry.\n\n## First preview release\n\nThese original assets are published as explicitly authorized previews. Final visual acceptance and untested native behavior remain distinct. They do not require Landscaper. Use the ZIP instructions and merge appearance rows into your own module; the optional HAK contains only the native resources and is not a self-installing pack. Cedar fixture UTPs use numeric appearance rows that must be remapped; the Ranger cabin relies on a user-owned stock texture. Occupied-row Toolset merge and graphical stock-texture resolution are not tested by this preview release.\n\n### Cedar rail fence (four-piece preview kit)\n\n[Download ZIP](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/cedar-rail-fence-R03-preview.zip) · [Optional native HAK](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/fx_cedarr03.hak) · [Manifest](catalog/assets/finux.cedar-rail-fence/R03-preview/manifest.json) · [Installation and limits](catalog/assets/finux.cedar-rail-fence/R03-preview/README.md)\n\n![Actual model preview](catalog/assets/finux.cedar-rail-fence/R03-preview/preview.png)\n\n### Ranger log cabin (native-qualified prototype preview)\n\n[Download ZIP](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/ranger-log-cabin-prototype-1-preview.zip) · [Optional native HAK](https://github.com/ajh-finux/finux-model-library/releases/download/preview-2026-12-24/fx_rangerp1.hak) · [Manifest](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/manifest.json) · [Installation and limits](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/README.md)\n\n![Actual model preview](catalog/assets/finux.ranger-log-cabin/prototype-1-preview/preview.png)\n\n## Contributing\n\nFollow the physical research, visual approval, native evidence and licensing gates in the linked building procedure. A contribution should include its actual source where distributable, compiled runtime output, textures/dependencies, preview renders, stable IDs and hashes, and validation evidence. Unknown rights or an incomplete automatic-import manifest must not be treated as a released asset.\n"
}
```
