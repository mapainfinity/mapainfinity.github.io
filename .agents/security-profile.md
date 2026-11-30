# Security profile — mapainfinity.github.io

This repository publishes public static HTML and CSS on GitHub Pages. It does not build an application binary.

Published URL: https://mapainfinity.github.io/

## Intellectual property

| Component | Class | Protection that applies |
| --- | --- | --- |
| `index.html`, `styles.css`, MaPa Money privacy page, MaPa Money support page | Public | Integrity of the copy GitHub Pages serves from this public repository |
| Secrets and credentials | Secrets and credentials | Absent from source. Do not add them |

The public class is the class of the pages already in the repository. It is not an owner risk acceptance, and it is not approval to add private source or credentials.

No proprietary algorithm, model, or confidential client workflow is stored here.

## Architecture observed on origin/main

Base commit `756094c87c945a375bc9318e7c04aa5e396ccd9d` tracks only:

- `.gitignore`
- `README.md`
- `index.html`
- `mapa-money/privacy/index.html`
- `mapa-money/support/index.html`
- `styles.css`

There is no package manifest, lockfile, workflow directory, Docker file, Android manifest, or Flutter project. The pages do not load scripts, frames, or remote assets.

## Controls that do not apply

| Control | Why it does not apply |
| --- | --- |
| Flutter `--obfuscate` and `--split-debug-info` | No Flutter project and no native release command |
| Android R8 minification and `android:debuggable` | No Android build |
| Play store policy, signing, and release evidence | No store artifact and no release build |
| Dependency lockfile | No package manifest for an ecosystem that uses lockfiles |
| Action commit SHA pins and container digest pins | No GitHub Actions workflow and no container image |
| Syft inventory of a shipped artifact | No release artifact is produced |

## Scanner limits

Gitleaks 8.30.1 is the secret scan for this adoption. Its result is recorded in `docs/security/STANDARDS_ADOPTION.yaml` from the local scan log.

OSV-Scanner, Trivy, and Syft were not run. Each applies to a dependency lock, container, or infrastructure file this repository does not have.

Semgrep is not installed. That coverage is `UNABLE TO VERIFY`. The MaPa Semgrep rules cover Python, JavaScript/TypeScript, and Go. They do not cover HTML or CSS. A missing scanner is not zero findings.

The local HTML pattern for `innerHTML` assignment had no match in the tracked pages. That pattern check is not a penetration test.

## What this profile does not claim

This file does not claim the site cannot be compromised. GitHub Pages account and repository access remain the integrity boundary for the published HTML.
