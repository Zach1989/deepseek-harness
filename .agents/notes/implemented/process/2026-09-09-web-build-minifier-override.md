# Agent Note: Selectable Web build minifier

Status: implemented

English | [中文](2026-09-09-web-build-minifier-override.zh.md)

## Problem

Some native Windows 11 hosts can reach the frontend Vite build's `rendering chunks` phase and stop making progress only when the default `esbuild` minifier is enabled. The same bundle graph completes when minification is disabled and also completes with `terser`, so the build needs a supported local override for affected hosts without changing the default minifier for every platform.

## Decision

The Web Vite config accepts a local troubleshooting selector, `DSH_BUILD_WEB_MINIFY`, and validates it before build startup. The supported values are `esbuild` (default), `terser`, and `false`. The default remains `esbuild` so unchanged worktrees and CI keep their current output and performance profile, while affected native Windows hosts can opt into `terser` for `pnpm run build` and related local Web builds.

The source-run README and development guide document the selector only as a native Windows troubleshooting path. They continue to recommend keeping the checkout, installed dependencies, and pnpm store in the same operating-system environment, and they still point users to WSL 2 when the native toolchain remains problematic.

## Alternatives considered

**Switch every Windows Web build to `terser`.** Rejected because the confirmed failure is host-specific rather than a repository-wide Windows guarantee. Making `terser` the automatic Windows default would change output and build time for every native Windows build, including unaffected hosts, without preserving an easy comparison against the current default path.

**Use an automatic native-Windows fallback after a detected stall.** Rejected because the build cannot distinguish a truly stuck minifier from a very slow host without adding another timeout policy and a second build attempt. A validated explicit selector keeps the local workaround deterministic and observable.

**Document WSL 2 only and keep the build graph fixed.** Rejected because the affected hosts can still complete a native Windows build by selecting `terser`. Keeping that path undocumented would force users to abandon a supported native environment even when only the default minifier is failing.

## Consequences

Local Web builds now have one additional supported troubleshooting input. Affected native Windows hosts can complete the repository build without editing package scripts or Vite config, while unaffected hosts and CI continue to use the faster default `esbuild` path unless a caller opts into a different setting.
