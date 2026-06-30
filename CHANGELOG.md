# Changelog

All notable changes to the "scopes-manager" extension will be documented in this file.

## [1.2.0]

### Added

- Status bar item shows the active scope as `Local / <name>` or `Shared / <name>`.
- Status bar item uses the warning background when a scope is active.
- Clicking the status bar item runs `scopesManager.switchScope`.
- Startup migration normalizes workspace-folder prefixes in scope patterns.
- Startup migration drops duplicate patterns.

### Changed

- Switching to a scope spanning multiple folders expands the top-level folder with the most direct children.

### Fixed

- Editing the active scope's patterns re-applies `files.exclude` immediately.
- Switching to a scope spanning multiple folders auto-expands a folder.
- Switching to a scope with stale path prefixes auto-expands a folder.

## [1.0.0] - Initial Release
