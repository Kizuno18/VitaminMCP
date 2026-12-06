---
name: vitamin-mcp-workflow
description: Develop, build, and test the VitaminMCP hybrid Gradle (Java/Kotlin) and Node.js repository (fork of Backas03/VitaminMCP). Use when working on the Paper/Purpur MCP agent plugin, Java MCP server, Mineflayer bot runner (bot/bot-runner-node), npm installer and jar fetcher (npm/), or Gradle module boundaries and release checksums.
---

# VitaminMCP Workflow

Develop and maintain `Kizuno18/VitaminMCP` (fork of `Backas03/VitaminMCP`), a hybrid Gradle/Java 21 and Node.js (`>=18.17`) project that exposes an MCP server inside a real Paper/Purpur Minecraft server and drives protocol-level Mineflayer test bots.

## Repository Layout and Remotes

- Default branch: `master` (`origin/HEAD -> origin/master`, upstream `Backas03/VitaminMCP`).
- Gradle multi-module build (`settings.gradle.kts`, JDK 21):
  - `contract`: shared protocol contracts.
  - `agent/agent-core` and `agent/agent-mcp`: Paper/Purpur plugin injected at runtime.
  - `bot/bot-core`, `orchestrator`, `testkit`, and `mcp-server`: MCP tools (`session_start`, `state_query`, `command_exec`, `wait_for`, `bot_spawn`, `bot_inspect`, `bot_run_scenario`, `bot_view`).
- Node.js packages:
  - `npm/`: `vitaminmcp` CLI installer, jar/asset downloader (`npm/lib/jars.mjs`), checksum stamping, and `npm/test/*.test.mjs`.
  - `bot/bot-runner-node/`: Mineflayer stdio line-protocol bot runner (`runner.mjs`), dependency overrides (such as `uuid: 11.1.1`), and `test/*.test.mjs`.
- Metadata and version files: `versions.yaml`, `server.json`, `.claude-plugin/marketplace.json`, `claude-code/.claude-plugin/plugin.json`, and `build-logic/`.

## Core Commands

Build and run all offline Gradle checks (no Minecraft server required):

```bash
./gradlew build
```

Assemble the distributable shaded jars into `build/dist/`:

```bash
./gradlew dist
```

Run Node unit tests for the npm installer and bot runner:

```bash
cd npm && npm test
cd bot/bot-runner-node && npm ci && npm test
```

Run live server integration tests only when a real Paper server and token are available (pass `-Dvitaminmcp.serverJavaHome` if Paper 26.1 requires Java 25 while tests run on Java 21):

```bash
./gradlew :testkit:test -Dvitaminmcp.liveServer=true -Dvitaminmcp.token=<token>
```

## Development Conventions

1. Branch off `master` using `feat/<topic>` or `fix/<topic>` and never push directly to `master`.
2. Respect one-way Gradle module boundaries enforced by `./gradlew build`: `mcp-server -> testkit -> {bot-core, orchestrator, contract}`, `bot-core -> contract`, and `agent-mcp -> agent-core -> contract`. Never make `mcp-server` depend on `agent-*`.
3. Clean up partial download artifacts on error in `npm/lib/jars.mjs`; for example, `fix/cleanup-partial-download-on-fetch-error` removes `.part` markers whenever a jar or asset fetch fails, verified by `npm/test/jars.test.mjs`.
4. Keep lockfiles reproducible when overriding transitive advisories in `bot/bot-runner-node/package.json` (as in `fix/uuid-advisory`).
5. When bumping release versions, update all versioned manifests together (`npm/package.json`, `server.json`, `bot/bot-runner-node/src/release.mjs`, `build-logic/.../vitaminmcp.java-conventions.gradle.kts`, and `.claude-plugin/` files).
6. If adding a new `-Dvitaminmcp.*` test system property, forward it explicitly in the module's `build.gradle.kts` so live tests do not silently skip.

## Pre-PR Verification

Before pushing or opening a PR to `Kizuno18/VitaminMCP` or `Backas03/VitaminMCP`:

- Run `./gradlew build` for any Java/Kotlin or Gradle change.
- Run `npm test` inside `npm/` and/or `bot/bot-runner-node/` for any Node change.
- Confirm no temporary `.part` files, local jars, or build outputs are staged.
