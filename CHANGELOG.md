# Changelog

## Unreleased

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-12-27

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Generated workers inherit omitted sensitive path prefixes and reject malformed
    deny rules. Repeated host checks respect global and sticky deny patterns
    without mutating caller state (#2).

- **Security**
  - (placeholder)

## [0.1.15] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-10-24

- Keep stale cache refresh fetches and cache write/eviction work in the fetch-event lifetime without delaying cached responses or extending consent (Task #28).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-10-24

- Preserve successful online responses when optional worker cache operations reject, with controlled offline errors and unchanged consent/no-store safeguards (Task #27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-10-21

- Restore approved self-hosted, trusted-push CI with isolated runner admission,
  clean installation, bounded jobs and final package-manifest verification.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - Updated Vitest and its coverage adapter to 4.1.11, clearing the patched redirect-mock path traversal advisory.
  - (placeholder)

## [0.1.2] - 2026-09-13

- Honour asset-pack abort signals for pending downloads and late cache writes.
- Preserve exact immutable and denied path patterns in generated workers.

- Add optional worker consent leases, acknowledged withdrawal and protection against late cache writes (#12).

- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.1.1] - 2026-07-12

- Refuse storage and reuse of requests or responses carrying RFC 9111
  `Cache-Control: no-store`, including generated service-worker strategies and
  asset-pack warming.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.0] - 2026-06-29

- Added the initial browser offline cache package with service-worker
  registration, request classification, CacheStorage asset-pack warming,
  status checks, quota guards, cache cleanup, and worker-script generation.


[0.1.0]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.0
[0.1.1]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/offline-cache/releases/tag/v0.1.16
