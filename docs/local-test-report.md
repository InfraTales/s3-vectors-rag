# Local test report — 2026-12-29

Local run only. This is not a live AWS deployment, not a smoke test against
AWS, and not evidence of production behaviour. No AWS credentials were used
(`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` and
`AWS_PROFILE` unset, `AWS_EC2_METADATA_DISABLED=true` for the test and synth
runs), and nothing was deployed.

- Commit tested: `a20ee0de9ff0a12f008f9a28cf6807b22582ec30`
- Runtime: Node.js v24.22.1, npm 10.9.4
- Install: `npm ci` — 437 packages added, exit 0

## Results

| Command | Result |
|---|---|
| `npm run build` (`tsc --noEmit`) | exit 0 |
| `npm run lint` (`eslint .`) | exit 0 |
| `npm run bundle` (via `npm test`) | exit 0 — `build/ingest/index.js` 3,392 KiB, `build/query/index.js` 2,552 KiB, with source maps |
| Jest, 11 suites (bounded runs, see note) | 148 passed, 0 failed |
| `npm run synth` (`cdk synth --quiet`, cdk-nag AwsSolutions) | exit 0, template synthesised to `cdk.out/` |
| `npm run cost` | exit 0, table matches README and `docs/cost.md` exactly |
| `npm audit --omit=dev --audit-level=high` (CI step) | could not run in this sandbox: the package registry returned `403 Forbidden` / `policy_denied` for the audit endpoint. This is a local registry restriction, not a finding about the dependencies. |

Test counts by suite: chunk 14, cost-model 17, distance 6, embed 7,
filter 32, ingest 15, limits 1, vector-store 15, bundle + flow 22,
stack 19. Total 148, matching the README.

## Note on `npm run check`

Run as a single command in this memory-constrained sandbox, `npm run check`
passed build, lint and bundle, then Jest's parallel workers were OOM-killed
(9 suites terminated by SIGKILL, 2 passed) before synth. Re-running Jest in
bounded form (`npx jest --runInBand`, per-suite for the unit tests) passed
all 148 tests, and `npm run synth` passed separately. So every step of
`check` passes locally; the single-command run needs more memory than this
sandbox gave it. CI (`.github/workflows/ci.yml`) runs `npm ci`, the audit
step, `npm run check`, and `npm run cost` on Node 24 — whether the latest CI
run is green was not verified in this local pass.
