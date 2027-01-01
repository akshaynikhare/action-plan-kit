# Changelog

## [Unreleased]

- `no-plan-refs` skips gitignored files in git work trees and no longer walks `target/`, `vendor/`, `.venv/` or `.dart_tool/`.
- Fix the `import-cycles` selftest for projects with custom `srcDirs`.
- Reposition the site and README around spec-driven development for Claude Code.
- Add JSON-LD structured data (software, how-to, command list, FAQ) and an on-page FAQ section.
- Add Open Graph image dimensions, robots/theme-color metadata and an explicit AI-crawler allowlist.
- Add a publishing test that keeps structured data valid and mirrored by the visible answers.
- Follow the system colour scheme on the site, defaulting to light when no preference is set.
- Add a duotone check icon (SVG, 32px, apple-touch, 512px) and redraw the social share card.

## [0.2.1] - 2026-09-12

- Add the MIT license with attribution to Akshay Nikhare; installed kits retain a license copy.
- Add the code of conduct, contribution, security, support, maintenance and citation documents.
- Add installation, usage, troubleshooting, development and release guides.
- Add GitHub Sponsors funding links and a sponsorship guide.
- Add issue forms, a pull request template, CODEOWNERS and automated Action dependency updates.
- Add CI on Linux/macOS with Node.js 22/24, release archives with checksums, and GitHub Pages deployment.
- Add a site-only staging step, a local 404 page and social-sharing metadata.

## [0.2.0] - 2026-09-12

- Publish the first public release under Akshay Nikhare's account.
- Add four focused reviewers for acceptance criteria, regressions, security and cleanup.
- Enforce session-owned lock claims and concrete file manifests, including light plans.
- Require explicit completion/sign-off and sealed verification/review evidence for archive.
- Add a dedicated gate runner, final verification, a quote-safe installer and write-free previews.
- Add 14 workflow integration tests and 12 synthetic focused-reviewer evaluation cases.

[0.2.1]: https://github.com/akshaynikhare/action-plan-kit/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/akshaynikhare/action-plan-kit/releases/tag/v0.2.0
