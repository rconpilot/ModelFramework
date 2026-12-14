# Changelog

All notable changes to ModelFramework are documented here.

## [1.1.1] - 2026-12-14

### Fixed
- `plugin.yml` now declares every optional integration as a
  `softdepend` (ItemsAdder, Nexo, ViaVersion, ModelEngine were
  detected at runtime but never declared), so those plugins are
  guaranteed to load before ModelFramework checks for them.
- The `/model` usage line now lists the `list` subcommand, which
  existed in code but was missing from the usage string.

### Changed
- README rewritten: fixed broken tables and code fences, corrected
  the requirements (Java 25+, all optional integrations), matched
  the configuration example to the shipped `config.yml`, and added
  installation, quick-start, permissions, and build sections.

## [1.1.0] - 2026-11-07

### Added
- Smart Dual-Engine Rendering: ModelEngine and BetterModel are shown
  dynamically based on the client protocol (via ViaVersion), falling back
  to ModelEngine for clients below 1.21.4.
- Nexo item provider, alongside the existing Oraxen and ItemsAdder providers.
- `ResourceGenerator`: auto-generates resource files for Nexo, ItemsAdder,
  and Oraxen.

### Changed
- Animation lists are now cached sorted per `FrameworkObject` instead of
  being re-sorted on every interaction.

### Fixed
- Entity despawning on chunk unload: added a `ChunkListener` with a chunk
  index so placed models respawn correctly when their chunk reloads.
- ItemsAdder provider called `CustomStack.isItem(ItemStack)`, a method that
  does not exist in the ItemsAdder API — the code could not compile. Item
  identity is now checked with `CustomStack.byItemStack()` +
  `matchNamespacedID()`.
- Java requirement corrected to 25+: BetterModel 3.3.0+ ships Java 25
  bytecode, so the plugin cannot build or run on Java 21 despite the
  previous README/pom saying so (pom `java.version` and `release`
  21 → 25).
- Dual-engine visibility rewritten for ModelEngine R4.2.0 (pom R4.0.4 →
  R4.2.0): R4.0.4 has no per-player visibility API at all, so the
  original `setGlobalVisibility`/`addPlayer`/`removePlayer` calls could
  never compile. The hook now uses R4.2.0's per-viewer visibility
  (`BaseEntity.setVisibility(player, CancelType.SHOW/HIDE)`), which is
  exactly the API that version added. Note: ModelEngine is a paid
  plugin, so the ModelEngine path is compile-verified only — the
  BetterModel path is the one verified live on a test server.

## [1.0.0] - 2026-08-08

- Initial public release: YAML-based interactive objects on BetterModel,
  with animations, triggers, item requirements, state machine, category
  GUI, instance persistence, and cooldowns.
