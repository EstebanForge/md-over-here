# Repository Guidelines

## Project Structure & Module Organization
This repository is a Go CLI application (`md-over-here`).

- `cmd/md-over-here/`: CLI entrypoint, Cobra commands, and command-level tests.
- `internal/cache`, `internal/fetcher`, `internal/extractor`, `internal/converter`, `internal/processor`: core application packages.
- `scripts/checks.sh`: wrapper for the full local/CI validation flow.
- `.github/workflows/`: CI (`build.yml`) and release automation (`release.yml`).
- `bin/` and `dist/`: local build and release artifacts (generated).

Keep new runtime code in `internal/` unless it is part of the CLI surface.

## Build, Test, and Development Commands
### Quick Commands (`just` recipes)

```bash
just            # List all available targets
just build      # Build bin/md-over-here
just build-release # Build optimized release binary
just fmt        # Format Go code
just vet        # Run go vet
just test       # Run tests
just check      # Full check suite (fmt, vet, lint, test, build)
just ci         # Run local CI checks
```

Or use the `Makefile` directly:

- `make build`: build `bin/md-over-here`.
- `make test`: download/verify modules, run tests (with `-race` when available), and perform a build check.
- `make lint`: run `golangci-lint`.
- `make fmt`: run `gofmt` on all packages; applies `goimports` when installed.
- `make check` or `./scripts/checks.sh`: full gate (`fmt`, `vet`, `lint`, `test`, `build`).
- `make ci`: alias of `make check`.
- `make run ARGS='https://example.com'`: local CLI run.

## Coding Style & Naming Conventions
- Follow standard Go formatting; do not hand-format (`make fmt`).
- Use idiomatic Go naming: exported identifiers in `CamelCase`, internal helpers in `camelCase`.
- Keep package names short, lowercase, and singular (`cache`, `fetcher`, `processor`).
- Prefer small, focused files in the relevant `internal/<module>/` package.

## Testing Guidelines
- Use the Go `testing` package with table-driven tests where useful.
- Place tests next to code in `*_test.go` files (for example, `internal/processor/processor_test.go`).
- Name tests `TestXxx` and ensure clear failure messages.
- Run `make test` before opening a PR; run `make test-coverage` when validating broader changes.

## Commit & Pull Request Guidelines
- Follow Conventional Commit style used in history: `feat:`, `fix:`, `chore:`, `docs:`.
- Keep commit subjects concise and imperative (for example, `fix: handle nil cache in processor`).
- Include a short summary of behavior changes in every PR.
- Link the related issue when one exists.
- Include test evidence (commands run, such as `make check`).
- Update `CHANGELOG.md` for user-visible changes.

## macOS Signing & Notarization (local release pipeline)

- Release layout: zips only. `md-over-here-macos-universal.zip` is the Apple-notary-submitted artifact and ships byte-identical; `md-over-here-darwin-{arm64,amd64}-<VERSION>.zip` and `md-over-here-linux-{amd64,arm64}-<VERSION>.zip` are the installer-facing versioned zips; `md-over-here-linux-{amd64,arm64}.zip` are the unversioned Homebrew-facing zips and carry the plain `md-over-here` binary name. `checksums.txt` regenerates after notarization.
- Keys live in the shared folder `~/Dev/Sign-Keys-Certs/xyz-actitud/` (`developer-id-application.p12`, `p12-password`, `asc-api-key.json`), never in the repo; every personal CLI repo signs from this folder. Signing identifier is `xyz.actitud.md-over-here`, team `CHA7PJT9X2`; cert expires 2028-01-07.
- Local flow: `just release-darwin` (cross-build, Developer ID sign the slices, lipo merge + re-sign, package zips, notary submit/wait/verdict, checksums). Publish with `gh release create <tag> dist/*.zip dist/checksums.txt --generate-notes`, then dispatch the tap bot with `-f ext=zip`.
- rcodesign traps: the p12 must be the `-legacy` export; `--p12-password-file` reads raw bytes with no trailing newline; lipo invalidates slice signatures so the merged fat gets re-signed; notary verdicts print lowercase (`accepted`) and `notary-list` flakes on the same network path as the submit call, so the script falls back to the `notary-log` JSON verdict.
- Mac-side verification (ATTD-ZenX): `scp` the universal zip, unzip, `xattr -w com.apple.quarantine md-over-here`, then `spctl -a -t exec -vv ./md-over-here` must say `accepted` with `source=Notarized Developer ID`. Bare executables cannot be stapled; Gatekeeper validates online.
