# Panel bundle provenance

`custom_components/dashable/frontend/dashable-panel.js` is a compiled artefact.
It is **not** authored here. Since 0.11.0 it is built from the public
[robot-one-software/dashable-viewer](https://github.com/robot-one-software/dashable-viewer)
repository, and `viewer-source.json` at the root of this repository names the
tag it was built from, the commit of the Dashable app the source was exported
from, and the SHA-256 of the file. The Verify bundle workflow rebuilds the
pinned tag on every push and the Release workflow will not publish unless the
rebuilt file is byte-identical to the committed one.

The viewer repository is itself an export: a script in the Dashable app
repository (private) walks every import from the
viewer entry and copies exactly those files, with their paths unchanged, so
the same Vite config builds them there. Its `SOURCE.json` records the app
commit each export came from.

## Why this file exists

The 0.10.1 bundle was rebuilt from app `master` HEAD, which was seven weeks
ahead of the commit the 0.10.0 bundle had been built from. The net size change
was 850 bytes, which reads as "nothing moved" — but ten widget renderers had in
fact changed. The CHANGELOG said nothing about any of it. Net minified bytes
measure the size of the output, not the size of the behaviour change; a release
that cannot name its source commit cannot tell the difference. (POT-2782.)

## How a bundle is released

1. **In the app repository.** Bump `PANEL_BUNDLE_VERSION` in
   `viewer/src/version.ts` (it is shown in the panel toolbar), commit, then
   export: `node scripts/export-viewer-source.mjs ../dashable-viewer`. The
   export builds the viewer with a sourcemap and refuses to finish if the
   bundle contains a file the import walk did not reach.
2. **In the viewer repository.** If `package.json` changed, `npm install` to
   refresh the lockfile — the export copies the app's lockfile verbatim, so
   this prunes it back to the viewer's own dependencies. Commit, tag `vX.Y.Z`
   (the tag must equal the version in `package.json`), push. The Build workflow
   typechecks, runs `npm test` (the security guards the export carries, on
   node's built-in runner), builds twice, fails if the two outputs differ, and
   attaches `dashable-panel.js` and its `.sha256` to the release.
3. **Here.** `scripts/update-bundle.sh vX.Y.Z` downloads that release's bundle,
   verifies the checksum, writes the bundle and `viewer-source.json`, and
   prints the row for the table below. Bump the manifest version, write the
   CHANGELOG entry, add the row, commit, tag, push.

## Rules

1. **Record the source below in the same commit that updates the bundle.**
   A bundle whose source is not written down is unauditable; CI now enforces
   the `viewer-source.json` half of this, the table is for people.
2. **Choose the export base deliberately.** Exporting from app `master` HEAD
   ships every app change merged since the last panel release, not just the one
   you set out to make. If some of that should not ship, export from a pinned
   commit instead.
3. **Declare the drift in CHANGELOG.md**, in user-facing terms, whenever the
   app commit moves by more than the change you intended. "No visible effect"
   is a fine thing to write; silence is not.
4. **Determine what actually ships from the module graph, not from paths.**
   A changed file under `src/components/dashboard/` is not necessarily in the
   panel's closure. The viewer repository's file list *is* the closure, so the
   intersection of the app's changed files with it is the list of shipped
   changes:

   ```sh
   # in the HADashboard checkout
   git diff --name-only <old-app-commit> <new-app-commit> \
     | grep -F -x -f <(cd ../dashable-viewer && git ls-files src viewer)
   ```

   Type-only modules are in that list but contribute no bytes; a change to one
   is a change to what the code means, not to what it does.

   **That intersection is a lower bound, not the answer.** The file list it
   matches against is the *previous* export, so it structurally cannot contain
   a file the import walk has only just started reaching — a module added since
   the last release is silently dropped from the result. Shipping 0.12.1 is
   where this was found: the intersection returned eight files and omitted
   `src/lib/animatedWeather/readability.ts`, which was both new and the most
   important file in the release. Run the export and read the file count it
   prints (163 to 164 is what caught it), or diff against the file list the
   fresh export produces rather than the one already committed.

   And do not compare an app-side `npm run build:viewer` against a shipped
   bundle to state a size delta: the two builds differ by tens of kilobytes for
   reasons that have nothing to do with the release (a pruned dependency tree,
   a smaller Tailwind content scan). The number for the table and the CHANGELOG
   is the one `update-bundle.sh` reports from the verified artefact.

## Shipped bundles

| Panel release | Viewer tag | App commit | Bundle bytes | sha256 (first 16) |
|---|---|---|---|---|
| 0.13.1 | `v0.13.1` | `19552b1a` (`master`, 10 Dec 2026) | 2,444,976 | `e6bfa6818999aa37` |
| 0.13.2 | `v0.13.2` | `0c11b453` (`master`, 10 Dec 2026) | 2,450,047 | `06595127fad85f08` |
| 0.13.3 | `v0.13.3` | `cf877d27` (`master`, 10 Dec 2026) | 2,451,903 | `322f89827e1deed6` |
| 0.18.0 | `v0.18.0` | `f526a2c2` (`master`, 31 Dec 2026) | 2,661,593 | `88f1cb6b7f1b9878` |
| 0.17.0 | `v0.17.0` | `f5944f62` (`master`, 23 Dec 2026) | 2,659,935 | `48ea27a26a99b3bf` |
| 0.16.0 | `v0.16.0` | `c35d1871` (`master`, 16 Dec 2026) | 2,515,115 | `342490edf052b8f9` |
| 0.15.1 | `v0.15.1` | `d04e942c` (`master`, 15 Dec 2026) | 2,495,865 | `c72cb11f0bd2ecc2` |
| 0.15.0 | `v0.15.0` | `528b7beb` (`master`, 15 Dec 2026) | 2,495,693 | `58e5fc1c05dcb61a` |
| 0.14.0 | `v0.14.0` | `056c9e1e` (`master`, 12 Dec 2026) | 2,465,006 | `493f9a8164f34d6a` |
| 0.13.0 | `v0.13.0` | `c5055bad` (`master`, 10 Dec 2026) | 2,438,855 | `128481a6e6e374af` |
| 0.12.1 | `v0.12.1` | `4b8a7684` (`master`, 28 Nov 2026) | 2,413,138 | `041c76f8166878dd` |
| 0.12.0 | `v0.12.0` | `cfa68df1` (`master`, 27 Nov 2026) | 2,404,987 | `8d4c7d895aeb4842` |
| 0.11.1 | `v0.11.1` | `27c8e667` (`master`, 18 Nov 2026) | 2,332,308 | `e64ace1741ee9ddc` |
| 0.11.0 | `v0.11.0` | `8eeb4bba` (`master`, 16 Nov 2026) | 2,331,336 | `74d3863f8abfb2ff` |
| 0.10.5 | — | `6d37169c` (`master`, 15 Nov 2026) | 2,409,888 | `11e7c63297b7c1cb` |
| 0.10.4 | — | `4261c630` (`master`, 15 Nov 2026) | 2,409,790 | `b0364254e75ee6b5` |
| 0.10.3 | — | `84e1bb9a` (`master`, 15 Nov 2026) | 2,409,617 | `1887e838efef3f23` |
| 0.10.2 | — | `565a3b90` (`master`, 15 Nov 2026) | 2,409,388 | `4609d9f9c3178b2c` |
| 0.10.1 | — | `6f9a678d` (`master`, 15 Nov 2026) | 2,408,747 | `5fe53c51c65f3b47` |
| 0.10.1 (earlier untagged build, superseded) | — | `c9c87f7e` (`master`, 12 Nov 2026) | 2,407,525 | `07a985b55abc07f1` |
| 0.10.0 | — | built 25 Sep 2026; app commit not recorded at the time, `04676308` is the last `master` commit of that day | 3,079,573 | `8ee74c393e5ba223` |

Releases before 0.10.1 predate this file and have no recorded source commit.
Releases before 0.11.0 were built privately in the app repository; their
source is not published.
