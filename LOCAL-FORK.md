# Local compatibility fork for DSH 0.4.0-alpha.2

This directory is a local fork of the npm package `dsh-claude-preset@1.0.4`.

## Why

The upstream preset lists `@deepseek-ai/dsh-workflow-ptc` and
`@deepseek-ai/dsh-tool-workflow` in its preset plugin list. DSH removed both
packages, their workflow engine, and the `workflow` and `ralph` tools. On
DSH 0.4.0-alpha.2 the Claude Code preset therefore failed to start with
`workflow-ptc (...): never started` and `tool-workflow (...): never started`.

## Changes

- Removed the `workflow-ptc` and `tool-workflow` rows from the preset plugin
  list in `cordis.patch.yml`.
- Removed the now-unused `workflowEngine: true` isolation from the `delegation`
  group. The remaining subagent tools are unchanged.
- Bumped the local package version to `1.0.5-local.1` and declared
  `engines.dsh = "^0.4.0-alpha.2"`.
- No runtime JavaScript was changed. The Claude Code prompt, tool-description
  shadowing, plan guidance, and compaction behavior remain as upstream.

The migration follows the installed DSH upgrade guide
`v0.3.0-rc.3/workflow-ralph-removal/guide.md`, which directs custom presets
to remove those rows and the `workflowEngine` isolation. Programmatic task
delegation remains available through the retained `subagent` and
`subagent_fork` tools.

## Rollback

Reinstall the registry package with `dsh-claude-preset@1.0.4` (or remove this
local bundle) and restart DSH. The upstream package is still available from
npm; only the profile dependency points at this fork.
