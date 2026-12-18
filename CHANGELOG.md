# Changelog

## 1.0.5 - 2026-12-18

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## 1.0.4 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0 - 2026-08-30

- Preserves the declaration surface of `@types/pg@8.23.1`.
- Replaces `pg-types@2.2.0` with the exact dependency-free
  `@stackline/pg-types@1.0.0` alias.
- Pins `pg-protocol` and `@types/node` to reviewed versions.
- Adds direct, alias, TypeScript, full-tree, zero-audit, SBOM, provenance, and
  artifact-integrity release gates.
