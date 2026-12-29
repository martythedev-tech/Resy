# Changelog

All notable public changes to Resy are documented here.

## 3.0.9 - 2026-12-29

- Updated LDAPts to 9.3.11 for StartTLS fixes and Nodemailer to 11.4.1 for mail security fixes.
- Updated Node Cron to 4.6.2, Express Rate Limit to 8.7.6, and the API's transitive Semver dependency to 7.8.6.
- Updated Lucide React to 1.96.0, React Router DOM to 7.18.8, TypeScript ESLint to 8.77.0, ESLint to 10.17.0, and the server Node.js type definitions to 26.6.12.
- Built the release source archive from the tagged Git tree.
- Upgrading from `v3.0.8` requires no database migration or configuration change.

## 3.0.8 - 2026-12-14

- Updated the web and API container builds and the API runtime to the Node.js 24.24.0 security release.
- Updated Nodemailer to 10.6.7, which includes security fixes for mail address parsing.
- Updated Lucide React to 1.87.0 and the transitive development dependency Minimatch to 11.0.10.
- Clarified the legacy-to-v3 migration procedure for copying persistent volumes and rolling back.
- Published web and API images for Linux AMD64 and ARM64 and smoke-tested the published images on both architectures. Verified the source bundle, AMD64 image archives, and release checksums.
- Upgrading from `v3.0.7` requires no database migration or configuration change.

## 3.0.7 - 2026-12-02

- Updated LDAPts to 9.3.6, React Router DOM to 7.18.7, and Lucide React to 1.84.0.
- Updated ESLint, TypeScript-ESLint, and server Node.js type definitions. Patched the transitive development dependency cross-spawn.
- Run the required CodeQL check on pull requests and group routine Dependabot npm updates by lockfile.
- No database migration or configuration change is required from `v3.0.6`.

## 3.0.6 - 2026-11-24

- Updated Express Rate Limit to 8.7.5, including safer configuration handling that ignores inherited `Object.prototype` properties.
- Updated LDAPts to 9.3.1, Nodemailer to 10.6.1, React Router DOM to 7.18.6, and Lucide React to 1.77.0.
- Updated ESLint and TypeScript-ESLint tooling, including a patched Minimatch dependency, and updated the React Refresh lint plugin.
- Retained Node.js 22.13, 24, and 26 compatibility; this release has no database migration or configuration-breaking change from `v3.0.5`.

## 3.0.5 - 2026-11-20

- Updated the canonical container build and API runtime to the Node.js 24.22.3 security release, including high-severity HTTP/2 and TLS fixes.
- Updated Nodemailer to 10.5.0, including the recipient-domain validation security fixes from 10.4.1 and later DKIM and header-encoding corrections.
- Updated Express Rate Limit, Dotenv, Lucide React, Vite, and TypeScript-ESLint dependencies.
- Retained Node.js 22.13, 24, and 26 source compatibility; this release has no database migration or configuration-breaking change from `v3.0.4`.

## 3.0.4 - 2026-11-11

- Modernized the application shell and room-discovery experience with a responsive, brand-aware visual system and container-aware room cards.
- Improved accessibility and user preferences with skip navigation, labeled primary navigation, inert mobile content, and system-theme initialization.
- Improved room-image and rendering performance with explicit dimensions, lazy asynchronous loading, layout-shift prevention, and offscreen rendering isolation.
- Updated React Router DOM, Lucide React, Nodemailer, Express Rate Limit, ESLint, and Node.js type definitions.
- Retained Node.js 22.13, 24, and 26 compatibility; this release has no database migration or configuration-breaking change from `v3.0.3`.

## 3.0.3 - 2026-11-02

- Updated the canonical container build and API runtime to Node.js 24.22.2, including the fixes from the October 2026 Node.js security release.
- Patched the transitive `qs` denial-of-service vulnerability by updating the API runtime dependency to 6.16.2.
- Retained Node.js 22.13, 24, and 26 compatibility; this release has no database migration or configuration change from `v3.0.2`.

## 3.0.2 - 2026-10-27

- Updated the web runtime base image and application dependencies, including `lucide-react`, `dotenv`, and the TypeScript-ESLint packages.
- Patched runtime denial-of-service vulnerabilities in `body-parser` and `multer` and address-parsing vulnerabilities in `nodemailer`.
- Patched a development-only resource-exhaustion vulnerability in the transitive `zod` dependency.
- Retained Node.js 22.13, 24, and 26 compatibility; this release has no database migration or configuration-breaking changes.

## 3.0.1 - 2026-10-21

- Added global API rate limiting and strengthened email-address validation.
- Confined Directory CA certificate loading to the configured certificate directory and blocked path traversal and symlink escapes.
- Restricted custom favicon URLs to valid HTTP and HTTPS addresses.
- Published a complete, sanitized backend environment template.
- Updated ten application dependencies, development dependencies, and GitHub Actions, including `express-rate-limit`, `ldapts`, `nodemailer`, `dotenv`, ESLint, and `docker/build-push-action`.
- Added CodeQL scanning and strengthened protected-branch policy; the release has no database migration or configuration-breaking changes.

## 3.0.0 - 2026-10-15

- Published the first clean public Resy source release.
- Licensed Resy under the permissive MIT License for public and commercial reuse.
- Standardized package, container-image, release-asset, environment-variable, Compose-project, and persistent-volume names on `resy`.
- Included room scheduling, approvals, recurring bookings, reporting, Directory authentication, notifications, diagnostics, data retention, and Docker deployment support.
- Added a migration guide for installations using legacy project identifiers.
