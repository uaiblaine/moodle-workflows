# uaiblaine fork

This is a fork of [moodle-an-hochschulen/moodle-workflows](https://github.com/moodle-an-hochschulen/moodle-workflows).
The workflows, their copyright and their documentation (README.md) are Moodle an Hochschulen e.V.'s;
this fork carries twelve changes to `.github/workflows/moodle-plugin-ci.yml`, kept as small as possible so
they can be re-applied on top of upstream.

## The changes

1. **Private plugin dependencies.** A new optional secret, `PLUGIN_DEPENDENCIES_TOKEN`. Each entry of
   `plugin-dependencies` is first probed anonymously; a public repository is cloned exactly as upstream
   does. A repository that does not answer anonymously is cloned with the token, through a per-command
   `url.<authenticated>.insteadOf` rewrite of that one repository's URL (`GIT_CONFIG_COUNT`), so nothing
   is written to the git configuration, the clone keeps the public URL as `origin`, and later steps never
   see the token. The token is passed through step `env` and masked. Without a token the step fails with
   an explicit message (forks and Dependabot pull requests receive no secrets).
2. **Development Leftover Checker skips declared third-party code.** Locations listed in the plugin's
   `thirdpartylibs.xml`, and for an `amd/src/*.js` location its `amd/build` `.min.js` and `.min.js.map`,
   are left out of the `TODO` / `@testme` / conflict-marker search: vendored libraries are not the
   plugin's to clean, and AMD modules cannot live in an excluded `vendor/` directory.
3. **gherkinlint skips the plugin dependencies' features.** `moodle-plugin-ci grunt` runs core's
   `gherkinlint` task from the Moodle root whenever the plugin has Behat features, and from there core
   lints every `tests/behat/*.feature` in the tree, dependencies included, so `no-dupe-feature-names`
   fails the plugin on two dependencies that share a feature name (`mod_customcert` and
   `tool_certificate` share seven). The Grunt step first writes a `.gherkin-lintignore` at the Moodle
   root, which core's task honours, naming the directory each dependency was installed in (its
   `$plugin->component` placed through core's `lib/components.json`). The dependencies are found in
   add-plugin's storage directory: `moodle-plugin-ci install` rewrites `ci/.env` with its own values,
   dropping the `EXTRA_PLUGINS_DIR` that add-plugin wrote, so the step falls back to add-plugin's
   default `moodle-plugin-ci-plugins`. The plugin's own features are
   still linted against core's, with core's `.gherkin-lintrc`; without dependencies the file is not
   written and the step is upstream's. The shell function is `bin/lib/mah-parity.sh`'s in
   `uaiblaine/moodle-dev`, copied verbatim, where `mdl selfcheck mahparity` tests it and `mdl ci`
   applies it to every leg whose job calls this fork.

4. **Self-hosted runner input.** A new optional input, `runner` (default empty). Every job runs on
   `${{ inputs.runner || 'ubuntu-24.04' }}`, so a caller passing `runner: ${{ vars.CI_RUNNER }}` stays on
   GitHub's runners until the repository variable names a self-hosted label (`mdl-mini`, the Mac mini
   in `uaiblaine/moodle-dev`'s `mdl runner`). On an ARM64 runner the Behat step's Selenium image
   defaults to `selenium/standalone-chromium:4`: `standalone-chrome` has no arm64 manifest.
   `MOODLE_BEHAT_SELENIUM_IMAGE` still overrides it. On a self-hosted runner the two setup-php
   steps also get `runner: self-hosted` and the extensions GitHub's prebuilt PHP carries (gd,
   intl, zip, sodium, exif, soap): setup-php then installs PHP from packages, and core's
   `composer install` refuses to run without gd. They also add
   `opcache.jit=disable` to `ini-values`, on every architecture since 2026-12-23: `opcache.enable_cli=1` makes setup-php turn the JIT on
   (`opcache.jit=1235`, 128M buffer on aarch64), and on aarch64 that JIT setting crashes PHP 8.4
   (SIGSEGV, SIGILL or a spin) in `admin_apply_default_settings()` once Boost Union's
   `settings.php` is in the tree, so a Boost Union child theme never gets past
   "Initialize test suite". opcache stays on; only the JIT goes.
   The same setting breaks TCPDF's QR code encoder on PHP 8.4 (`qrcode.php`, "Trying to access array
   offset on null"), so on an x86_64 runner no PDF with a QR code could be built: local_evidencehub's
   dossier scenario passed on the ARM64 host and failed on the x86_64 one.

