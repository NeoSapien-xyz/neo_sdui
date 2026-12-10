# neo_sdui

Server-driven UI for Neo — a Firebase Remote Config JSON document becomes baked,
themed Flutter widgets for pure-content screens (guides, walkthroughs, FAQs).

The governing rule (the **Iron Rule**): the wire carries only *semantics* — what a
thing is and its content — never *look*. No hex, pixel sizes, fonts, or gradients
on the wire. A client-owned `NeoSduiTheme` resolves every look decision, so two
guides differ only by the theme data each view is handed, not by shipping
different block code or different wire pixels.

## Layout

Melos monorepo (`packages/*`):

| Package | What it is |
|---|---|
| [`neo_sdui`](packages/neo_sdui) | Core. Renders a `{version, blocks, views}` wire document; resilient by design — a bad block degrades to a fallback, never crashes the view. Zero heavy deps (`flutter` + `meta`). |
| [`neo_sdui_media`](packages/neo_sdui_media) | Add-on. One media block that infers image vs video from the URL, plays video, and disk-caches both. |
| [`neo_sdui_syntax`](packages/neo_sdui_syntax) | Add-on (scaffold). Re-registers the `code` block to syntax-highlight by language; highlighting is a placeholder until `flutter_highlight` is wired. |

Add-ons compose into the core via `NeoSdui.compose([...])`, re-registering an
existing block `type` (last-wins) so a build without a given add-on degrades to
the core floor instead of breaking.

## figwire skill

[`.claude/skills/figwire`](.claude/skills/figwire) turns any Figma selection into
neo_sdui wire JSON, and its **theme companion** forks that same single read into a
persistent *role ledger* that compiles to a paste-in `NeoSduiTheme` (base +
per-page `copyWith` overrides). One read, two projections: semantics onto the
wire, look into the theme.

## Docs

- [`CONCEPTS.md`](CONCEPTS.md) — shared domain vocabulary (Wire, Block, Role, Role ledger, …).
- [`docs/solutions/`](docs/solutions) — architecture-pattern and bug learnings.
- [`docs/plans/`](docs/plans), [`docs/ideation/`](docs/ideation) — how each piece was designed.

## Develop

Uses [FVM](https://fvm.app) (Flutter 3.41.4, pinned in `.fvmrc`) and
[Melos](https://melos.invertase.dev).

```sh
fvm flutter pub get
melos bootstrap        # link the workspace
melos run analyze      # analyze every package
melos run test         # test every package
```

Per package: `cd packages/neo_sdui && fvm flutter test`. Some authoring tools are
env-gated tests (e.g. `NEO_WIRE_JSON=… NEO_THEME_LEDGER=…`) that skip on a plain
run so the suite stays green in CI.

## Versioning

Each package has its own version and its own git tag, named
`<package>-v<version>` (for example `neo_sdui-v0.2.0`). Tags are the only
release channel; nothing is published to pub.dev.

Below 1.0.0 we follow the Dart convention:

- **Breaking change: bump the minor** (`0.1.x` to `0.2.0`). Breaking means a
  removed or renamed public API, a new meaning for an existing wire field, or a
  change in default rendering for a consumer who changes nothing.
- **`feat`, `fix`, `perf`, `refactor`, `revert`: bump the patch.** `chore`,
  `docs`, `test` and similar release nothing.

Bumps come from [Conventional Commits](https://www.conventionalcommits.org).
Mark a breaking commit with `!` and a `BREAKING CHANGE:` footer; the footer text
goes into the changelog. If the commits under-declare a release, override with
`melos version -V <package>:<exact version>` and say why in the release PR.

A pushed release tag is never moved or deleted. Fix a bad release with the next
one.

Merge feature PRs into `dev` with a merge commit, or squash with a Conventional
Commit title. Melos reads individual commits, so a squash titled
`NEO-1234: ...` drops out of versioning and the changelog.

**Consuming a release.** Pin all three packages to tags from the same release,
with the same `url` and `path` strings the add-ons use for core. Pub matches
those strings literally, and refuses to resolve tags from two different
releases (`neo_sdui_syntax from git is forbidden`).

```yaml
neo_sdui:
  git: {url: https://github.com/NeoSapien-xyz/neo_sdui.git, ref: neo_sdui-v0.2.0, path: packages/neo_sdui}
neo_sdui_media:
  git: {url: https://github.com/NeoSapien-xyz/neo_sdui.git, ref: neo_sdui_media-v0.1.1, path: packages/neo_sdui_media}
neo_sdui_syntax:
  git: {url: https://github.com/NeoSapien-xyz/neo_sdui.git, ref: neo_sdui_syntax-v0.1.1, path: packages/neo_sdui_syntax}
```

Melos config lives under `melos:` in the root `pubspec.yaml` (melos 7+ ignores
`melos.yaml`). `updateGitTagRefs` moves each add-on's core `ref:` to the new
core tag on every release, and `versionPrivatePackages` (melos 8.8.0+) makes
melos version the `publish_to: none` packages. See the
[melos versioning docs](https://melos.invertase.dev/~melos-latest/guides/automated-releases).

## Releasing

Release from `dev` through a PR merged with a **merge commit**, and push the
tags only after the merge. Melos tags the local release commit; a merge commit
keeps that commit on `dev`, while squash and rebase merges do not.

1. Branch from fresh `dev` and push it, so melos's `git pull --tags -f` has an
   upstream. Use a `chore/release-<summary>` name; `release/**` branches can't
   be deleted afterwards.
   ```sh
   git fetch origin --tags
   git switch -c chore/release-<summary> origin/dev
   git push --no-follow-tags -u origin HEAD
   fvm flutter pub get
   ```
2. Delete any local release tags left from an aborted run. Melos won't
   recreate a tag that already exists, so a stale one keeps pointing at the old
   commit.
3. Run `melos version` (add `-V <package>:<exact version>` only when overriding,
   see Versioning). Read the table before answering: every package you expect,
   the right version for each, and both add-ons whenever core bumps. Answer `n`
   to abort.
4. Check the result: `git show --stat HEAD` lists the pubspecs and changelogs,
   and `git tag --points-at HEAD` lists one tag per bumped package.
5. `git push --no-follow-tags` and open a PR into `dev` with the version table.
   `--no-follow-tags` matters if your git config has `push.followTags=true`:
   without it the tags go out before review.
6. If review asks for changes, drop the release commit and redo it:
   ```sh
   git reset --hard HEAD~1
   git tag -d <the release tags>
   git push --force-with-lease --no-follow-tags
   ```
   Fix, push, and go back to step 3. The force-push matters: otherwise melos's
   `git pull` brings the dropped release commit straight back.
7. Merge with **Create a merge commit**.
8. Check the tags are on `dev`, then push them by name (never `--tags`, which
   sends every local tag):
   ```sh
   git fetch origin
   ok=1
   for t in <tag1> <tag2> <tag3>; do
     git merge-base --is-ancestor "$t" origin/dev || { echo "NOT ON DEV: $t"; ok=0; }
   done
   [ "$ok" = 1 ] && git push origin <tag1> <tag2> <tag3>
   ```
   If a tag is not on `dev` (the PR was squashed or rebased), delete the local
   tags and recreate them, annotated, on the `dev` commit that carries the
   release, then push.
9. Check a consumer resolves the new tags: in a scratch app pinned as shown under
   Versioning, run `fvm flutter pub get` with an empty `PUB_CACHE`.
