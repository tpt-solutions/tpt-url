# tpt-url

WHATWG URL parsing and serialisation for the browser (spec §15 Phase 2).

**Status:** skeleton, Phase 2. Skeleton only. No implementation yet. The crate exists so the workspace can depend on the name before the phase that needs it starts.

## Purpose

Parses and serialises URLs under the WHATWG URL standard. Used by navigation, origin computation in `tpt-websec`, and resource requests in `tpt-net`.

## Licence

Licensed under either of MIT or Apache-2.0, at your option. Copyright 2026 TPT Solutions.
Clean-room: do not copy or port code from other engines (see tpt-browser `CLEAN_ROOM.md`).
