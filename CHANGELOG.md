# Changelog

Changes to the esliph marketplace: plugins added, removed or renamed, and
dependencies on other marketplaces. What changes inside a plugin is in that
plugin's own changelog.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with one
section per date instead of per version, because the marketplace has no
version.

## 2026-12-03

### Removed

- The `documentation` plugin's dependency on the `joshthomas-agent-skills`
  marketplace: the `crafting-effective-readmes` skill is now copied into the
  plugin, and the marketplace no longer allows dependencies on any other.

### Added

- The `engineering` plugin. See
  [its changelog](plugins/engineering/CHANGELOG.md).
- The `documentation` plugin. See
  [its changelog](plugins/documentation/CHANGELOG.md). It depends on the
  `crafting-effective-readmes` plugin from the `joshthomas-agent-skills`
  marketplace, which must be added before installing.
- The `skill-design` plugin. See
  [its changelog](plugins/skill-design/CHANGELOG.md).
- The `kanon` plugin. See [its changelog](plugins/kanon/CHANGELOG.md).
- The `corpus` plugin. See [its changelog](plugins/corpus/CHANGELOG.md).
