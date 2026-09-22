# Upgrading Existing Projects and Agent Hooks

This page applies to repositories using SpecGit v1, an older SpecGit 2 release, or SpecGit 2.1 integrations for Codex, Claude Code, and OpenCode. A global installation provides the CLI, skill, global guidance, and registered host hooks. Each existing repository still needs its own inspection or migration.

## 1. Check the CLI and repository

Run these commands from the repository root:

```sh
specgit --human --version
specgit status --json
specgit init --check --json
```

Confirm that PATH selects 2.1.x and review the capabilities, diagnostics, and remedies from `init --check`. Exit zero means the command succeeded; it does not mean delivery is complete.

## 2. Refresh an existing SpecGit 2 project

Preview project file changes first:

```sh
specgit init --provider github --dry-run --json
```

Apply the reviewed plan:

```sh
specgit init --provider github --json
```

Use `gitlab` instead of `github` for a GitLab project. Initialization maintains `.specgit.yaml`, project agent guidance, and local exclusions. It does not authorize Issue, PR/MR, push, or merge operations.

## 3. Migrate from v1

The v1 `finish`, `accept`, `bind`, `unbind`, and `init --force` commands are retired. Prepare a complete v2 declaration and preview the migration:

```sh
specgit migrate --config-file /path/to/v2-config.yaml --json
```

Review the retired assets, preserved content, and transaction digest. Apply the same reviewed transaction with the exact digest returned by the preview:

```sh
specgit migrate \
  --config-file /path/to/v2-config.yaml \
  --apply \
  --expect '<preview-digest>' \
  --json
```

If the local inventory changes between the two commands, the old digest becomes invalid and a new preview is required. Follow the reported rollback information to restore a migration transaction.

## 4. Install global agent integrations

Codex and OpenCode assets can be previewed and installed together:

```sh
specgit setup \
  --provider github \
  --register-codex \
  --register-opencode \
  --dry-run \
  --json
```

Remove `--dry-run` after reviewing the plan. `--register-opencode` installs the OpenCode skill and global agent guidance.

### Claude Code

Claude Code stores hooks under the `hooks` object in `settings.json`:

```sh
specgit setup \
  --provider github \
  --register-claude \
  --claude-settings "$HOME/.claude/settings.json" \
  --dry-run \
  --json
```

### OpenCode distributions using the Claude protocol

Some OpenCode distributions implement Claude-compatible hook events and input/output framing but load a dedicated `~/.config/opencode/hooks.json`. This file commonly places events such as `PreToolUse`, `PostToolUse`, `SessionStart`, and `Stop` directly at the JSON root. Claude `settings.json` instead wraps them in `{ "hooks": { ... } }`.

SpecGit 2.1.0 `--register-claude` targets Claude `settings.json`. Do not point it directly at a bare OpenCode hook file: the resulting nested `hooks` key is not loaded by OpenCode. For these OpenCode distributions:

1. Use `--register-opencode` to install the skill and global guidance.
2. Merge the generated SpecGit `PreToolUse`, `PostToolUse`, `SessionStart`, and `Stop` arrays into the root of OpenCode's `hooks.json`.
3. Preserve existing matchers and DCG, memory, or other hooks; do not replace the whole file.
4. Validate the JSON and restart OpenCode. Global hook files commonly require a restart.

`PreToolUse` checks the Issue work context before file-writing and related tools. `PostToolUse` records changes and starts bounded observation. `SessionStart` injects current context, and `Stop` reports pending or attention states. Host hooks provide immediate feedback but do not replace Git enforcement.

## 5. Install repository Git guards

For host-independent enforcement, install both Git hooks in each repository:

```sh
specgit guard --stage pre-commit --install --json
specgit guard --stage pre-push --install --json
```

The pre-commit guard checks the local Issue checkpoint. The pre-push guard validates every branch ref being pushed and replays stdin to an existing shell hook. SpecGit merges its owned blocks without replacing Husky or other existing hooks. `guard --uninstall` removes only recorded SpecGit blocks.

## 6. Development flow

Inspect duplicate work and select a complete Issue before implementation:

```sh
specgit issue 'feat: concise title' --inspect --json
specgit issue 'feat: concise title' --dry-run --json
```

The Issue must include Why, Scope, Approach, and Acceptance. Create or adopt it before editing files. After implementation, verification, commit, and a real push, preview the native draft with `specgit pr --dry-run`, then create or adopt the PR/MR. Delivery completes only after native readback confirms the target merge and closure of every linked Issue.