5. **Jest step.** After Grunt, a `Jest` step runs core's own Jest over the installed plugin copy's
   `js/esm/tests`: Moodle 5.3+ ships `jest.config.js` at the root (testMatch
   `**/esm/tests/**/*.test.{ts,tsx}`, jsdom, ts-jest with `tsconfig.jest.json`, Testing Library,
   jest-dom), which needs the generated `tsconfig.aliases.json`, so the step runs
   `npx grunt jsconfig` and then
   `npx jest --ci --maxWorkers=2 <plugin path relative to the Moodle root>/js/esm/tests` from the
   Moodle root. Two workers, because Jest's default is one per processor but one, whatever the
   memory: nine on the Mac mini, which runs up to six jobs in 16 GB, and there the kernel killed
   them (2026-12-26). theme_dimensions' suite (1038 tests) peaks at 1.7 GB with two and
   2.3 GB with three. A plugin without `js/esm/tests` skips silently; a core without
   `jest.config.js` (5.2 and older) prints that it skips and passes; a failing test fails the job.
   The shell function is `bin/lib/esm-jest.sh`'s in `uaiblaine/moodle-dev`, kept in step; `mdl ci`
   runs the same step as `jest` (`--only jest`).
6. **ESM build check.** After Grunt, an `ESM build check` step rebuilds the installed plugin copy's
   `js/esm` with core's `npx grunt esm` and fails if it differs from the committed `js/esm`
   (`diff -rq`), naming each stale, missing or orphan file. `moodle-plugin-ci grunt` runs a fixed task
   list without `esm` and then compares the plugin's `*.js` with a pre-run backup, so a stale
   `js/esm/build` always passes it. Core 5.3's task deletes every component's `js/esm/build` before
   rebuilding, writes `.dev.js` variants and rewrites `js/esm/src/swizzle.json`, so the whole `js/esm`
   is compared, which also catches an orphan output. The task rebuilds every component in the tree:
   the other components' `js/esm/build` directories are archived first and put back afterwards, and
   the plugin's copy is restored, so later steps read what was installed. A plugin with
   `js/esm/bundle.json` gets its bundles (`others` names more than one) rebuilt after the task (it deletes them) by moodle-dev's
   `ci/esm-bundle.mjs`, copied verbatim into the step. A plugin without `js/esm/src` skips silently;
   a core without `.grunt/tasks/esm.js` (5.2 and older) prints that it skips and passes. The function
   mirrors `esm_tree_check` in moodle-dev's `bin/mdl-ci`, which `mdl ci` runs inside its grunt step.

