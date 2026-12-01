**Working on your first Pull Request?** You can learn how from this *free* series [How to Contribute to an Open Source Project on GitHub](https://kcd.im/pull-request)

## Releasing

Releases are published from GitHub Actions only:

1. Go to **Actions → Release → Run workflow** (requires write access to the repo).
2. Pick the branch and the inputs:
   - `release_type`: `auto` (from conventional commits), `patch`, `minor` or `major`;
   - `prerelease`: `none` for a stable release (only from `master`), or `alpha`, `beta`, `unstable` (named after the branch), published with the `unstable` npm dist-tag.
3. Another member of the release reviewers approves the `release` environment deployment.

The job then runs the tests, bumps the version and CHANGELOG with `standard-version`, builds, publishes to npm via trusted publishing and pushes the release commit and tag.
