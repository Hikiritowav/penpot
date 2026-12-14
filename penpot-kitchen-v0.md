# Penpot Kitchen v0 plan

Status: v0 done, 2026-12-14. Steps 1–7 are built, and the done checks passed again with file sort, which replaced font change after step 7. Design: `penpot-kitchen.md`. Branch: `poc-penpot-kitchen`, pushed to `origin` up to `f5bbc6efc2` (no PR yet). Experiments and registry: `Alotor/penpot-experiments` and `Alotor/penpot-kitchen-registry` on GitHub.

## Goal

v0 is done when three experiments run together for one user in the local devenv, from a release build of the woven tree:

- **File sort**, in both variants (it replaced font change on 2026-12-14; see "After step 7")
- **Double click to create the last shape**, in both variants
- **Viewer board link**

With all three installed, three checks must also pass: the core tests with every experiment off (off-means-core), the check that loading experiment code changes nothing (load-time check), and the weaver's fixture tests.

v0 covers the frontend only. There is no file data, no backend weaving and no `requires` (`requires` comes in v1). Deployment to a real instance waits for a later phase.

## Decisions for v0

| Topic | Decision |
|---|---|
| Where it runs | The local devenv only, from a release build. No real instance yet |
| Registry and experiments | Two GitHub repositories (2026-12-14): the registry, `Alotor/penpot-kitchen-registry`, and one shared experiments repository, `Alotor/penpot-experiments`, with a folder per experiment. Registry entries name each experiment by repository URL, folder and pinned commit; while someone works on an experiment, its entry in their local registry clone points to a folder on disk instead (`local`), which release builds leave out. Local clones sit under `tmp/kitchen/`, because the devenv container mounts only the Penpot checkout. The design's one repository per experiment waits until owners outside the team arrive |
| Dashboard experiment | File sort, frontend only. Font change was dropped: renaming families doesn't merge them, which needs backend experiments (v4) |
| Delivery | One PoC branch, `poc-penpot-kitchen`, with everything. It is split into reviewable core PRs afterwards |

## Key design choices

1. **The weaver is a Clojure tool built on rewrite-clj, kept in a new `kitchen/` folder in the monorepo.** It counts as core code. It reads the registry (`tmp/kitchen/penpot-kitchen-registry/registry.yaml`), reads each experiment's folder from its repository at the pinned commit (or, for a `local` entry, a folder on disk), and writes the woven tree to `tmp/kitchen/woven/`. That tree holds copies of `frontend/` and `common/`, with `node_modules` linked rather than copied.
2. **Generated registries instead of load-time registration.** Core ships empty `app.kitchen.*` namespaces, and the weaver rewrites them in the woven tree:
   - `app.kitchen.installed` lists each experiment's id, name, description and variants.
   - One registry per lazy module (`:main-dashboard`, `:main-workspace`, `:main-viewer`, `:main-settings`) requires the experiment namespaces for that area.

   Experiment code then lands in the module that uses it, and experiment namespaces never need top-level side effects. That makes the load-time check easy to pass.
3. **Overrides are the only way into core.** Core code outside Kitchen gets no hook points or slots (decided 2026-12-14, after a hook API was built and dropped). An experiment replaces a whole core form: a function, a component or an event. The weaver renames the core form to `<name>--core` in the woven tree and puts a dispatcher under the original name. The dispatcher calls the version of the first active experiment in registry order, which can call the next one (another experiment, or core). With none active, it calls core. The hash is a SHA-256 of the core form's source, checked strictly.
4. **Translations.** The weaver adds each experiment's `exp.<id>.*` keys to `translations/*.po` in the woven tree. Core's translation build stays as it is.
5. **Renderer build outputs.** `render-wasm/build frontend` writes `shared.js`, `render-wasm.js` and `render-wasm.wasm` into core's frontend, and git ignores them. v0 weaves no Rust, so the weaver copies them from core's last build. Core needs a render-wasm build before weaving.

Built in step 2:

- **Registry format:** a list of entries in order. In step 2 an entry was `{id, path, commit}`, with `path` a local repository relative to the registry file. Since 2026-12-14 it is `{id, repository, path, commit}`: the repository's URL, the experiment's folder in it (optional) and the pinned commit; or `{id, local}`, a folder on disk for an experiment being worked on. See "After step 7".
- **Experiment layout:** `experiment.yaml` (id, name, description, variants, `frontend.entries` mapping an area to its entry namespace), sources under `frontend/src/exp/<id>/`, translations in `frontend/translations/<lang>.po`. An entry namespace defines `contribution`.
- **Checks that leave an experiment out:** a bad manifest, frontend files outside `exp/<id>/`, translation keys outside `exp.<id>.` or for a language core lacks, a missing entry namespace, or an id listed twice.
- **Run:** `clojure -M -m kitchen.main weave` from `kitchen/`. Tests: `clojure -M:test`.

