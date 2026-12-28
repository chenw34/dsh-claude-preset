# Local compatibility fork for DSH 0.4.0-rc.1

This directory is a local fork of the npm package `dsh-claude-preset@1.0.4`.

## Why

The upstream preset lists `@deepseek-ai/dsh-workflow-ptc` and
`@deepseek-ai/dsh-tool-workflow` in its preset plugin list. DSH removed both
packages, their workflow engine, and the `workflow` and `ralph` tools (removed
since DSH 0.3.0-rc.3, still absent in 0.4.0-rc.1). On DSH 0.4.0-rc.1 the
upstream Claude Code preset fails to load with
`workflow-ptc (...): never started` and `tool-workflow (...): never started`.

## Changes

- Removed the `workflow-ptc` and `tool-workflow` rows from the preset plugin
  list in `cordis.patch.yml`.
- Removed the now-unused `workflowEngine: true` isolation from the `delegation`
  group. The remaining subagent tools are unchanged.
- Declared `engines.dsh = "^0.4.0-rc.1"`, set `peerDependencies` for
  `@deepseek-ai/dsh-agent-preset` and `@deepseek-ai/dsh-compaction-basic` to
  `^0.4.0-rc.1` (both remain `optional: true`), and bumped the local package
  version to `1.0.5-local.2`.
- No runtime JavaScript changes were needed for 0.4.0-rc.1: prompt section
  shadowing, scoped tool-description overrides, plan guidance, and the
  `BasicCompactionEngine.prototype.summarize` subclass override were verified
  against the 0.4.0-rc.1 sources.

## DSH compatibility check and installation

- `engines.dsh: "^0.4.0-rc.1"` satisfies `0.4.0-rc.1` under `semver` (and
  subsequent `0.4.0` releases). DSH's `evaluatePluginCompatibility` returns
  `undefined` for this manifest, so both the install-time preflight in
  `dsh-plugin-manager` and the startup profile preflight pass without
  `compatibility.json` or `allow-version` exemptions.
- `peerDependenciesMeta` keeps both peers optional so pnpm does not fetch or
  enforce them during installation.
- On DSH Desktop (`desktop` profile), install from this local directory via the
  desktop Plugins UI rather than `dsh plugin --profile desktop` (DSH marks that
  profile as managed by the desktop app).

## Rollback

Reinstalling upstream `dsh-claude-preset@1.0.4` restores the failing workflow
rows on DSH 0.4.0-rc.1; to roll back the fork itself, restore
`package.json` version `1.0.5-local.1` from git and restart DSH.
