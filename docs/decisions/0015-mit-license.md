# 0015. License Scape under MIT

Status: Accepted · 2026-12-24

Supersedes [0001](0001-agpl-license.md).

## Context

Scape was under AGPL-3.0-or-later so that anyone offering a modified Scape over a network had to publish their changes. The owner now wants every app in the family under one of two permissive licences, MIT or Apache 2.0.

## Decision

License every package in this repository under the MIT licence. The copyright holder is still FiftyTwo Software, Inc.

## Consequences

- Anyone may self-host, change, sell or run Scape, including in closed products, as long as they keep the copyright and licence notice.
- People who offer a modified Scape no longer have to publish their changes.
- Copies already received under AGPL-3.0-or-later stay available under it.
- New dependencies must be MIT-compatible: no GPL or AGPL code in the shipped packages. Current runtime dependencies are MIT (Fastify, React, idb); Demucs is MIT; ffmpeg is invoked as a separate process.
