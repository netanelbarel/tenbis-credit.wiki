# Releasing

*For maintainers.* Releases are published to PyPI by GitHub Actions with Trusted
Publishing, so no token is involved.

## Steps

1. Bump `__version__` in `src/tenbis_credit/__init__.py` (for example `0.2.0` → `0.2.1`).
2. Commit and push to `main`, then wait for **CI** to pass on all 6 jobs.
3. Tag and push. The tag must be `v` followed by the exact version:
   ```
   git tag -a v0.2.1 -m "tenbis-credit 0.2.1"
   git push origin v0.2.1
   ```
4. The **Release** workflow runs the full test matrix, checks the tag matches the version,
   builds and runs `twine check`. Then it waits.
5. Open the run in the repository's **Actions** tab and click
   **Review deployments → pypi → Approve and deploy**.
6. Check the release on https://pypi.org/project/tenbis-credit/.

## What protects a release

| Guard | Where |
|---|---|
| Only the maintainer can create `v*` tags, and tags can't be moved or deleted | Repository ruleset "protect release tags" |
| Tests on macOS, Windows and Linux must pass | `release.yml` reuses `ci.yml` |
| Tag must equal the package version | `release.yml` build step |
| Manual approval before publishing | `pypi` environment, required reviewer, `v*` tags only |
| PyPI accepts uploads only from this repo's `release.yml` in environment `pypi` | PyPI Trusted Publisher |
| Actions pinned to commit SHAs, only allowed Actions run | Workflow files, repository Actions settings |

## Versioning

- **Patch** (`0.2.0` → `0.2.1`): fixes that don't change behavior.
- **Minor** (`0.2.x` → `0.3.0`): new features or changed behavior. Explain existing users'
  migration in the commit and release notes.
