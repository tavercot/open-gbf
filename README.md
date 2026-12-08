# Open GBF

A workspace for AI-assisted software development that brings agent plugins, project instructions, and Git repositories into one place.

## Getting started

You need Git, Python 3.11 or later, and SSH access to the repositories you want to clone.

```sh
git clone git@github.com:xandr0x/open-gbf.git
cd open-gbf
```

## Manage repositories

Configure the repositories you want to work with in [workspace.toml](workspace.toml).

| Command | Description |
|---|---|
| `python bin/gbf-workspace list` | List configured repositories. |
| `python bin/gbf-workspace sync` | Synchronize local checkouts. |

Use `python3` on Linux and macOS if required.

Repositories are checked out under `repositories/` by default.

## Plugins

Reusable agent capabilities are provided by [GBF Catalog](https://github.com/tavercot/gbf-catalog).

Follow the catalog's installation guides to configure plugins for your preferred AI coding agent.

## Integrations

Configure external tools and services using the integration guides provided by [GBF Catalog](https://github.com/tavercot/gbf-catalog#integrations).

## Workspace

Open [open-gbf.code-workspace](open-gbf.code-workspace) in VS Code to use the shared workspace configuration.

Agent instructions and workspace conventions are defined in [AGENTS.md](AGENTS.md).

## License

See [LICENSE](LICENSE) for details.
