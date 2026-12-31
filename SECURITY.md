# Security policy

## Reporting a vulnerability

Report security problems privately through GitHub private vulnerability reporting: open the repository's Security tab and choose "Report a vulnerability". Please do not open a public issue for a security problem.

In scope: the app in `src/`, the headers in `public/_headers`, and the scripts in `scripts/`. The app is a static bundle with no server; it never holds a key, and every payment is signed in the payer's own wallet.

## Checks that run

- OpenSSF Scorecard (`.github/workflows/scorecard.yml`) runs weekly and on every push to `main`, and uploads its results to code scanning.
- CodeQL code scanning runs from the repository's default setup.
- Dependabot (`.github/dependabot.yml`) checks `package-lock.json` and the pinned GitHub Actions weekly, with a 7-day cooldown on new releases.
- GitHub secret scanning and push protection are on.

## Known, accepted risks

- `bigint-buffer` 1.1.5, pulled in by `@solana/spl-token` through `@solana/buffer-layout-utils`, has a buffer-overflow advisory in `toBigIntLE()` (GHSA-3gc7-fjrx-p6mg) and no fixed release. The overflow is in the package's native Node addon. The package's `browser` field maps it to a plain JavaScript build, which is what the Vite bundle contains, so the deployed app does not load the native code. The only fork with later releases (`@trufflesuite/bigint-buffer`) is archived, so there is no maintained drop-in replacement. Revisit when `@solana/spl-token` drops `@solana/buffer-layout-utils`.
- `minimatch` 11.0.22, a development dependency of `typescript-eslint`, has two denial-of-service advisories (GHSA-69rp-mmxg-f33g, GHSA-p9q2-3w37-w9wr), fixed in 11.0.25. That release was under 7 days old when the lockfile was last updated, so it was left for Dependabot to propose once its cooldown passes. It runs only inside ESLint on this repository's own files.

The Content-Security-Policy in `public/_headers` is report-only: a violation is logged in the browser console and nothing is blocked. It is meant to be switched to an enforced `Content-Security-Policy` once it has run without reports.
