# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [0.2.1] - 2026-10-17

### Changed
- Analytics moved from self-hosted Plausible (retired 2026-10-17) to self-hosted GoatCounter at `https://ugh.8a9s.com`. The landing page (`index.html`) now loads `https://ugh.8a9s.com/count.js` with a path callback that reports `/<hostname><path>` (query strings stripped), so live pageviews line up with the Plausible history imported into GoatCounter. Outbound-link and file-download auto tracking from the old Plausible script variant is not carried over.

## [0.2.0] - 2026-08-18

SemVer baseline established.

- 2026-05-19: Initial commit — AR QC Station browser HUD demo (Three.js / WebRTC)
- 2026-05-20: Added AR Builder sibling demo; re-themed QC parts from sheet metal to 3D prints
- 2026-05-29: CI-on-push deploy via GitHub Actions OIDC to `demo.justintormey.com/ar-qc/`
- 2026-06-10: Added self-hosted Plausible analytics (privacy-respecting, cookieless)
- 2026-08-18: Adopted Semantic Versioning policy; `package.json` version formalized as source of truth
