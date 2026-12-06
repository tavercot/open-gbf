# Open GBF

Open GBF is a workspace for AI-assisted software development. It brings reusable agent skills, project instructions, and local Git checkouts into one place.

## Get started

You need Git, Python 3.11 or later, and SSH access to the GitHub repositories you want to clone. Run the workspace commands from the root of `open-gbf`.

### Windows (PowerShell)

```powershell
git clone git@github.com:xandr0x/open-gbf.git
Set-Location open-gbf
python bin/gbf-workspace list
```

If Windows exposes Python through the launcher, use `py -3` in place of `python`.

### Linux and macOS

```sh
git clone git@github.com:xandr0x/open-gbf.git
cd open-gbf
python3 bin/gbf-workspace list
```

## Manage checkouts

1. List the repositories you want in [workspace.toml](workspace.toml).
2. Run `python bin/gbf-workspace sync` on Windows or `python3 bin/gbf-workspace sync` on Linux and macOS. By default, checkouts go under `repositories/`.
3. If you use VS Code, open [open-gbf.code-workspace](open-gbf.code-workspace) to load the configured folders, extension recommendations, and shared settings. These include `"git.repositoryScanMaxDepth": 2` so VS Code can find Git checkouts at `repositories/<repo-name>/`.

## Choose a workflow

Open this workspace in your coding agent. If it needs file paths, point it to [AGENTS.md](AGENTS.md) for project rules and [`.agents/skills/`](.agents/skills/) for the workflows below.

### Start from an existing ticket

1. **Clarify the ticket if needed.** If the ticket is clear, go to step 3. Otherwise, use [`grill-me`](.agents/skills/grill-me/SKILL.md) to settle open questions. Choose [`grill-with-docs`](.agents/skills/grill-with-docs/SKILL.md) for this step if you also want to record domain terms or architecture decisions in the repository.
2. **Hand off if you want a fresh session.** After the discussion, use [`handoff-to`](.agents/skills/handoff-to/SKILL.md). Open the new session with the ticket and the handoff. If you are staying in the same session, go to step 3.
3. **Implement the ticket.** Run [`implement`](.agents/skills/implement/SKILL.md) with the ticket and any decisions from the discussion.

### Start from a new idea

1. Use [`grill-with-docs`](.agents/skills/grill-with-docs/SKILL.md) to clarify the idea in the context of the repository. Use [`grill-me`](.agents/skills/grill-me/SKILL.md) if you are planning outside a repository.
2. Use [`to-design`](.agents/skills/to-design/SKILL.md) if you need to settle module boundaries or interfaces. If you need to see the behavior or UI to make a decision, build a small prototype first.
3. If you can build the feature in one session, continue with [`implement`](.agents/skills/implement/SKILL.md). If it needs several tickets or sessions, use [`to-spec`](.agents/skills/to-spec/SKILL.md) to publish the agreed scope and behavior, then [`to-tickets`](.agents/skills/to-tickets/SKILL.md) to split the work and record which tickets depend on others.
4. For a multi-ticket feature, keep the discussion, spec, and ticket creation in the same session. Then use [`implement`](.agents/skills/implement/SKILL.md) in a fresh session for each ticket. Give it the ticket and the spec, and start with tickets whose dependencies are complete.

This follows [Matt Pocock’s workflow guide](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md#the-main-flow-idea--ship) and uses the skills available in this repository.

## Optional GitHub MCP setup for Codex

The project [Codex configuration](.codex/config.toml) uses `GITHUB_MCP_TOKEN` for GitHub MCP. Set it in the shell that starts Codex. The workspace commands use Git over SSH and work without this token.

**Windows (PowerShell)**

```powershell
$env:GITHUB_MCP_TOKEN = [Environment]::GetEnvironmentVariable('GITHUB_MCP_TOKEN', 'User')
codex
```

This example reads the token from your Windows user environment.

**Linux and macOS (Bash or Zsh)**

```sh
printf 'GitHub MCP token: '
IFS= read -rs GITHUB_MCP_TOKEN
printf '\n'
export GITHUB_MCP_TOKEN
codex
```

If Codex connects to an app server that was already running, restart that server with the token in its environment. In the Codex CLI, run `/mcp` to check that GitHub lists its tools.

## References

- [Matt Pocock’s skills](https://github.com/mattpocock/skills/tree/main)
- [Official Cursor plugins](https://github.com/cursor/plugins)
- [Cursor pstack plugin](https://github.com/cursor/plugins/tree/main/pstack)
