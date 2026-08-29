# Bumping Ebuilds

`scripts/bump_and_qa_ebuild.sh` is the primary tool for moving COSMIC packages to a new `cosmic-epoch` tag. It's resumable and safe to re-run.

## Basic usage

```bash
# Full release bump, all packages
./scripts/bump_and_qa_ebuild.sh epoch-1.4.0

# Preview only
./scripts/bump_and_qa_ebuild.sh -n epoch-1.4.0

# Single package (also how you retry a package that failed)
./scripts/bump_and_qa_ebuild.sh -v epoch-1.4.0 -p cosmic-comp

# Multiple specific packages in one invocation
./scripts/bump_and_qa_ebuild.sh -v epoch-1.4.0 -p cosmic-greeter -p cosmic-settings

# Verbose logging (recommended — always use -v in practice)
./scripts/bump_and_qa_ebuild.sh -v epoch-1.4.0
```

Useful flags:

- `-r<N>` — Gentoo revision bump (`-r1`, ...), for overlay-only patch bumps
- `--no-commit` — run the pipeline without committing, to eyeball the result first
- `--no-upload` — skip the GitHub release/tarball upload step (local-only testing)
- `--allow-non-frozen-vendoring` — run `cargo vendor` without `--locked`; needed when upstream forgot to bump `Cargo.lock` for a tag (requires `-p`)
- `-c/--create <pkg> --description <text>` — bootstrap a brand-new package from `scripts/ebuild_template/` (see [[Adding and Updating Packages]])
- `--clean-temp` — remove the temp working directory when done

State/log files (auto-gitignored): `.bump-state-<version>.json`, `.bump-<version>-<timestamp>.log`.

## What it does per package

Tarball → Manifest → Bump → Fetch → Sysdeps check → `src_prepare` test → `pkgcheck` scan → commit. Meta-packages (`cosmic-meta`, `pop-theme-meta`) skip the source-related phases (tarball/fetch/prepare) since they have no source.

The `src_prepare` test step actually runs `ebuild <pkg>-<version>.ebuild prepare` (unpack + apply `PATCHES`). If that fails **and** the ebuild has a `PATCHES=` entry, the script assumes the patch is what broke and automatically comments out the whole `PATCHES` block, then retries `prepare`. If it passes with `PATCHES` commented, the package is treated as bumped but flagged `PATCHES COMMENTED` in the final report for manual review (see "Manual patches / backports" below) — it does **not** silently drop the fix, it just defers dealing with it. If `prepare` still fails without `PATCHES` involved, the package is recorded as failed for that phase.

## Failures don't stop the run

On any failed phase for a package (validation, bump, archive, manifest, upload, fetch verify, or prepare), the script records the failure and **moves on to the next package** rather than aborting — a full `epoch-<version>` run against ~35 packages will get through the rest even if a few need manual attention. That's what makes `-p <pkg>` re-runs the normal workflow for cleanup rather than an edge case.

## Reading the run

At the end of a full run it prints a report: completed / failed / PATCHES-commented / missing-sysdeps / QA-issues, per package. When something fails, grep the log for the actual error rather than scrolling:

```bash
grep -i -e rror -e failed .bump-<version>-<timestamp>.log
```

## When a package fails the automated bump

This is the common case — the script gets most packages through cleanly, and a handful need a manual look. The recorded pattern:

1. **Undo the half-generated ebuild** the script left behind, so a retry starts clean:
   ```bash
   git rm --cached cosmic-base/<pkg>/<pkg>-<version>.ebuild
   rm cosmic-base/<pkg>/<pkg>-<version>.ebuild
   git checkout -f -- cosmic-base/<pkg>/Manifest   # if Manifest was touched too
   ```
2. **Reproduce interactively** from inside the package directory:
   ```bash
   cd cosmic-base/<pkg>
   ebuild <pkg>-<version>.ebuild prepare   # unpack + patch
   ebuild <pkg>-<version>.ebuild compile
   ebuild <pkg>-<version>.ebuild install
   ebuild <pkg>-<version>.ebuild clean     # always clean up the work dir after
   ```
3. **Diff against the previous tagged ebuild and against `-9999`** to see what upstream/eclass changes need porting in:
   ```bash
   diff -Nuar <pkg>-<prev-version>.ebuild <pkg>-<version>.ebuild
   diff -Nuar <pkg>-<version>.ebuild <pkg>-9999.ebuild
   ```
   A recurring source of failures: a variable/function was renamed in the eclass (e.g. `cosmic-de-r2_target_dir` → `cosmic-common_target_dir`) and the generated ebuild still references the old name. Fix with a targeted `sed` across the affected ebuilds if it's systemic:
   ```bash
   sed -i -e 's:cosmic-de-r2_target_dir:cosmic-common_target_dir:' */*/*-<version>.ebuild
   ```
4. **Manual Manifest entries**, if you generated the vendor tarball out-of-band: append a `DIST` line with both hashes rather than hand-computing them —
   ```
   DIST <pkg>-<version>.tar.zst BLAKE2B <hash> SHA512 <hash>
   ```
   (`b2sum`/`sha512sum` produce these; the script does this for you in the normal path.)
5. **Re-run the script for just that package** once the manual fix is in place — it will pick up from where it left off:
   ```bash
   ./scripts/bump_and_qa_ebuild.sh -v epoch-1.4.0 -p <pkg>
   ```

## Manual patches / backports

For a fix that needs to ship as an ebuild-level patch rather than waiting for upstream to retag:

```bash
ebuild <pkg>-<version>.ebuild prepare        # unpacks to a work dir
diff -Nuar <pkg>-<version>.orig <pkg>-<version> \
  > cosmic-base/<pkg>/files/<pkg>-<version>-backport-<PR#>.patch
```

Reference the new patch file from `PATCHES=()` in the ebuild. Name patches descriptively (`-backport-137.patch` for "backports upstream PR #137") so a future reader knows why it exists without archaeology.

If the automated bump comments out a `PATCHES` entry because it failed to apply (see above), that's a signal the patch needs regenerating against the new source. The script only auto-comments it out to let the rest of the bump proceed — it always surfaces the package as `PATCHES COMMENTED` in the run report, and regenerating/re-enabling the patch is left to a manual look rather than attempted automatically.

## Post-bump sanity checks

After a batch of bumps, before committing the "drop old version" cleanup (see [[Release Workflow]]):

```bash
pkgcheck scan
python3 scripts/simple-qa-check.py
emerge -uDN @world --quiet --keep-going
```

The `emerge` run is what actually proves the bumped packages build and install — see [[QA and Testing]] for why a `pkgcheck` scan alone isn't sufficient proof.