Built in step 3:

- **Manifest:** `overrides` lists `{target, with, hash}`. `target` is a qualified name in core's frontend, `with` a qualified name under `exp.<id>.`, and `hash` the quoted SHA-256 of the target's source. `clojure -M -m kitchen.main hash <target>...` prints the entry for the current core.
- **What can be overridden:** `defn`, `defn-` and `mf/defc` forms in `frontend/src` `.cljs` files. Anything else, a missing target or namespace, or a stale hash leaves the experiment out.
- **Rewrite** (`kitchen.override`, rewrite-clj): `(declare name)`, core's form renamed to `name--core` (`name--core*` for components), a private `name--overrides` vector of `[id replacement]` in registry order, and the dispatcher under the original name. The target namespace gains bare requires of `app.kitchen.runtime` and the replacement namespaces.
- **Runtime** (`app.kitchen.runtime`, shipped by core, called only by woven code):
  - functions and events: `call-override`; a replacement is `(fn [{:keys [next variant]} & args])`;
  - components: `override-component` passes core's props object through unchanged. A replacement renders `[:> next*]` for the next version and calls `(use-variant)`. Since 2026-12-14, props given to `next*` replace core's props of the same name (`[:> kitchen/next* {:files sorted}]`), so an override that only changes what core's component receives needn't copy it;
  - with no experiment on, core's version runs.
- **Demo:** a local hello-kitchen experiment overrode the experiments page to prove overrides worked live. It was removed once the three v0 experiments worked (2026-12-14). The repo fixture of the same name stays, without overrides, because the weaver's unit tests weave it against a fake core.

## Core changes

| # | Change | Where |
|---|---|---|
| 1 | Profile field `:experiments`, mapping each experiment id to `{:variant …}`. Users can write it through `update-profile-props`. Its size is capped. Unknown ids are kept but ignored by the frontend, because the backend doesn't know the installed list until v1 | `backend/src/app/rpc/commands/profile.clj`, `schema:props` |
| 2 | Runtime switch: the user's active set, and events to turn an experiment on or off. The override runtime (`app.kitchen.runtime`) the woven dispatchers call | new `frontend/src/app/kitchen/` |
| 3 | Kitchen registries: one empty namespace per lazy module, required by the module's root namespace. Kitchen code, not a hook point | `frontend/src/app/kitchen/registry/` |
| 4 | Activation panel: a new `/settings/experiments` page with a switch and a variant selector for each experiment. It is reachable from the dashboard profile menu (`dashboard/sidebar.cljs`) and the workspace main menu (`workspace/main_menu.cljs`), and hidden when no experiment is installed | `ui/routes.cljs`, `ui/settings/` |

The overrides v0's experiments need:

| Core form | Kind | Experiment |
|---|---|---|
| `app.main.ui.viewer.header/header-options` | component | Viewer board link: adds the copy button |
| `app.main.ui.workspace.viewport.actions/on-double-click` | function (it calls a React hook) | Double click: makes the shape on empty canvas |
| `app.main.data.workspace.drawing.common/handle-finish-drawing` | event | Double click: remembers the last tool and size |
| `app.main.ui.dashboard.grid/grid*` | component | File sort: adds the sort menu and passes core's grid the sorted files |

## The weaver (`kitchen/`)

- **Commands** (`clojure -M -m kitchen.main <command>` from `kitchen/`):
  - `weave` builds the woven tree from a registry, writing only the files that changed.
  - `watch` weaves, then weaves again whenever core's working tree, the registry or a local experiment changes; stale override hashes only warn.
  - `hash <target>...` prints the override entry, with its hash, for core's current form.