7. **ffprobe on the runtime jobs.** After setup-php, an `Install ffprobe` step installs the
   distribution's `ffmpeg` (`/usr/bin/ffprobe`) when the runner has no `ffprobe`:
   `mod_interactivevideo`'s uploaded-video pipeline runs it in an adhoc task and its PHPUnit tests
   call it. The self-hosted runner image (`uaiblaine/moodle-dev`'s `docker/Dockerfile.runner`) and
   moodle-dev's `mdl ci` image already carry it, so the step only prints the version there; a
   GitHub-hosted runner pays the apt install.

8. **Third-party references pinned to commits.** Every `uses:` outside GitHub's own `actions/*`
   names a full commit SHA with the reference and date it was taken from
   (`@<sha> # main 2026-11-14`): MAH's three composite actions, `shivammathur/setup-php`,
   `JJ/github-pr-contains-action` and `adambirds/docker-compose-action`, and so does the
   preflight's checkout of MAH's `matrix.json`. The callers pin this workflow by SHA, but a
   branch or tag inside it would still let whoever can move that reference change what runs in
   jobs that carry `PLUGIN_DEPENDENCIES_TOKEN` (the dependency steps) and the `GENERIC_*` secrets
   (job `env` of the runtime and verify jobs, readable by every step there), on the self-hosted
   runners. GitHub's `actions/checkout`, `actions/upload-artifact` stay on major tags. A sync with
   upstream re-pins MAH's references to the merged upstream commit; the others move on purpose, after
   reading the action at the new SHA (`uaiblaine/moodle-dev`'s `docs/github-actions-pinning.md`).
   setup-php still downloads PHP builds and tools at run time from its own hosts; the pin fixes
   its code, not those downloads.
   `.github/workflows/moodle-release.yml` (MAH's release wrapper, not used by the fleet's plugins,
   whose release workflow calls moodlehq directly) pins `moodlehq/moodle-plugin-release` the same
   way, since it hands that workflow `MOODLE_ORG_TOKEN`, and declares `permissions: contents: read`.

9. **Opt-in skip of validate's table-prefix requirement.** A new optional boolean input,
   `validate-skip-table-prefix` (default false, which leaves the Validating step upstream's
   `moodle-plugin-ci validate`). moodle-plugin-ci has no switch for the check
   (`GenericRequirements::getRequiredTablePrefix()` wants every table in `db/install.xml` to start
   with the component), and a fork that keeps its upstream's table names cannot meet it without
   renaming every reference: `local_notificationsagent`, whose tables are `notificationsagent_*`
   (owner's decision, 2026-12-06). With the input true, validate still runs in full and its output
   is printed; a failure passes only when the one requirement it reports missing is the
   `X In db/install.xml, failed to find table prefixes ...` line, so a missing `pluginname` string,
   file, capability or anything else still fails the step, and so does a failure that reports no
   requirement at all. No repository variable stands in for the input. The shell function is
   `bin/lib/mah-parity.sh`'s `mah_validate_skip_table_prefix` in `uaiblaine/moodle-dev`, copied
   verbatim, where `mdl selfcheck mahparity` tests it; `mdl ci` reads the input from the leg's
   `ci.yml` job and applies the same verdict.

10. **The install does not download React again.** From Moodle 5.2 on, core's `package.json` has a
   `postinstall`, `npm run update-packages`, that `npm install` runs last: it deletes the bundles core
   tracks in git (`lib/js/bundles` on 5.2, `lib/bundles` on 5.3) and writes them again, React's from
   `esm.sh` through Node's own `https.get`, with no retry. One connection that does not open fails
   `moodle-plugin-ci install`, and with it the job, before any check of the plugin. The two "Install
   moodle-plugin-ci" steps give npm a `script-shell` that drops exactly that command and hands every
   other one to `sh` unchanged, so the leg tests against the bundles in core's git, the ones a site
   serves. npm's own `ignore-scripts` would be shorter, but it also drops the dependencies' install
   scripts: core 5.2's lock file does not list `@esbuild/linux-arm64`, so without esbuild's script
   nothing that needs esbuild runs on an ARM64 runner. The step prints a line when it skipped the
   command. Moodle 5.1 and older have no `postinstall`, so their legs print nothing and install as
   before; if core renames the command, the download comes back and the line disappears.

11. **A dropped connection is tried again.** The steps "Initialise moodle-plugin-ci", "Add plugin
   dependencies" and "Install moodle-plugin-ci" run their downloads through `net_retry`: up to four
   attempts, after 15, 45 and 90 seconds, and only when the output names a connection that failed (a host
   not resolved, `ENETUNREACH`, `ETIMEDOUT`, a 502 of GitHub). Any other failure is returned at once. The
   install's half-made `moodle`, `moodledata` and database are removed between attempts;
   `moodle-plugin-ci` writes `ci/.env` only at the end, so the dependencies stay known to the next one.
   Until this change the dependency probe threw git's message away and called every failure "not publicly
   readable": in the last week of December 2026 six jobs failed with that text over five repositories
   that are all public. Now a network that stays down says so (exit 75). The functions are
   `bin/lib/net-retry.sh`'s in `uaiblaine/moodle-dev`, copied verbatim, where `mdl selfcheck netretry`
   tests them. setup-php's own downloads are an action's and are not covered.

12. **Documents run the checks too.** Upstream's `skip-non-code-changes` (2026-12-31) is off here by
   default, and on there. Its default list calls `/*.md`, `/docs/**` and the pictures of `/pix` no code,
   but 82 test files of the fleet read `README.md` (the Marketplace readiness test wants every table and
   capability named in it) and others read `CLAUDE.md`, `docs/` and `pix/`; the leftover checker reads all of them. A
   caller turns it on with `skip-non-code-changes: true`, or a repository with the variable
   `MOODLE_PLUGIN_CI_SKIP_NON_CODE_CHANGES`. A manual run (`workflow_dispatch`) never skips, here or upstream.

Upstream's "Pull request checks" job runs on the `runner` input like the others, with its action pinned.
`moodle-housekeeper.yml`, `moodle-janitor.yml` and `templates/` come from upstream unchanged and nothing
of the fleet calls them: they name their actions at `@main`, so pin them before a first use
(`uaiblaine/moodle-dev`'s `docs/moodle-housekeeping-evaluation-2027-01-01.md`).

Upstream's inputs keep their names, and their defaults but for change 12; job names and the file name are upstream's, so callers and tools that read callers
(`uses: .../moodle-plugin-ci.yml`) work unchanged.

## Using it

```yaml
jobs:
  ci-503:
    uses: uaiblaine/moodle-workflows/.github/workflows/moodle-plugin-ci.yml@<sha> # main <date>
    with:
      moodle-core-branch: MOODLE_503_STABLE
      runner: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.CI_RUNNER || '' }}
      plugin-dependencies: |
        uaiblaine/moodle-mod_interactivevideo,main
    secrets:
      PLUGIN_DEPENDENCIES_TOKEN: ${{ secrets.IV_READ_TOKEN }}
```

The token is a fine-grained personal access token with read-only Contents access to the private
dependency repositories only.

The `runner` expression asks for the self-hosted label in `CI_RUNNER` only for the repository's
own code. A pull request from a fork carries the fork's copy of the workflow, so the Mac mini's
dispatcher refuses it whatever it asks for (`uaiblaine/moodle-dev` #111); the expression sends
such a pull request to `ubuntu-24.04` instead of leaving its jobs waiting. Public repositories
also require approval for every external contributor's workflow run.

## Syncing with upstream

Merge upstream's `main` into this fork's `main`; on a conflict in `moodle-plugin-ci.yml`, take
upstream's file and re-apply `uaiblaine/mah-delta.patch` (regenerate it afterwards with
`git diff upstream/main -- .github/workflows/moodle-plugin-ci.yml`). Then move the MAH pins
(the three composite actions and the preflight's `matrix.json` checkout) to the upstream commit
merged, and re-pin the plugins' callers to the fork's new head.
