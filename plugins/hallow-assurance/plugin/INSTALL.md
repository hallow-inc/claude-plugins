# Installing assure, running it in CI, and releases

## Install

The hooks need `assure` on `PATH`, plus the adapter for each language the manifest's `languages`
lists. One line installs `assure` and every adapter at a release tag:

```sh
go install github.com/hallow-inc/claude-plugins/plugins/hallow-assurance/...@v0.3.0
```

Install the tools the adapters run at the versions your repository pins (`assure tools` lists them):

```sh
assure tools --install-script | sh
```

Then install the plugin from the `hallow-claude-plugins` marketplace:

```
/plugin install hallow-assurance@hallow-claude-plugins
```

If `assure` is missing or speaks a different hook protocol than the plugin, SessionStart and Stop
show you a message giving the `go install` line for the plugin's version and block nothing, because
the agent cannot fix the install.

### Building from a clone

Changes merged since the last tag reach you only from a clone. Install `assure` and every adapter
from the module root:

```sh
cd plugins/hallow-assurance
go install ./...
```

`go install` writes to `go env GOBIN`, or to `$(go env GOPATH)/bin` when `GOBIN` is unset. If
`which -a assure` shows a different `assure` earlier on `PATH`, the old binary keeps running. Set
`GOBIN` to that earlier directory:

```sh
GOBIN="$HOME/go/bin" go install ./...
```

Check that `PATH` finds the adapter for each language the manifest lists, such as
`which assure-adapter-python`. `assure init` lists the adapters it found in its `languages:` line.

### Upgrading from v0.1.x

v0.2.0 removes the edit guard, protected files, provenance, and reviews. Before upgrading:

1. Delete these keys from `assurance.yaml` if present: `protected`, `authority`, `human_review`,
   `provenance`. v0.2.0 rejects a manifest that still has one.
2. Delete any `.assure/waivers.yaml` entry for `CFG-PROTECTED` or `IND-VERIFIER-DISTINCT`. They
   apply to nothing now, and an expired one still fails `assure evaluate`.
3. Update both halves together, then restart Claude Code. A v0.1.x plugin denies every edit when a
   v0.2.0 or later `assure` is on `PATH`:

   ```sh
   go install github.com/hallow-inc/claude-plugins/plugins/hallow-assurance/...@v0.3.0
   ```

   ```
   /plugin update hallow-assurance
   ```

4. Drop `--reviews` and any `assure reviews` step from your own scripts.

## Running in CI

The shared workflow runs `assure evaluate` on every pull request.

1. Add `assurance.yaml` and a workflow that calls the shared workflow at the same tag as your
   install line. Both can land in one pull request:

   ```yaml
   on:
     pull_request:

   jobs:
     assure:
       permissions:
         contents: read
       uses: hallow-inc/claude-plugins/.github/workflows/assure-evaluate.yml@plugins/hallow-assurance/v0.3.0
   ```

   Pass `with: {working-directory: <dir>}` when `assurance.yaml` is not at the repository root.
   The workflow has no path filter, so you can require its job (`assure / evaluate`) in branch
   protection.

2. Pin toolchains so CI and your machine run the same versions:
   - Go: add a `toolchain` line to `go.mod` (for example `toolchain go1.27.1`). The workflow sets
     `GOTOOLCHAIN=auto`, so CI downloads that exact toolchain.
   - TypeScript: pin Node in a tracked `mise.toml`. The workflow runs `mise install` when git
     tracks a mise config, and installs no Node otherwise.

Run the same verdict locally:

```sh
assure evaluate --merge-base-with origin/master
```

### Scheduled audit

A second shared workflow runs `assure audit` on a schedule and uploads
`.assure/state/audit/findings.json` as the `assure-audit-findings` artifact. It is advisory: do not
require it in branch protection. The job fails when a language could not be audited (a missing
adapter or tool), and the findings are uploaded either way.

```yaml
on:
  schedule:
    - cron: '41 7 * * 1'
  workflow_dispatch:

jobs:
  audit:
    permissions:
      contents: read
    uses: hallow-inc/claude-plugins/.github/workflows/assure-audit.yml@plugins/hallow-assurance/v0.3.0
```

`assure audit` first shipped in v0.3.0. Pass `with: {working-directory: <dir>}` when
`assurance.yaml` is not at the repository root, and
`scope: <args>` to audit less than the whole repository. A whole-repository audit can take hours;
the job allows six.

## Releases

A tag `plugins/hallow-assurance/vX.Y.Z` on `master` versions `assure`, every adapter, and the
plugin together.

- While `X` is `0`, a change to the hook protocol or the adapter protocol ships as a minor release
  (`Y` goes up), never a patch. CI does not check this; the hook's protocol check catches a
  mismatched install when it runs.
- `plugin/.claude-plugin/plugin.json` carries `version` equal to the tag's `X.Y.Z`; the release job
  fails a tag that differs. The marketplace entry carries no `version`.
- Claude Code updates a plugin only when its version changes, so plugin-only edits (skills, docs)
  reach users at the next release.