- **Options:** `--registry` (default `tmp/kitchen/penpot-kitchen-registry/registry.yaml`), `--cache` (the weaver's clones of experiment repositories, default `tmp/kitchen/repositories`), `--out` (default `tmp/kitchen/woven`), `--core` and `--core-commit` (default: core's working tree), `--own-public` and `--pinned-only` (release builds: own public folder, no local entries).
- **Compatibility:** if a hash differs or an experiment fails to compile, that experiment is left out of the build and reported. The others keep building.
- **Fixture tests** (the four of the design's seven fixtures that apply to v0; missing prerequisites and forbidden namespaces wait for v4):
  - a stale hash;
  - two overrides of one function, chained in registry order;
  - a compile failure that leaves the others building;
  - the same inputs giving the same tree.

## The three experiments (one shared repository)

| Experiment | Uses | Notes |
|---|---|---|
| Viewer board link | overrides `header-options` | Copies a link that includes the current board's index. Simplest one, so build it first |
| Double click to create the last shape | overrides `on-double-click` and `handle-finish-drawing` | Variant `default-size` makes a shape of the tool's default size at the cursor. Variant `last-size` reuses the last size drawn. It stores nothing in the file |
| File sort | overrides `grid*` | Sorts the files of a project or of Drafts by last change, name or creation date, ascending or descending. Variant `remember` keeps the choice; `per-visit` starts each visit with core's order. Replaced font change, which renamed several font families at once and is kept below for the record |

Built in step 5:

- **Viewer board link** (now `viewer-board-link/` in `penpot-experiments`): a plain `mf/defc header-options` replacement takes core's grid cell with a flex row holding a copy button and `[:> next*]`. The button copies the viewer URL with the current route's parameters, so the link opens on the board on screen. Checked live: the copied link carries `index=1` on the second board, and with the experiment off the header is core's.
- **Double click to create the last shape** (now `double-click-shape/` in `penpot-experiments`), in two namespaces:
  - `exp.double-click-shape.drawing` wraps `handle-finish-drawing`: an `UpdateEvent` records the type and size of the last rectangle, ellipse or board under the experiment's own key in the app state, then core's event runs unchanged. The wrapper keeps core's event type, because the drawing flow waits for it. The namespace requires only potok, since core's drawing namespace requires it.
  - `exp.double-click-shape.viewport` replaces `on-double-click`. Core's version calls a hook, so the replacement calls `next` on every render and adds no hook. Its handler is cached in a `WeakMap` keyed by core's handler, so it changes only when core's does. On empty space with no tool or edition active it creates the last shape centered on the cursor through `create-and-add-shape`, inside the board under the cursor if any. Before anything is drawn it creates a 100 by 100 rectangle. Empty space means nothing under the cursor, or only one board without grid layout: the first version required nothing at all, so it did nothing inside boards. Otherwise it calls core's handler, which edits grid layouts and selects into nested boards.
  - Checked live on a throwaway file: `default-size` makes 100 by 100 after a 120 by 80 drag; `last-size` repeats a 60 by 140 ellipse; inside a board the new shape's parent is the board; a double click on a shape still selects it; with the experiment off nothing is created.
- **Font change** (dropped; its repository was deleted): an `installed-fonts*` replacement puts a "Rename several families" button above core's list, then renders `[:> next*]`. The button opens a panel with a checkbox per family, a name field and a Rename button; it emits core's `update-font` for each selected family, with core's name check. It shows only to editors of teams with at least two families. Checked live on a throwaway team: two families renamed to one name in the backend, and with the experiment off only core's list shows.
- **Open question: renaming is not merging.** Families renamed to one name keep their own font ids, so the list shows two rows with the same name. Merging them into one family needs a backend change, so it waits for backend experiments (v4) like weight and style changes.
- **Replaced by file sort (2026-12-14):** see "After step 7".
- **File sort** (`file-sort/` in `penpot-experiments`, 2026-12-14): a `grid*` replacement (`app.main.ui.dashboard.grid/grid*`) puts a "Sort by" menu (last modified, name, date created) above the files of a project or of Drafts and passes the sorted files to core's grid; elsewhere (search, libraries, deleted files) it renders core's grid unchanged. A button beside the menu flips the direction, with the experiment's own A→Z and Z→A icons drawn inline: an experiment can't add icons to core's sprite (`icon-button*` only takes core's icon ids). Each order starts in its usual direction (names A→Z, dates newest first). Variants: `remember` keeps the order and direction in local storage (`penpot-global:exp.file-sort.dashboard/order` and `/direction`; core's storage writes 2 s after a change, so a change made just before closing the tab is lost), `per-visit` starts each visit with core's order. To change a prop, the runtime's `next*` now takes props that replace core's props with the same name. Checked live on Drafts (29 files): names A→Z and Z→A, creation order both ways matching the database, and order and direction kept after a reload with `remember`. A first version lost the order when the direction flipped, because the button's handler kept the first render's state; fixed before the commit.
- **Gap: experiment styles.** `stl/css` derives the class prefix from the path below `app/`, so an SCSS module under `exp/<id>/` gets a wrong prefix, and `scripts/watch.js` joins only the SCSS files that existed when it started. v0 experiments use inline styles with core's design tokens until the weaver or the style build learns about `exp/`.
- **Gap: the copy button shows on a page with no boards**, because `header-options` only gets the index. Good enough for v0.

## Developer workflow

`node kitchen/scripts/dev.mjs`, run inside the devenv, takes the place of core's frontend watch while someone works on an experiment (decided 2026-12-14). Two frontend builds at once cost too much, so there is no second port: stop `./scripts/watch app` in the tmux window "frontend watch", start the tool, and use https://localhost:3449 as usual. The tool refuses to start while shadow-cljs's ports (3447, 3448) are in use. It starts:

- the weaver's `watch` command, which weaves again whenever core's working tree, the registry or a local experiment changes. In development a stale override hash only warns, so editing core doesn't drop experiments;
- shadow-cljs watch of `main` and `worker` from `tmp/kitchen/woven/frontend`, with core's ports and settings, so hot reload works as before;
- the woven copy of `scripts/watch.js`, for styles, translations and templates.

To work on an experiment with hot reload, replace its entry in your local registry clone with a local one, `local: ../penpot-experiments/<id>` (a folder relative to the registry file, read as it is on disk, in a git repository or not). The dev tool weaves it again on every change. A new experiment starts the same way, before it is in any repository. When done, commit and push the experiments repository, put the entry back to `repository`, `path` and the new pinned commit, and push the registry: pushing the registry is shipping. Release builds (`build.mjs`, which passes the weaver's `--pinned-only`) leave local entries out, with a report. The dev tool needs a restart after the weaver's own code changes.

The woven tree links `frontend/resources/public` to core's, so the woven build writes where nginx serves from. The weaver never writes or deletes through a link. Ctrl-C stops everything; starting `./scripts/watch app` again rebuilds core over the woven output.

## Checks and build

Done in step 6 (2026-12-14):

- **Off-means-core, unit level:** lint, format and the full unit suite run on the woven frontend with the three experiments installed and none on. Same result as core: 2806 tests, 10018 assertions, 0 failures; lint has the one warning core has too (`subscription.cljs`).
- **What it found:**
  - the weaver appended its requires at the end of the `:require` list, which core's lint and format reject; it now inserts them in sorted order, after any JS string requires;
  - the double click experiment named its event type with a full keyword; core's lint wants `::alias/name`, so it now uses `:as-alias`, which loads nothing and adds no require cycle;
  - core still shipped the hand-written installed list from step 1. It now ships it empty, and Kitchen's own tests install a test list (`frontend-tests.helpers.kitchen`), so they pass in core and in the woven tree. The runtime's active-set cache now also keys on the installed list.
- **Never run pnpm in the woven tree.** pnpm installs before `run`, treats the woven folder as the project and writes through the linked `node_modules`: it repointed core's `@penpot/*` links into the woven tree, and the woven `postinstall` re-ran `pnpm install` in a loop. Call the tools directly, as `kitchen/scripts/dev.mjs` does. `pnpm install` in core's `frontend/` repairs it.
- **Memory:** the devenv machine has about 12 GB, and no JVM caps its heap (each may take about 3 GB). Cap the JVMs these checks start (`clojure -J-Xmx2g`, `node --max-old-space-size=2048`) and run one heavy job at a time.

Done in step 7 (2026-12-14):

- **Release build:** `node kitchen/scripts/build.mjs [--registry FILE] [--out DIR]`, inside the devenv, weaves into `tmp/kitchen/release` and builds the bundle there, in `frontend/target/dist`. It runs the frontend steps of core's `frontend/scripts/build`, calling the tools directly (no pnpm), with the compile's heap capped at 3 GB. The release tree gets its own `resources/public` (weaver option `--own-public`). It takes from core what v0 doesn't weave: the renderer, from the output of core's last `render-wasm/build frontend` (module, wasm, and the worker's `worker/render.js`), the design system's `ui.css` from `packages/ui/dist`, and the plugins when core has built them.
- **`manage.sh build-frontend-bundle --kitchen <registry>`** runs core's full frontend build first, for the packages, renderer and plugins, then the Kitchen build, and moves its bundle to `bundles/frontend`. Not run yet: core's build reinstalls `frontend/node_modules` and wipes `frontend/resources/public`, which the devenv shares.
- **Core baseline:** the same script with an empty registry (`experiments: []`) builds core's own bundle the same way, so the checks compare like with like.
- **Load-time check:** `node kitchen/scripts/check-release.mjs` runs `kitchen/checks/load-time.spec.js` on both bundles, on the dashboard (fonts), workspace and viewer, with the e2e suite's mocked backend, and fails on any difference in the window's own properties, local and session storage keys, and the event listeners on window and document. It ignores Playwright's globals and the random number in Closure's `closure_lm_*`/`closure_uid_*` names. Passed. The app's own atoms are out of reach in an advanced-compiled bundle. A deliberate leak (a global and a `resize` listener at load in the board link experiment) failed it on all three pages, as it should.
- **Off-means-core, e2e:** `check-release.mjs --e2e` runs a Playwright project (`default`, as CI does; `--project` picks another) on both bundles and fails when a test fails only on the woven one. A test that fails only on the woven bundle runs again three times there, alone, and counts only if it fails again: two tests (text editor, variant drag and drop) failed once under a 4-worker run and passed 5 times out of 5 alone on both bundles. Result: 370 passed, 0 failed, 8 skipped on both bundles.
- **Done criteria, live:** `node kitchen/scripts/serve-release.mjs` serves the woven bundle on https://localhost:3449 with the real backend (it moves `frontend/resources/public` to `tmp/kitchen/public-dev` and links the bundle in its place, keeping the devenv's `js/config.js`; `--restore` undoes it). With the frontend watch stopped, all three experiments worked from the release build: double click made a 100×100 rectangle on an empty file, then ellipses at the default size and, with the other variant, at the last size drawn; the viewer copied the board's link; two font families were renamed at once. Turned off, the features were gone.
- **What it found:**
  - the first bundles lacked `worker/render.js`, so the worker failed to start and drawing on the canvas did nothing, in core's bundle as much as the woven one: the e2e suite failed the same 32 tests on both. With it, core's bundle passes all 370; and `ui.css`, so pages had no design system styles. Both now come from core's last builds;
  - weaving while core's public folder was a link copied that link into the release tree as a core file, and the next weave failed deleting it. The weaver now never takes core files from folders the woven tree links or builds into, and a stale path that has become a folder stays.

## Order of work

1. Profile field, runtime switch, and the activation panel with a hand-written list of installed experiments.
2. A minimal weaver: copy the tree, add the namespaces, generate the registries, merge translations. Prove it with one fixture experiment.
3. Overrides: the dispatchers, hashes and the fixture tests.
4. The developer tool: the weaver's watch mode and the dev script, so the experiments are built with hot reload.
5. The experiments: viewer board link, then double click, then font change (later replaced by file sort).
6. Off-means-core and the load-time check.
7. The release build from the woven tree, served in the devenv.

## After step 7 (2026-12-14)

**Font change replaced by file sort.** Tried live with 69 Zen Maru Gothic uploads, font change gave 69 rows named "Zen Maru". Renaming doesn't merge families: each upload keeps its font id, and changing it needs a backend RPC. The uploads also showed two things about core:

- core saved every file as weight 400: it reads woff2 weights from the file name, never from the font's `usWeightClass`, though the files said 300 to 900;
- the files were Google Fonts subsets of 50–110 glyphs, about 14 per weight, and a Penpot family keeps one file per weight and style.

File sort took its place as the dashboard experiment (see "Built in step 5"). Building it added the `next*` props to the runtime (commit `40db497445`). Its sort direction button draws its own A→Z and Z→A icons inline, because an experiment can't add icons to core's sprite: the weaver only takes `frontend/src` and translations from an experiment, and `icon-button*` only accepts core's icon ids.

**Repositories.**

- Experiments live in `https://github.com/Alotor/penpot-experiments.git`, one folder per experiment, cloned at `tmp/kitchen/penpot-experiments`. The histories of viewer board link, double click shape and file sort were moved into their folders with `git filter-branch`; each folder's tree is identical to the commit the old registry pinned. Font change was left out, and its old repository was deleted with the others.
- The registry lives in `https://github.com/Alotor/penpot-kitchen-registry.git`, cloned at `tmp/kitchen/penpot-kitchen-registry`. Each entry names the repository by URL, the experiment's folder in it and the commit:

  ```yaml
  - id: file-sort
    repository: https://github.com/Alotor/penpot-experiments.git
    path: file-sort
    commit: 517e591ef1651524904b4ba94255e17e7daac4bd
  ```

  `path` is optional: without it the experiment is the whole repository.
- The weaver keeps a bare clone of each URL in `tmp/kitchen/repositories` (`--cache`), cloned on first use and fetched again only when a pinned commit is missing. (A first version also had `commit: working-tree` entries, read from local clones listed in `tmp/kitchen/checkouts.yaml`; local entries replaced both, see below.)
- The URLs are https because the devenv has no ssh client. The repositories are public, so no credentials are needed.
- The dev tool, the release build and the weaver default to `tmp/kitchen/penpot-kitchen-registry/registry.yaml`. `tmp/kitchen/registry-core.yaml` (`experiments: []`) stays for core's baseline bundle.
- Checked: a weave without local clones cloned the experiments repository from GitHub and gave the same tree as the dev tool; the dev tool wove all three experiments and built with 0 warnings. The weaver's tests: 81 tests, 119 assertions, 0 failures.

**Local entries (2026-12-14).** A registry entry names either a repository (`repository`, optional `path`, `commit`) or a folder on disk (`local`, relative to the registry file). A local folder needs no git: the weaver reads its files as they are, without `.git` folders, and the watch weaves again when any of them changes. The weaver's `--pinned-only`, which the release build passes, leaves out local entries. They replaced `commit: working-tree` and the checkouts file, which were removed (commit `f5bbc6efc2`): an entry with `commit: working-tree` is left out with a pointer to local entries; core itself is still woven from its working tree. An entry with both `local` and `repository`, or with neither, is left out too. Checked live: file sort switched to `local: ../penpot-experiments/file-sort` wove the same tree, a label edited in that folder reached the woven translations within seconds, and a `--pinned-only` weave left file sort out with its reason. The registry repository's README and `registry.yaml` comment explain local entries. Weaver tests: 84 tests, 122 assertions, 0 failures.

**Commits on the branch:** `40db497445` (`next*` props), `93cd1987b5` (experiments read from a folder of a shared repository, with a relative `folder` field), `7d6546e84d` (repository URLs replace the relative path and `folder`), `f5bbc6efc2` (local entries replace `working-tree` and checkouts). All are pushed to `origin`, and the registry's commit `934e547`, documenting local entries, to its repository.

**Done checks with file sort (2026-12-14).** The step 6 and step 7 checks ran again with the three current experiments installed:

- strict weave: all three woven, no stale hash;
- off-means-core, unit level: the woven frontend gives the same as core, 2807 tests, 10019 assertions, 0 failures; format clean; lint has only core's own warning (`subscription.cljs`);
- release bundles, core's and the woven one, rebuilt with 0 warnings;
- load-time check: passed on dashboard, workspace and viewer;
- off-means-core, e2e: 370 passed, 0 failed, 0 flaky, 8 skipped on both bundles;
- file sort from the release build, served live: the menu shows on Drafts (29 files), name A→Z and Z→A (Z→A is exactly A→Z reversed), last modified matches the database, the choice is saved; turned off on the experiments page, Drafts shows core's grid with no menu, and turned on again, the menu returns.

The release build first stopped with "no renderer in core": `render-wasm/target/frontend/build-info.json` was gone. The renderer's build deletes that file before building and writes it again only on success, and a frontend renderer build had failed at 18:54 (`pnpm run test:quiet` runs one, and Cargo can't write to `/opt/cargo`). `CARGO_HOME=/home/penpot/.cargo PENPOT_WASM_PREPARED=1 render-wasm/build frontend` built it again.

**Still to do:**

- `pnpm run test:quiet` fails in the devenv: it rebuilds the renderer first, and Cargo can't write to `/opt/cargo`; the failed build also deletes the renderer's `build-info.json`, which the release build needs. Compiling the test build with `clojure -M:dev:shadow-cljs compile test` and running `node target/tests/test.js` works.
- The weaver's tree sync deletes stale files but not the folders they leave empty.
- Private experiment repositories would need credentials for the weaver's clones.
- `manage.sh build-frontend-bundle --kitchen` has still not run end to end.
- Core's storage (`app.util.storage`) writes 2 s after a change, so a change made just before closing the tab is lost. Core behavior, noticed through file sort.
