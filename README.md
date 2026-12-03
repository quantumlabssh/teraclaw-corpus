# TeraClaw proof corpus

Public hosted proof corpus. It does not run on a self-hosted runner. It does
not call `teraclaw-verify-action`. That action verifies the repository that
calls it. This corpus verifies pinned third-party commits instead.

Triggers are `workflow_dispatch` plus a daily `schedule` at 06:17 UTC (off the
top of the hour; GitHub delays or drops on-the-hour schedules). A pull request
cannot start it. The schedule runs on the owner-accepted pinned runner
(`aef0367e...`, source `6e98b67a`); ADR 0041 accepts that pin without a tagged
runner release and sets the 1.0 corpus bar to 5 consecutive clean daily runs.
A red run fails; never mask it.

The workflow deliberately uses pnpm action `version: 10` / `pnpm@10.17.0` and Rust `stable` (`corpus.yml:35-41`, `:197-213`) while the product repos pin pnpm 12.21 and Rust 1.99.1. These are reproducibility pins for the signed runner, not drift — do not "fix" them to match the products.

`permissions` is `contents: read`. The corpus does not post GitHub checks. A
false `verified` fails the job. Evidence from a manual run is the entry summary
artifact.

## Three jobs

`license-probe` runs only this repository's `corpus/license_refusal_probe.py`
and a separate teraclaw.org test-account token. It sends a wrong refresh
signature for the test licence/install pair and for unknown ids; both must
return `403 license_request_sig_invalid`. It never checks out or runs a target
repo. Before configuration it prints `::warning::license probe not configured`;
once `TERACLAW_PROBE_CONFIGURED=true` is set, a missing secret fails the job.

The same job first runs `corpus/license_ua_probe.py`. The engine and verify
User-Agents must get JSON, and default `Python-urllib` is the Browser Integrity
Check baseline: teraclaw.org answers `403 text/plain` with `error code: 1010`.
A challenge for the engine or verify client fails the job; if Python-urllib
stops being blocked, the job warns so a Cloudflare setting change is visible.
The harness check includes a regression test that a 403 `error code: 1010`
block is not mistaken for the verify client's JSON `license_ci_unavailable`
refusal, even though both use status 403.

`fetch` holds `TERACLAW_LICENSE_CI_KEY` and runs no target code. It exchanges
the key for a CI licence bound to repository `1449567302`, downloads the
runner, and checks the SHA-256 and Sigstore bundle. It passes the runner
binary and the licence document on as an artifact. The key is not in that
artifact.

`entries` is a matrix with no secrets. It covers pnpm, npm, uv, pip, cargo, and
Go targets. For each row in `corpus/manifest.json` it clones the pinned SHA,
applies a planted case as a commit on top of that pin, and runs:

```text
teraclaw-verify run --repo <clone> --sha <tip> --policy-ref <pin> --policy-file <corpus policy>
```

The pin is the policy ref and the merge-base. The corpus policy file is this
repo's file, not the target's. The job fails on a false `verified` or any
other mismatch.

A new manifest row also needs its id in the workflow matrix. The evidence job
asserts the exact expected id set, so a partially failed matrix (missing row,
extra row, or an `error` level) fails the artifact instead of writing a green
file with 7/13 rows.

The runner hash variable stays empty until a signed runner exists. While it is
empty, `fetch` and `entries` do not run and the `waiting` job **fails** with an
explicit error: an empty pin must not produce a green workflow that tested
nothing. The daily cron started 2026-11-27 on the pinned signed build; a change
to the pin restarts the five-day streak.

## Five-run 1.0 bar

ADR 0041 (2026-11-27) replaces the four-week corpus clock with **5 consecutive
clean daily runs** on the pinned runner — 5 days, not a month of coverage. Each
day's **final** run must be green with all 13 rows matching and no false
`verified`; record its run id, commit, and runner hash in
`docs/verification-evidence/runs/corpus-YYYY-MM-DD.md` in the engine repo.

**Missed or red day.** If a scheduled run has not started by 12:00 UTC, a manual
`workflow_dispatch` at the same pin counts as that day's run; record it as
"manual, schedule dropped". A red run, or a day with no run at all, resets the
count to zero. The clock starts with the first run of 2026-11-27.

## Probe secrets and variable

Create a separate teraclaw.org test account with its own internal grant and one
activation. Mint a read-only key there. Do **not** use the owner's licence.

| Name | Kind | Value |
| --- | --- | --- |
| `TERACLAW_PROBE_READ_TOKEN` | secret | read-only test-account key |
| `TERACLAW_PROBE_LICENSE_ID` | secret | test-account `license_id` |
| `TERACLAW_PROBE_INSTALL_ID` | secret | matching `install_id` |
| `TERACLAW_PROBE_CONFIGURED` | variable | `true` once the three secrets exist |

While `TERACLAW_PROBE_CONFIGURED` is unset or not `true`, the job prints
`::warning::license probe not configured` and passes. Once it is `true`, a
missing secret fails the job. The probe prints only status/error codes.

`ENGINE_VERSION` in the probe must match the engine's `_version.py`. The engine
repo's `scripts/sync-version.mjs` fails when a sibling `../teraclaw-corpus`
checkout is present and the marker is stale, so `pnpm sync-version` catches the
drift before a release.

## Repository variables

Set these after the signed runner is uploaded. `fetch` fails if any of the
last four is empty.

| Variable | Value |
| --- | --- |
| `TERACLAW_RUNNER_SHA256` | SHA-256 of the signed archive. Empty fails the `waiting` job; it is never a green no-op. |
| `TERACLAW_RUNNER_DOWNLOAD_HOST` | `0c3b1eaf3761b5f9aee5c81675890a3f.r2.cloudflarestorage.com`. This is the release account (`R2_ACCOUNT_ID`), not the images account. |
| `TERACLAW_RUNNER_SOURCE_COMMIT` | `github.sha` of the run that built the runner. |
| `TERACLAW_RUNNER_SIGNER_WORKFLOW` | Workflow ref in the certificate: `quantumlabssh/teraclaw/.github/workflows/release-verify-runner.yml@<ref>`, or the absolute `https://github.com/...` form. |
| `TERACLAW_SOURCE_REPOSITORY_ID` | `1156873560`. |

The website needs `R2_VERIFY_READ_*` and `R2_VERIFY_ACCOUNT_ID` for the private
`teraclaw-verify` bucket; without them the licence exchange returns no runner
URL. `R2_VERIFY_ACCOUNT_ID` must be the account that owns the bucket, which is
the release account used by the upload workflow, not the images account.
