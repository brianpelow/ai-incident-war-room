# Changelog

Earlier history is in the git log.

## [Unreleased]

## 2026-12-30

### Security
- GitHub Actions are pinned to commit hashes, and workflows run with read-only tokens unless a job needs more.

## 2026-12-13

### Changed
- Regulatory references now cite SR 26-2 and OCC Bulletin 2026-13, which replaced SR 11-7 on April 17, 2026, and ECOA and Regulation B for adverse action.
- The Rogue Agent scenario includes an identity failure: the agent's authority could not be verified.
- Model calls use `openrouter/free`, and the model that actually answered is logged.

### Added
- Tests, a security policy and ADR 0001.
