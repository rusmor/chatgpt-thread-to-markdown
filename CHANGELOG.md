# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.5] - 2026-12-26

### Fixed

- Recognize messages in the live transcript layout and limit collection to the active conversation.
- Stop collection when the conversation changes during export.

## [1.1.4] - 2026-12-26

### Fixed

- Read user and final assistant messages from the virtualized history layout.
- Exclude role headings, timestamps, and action controls from exported messages.
- Preserve inline code and mark user attachments in the export.

### Added

- A local HTML fixture for checking the history layout in a browser.

## [1.1.0] - 2026-09-02

### Added

- Original chat-and-Markdown extension icon in Chrome-supported sizes.
- Social preview artwork and prepared repository/store metadata.

### Changed

- Improved the README introduction for clearer GitHub discovery and positioning.

## [1.0.0] - 2026-09-01

### Added

- One-click export of the active ChatGPT conversation to Markdown.
- Automatic scrolling and collection of long, virtualized threads.
- Conversion of roles, headings, paragraphs, lists, links, code, tables, blockquotes, images, and LaTeX source.
- Local-only processing with temporary `activeTab` access and no network requests.
- Progress panel, cancellation, safe filename generation, and scroll-position restoration.
