# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.5] - 2026-12-09

### Changed

- glimmer is pinned to v0.2.1.

## [0.1.4] - 2026-11-12

### Changed

- glimmer is pinned to v0.1.8. It puts a widget that is gained after its
  siblings in slot order, including when a reused container's child changes tag.

## [0.1.3] - 2026-10-15

### Changed

- glimmer is pinned to v0.1.6, after v0.1.4. From v0.1.4, `swap!` on a ratom
  is atomic, so concurrent swaps no longer lose writes. (#4)

## [0.1.2] - 2026-09-23

### Changed

- The library is renamed to glimmer-appkit.
- The glimmer-gtk backend is removed from this repo. It lives in
  jolt-lang/glimmer-gtk.
- glimmer is pinned to v0.1.3, whose `make-reaction` is public. The `reaction`
  macro needs that on jolt 0.8.11.
- The code is licensed under MIT.

### Added

- `run!` installs an uncaught-exception handler that writes an
  NSException's name and reason to stderr before the runtime aborts, so the
  crash report names the failing call.

### Fixed

- The shared action target is built on first use, so `glimmer-appkit.widget`
  loads where there is no Objective-C runtime, such as Linux.
- The run loop's mode string is made on first use, not at load, so the
  binding namespace loads on Linux.

## [0.1.1] - 2026-09-01

### Changed

- `jolt.ffi/write` calls pass the value before the offset, as jolt 0.8.0
  expects. `deps.edn` declares `:jolt/min-version "0.8.0"`, so a jolt from
  0.8.0 on refuses to run below it. An older one would write to the wrong
  place without an error.

## [0.1.0] - 2026-08-19

### Added

- An AppKit backend for glimmer on macOS, using fixed-arity `objc_msgSend`
  bindings.
- A widget layer with boxes, labels, buttons, entries, check buttons and
  scrolled lists.
- A subset of Pango markup, mapped onto `NSAttributedString`.
- A `CFRunLoopSource` scheduler that marshals work onto the main loop.
- Headless widget tests, and smoke and keyed examples.
