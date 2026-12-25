# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Changelog tracking for upcoming releases.

### Changed

- Reset zoom to 100% is now Ctrl+0 (number row or numeric keypad) instead of Ctrl+8 (Ctrl+NUM* and Ctrl + middle mouse button still work).
- The zoom shortcuts Ctrl+0, Ctrl+Plus and Ctrl+Minus (number row) also work without focus while Total Commander is active and
  the mouse is over the document.
- README.md is now in English.

### Fixed

- Vertical mouse wheel scrolling could jump to the end of the document in the 64-bit plugin.
  The plugin now scrolls the view itself and follows the Windows wheel settings (number of lines or one screen at a time).
