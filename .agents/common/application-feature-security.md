# Application Feature-Security Playbook

Synced from `mapa-security-standards` to `.agents/common/application-feature-security.md`. Do not edit the copy inside an application. Propose changes in the central repository.

This playbook is for the **application coding agent** during feature work. It is not a substitute for a read-only security audit (`security-auditor.md`).

SAR, pentest reasoning, and policy reasoning happen in the application repository as documents are updated. GitHub Actions must not call an LLM to perform that reasoning.

## Required assessment

Whenever implementing or modifying a feature, assess whether the change
affects the application's security architecture, pentest attack surface,
privacy/data handling, Android/iOS permissions, third-party SDKs, or store
policy declarations.

If affected, update the relevant application-specific SAR, pentest,
security profile, policy profile/audit, tests, and behavioral/security
contracts as part of the same feature work.

Do not defer known security or policy impacts until release preparation.

Before preparing or publishing a release, read docs/release/RELEASE.md and
follow the current MaPa Release Standard.

For a first Google Play Production release, confirm Console Production
readiness (access, countries/regions, automation permission, declarations)
before the final artifact is promoted. Upload the binary once to Internal,
then promote the same existing versionCode. Do not infer latest.

## Where to write updates

Use the application's living baseline. Default paths:

```text
.agents/security-profile.md
docs/security/SECURITY_PROFILE.yaml
docs/security/SAR.md
docs/security/PENTEST.md
docs/release/RELEASE.md
docs/release/RELEASE_PROFILE.yaml
docs/release/POLICY_PROFILE.yaml
docs/release/GOOGLE_PLAY_POLICY_AUDIT.md
docs/release/GOOGLE_PLAY_DECLARATIONS.yaml
```

If `docs/release/RELEASE.md` maps different paths, use those. Never write application findings into `mapa-security-standards`.

## Checklists

Update only the documents that the change actually affects. If none apply, record `SECURITY/POLICY IMPACT: NONE` in the feature completion report and do not churn documents.

### SECURITY / SAR

Architecture boundaries; trust boundaries; sensitive data; storage; database; authentication; authorization; biometrics/device credentials; networking/API usage; cryptography; backup/restore; import/export; file handling; deep links; IPC; Android/iOS native code; exported components; permissions; notifications; third-party SDKs; secrets; logging; sensitive business logic; intellectual-property class; Flutter obfuscation and split debug symbols; Android minification; dependency and SDK changes; workflow and container pins.

### PENTEST

New or changed attack surface; new input/parser; new file format; new network endpoint; new auth flow; privilege boundary; external intent/deep link; WebView; upload/download; backup/restore; native/platform integration; cryptographic handling.

### POLICY

Collected/shared data; network access; analytics/crash reporting; advertising; Advertising ID; cloud/account/login; account deletion; financial functionality; health functionality; payments/IAP/subscriptions; notifications; restricted permissions; target audience; UGC; backup/export; privacy-policy behaviour; store claims; third-party SDK behaviour; Play declaration controls (`PLAY-DPP-001`, `PLAY-EXPORT-001`) when Google Play applies.

## Completion labels

- `SECURITY/POLICY IMPACT: NONE`
- `SECURITY/POLICY IMPACT: UPDATED` — list files
- `SECURITY/POLICY IMPACT: UNRESOLVED` — list open risks

Unresolved security or policy TODOs fail later release baseline checks.

## Authority

Methodology lives in the central standards (SAR, pentest, security-change, release, policy-delta). Application contracts remain authoritative for product behaviour unless they introduce a security weakness. Do not invent payroll, legal, or product rules.
