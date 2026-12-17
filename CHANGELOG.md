# Changelog

All notable changes to the **Apify for Cursor** plugin are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1]

### Changed

- Updated Apify MCP server to include `?client=cursor+plugin` for client identification.

## [Unreleased]

### Added

- Grok Build Terminal UI support via `apify/.grok-plugin/plugin.json` and `.grok-plugin/marketplace.json`. Both clients share the same skills, agent, and `mcp.json`. Replaces [apify-grok-build-plugin](https://github.com/apify/apify-grok-build-plugin).

### Fixed

- Register the repo as a Cursor marketplace via `.cursor-plugin/marketplace.json` so the nested `apify` plugin is discoverable.

## [1.0.0] — Initial Cursor release
