---
name: godot-asset-store
description: Search, inspect, and download reusable packages from the Godot Asset Store.
license: MIT
compatibility: "dcc-mcp-core 0.19+, Python 3.9+"
metadata:
  dcc-mcp:
    version: v0.1.1
    dcc: godot
    layer: domain
    lifecycle: experimental
    tags:
      - asset
      - godot
      - asset-store
      - addon
      - project
      - download
    search-hint: "godot asset store, godot addon, plugin, reusable game asset, download"
    produces: [godot_asset_package]
    tools: tools.yaml
---

# Godot Asset Store

Use this skill to discover and download packages from the Godot Asset Store.
It does not extract or install into a Godot project; its output directory may
still be inside one. Pass the returned `package` to the companion `godot-assets`
skill provided by the Godot adapter, if available, to plan an installation.

Downloads require `accept_terms: true`. Paid assets are reported but are not
downloaded because checkout and license acceptance require an interactive user.
The first version matching the requested filters is selected in store order;
it is not independently sorted by version. Godot compatibility filtering occurs
only when `godot_version` is supplied. SHA-256 is calculated locally, not
compared with a trusted upstream digest.

The download can overwrite a same-name archive and uses a same-name `.part`
file in `output_dir`. Use a new or empty directory to avoid overwriting files.
