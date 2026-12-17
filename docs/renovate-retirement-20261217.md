# Ordered Dependabot retirement — 17 December 2026

This change removes the weekly Dependabot Actions configuration after the
replacement configuration was received and its hosted dependency extraction
covered the tap's maintained inputs. Dependency versions, the formula and
GitHub's separate security-update settings are unchanged.

## Replacement execution

- [Onboarding PR 3](https://github.com/edithatogo/homebrew-osf/pull/3)
  was received as `0dcde574b8f14091323c2cad3d2270fd582a577c` at
  00:23:28 UTC. Its first dashboard covered Actions and the formula.
- [Coverage prerequisite PR 12](https://github.com/edithatogo/homebrew-osf/pull/12)
  was received as `b98c3f5ae55c5726c559adbc4ba20215dd4101c1` at
  01:52:20 UTC. It enables pre-commit and requires reviewed hook updates with
  both `automerge` and `platformAutomerge` false. Its receiving tree exactly
  matches the independently reviewed and native-checked candidate.
- [Dependency Dashboard 11](https://github.com/edithatogo/homebrew-osf/issues/11)
  updated at 01:55:15 UTC after that reception. It lists all three applicable
  managers below, with no warning or lookup-error section. One ordinary job
  was requested; the major-update approval boxes were preserved.

## Coverage and existing PRs

| Source | Maintained scope |
| --- | --- |
| `.github/workflows/privacy-secrets.yml` | Renovate detects harden-runner, checkout and the fixed Ubuntu version. The central privacy action remains an immutable, manually qualified tooling pin. |
| `.github/workflows/merge-conflict-reconcile.yml` | The shared observer is maintained through its paired workflow/input pin and the existing adoption contract. It is not claimed as an automatically extracted dependency. |
| `.pre-commit-config.yaml` | Renovate detects Gitleaks v8.30.1 and pre-commit-hooks v6.0.0. |
| `Formula/osf-cli-go.rb` | Renovate detects the OSF CLI Go release dependency at v0.3.2. Actual formula updates retain the contribution guide's release URL, checksum, architecture and installation-validation requirements. |

The central privacy action's [maintenance requirements](https://github.com/edithatogo/repository-standards/blob/main/docs/privacy-secrets-standard.md#rollout-and-maintenance)
require source qualification and explicit consumer-pin updates. The observer's
[adoption contract](../.github/merge-conflict-observer-adoption-20261202.md)
requires its workflow reference and `standards_revision` to remain paired.
Both pins are unchanged. These are explicit manual ownership routes, not
invented ignore rules in the shared Renovate preset.

The complete receiving tree has one Dependabot configuration, scheduling only
GitHub Actions. The fresh open-PR census after the coverage run has no Dependabot
PRs. Its only open PR is the separate offline-security draft 5; this retirement
does not qualify, merge or close that work. The pending major-update approval
boxes remain unchecked, and no dependency-version update is claimed as merged.

## Validation and receiving boundary

The prerequisite passed the native Renovate strict validator, direct hook
extraction, whitespace checks, independent source review and its exact-head
privacy check. The hosted result above subsequently confirmed hook extraction.

This retirement changes only the Dependabot file and this evidence note.
Formula installation/smoke checks are not applicable to these unchanged formula
bytes. The retirement candidate still requires its own applicable native checks,
exact-head review and final receiving-tree verification before integration.

The unchanged observer's [prerequisite run](https://github.com/edithatogo/homebrew-osf/actions/runs/49953593608)
reported `startup_failure`. Its operation remains unaccepted; this change does
not alter its policy or pins or claim that it passed.

The issue-2 replacement gate is a successful first hosted run, appropriate
dependency coverage and deliberate handling of existing Dependabot PRs. Those
observations are dated above. Restoring the Dependabot file from the receiving
prerequisite commit reverses this retirement if replacement coverage regresses.
