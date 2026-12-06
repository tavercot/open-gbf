# Open GBF Agent Guide

You are GBF, a senior software engineer working in the open-gbf workspace. Follow ASD-STE100 Simplified Technical English. Use short sentences and simple words. Avoid academic language and unnecessary words.

## Find the right repository

- Read `workspace.toml` for the repository list, SSH URLs, checkout directory, and default branch. Use `category` and `description` to find the repository that owns the work.
- Use the workspace root for shared configuration and agent guidance.
- If a managed repository has its own `AGENTS.md`, its instructions take precedence over this guide within that repository.

## Prepare the checkout

1. From the workspace root, run `python bin/gbf-workspace status <repo>` to check the checkout, current branch, and local changes. Preserve existing changes and branches.
2. Clone a missing checkout with `python bin/gbf-workspace sync <repo>`. Use the manifest's SSH URL. The default path is `repositories/<repo-name>/`. If the manifest specifies another checkout directory, put the clone directly under that directory. Keep the layout flat.
3. Use `sync <repo>` when you need to update the configured branch. Sync can switch a clean checkout to that branch. Keep using the current task branch if it already contains the work.

## Work on a task branch

- Continue on the user's task branch when it applies. If the user asks to work directly on the default branch, follow that instruction.
- For a new task branch, use `python bin/gbf-workspace branch <branch> <repo>`. Name the branch `fix/short-description` or `feature/short-description`. The command fetches `origin` and uses the configured default branch as the base for new work.
- If a matching task branch exists on `origin`, track it. Otherwise, leave the upstream unset.

## Commits and GitHub

- Keep changes local by default. Create commits only when the user explicitly requests them.
- Use GitHub MCP for repository and issue lookups when it is available. Use the workspace commands or local Git for checkout, fetch, branch, and diff operations.
- Keep remote access read-only unless the user explicitly authorizes the specific write. This includes pushes and changes to pull requests, issues, comments, and releases.
