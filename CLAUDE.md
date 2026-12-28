# CLAUDE.md

## Plugin Overview

Generate HTML plugin for GUIChat. Generate HTML content from LLM responses.

## Common Guidelines

For standard plugin development guidelines, see:
https://github.com/receptron/GUIChatPluginTemplate/blob/main/CLAUDE.md

## Plugin-Specific Notes

### Features
- HTML generation from prompts
- Preview generated HTML
- Export capabilities

### Page Isolation
- The page runs in an iframe without `allow-same-origin`, so its scripts cannot read the host's page, storage or cookies, and the page has no `localStorage` or cookies of its own. It can still send requests to the host's API, without the user's cookies, so the API must check the origin

### Dependencies
- `gui-chat-protocol`: Core protocol for GUI Chat plugins

## Updating This Document

When making spec changes through discussion with Claude, update this file to reflect new constraints or architectural decisions.
