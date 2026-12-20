# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-sleep`, a scafctl provider plugin exposing the `sleep` provider.

## Commands

Repository tasks live in root `actions.yaml` (there is no `Taskfile.yaml`). Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-sleep (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name sleep --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-sleep"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-sleep/main.go`: Plugin entrypoint calling `sdkplugin.Serve(&sleep.Plugin{})`.
- `internal/sleep/provider.go`: `sleep.Plugin` implementation of the scafctl `ProviderPlugin` interface.
- `internal/sleep/provider_test.go`: Unit tests and benchmarks for `sleep.Plugin`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `sleep` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`DCO`, `Lint`, `Test`, `Validate`).

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"sleep"`), input schema (`duration`), and capabilities. Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Context cancellation and timer cleanup**: Always stop `time.Timer` with `defer timer.Stop()` and return promptly on `ctx.Done()`.
- **Dry-run and WhatIf safety**: Dry-run mode validates `duration` without sleeping; `DescribeWhatIf` must remain side-effect-free.
- **Formatting and lint**: Keep all Go code `gofmt -s` clean and pass `golangci-lint` (`.golangci.yml`) and `go mod tidy` with no diff.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Follow `REVIEW.md` for code review criteria.
