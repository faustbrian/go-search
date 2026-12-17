# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run standalone Go tests in the affected module.
3. Identify dependants among this repository's modules (`.` and
   `adapters/opensearch`).
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.
OpenSearch adapter changes must also update its
[decision register](adapters/opensearch/docs/specification-decisions.md).

Mutation testing is optional and local, not a required PR status.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Standalone tests need no sibling checkout or ecosystem goal ledger. Run each
intentional module independently; untagged adapter tests use deterministic
transports, not a live engine:

```bash
GOWORK=off go test ./...
(cd adapters/opensearch && GOWORK=off go test ./...)
```

These tests include fuzz seeds and saved corpus regressions.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec, for every
module. Tool versions are pinned in `tools/go.mod`, so the Go toolchain is the
only prerequisite. Run one step with `scripts/check.sh test` (or `vet`, `lint`,
`vuln`, `gosec`). `API_BASE=<commit> scripts/check.sh api` fails on
incompatible API changes since that commit; CI runs it against the pull
request's base. CI also runs the root and adapter contract checks (repeated
stress, leak, fault and soak tests, image pins, operational artifacts and
clean consumers) and a short fuzz smoke for each registered fuzz target.

The adapter's `integration` tests need a live OpenSearch node. `tools/testenv`
starts the image pinned in `adapters/opensearch/scripts/opensearch-images.env`
in Docker, runs a command with `OPENSEARCH_URL` and
`OPENSEARCH_EXPECTED_VERSION` set and removes the node again; CI runs:

```bash
cd tools && GOWORK=off go run ./testenv -services=opensearch \
  -opensearch-images=../adapters/opensearch/scripts/opensearch-images.env -- \
  bash -c 'cd ../adapters/opensearch && GOWORK=off go test -tags=integration -count=1 -timeout=20m ./...'
```

Short active exploration selects one target:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzCursorDecode$' -fuzztime=2s -parallel=1 -timeout=2m .
```

The adapter Makefile keeps the explicit conformance (`make -C
adapters/opensearch conformance`: pinned specification sources, version and
security matrices) and interoperability (`make -C adapters/opensearch
interoperability`: rolling upgrade) campaigns; CI does not run them. Backend
changes retain the exact-version [real-cluster contracts](adapters/opensearch/docs/real-cluster-testing.md),
including security, mixed-version peers and benchmark sampling. Tagged live
tests require a disposable `OPENSEARCH_URL` and matching
`OPENSEARCH_EXPECTED_VERSION`; never use a shared or production service.
Report unavailable, skipped and failed boundaries honestly.

glippy accepts the existing findings recorded in each module's
`.glippy-baseline.json`; new findings fail. Fix a finding, or suppress it
inline with `//glippy:ignore <rule> <reason>`. Secret scanning runs gitleaks
with `.gitleaks.toml`; reviewed false positives go in `.gitleaksignore` as
exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.

