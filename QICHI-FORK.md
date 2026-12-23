# Qichi fork of Smithay 0.7.1

This public fork exists only for the Qichi M1 prototype (2026-12-23).

Source: crates.io `smithay` 0.7.1 (upstream: https://github.com/Smithay/smithay, MIT).
Branch `main` adds one read-only accessor and no other changes:

- `InputMethodHandle::text_input_rectangle()` in
  `src/wayland/input_method/input_method_handle.rs` — returns the latest
  `zwp_text_input_v3.set_cursor_rectangle` value stored in
  `popup_handle.rectangle`, so the Qichi compositor can position its candidate
  window at the client's caret (M1-05, D-027).

The getter should be proposed upstream; once available in a released Smithay,
Qichi should drop this fork and return to the crates.io release.

Used by Qichi via `[patch.crates-io]` in the workspace root Cargo.toml.
