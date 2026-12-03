# DCC-MCP Godot Asset Store

<p align="center">
  <img src="docs/assets/dcc-asset-godot-store.svg" alt="DCC-MCP · GODOT-ASSET-STORE" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents; `dcc-mcp-cli`
remains a compatibility executable in distributions that include it. If
`dccmcp` is missing, ask the user before installing the latest official release:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
```

Only after the user explicitly confirms the update:

```bash
dccmcp update
```

`update` downloads and stages the latest CLI for a later eligible launch. Run it
from the executable you intend to update. It
does not update a running `dcc-mcp-server`; update that server in its own
environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


![Workflow showcase](docs/images/dcc-asset-godot-store-showcase.webp)

Discover and download reusable packages from the
[Godot Asset Store](https://store.godotengine.org/) without coupling remote
catalog logic to the Godot adapter.

The provider returns a `godot_asset_package` containing the archive path,
SHA-256 digest, package type, version compatibility, license, and source URLs.
The companion `godot-assets` host skill in the Godot adapter plans and installs
that package into a Godot project; it is not bundled in this repository. Make
the host skill available separately before handing it the returned package.

## Install

```bash
dccmcp marketplace install dcc-asset-godot-store
```

The official marketplace lists this provider. `marketplace add` adds a catalog
source, not an individual provider repository. The catalog pins a source
revision, which can differ from the current repository main branch; inspect the
selected entry before installation.

## Tools

- `search_godot_assets`
- `inspect_godot_asset`
- `download_godot_asset`

`download_godot_asset` supports free packages and requires explicit acceptance
of the [Godot Asset Store terms](https://store.godotengine.org/terms/).
It selects the first matching version in the order returned by the store, not
an independently sorted newest version. Godot compatibility filtering occurs
only when `godot_version` is supplied. The SHA-256 is computed locally and is
not compared with a trusted upstream digest.

Downloads can overwrite an existing archive with the same name and use a
same-name `.part` file in `output_dir`; use a new or empty directory. The
current download schema marks the operation non-destructive despite this.
