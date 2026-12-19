# Renovate Bot Shared Config

This repo contains the shared configuration for Renovate Bot used across Coraza WAF repositories.

## Configuration

### default.json

The main entry point that extends Renovate built-in presets (best-practices, semantic versioning, monorepos, Docker/GitHub Actions managers) and imports the modular configs below (`first-party` last) via `github>corazawaf/renovate-config`. Always uses semantic commit prefixes (`fix(deps):` for dependencies, `chore(deps):` for the rest) instead of letting Renovate detect them from the repository history, so release-please can read every update. Adds a commit message suffix with the package file path and auto-closes the dependency dashboard.

### package-rules.json

Defines how dependency updates are handled:

- **Stability gate**: External updates require a 15-day minimum release age before a PR is created (`prCreation: not-pending`).
- **GitHub Actions**: Auto-merged as a group.
- **Golang version pinning**: Both the Go toolchain (`golang-version`/`docker` datasources) and the `go` directive in `go.mod` are constrained to `~1.26.0` (i.e. only 1.26.x patch updates are allowed). This keeps Coraza one minor release behind the latest Go version for stability, so the code stays compatible with the two most recent Go releases. Bump this when a new Go minor is released.
- **Go modules**: Minor, patch, pin, and digest updates are auto-merged with `gomodUpdateImportPaths` and `gomodTidy` post-update options.
- **Non-major dependencies**: Grouped, auto-merged, and annotated with an [OpenSSF Scorecard](https://securityscorecards.dev) badge for GitHub-sourced packages.
- **Dev dependencies**: Auto-merged.
- **Major updates**: Grouped into a single PR for manual review (not auto-merged).

### first-party.json

Extended last from `default.json`, so it overrides the other presets for corazawaf's own packages (`github.com/corazawaf/**`, `corazawaf/**`, `ghcr.io/corazawaf/**`). They are our own releases, not external dependencies, so:

- they skip the 15-day stability gate and the daily schedule, and the PR is created immediately (`prCreation: immediate`);
- they go into their own `corazawaf packages` group, so a held-back third-party dependency never delays them;
- non-major updates are auto-merged, which is what makes the [renovate-approve](https://github.com/apps/renovate-approve) app approve the PR when branch protection requires a review;
- major updates (which change Go import paths) are opened immediately but merged by a human.

A repository that does not extend `default.json` can take only this behaviour with `"extends": ["github>corazawaf/renovate-config:first-party"]`.

### labels.json

Applies three labels to every PR: `dependencies`, the datasource name, and the update type.

### security.json

Enables OSV vulnerability alerts and labels security-related PRs with `security`.

## Testing

Tests use [Jest](https://jestjs.io/) with Renovate's internal `applyPackageRules` utility to verify that each package rule routes dependency updates to the correct group, automerge setting, and version constraint.

```bash
npm install
npm test
```
