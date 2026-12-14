# Penpot Kitchen

A test kitchen for Penpot: a system for running product experiments with real users before they go on the menu. Experiment code lives outside the main repository and ships without the PR, QA or design process. Users turn experiments on for themselves, several at once, anywhere in the app: dashboard, workspace, viewer.

Status: draft from a brainstorm, last revised 2026-12-14.

## Problem

We want to test product ideas with real users quickly. Today every idea goes through design, code review and QA, and lands in core behind a feature flag. That is slow, and even behind a flag the code stays coupled to core and is hard to throw away.

Ideas we want to try this way:

- skew operation
- text boxes
- new primitives
- arrow snapping and padding
- double click to create the last shape
- text resources/tokens
- Japanese support
- font changes in the dashboard

## Goal

- Anyone, with AI help, can build an experiment and deploy it without code review, QA or design.
- Experiments stay out of the core code and are cheap to throw away, even if that makes them harder to maintain.
- An experiment can touch any part of the app: dashboard, workspace, viewer, data model, backend, plugin API and the wasm renderer.
- Several experiments can be active at the same time, for the same user and in the same file.
- Large work fits as well as small ideas. The stress test is the timeline animation fork (see Stress test): it must run in full, as experiments, without dropping any of its features.
- When an experiment confirms its hypothesis, we build the polished version in core through the normal process, rewritten from scratch. Experiment code is never merged as-is.

## Decisions so far

| Topic | Decision |
|---|---|
| Code location | One repository per experiment, outside the main repo |
| Registry | A YAML file in a central repository, pointing to each experiment at a pinned commit. Its repository permissions decide who can ship |
| Install / remove | Change the registry, then rebuild and redeploy. No PR to core |
| Several at once | Hard requirement. One build holds every installed experiment, each switched on at runtime |
| Activation | Per user, by the user, from a panel reachable in the dashboard and the workspace |
| Variants | Chosen by the user in the activation panel. The first variant is the default, so activation is deterministic |
| Dependencies | An experiment can require others (`requires`). Turning it on turns them on, and a file that requires it requires them too |
| Files | A file requires an experiment only when it holds that experiment's data. Anyone who opens it gets the experiment loaded for that file, whether or not they turned it on |
| Variant inside a file | The file records the variant it was first written with. Inside that file, everyone gets that variant |
| Model data | Everything an experiment stores is namespaced (`:exp.<id>/...`): attributes, whole collections, new asset types and change types. A generic cleanup can find and delete it all without the experiment's code |
| How experiments reach core | Only through overrides the weaver writes into the woven tree. Core code that isn't part of Kitchen gets no hook points, slots or registration calls. Kitchen's own code in core (the registries, the runtime switch, the activation panel) is allowed |
| Override shape | An override replaces a whole core form (function, component, event or definition) and can call core's version through `next`. No patches inside a form |
| Open sets | Schemas, change types, asset types and similar sets in core are open: the woven value is the union of what every installed experiment adds |
| Backend | Experiments can add RPC commands, extend RPC params with namespaced keys, and keep their own tables in their own DB schema. They never alter core tables |
| Core prerequisites | Experiments can't change authentication, permissions, upload validation, response headers or infra config. Those changes go to core as a normal PR, and the experiment declares the core version it needs. The weaver enforces it |
| Removing from a file | Editors can remove all of an experiment's data from a file, from the workspace, the dashboard or the broken-experiment dialog. A snapshot is taken first, and the file then excludes the experiment so library syncs and pastes don't bring it back |
| Experiment broken by core | Files that require it don't open. A dialog lets the user remove the experiment from the file (and lose its data) or wait until it is fixed |
| Experiment removed from the registry | It disappears from users' settings, its keys on teams, projects, fonts and profiles are removed, and its data in files is cleaned up when each file is next opened |
| Version history | Removing an experiment, from a file or from the registry, leaves older versions as they are. The removal snapshot expires like other system snapshots, and a restored version goes through the normal file-open checks |
| Verification | Core's suites run on the woven build with every experiment off; a failure leaves the experiment that causes it out of the build. Every other check (the experiment's own tests, a conformance suite generated from its manifest, visual parity, combinations) reports to the owner only |
| Kill switch | An instance config lists disabled experiments, which act as if left out of the build. No rebuild needed |
| Metrics | Out of scope for now |
| Developer workflow | A local tool, with hot reload, that should feel like editing core |
| Who can opt in | Every user |
| Self-hosted | Official images ship with an empty registry |
| Paste | Experiment data carries into the target file only when the experiment is active for the user pasting. Otherwise it is stripped |
| Library sync | Experiment data from a library always carries into the files that use it, whoever runs the sync, unless the file excludes the experiment |
| Data outside files | Experiments can add namespaced keys to team, project, font and profile records. They are removed when the experiment leaves the registry |
| Broken file for viewers | Viewers and share-link visitors see the broken-experiment dialog, without the actions to remove the experiment or wait |
| Override hashes | Strict: any change to the source of an overridden function or definition marks the experiment broken, not only a change of signature |
| Core prerequisites, review | No fast track: they get the full review and ship with a release |
| Instance-wide behavior | No instance-level switch. An experiment like the fork's phone view is per user and acts only on that user's own devices |
| Fork files | Files made with the standalone fork are not compatible and are not migrated. When the fork moves to experiments, its code switches to namespaced keys |
| Performance budget | With every experiment off, the woven build may render at most 1% slower than core, in frame time |

## What exists today

**Switches.** There are three, and none fits as-is.

- Instance flags in `common/src/app/common/flags.cljc`, set by environment config.
- File and team features in `common/src/app/common/features.cljc`. They are stored per file and checked against the client (`check-client-features!`, `check-paste-features!`). But `supported-features` is a fixed set, and `active-feature?` in `frontend/src/app/main/features.cljs` fails on unknown names.
- Runtime frontend features (`:features-runtime`), limited to the same fixed set.

**User settings.** Profile `:props` (`backend/src/app/rpc/commands/profile.clj`) is a closed schema stored per user. It already holds a per-user registry, `:plugins`, which is system-managed and not writable through `update-profile-props`. A user's experiments would be a new key there.

**Frontend build.** `frontend/shadow-cljs.edn` builds release bundles with `:advanced` optimizations and `:fn-invoke-direct true`. Functions get inlined or called directly, so overwriting them in the compiled JS at runtime is unreliable. `:pseudo-names true` keeps names readable but doesn't fix that.

**Renderer.** `render-wasm` is one Rust crate built with Emscripten. The release profile uses `lto = "fat"` and `codegen-units = 1`, which inlines aggressively, so replacing functions in the compiled `.wasm` is unreliable too. The frontend loads a single `js/render-wasm.wasm` (`frontend/src/app/render_wasm/api.cljs`). The crate already has a proc-macro crate (`render-wasm/macros`, with `#[wasm_error]`).

**Data model.** Shape maps accept attributes they don't declare, so namespaced attributes pass. `shape-types` in `common/src/app/common/types/shape.cljc` is a closed set, and the backend validates saves against the schema, so new shape types need a change to core definitions.

**Changes.** `process-change` in `common/src/app/common/files/changes.cljc` is a multimethod, so new change types can be added without touching existing code. The change schema is a closed multi-schema, and `backend/src/app/rpc/commands/files_update.clj` sorts change types into fixed sets (library changes, file changes).

**Library assets.** Colors, typographies, components and tokens each have their own code for sync, absorb, detach, usage search and binfile import/export. There is no shared protocol a new asset type could implement.

**File migrations.** `common/src/app/common/files/migrations.cljc` runs forward-only migrations when a file is loaded and records them in the file's `:migrations`.

**Snapshots.** `backend/src/app/rpc/commands/files_snapshot.clj` creates and restores file versions. Restoring already takes a system snapshot of the current state first, which is the same safety net a removal needs.

**Plugins.** They run sandboxed with a limited API, so they can't change the UI or the renderer the way experiments need.

## Design

### Approach: added at build time, switched at runtime

Every installed experiment is compiled into the same build: one frontend bundle, one exporter, one backend, one `render-wasm.wasm`. Each experiment's code is gated by a runtime switch, which is on when the user has turned the experiment on or the open file requires it. There is never a per-experiment build to choose between, so any combination of experiments works.

The alternatives we discarded:

- **Loading wasm at runtime** (Emscripten main and side modules). Rust has no stable ABI, side modules are poorly supported from Rust, Skia is statically linked, and it weakens whole-program optimization.
- **Patching compiled JS or wasm.** Inlining in release builds makes it unreliable.
- **One build per experiment.** Experiments couldn't be combined.

### Experiment repository

Each experiment repository holds its code, its tests and an `experiment.yaml` with:

- id, name, description, owner, hypothesis;
- variants, in order (the first is the default);
- `requires`: experiments it needs, and `incompatible-with`: experiments it is known not to work with;
- the runtimes it touches: frontend, exporter, common/backend, wasm, plugin API, MCP;
- the core forms it overrides, each with its replacement and a hash of the core form's source;
- what it adds to open sets: attributes and their schemas, change types, asset types;
- its backend parts: RPC commands, RPC param extensions, DB migrations for its own schema;
- its core prerequisites, if any (see Core prerequisites);
- its activation migration and its data migrations between its own versions.

Code is laid out by runtime, mirroring core (frontend namespaces, `common` namespaces, exporter namespaces, backend namespaces, Rust modules).

Translations and static files live in the experiment too:

- **Translations.** Its own `.po` files, one per language, with keys under `exp.<id>.`. The weaver merges them into core's. A missing language falls back to English, as in core.
- **Static files.** Icons, images and other files under `images/exp/<id>/` and similar folders. Icons it adds join the icon list, which is an open set.

An experiment that grows large should be split into several that require each other. Each part can then break, be removed or be excluded on its own, and a file only depends on the parts it uses.

### Registry

A YAML file in a central repository. One entry per installed experiment: id, repository URL, pinned commit, and order. The order decides how overrides of the same form chain.

Who can ship an experiment is whoever can push to the registry repository.

Official images ship with an empty registry, so self-hosted builds start with no experiments.

### How experiments reach core

Decided on 2026-12-14: only through overrides the weaver writes into the woven tree. The point of weaving is that core needs no places prepared for experiments, so code outside Kitchen gets no hook points, slots or registration calls. Kitchen's own code in core is the exception: the registry namespaces, the runtime switch and the activation panel. An earlier version of this design used hook points (UI slots, behavior hooks, render hooks, backend hooks), with overrides only as a fallback. A hook API was built in the v0 proof of concept and dropped.

**Overrides.** An experiment replaces a whole core form: a function, a component, an event or a definition, and in Rust a function or method. Its manifest names the target, its replacement and a hash of the target's source. In the woven tree, the weaver renames the core form to `<name>--core` and writes a dispatcher of the same kind under the original name:

- The dispatcher calls the version of the first active experiment, in registry order. With none active, it calls core's.
- Each version gets `next` (the next active experiment's version, or core's) and the user's variant. A version that only adds something calls `next` and adds to the result; one that changes the inside of a form copies the form. Chaining through `next` is what lets two experiments change the same form.
- A component's dispatcher follows the active set and renders the chosen version as its own element, with the core form's props style and memo wrapping.
- A function that calls React hooks, such as a handler built with `mf/use-callback`, changes version on its next call. Its replacement must call `next` and add no hooks of its own, so the hooks React sees stay the same when the user switches the experiment.
- The weaver adds the experiment's require to the target namespace, so the experiment's code loads in the same module as the form it replaces.
- In Rust, the weaver adds an `#[overridable]` attribute to the target in the woven tree. It is a proc macro kept with Kitchen, and it generates the dispatch.

**Kitchen's own overrides.** Some features need core code to call every active experiment: the asset-type protocol in library sync and usage search, the open sets, the extension field on renderer structs. The weaver writes those overrides too, from Kitchen's code and in the woven tree only. Core's sources stay as they are.

**What experiments reach.** Everything once planned as a hook point is an override target:

- **UI:** sections of the options sidebar, panels and bars in the workspace layout, menus in the dashboard and workspace, viewer overlays and controls, context menu entries, shortcuts.
- **Behavior:** shape modifiers, clipboard paste, undo groups, selection, viewer navigation and scroll, code generation in inspect, exports, text editor input (keys, IME composition, caret movement), and the text styles generated for the SVG and HTML text renderers.
- **Rendering:** the per-shape transform and paint step, passes before and after a frame, ordering of children, the render quality for frames that play an animation, text layout (line breaking, direction, annotations), text paint, and the geometry of the text editor's caret and selection.
- **Backend:** RPC command handlers and validators for file data.
- **Plugin API and MCP.** Experiments add methods under `penpot.experiments.<id>` in the plugin API, properties under `experiments.<id>` on existing objects (for example `shape.experiments.japanese.writingMode` on a text shape), and tools prefixed with their id in the MCP server. Their types go into the plugin type definitions under the same names. They exist only while the experiment is active for the file or user.

**The cost.** Overrides are fragile. Hashes are strict, so any change to an overridden form's source leaves the experiment out until its author updates it, and a large experiment will drop out often. Overriding a large form to change a small part of it, such as copying a whole component to add one button, breaks more often than a small override. The developer tool and the daily weave report broken overrides early.

A dispatcher with no active experiment costs one check per call. In the render loop, the active set is read once per frame, not per call.

### Weaving

A build step ("the weaver") takes a throwaway copy of core and the experiments at their pinned commits, and produces the tree that gets built. Core's repository is never changed.

- **Overrides.** Each overridden core form becomes a dispatcher, as described in How experiments reach core. The weaver also writes Kitchen's own overrides.
  - ClojureScript and Clojure: the weaver renames the overridden `defn`, `mf/defc` or `def` and writes the dispatcher with rewrite-clj.
  - Rust: the weaver adds the `#[overridable]` attribute. Experiment code is added as modules inside the crate, and the weaver relaxes the visibility of overridden items to `pub(crate)`.
- **New code.** Experiment namespaces and modules are added to the build: new UI, new events, new exported wasm functions, new RPC commands, new `defmethod`s on core multimethods.
- **Open sets.** The weaver merges what each experiment adds to the sets core keeps closed today (see Open sets). The merged value is the same for every file; per-file enforcement is the backend's job.
- **Compatibility.** The weaver hashes the source of each overridden function and definition and compares it with the manifest (any change to the source counts, not only a change of signature). If one differs, a required experiment is left out, or the experiment fails to build on its own, the experiment and every experiment that requires it are left out of the build and reported. It is never allowed to break the build for the others.

### Open sets

These sets are closed in core today and become open: the woven value is core's plus what each installed experiment declares.

- shape attributes and their schemas, and which sync group each belongs to in components (`sync-attrs` in `common/src/app/common/types/component.cljc`);
- text content attributes at each level (root, paragraph, span), each marked as style or content (see Data);
- page and file-data keys and their schemas;
- team, project, font and profile keys and their schemas;
- shape types;
- change types: the change multi-schema, and the backend's sets of library and file changes;
- asset types (see Data);
- RPC param schemas, extended only with namespaced keys;
- the icon list and translations.

Everything an experiment adds is namespaced with its id: `:exp.motion/rotate-x`, `:exp.motion/timelines`, `:exp.motion/set-timeline`. That is what lets the backend reject data from excluded or unknown experiments, and lets removal find it.

### Data

**Attributes and collections.** An experiment can add namespaced keys anywhere in file data: on the file, pages, shapes, components and assets. A key can hold a single value or a whole collection, such as a map of timelines per page.

**Text attributes.** An experiment can add namespaced keys to the nodes of a text's content: the root, paragraphs and spans. Each one is declared as style or content. Style attributes behave like font or color: copy styles, paste styles and typographies carry them. Content attributes belong to the characters they annotate, such as a ruby reading, and stay with them: copy styles doesn't carry them.

**Renderer data.** Experiments never change core's binary formats between the frontend and the wasm renderer (the shape and text serializers). They send their data through their own exported wasm functions. On the Rust side, the weaver adds an extension field to the core structs experiments extend most (shapes and text content), in the woven tree only: data and caches each experiment keeps under its id. Experiments override the functions that change a shape or its text content, so they can drop what they cached.

**Change types.** An experiment can add its own change types, with namespaced names, by adding `defmethod`s to `process-change` and entries to the change schema. Experiments that need fine merges between users (one change per track, not per timeline) get them this way.

**Asset types.** Kitchen defines an asset-type protocol for experiment asset types only. Kitchen's own overrides of core's asset code (sync, usage search, sidebar, binfile) run the implementation of every active experiment asset type at each point below. Colors, typographies, components and tokens keep their own code. The protocol covers:

- usage search in a file and in its libraries;
- library sync, absorb (when a library is unlinked) and detach;
- the asset panel in the sidebar;
- binfile export and import;
- plugin data.

An experiment adds an asset type by implementing the protocol. Its assets live under a namespaced key of the file data (`:exp.motion/animation-styles`).

**Media.** An experiment can store media through core's file-media objects, using the media types core accepts. Its references to them (for example, an audio clip on a timeline) are found by a function the experiment declares, so file GC and binfile import keep them.

**Data outside files.** Dashboard experiments can store data on teams, projects, fonts and the profile, as namespaced keys on those records. When an experiment leaves the registry, the backend removes its keys from them.

### Backend

- For each request, the backend switches on the user's experiments and, for file requests, the file's.
- On save, a change that adds data, change types or asset types of an installed experiment the file doesn't require yet adds `<id>` to the file's requirements, and its required experiments with it.
- Rejects saves with data from experiments that are unknown, removed, left out of the build, or excluded by the file.
- Provides the removal command, for one experiment or all of them, checked against the user's edit permission on the file.
- Core schema validation covers core attributes only. Experiments add schemas for their own data.
- **RPC.** Experiments can add RPC commands, under their own namespace, and extend the params of core commands with namespaced keys, read by an override of that command. For example, a comment thread can carry `:exp.motion/animation-time`, stored by an override of `create-comment-thread` that calls core's version first.
- **Database.** Each experiment gets its own DB schema (`exp_<id>`). Its migrations run there only, and can reference core rows by id but never alter core tables. A comment thread's animation time is a row in `exp_motion.comment_thread_time`, not a column on `comment_thread`. When an experiment is removed from the registry, its schema stays until an admin drops it.

### Core prerequisites

Some changes put every user at risk if they are wrong, whoever has the experiment on:

- authentication and permission checks, such as letting a share link read media from the libraries of its file;
- upload validation: new media types, their byte sniffing and their size limits;
- response headers (CSP and other security headers) and other nginx or docker config;
- instance config keys.

A runtime switch doesn't make them safe. An attacker turns the experiment on, or adds its data to a file, on purpose, so a hole in a gated check is open to anyone.

Experiments can't make these changes. They go to core as a normal PR, built as a general capability that doesn't name the experiment (for example, "audio uploads, behind an instance flag", not "audio for motion"). The experiment lists them under `core-prerequisites` in its manifest, as the core version that brought each one, and the weaver leaves the experiment out of the build while core lacks any of them. There is no fast track: a prerequisite gets the full review and ships with a release.

The weaver enforces the rule: if experiment code overrides forms in the namespaces that hold these concerns (authentication, permissions, media validation, HTTP handlers and headers, config), the experiment is left out of the build and reported.

A prerequisite stays in core after the experiment is gone. When it was only there for an experiment, its removal goes through the normal process too.

### Where experiments are on

Two things turn an experiment on:

- **The user.** Their profile stores the experiments they turned on and the variant of each. These are on everywhere the user goes: dashboard, workspace, viewer.
- **The file.** A file stores the experiments it requires and their variants, next to its features. These are on while the file is open, for anyone.

The active set in each context:

| Context | Active experiments |
|---|---|
| Dashboard, settings and other pages outside a file | The user's |
| Workspace and viewer, logged in | The file's, plus the user's |
| Share links without a session, thumbnails, exporter | The file's only |

Required experiments are always added to the set. When an experiment is both the user's and the file's, the file's variant wins inside that file. When a user's experiment is declared incompatible with one the file requires, the user's is off inside that file.

Opening a file sets the active set in the frontend, in the backend for that file's requests, and in the wasm renderer (through an exported function). Leaving the file goes back to the user's set.

An experiment that changes how a file looks without adding data of its own (for example, a rendering change to existing shapes) must write a marker attribute on the file (`:exp.<id>/used`), so the file requires it and every viewer, thumbnail and export renders it the same way. An experiment that only changes the UI (double click to create the last shape) never touches files, and collaborators without it see core behavior.

### How a file comes to require an experiment

The rule is: a file requires an experiment when it holds any `:exp.<id>/...` data, an experiment-only shape type or an asset of an experiment's asset type.

- The requirement is added when a change first introduces that data: the user's own edit, a paste, or a library sync. Data carries the requirement with it, so a component from a library that uses an experiment makes the files that use it require the experiment too. There are two exceptions: a file that excludes the experiment (see below), and a paste by a user for whom the experiment isn't active.
- A paste carries an experiment's data only when the experiment is active for the user pasting, through their own settings or the target file's. Otherwise the data is stripped and the file's requirements don't change.
- A library sync always carries the data, whoever runs it, so a file stays the same as its library.
- A file that requires an experiment also requires the experiments it requires.
- The variant recorded is the one active in the client that made the change.
- The requirement stays when the data is deleted by normal edits. It is dropped only by removing the experiment from the file, or by a recompute during file GC that finds no data left.
- If other users have the file open when it starts requiring a new experiment, their clients reload the file with the experiment on.

### Removing an experiment from a file

Editors can remove all of an experiment's data from a file. The action is available from:

- the workspace activation panel, next to each experiment the file requires;
- the file's menu in the dashboard, which lists the experiments the file requires, so a file can be cleaned without opening it;
- the dialog shown when a file can't open because an experiment is broken or unknown.

Each place also offers "Remove all experiments" when the file requires more than one. Before confirming, the user sees what will be lost: how many shapes carry the experiment's data, how many shapes will be deleted, which experiments that require it will be removed too, and whether the data comes from a connected library.

All of them call the same backend command. It runs without the experiment's code, so it also works when the experiment is broken, unknown or removed from the registry. It:

1. Takes a system snapshot of the file ("Before removing <experiment>"), so the removal can be reverted from the version history. Like the snapshot taken before a restore, it expires after the team's deletion delay.
2. Adds every experiment the file requires that requires this one, and removes them all together.
3. Loads all the file's data: every page, every component (including deleted components kept for restore), and every library asset.
4. Deletes every `:exp.<id>/...` key, wherever it is: the file, pages, shapes, the nodes of text content, components, assets and tokens. A key that holds a whole collection, or an asset type, goes with everything in it.
5. Deletes shapes whose type exists only in the experiment, and moves their children to the deleted shape's parent. An experiment can declare a fallback in its manifest (for example, converting a new primitive into a path, or baking an animation's first frame into the shapes). The fallback runs instead of the deletion, but only while the experiment is in the build.
6. Removes the experiments from the file's requirements and adds them to the file's exclusions.
7. Regenerates the file's thumbnails and makes clients that have the file open reload it.

Data the experiment keeps in its own DB schema stays; the experiment ignores rows for files that exclude it.

**Exclusions.** Without them, the next library sync or paste would bring the data back. While a file excludes an experiment:

- data for it arriving by paste or library sync is stripped instead of adding the requirement;
- the experiment is off inside that file, even for users who have it on;
- editors can lift the exclusion from the workspace panel.

When the data came from a connected library, the confirmation suggests removing the experiment from the library too.

**Version history.** Older versions keep the experiment's data. Removal doesn't rewrite them: snapshots share stored data with the live file and are roots for file GC, so rewriting them is risky, and the removal snapshot is what makes removal undoable. The data does no harm until a version is restored, and a restored version goes through the same rules as any file:

- if the experiment is in the build, the file requires it again and the exclusion is lifted;
- if it was removed from the registry, the file-open check cleans the data up, since the list of removed experiments is kept permanently;
- if it is broken or unknown, the file-open dialog appears.

An experiment whose data must not be kept even in history is handled with a one-off admin script, not a product feature.

### Activation panel

A panel reachable from the dashboard and the workspace (for example, from the profile menu) lists the installed experiments. Every user can open it and turn experiments on.

- Each has a switch for the user and a variant selector. Turning an experiment on or off for the user never changes any file. Turning one on turns on what it requires; turning one off turns off what requires it.
- Experiments declared incompatible with one the user has on can't be turned on.
- In the workspace, the panel also lists the experiments the current file requires, with their variant, and the ones it excludes. Editors can:
  - **remove an experiment from the file** (see Removing an experiment from a file);
  - **lift an exclusion**;
  - **change the file's variant**: the data is kept. The experiment is responsible for handling it.
- An experiment's activation migration runs when the experiment first writes to a file.

### Opening a file

The client compares the file's required experiments with what the build has:

| State | What happens |
|---|---|
| Installed and in the build | Loaded and switched on for this file, whether or not the user has it on |
| Excluded by the file | Switched off for this file |
| Removed from the registry | The removal command runs on open, without adding an exclusion |
| Installed but left out of the build (core broke it, something it requires is out, or the kill switch disabled it), or unknown (e.g. a file imported from another instance) | The file doesn't open. A dialog offers to remove the experiment from the file (losing its data) or to leave the file as it is until the experiment is fixed |

Viewers and share-link visitors get the same dialog, saying which experiment is broken, without the actions to remove it or wait.

To tell "removed" from "unknown", the backend keeps the list of installed experiments in the database. At startup it compares it with the list embedded in the build: new ones are registered, missing ones are marked removed, dropped from users' settings, and their keys removed from teams, projects, fonts and profiles. The list of removed namespaces is kept permanently so cleanup can still run on files opened months later.

When an experiment's version changes its data format, its data migrations run on file open, recorded in the file's `:migrations` under the experiment's namespace.

### Outside the app

- **Plugin API and MCP.** Calls to an experiment's plugin methods or MCP tools fail with a clear error when the experiment isn't active for the file or user.
- **Binfile export and import.** Namespaced keys are exported as they are; experiment asset types are exported through the asset-type protocol. A file imported into an instance without the experiment goes through the file-open states.
- **Exporter and thumbnails.** They use the file's set only, so animations and 3D render the same for everyone.

### Verification

Verification answers three questions, in order of weight:

1. Does an installed experiment leave users who didn't turn it on alone?
2. Does each experiment handle its own data safely?
3. Does Kitchen's own machinery work?

Only the first can take an experiment out of the build.

**Off means core.** Every daily weave and every deploy build runs core's own suites on the woven tree with every experiment off: the unit tests of each module, the Playwright e2e specs, and the visual specs (`frontend/playwright/ui/visual-specs`, `frontend/playwright/ui/render-wasm-specs`). A test that also fails on core alone doesn't count. Any other failure means an experiment changes behavior for users who never turned it on. CI weaves the experiments one at a time to find which, and leaves it out of the build, with the experiments that require it.

The same run checks load-time side effects. The weaver allows only definitions at the top level of experiment namespaces. A test loads the bundle with every experiment off and compares global state with core's: event listeners, DOM, window properties, global atoms.

**Conformance suite.** Kitchen generates tests from each manifest, so every experiment gets the same baseline whatever tests its author wrote. They run on the woven tree with the experiment on. For each attribute, collection, change type and asset type the experiment declares:

- save and load, and binfile export and import, keep it unchanged;
- undo and redo of each change type return the file to where it was;
- two clients editing the same data at once end with the same file;
- library sync carries it to files that use the library, and absorb and detach keep it;
- pasting it into a file that excludes the experiment strips it;
- pasting it as a user for whom the experiment isn't active strips it;
- copy styles carries its text style attributes and leaves its text content attributes;
- removal leaves a file that passes core's schema, with no `:exp.<id>/` key left;
- a second user who doesn't have the experiment on can open and edit the file;
- its data migrations bring fixture files saved by each earlier released version of the experiment to the current format.

**Visual parity.** Core's visual fixtures, rendered with the experiment turned on by the user, must match core's render, unless the manifest declares that the experiment changes rendering. When it does, files it has written must render the same in the editor and in the thumbnail and exporter context, which use the file's set only. This catches an experiment that forgot its marker.

**The experiment's own tests.** Each experiment carries tests for each runtime it touches. The weaver weaves test trees as well as source trees. Core provides test helpers that turn an experiment on for a user or a file in unit and e2e tests.

**Combinations.** Every day, CI runs two more checks:

- **All on:** core's suites and every conformance suite, with every experiment active at once.
- **Pairs:** experiments that override the same form or touch the same data run their conformance suites together. Their manifests show which pairs.

**What a failure does.** Off-means-core failures, broken hashes, missing core prerequisites and failed builds leave an experiment out. Everything else (conformance, visual parity, the experiment's own tests, combinations) is reported to the owner and doesn't block registry changes. Keeping files safe is the owner's job.

**Kitchen's own tests.** Kitchen is core code and goes through the normal process, but these invariants need property tests driven by the schema generators core already has (`sg/generator` in `changes.cljc` and `shape.cljc`):

- removal: any file with random namespaced data, text content nodes included, ends with none of the experiment's keys, passes core's schema, keeps its shape tree consistent, and is otherwise unchanged;
- requirements: after any sequence of changes, a file requires every experiment whose data it holds, and those that requires;
- the backend rejects changes from unknown, removed, disabled and excluded experiments;
- the active set matches the contexts table for every mix of the user's set, the file's set, exclusions, `requires`, `incompatible-with` and the kill switch;
- the startup comparison tells installed, removed and unknown experiments apart.

The weaver is tested with fixture experiments: a stale hash, two overrides of one form chaining in registry order, a build failure that leaves the others building, a missing prerequisite, code in a forbidden namespace, and the same inputs giving the same tree.

**Performance.** A render benchmark compares the woven build, with every experiment installed and off, with core. It must stay within 1% of core's frame time. The same benchmark with every experiment on is reported, not enforced.

**In production.** Error reports and bug reports carry the active set automatically: the user's experiments, the file's, and their variants. When an experiment does damage in production, operators add it to the kill switch (`disabled-experiments` in the instance config). It then acts as if left out of the build: it is off everywhere, and files that require it show the broken-experiment dialog. Taking it off the list brings it back without a rebuild.

### Developer workflow

A local tool that runs the weaver in watch mode over a local Penpot checkout and one or more local experiment repositories:

- It regenerates only the files affected by a change, into a generated tree, and keeps core's working tree untouched.
- shadow-cljs, the backend REPL and the Rust watcher run on the generated tree, so ClojureScript hot reload works as it does for core. Rust changes rebuild the wasm, the same as core today.
- It recomputes and writes the override hashes into `experiment.yaml`, and warns when core has changed a form an experiment overrides.
- It runs the experiment's own tests, its conformance suite and the off-means-core run on the woven tree, so authors see what CI will report before they push.
- The weaver is the same code in dev and in the deploy build, so what works locally is what ships.

### Core changes

A one-time investment that goes through the normal process:

- Profile field for the user's experiments and variants.
- File field for required experiments and variants, kept up to date by the backend on save.
- Runtime switch API for frontend, backend and wasm, combining the user's and the file's sets and what they require.
- The weaver, the `#[overridable]` macro and its ClojureScript equivalent.
- Open sets for shape and text attributes, change types, shape types, RPC params, icons and translations, merged by the weaver.
- The extension field the weaver adds to shape and text content structs in the renderer.
- Weaving the exporter build, and merging experiment translations and static files.
- The asset-type protocol for experiment asset types, called from Kitchen's overrides of core's sync, usage search, sidebar and binfile code.
- Per-experiment DB schemas and their migrations.
- The weaver's check that keeps experiments out of authentication, permissions, upload validation, HTTP handlers and config, and its check of core prerequisites.
- The `penpot.experiments.<id>` namespace in the plugin API and id-prefixed tools in the MCP server.
- Activation panel, in the dashboard and the workspace.
- File field for excluded experiments, and stripping excluded data on paste and library sync.
- The removal command, with its snapshot, and its entry points in the workspace panel, the dashboard file menu and the dialog.
- File-open check and the dialog for broken experiments.
- Reloading open sessions when a file starts requiring a new experiment.
- Installed-experiments table and startup comparison.
- Build pipeline reading the registry, the daily weave and test run, and the local developer tool.
- The verification pipeline: the off-means-core run with its one-at-a-time search, the conformance suite generator, visual parity, the all-on and pair runs, and the render benchmark.
- Test helpers that turn an experiment on for a user or a file.
- The kill switch, and the active set in error reports.

## Test experiments

Small experiments, each one useful on its own and chosen to exercise one or two parts of Kitchen. Each phase is done when its test experiments pass; the pieces of the fork come after, as the larger test.

| Experiment | What it does | What it tests | Phase |
|---|---|---|---|
| **Font change** (from the list of ideas) | Change fonts from the dashboard | Override of a dashboard component | v0 |
| **Double click to create the last shape** (from the list of ideas) | Double-clicking the canvas repeats the last shape tool. Two variants: the default size, or the last size used | Overrides of a canvas handler and an event, variants, UI only with no file data | v0 |
| **Viewer board link** | A "copy link to this board" button in the viewer | Override of a viewer component | v0 |
| **Shape notes** | A text note on any shape, edited in the options sidebar | Namespaced shape attribute, override in the options sidebar, `sync-attrs`, paste, library sync, removal, exclusions, a second user without it | v1 |
| **Notes list** | A panel listing every note on the page | `requires` (needs shape notes), override of the workspace layout | v1 |
| **Layer bookmarks** | A list of bookmarked layers per page, with add and remove | Page-level collection, its own change types, two users editing at once, undo | v1 |
| **Skew** (from the list of ideas) | Skew a shape | Namespaced attribute and a Rust override in the render loop, thumbnails, exporter, visual parity | v2 |
| **Round joins** | Paths draw with round stroke joins | A rendering change with no data of its own, so it must write the marker | v2 |
| **Star primitive** (a new primitive, from the list of ideas) | A star tool, with a fallback that turns stars into paths | New shape type, removal fallback | v3 |
| **Shadow presets** | Shadows saved as library assets and applied to shapes | Asset-type protocol: sync, absorb, detach, usage search, binfile | v3 |
| **Comment reactions** | Emoji reactions on comments | RPC commands, its own DB schema (`exp_reactions`), data outside files | v4 |
| **Comment labels** | A "question" or "to do" label when creating a comment thread | RPC param extension through an override of the command | v4 |
| **Notes in plugins** | `penpot.experiments.notes` in the plugin API, and an MCP tool that lists notes | Plugin API and MCP extensions, `requires` | v4 |
| **AVIF import** | Import AVIF images | Core prerequisite: AVIF upload support lands in core behind a flag, and the experiment adds the import UI | v4 |

Two cases are weaver fixtures, not shipped experiments: two experiments overriding the same function, and a canary that changes behavior while off (see Verification).

## Stress test: the timeline animation fork

The fork at `github.com/girafic/penpot`, branch `girafic-penpot-timeline-animation`, is the test of whether this design is flexible enough. Checked on 2026-12-10 against `develop`:

- 1,070 commits; 793 files changed, +175k / −7.4k lines, about 48k of them tests.
- 153 new source files (75k lines), and changes to about 530 top-level Clojure forms and about 100–230 Rust functions in 379 core files.
- About half the Clojure changes are 5 lines or fewer. A few are very large: `measures-menu*` (839 lines changed), `viewer-content*` (639), `shape-proxy` in the plugin API (573), and the render loop in `render.rs`.

It must run in full, with none of its features dropped. How each part maps onto the design:

| Fork part | Kitchen mechanism |
|---|---|
| Keyframe timelines on boards, with tracks per layer | Namespaced page collection (`:exp.motion/timelines`) and namespaced change types, one per track so edits merge |
| Animation styles as library assets | An experiment asset type through the asset-type protocol |
| Audio clips on timelines | File-media objects, and references declared for GC and import. Audio uploads (media type, sniffing, size limit) are a core prerequisite |
| Comments pinned to a moment | Namespaced RPC param and a row in `exp_motion`, stored by an override of `create-comment-thread` |
| 3D tilt, camera, light and depth | Namespaced shape and board attributes, their sync groups, and Rust overrides for depth order and per-shape transforms |
| Mask modes, stroke dash offset, text units | Namespaced attributes and Rust overrides in the render loop |
| Offset lines | Namespaced group attributes; the lines are ordinary path shapes |
| Sticky layers and board scroll overflow | Namespaced attributes and overrides of viewer scroll |
| Phone view and turned phones | Overrides of viewer components, no file data. A per-user experiment that acts only on that user's own devices |
| Timeline panel, options sections, touch bar | Overrides of the workspace layout and options sidebar components |
| Playback in the workspace and viewer | Overrides of modifiers, viewer navigation and the render quality for frames that play an animation |
| Lottie, SVG, CSS and JSX export | New code and overrides of inspect code generation |
| Share-link access to library media | Core prerequisite |
| CSP headers for audio and media | Core prerequisite |
| Binfile export and import | Namespaced keys as they are; animation styles through the asset-type protocol |
| Plugin API and the `export_animation` MCP tool | `penpot.experiments.motion` and an id-prefixed MCP tool |
| 48k lines of tests | Experiment tests, run daily on the woven tree |
| Files made with the fork | Not carried over: they stay incompatible, and the experiments use namespaced keys from the start |

A split that would fit: `motion` (timelines, keyframes, styles, playback), `motion-audio`, `motion-comments`, `motion-export`, `motion-plugin`, `tilt-3d`, `mask-modes`, `text-units`, `offset-lines`, `sticky-scroll`, `phone-view`. The `motion-*` experiments require `motion`; animating 3D requires both `motion` and `tilt-3d`.

The test passes when all of these hold:

- the fork's own tests (about 48k lines) pass on the woven tree, moved into the experiments;
- e2e flows recorded on the standalone fork pass on the Kitchen build;
- off-means-core passes with all of the fork's experiments installed;
- the conformance suite passes for every one of them, including two clients editing one timeline and animation styles syncing from a library;
- visual parity passes: thumbnails and exports of animated and 3D files match the editor;
- an automated e2e flow has one user, with the experiments on, make an animated file, and a second user, without them, open, play and edit it;
- the render benchmark stays within budget with all of them off;
- the daily weave logs show a month against `develop` with each break fixed within a day.

The fork reaches core through overrides only: about 530 Clojure forms and 100–230 Rust functions. The month in the daily weave shows which overrides break most, and those are the ones to make smaller or split out.

## Phases

| Phase | Scope | Done when |
|---|---|---|
| v0 | Registry, weaver for ClojureScript, per-user activation panel, runtime switches in the frontend, overrides of ClojureScript forms, developer tool with hot reload | Font change, double click to create the last shape (both variants) and viewer board link run together for one user in production. Off-means-core and the load-time check pass with all three installed, and the weaver's fixture tests pass |
| v1 | File requirements, `requires`, namespaced data anywhere in a file, open sets for attributes and change types, backend checks, removal command and exclusions, installed-experiments table, file-open states and dialog, session reload, viewer/thumbnail/exporter switches, experiment tests in CI | Shape notes, notes list and layer bookmarks pass the conformance suite together. A file with notes, made by one user, opens for another who doesn't have the experiments on; removing shape notes from it also removes notes list, and the notes don't come back through a library sync; removing shape notes from the registry doesn't break files. Sticky layers and offset lines from the fork run as experiments. The pair runs, the kill switch and Kitchen's property tests are in CI |
| v2 | Rust weaving with `#[overridable]`, overrides in the render loop, experiment-exported wasm functions | Skew and round joins run together on one file. Round joins writes its marker, and visual parity passes for both. Mask modes and 3D tilt from the fork run as experiments. The render benchmark is in CI |
| v3 | Open sets for shape types, the asset-type protocol | Star primitive works, and its fallback turns stars into paths on removal. Shadow presets sync between a library and a file, and the conformance suite covers asset types. The fork's animation styles sync the same way |
| v4 | Backend extensions (RPC commands and params, per-experiment DB schemas), core prerequisites and their check, plugin API and MCP extensions | Comment reactions, comment labels and notes in plugins pass their conformance suites. AVIF import runs, with its prerequisite landed in core first. Then the stress test passes, by every check in its list, with the fork's core prerequisites landed in core first |

## Risks

- **Unreviewed code in production.** Every experiment ships in every user's bundle, even when inactive. An error at load time, a global side effect or a security hole in one experiment affects everyone. Experiment namespaces must have no load-time side effects. Keeping experiments out of authentication, permissions, upload validation and headers limits the damage, but an experiment can still leak data it reads or break the files it touches.
- **Waiting on core.** An experiment that needs a core prerequisite waits for core's review and release. Experiments that need many of them lose most of Kitchen's speed.
- **No stable contract with core.** Core developers change forms freely, and any change to an overridden form leaves the experiment out until its author updates it. Core gains nothing that limits how it can change; experiment authors carry the cost.
- **Two ways to handle assets.** Core asset types keep their own code and experiment asset types use the protocol, so library sync has two paths that can disagree on edge cases (deleted components, nested libraries, absorb on unlink).
- **Large experiments break often.** A project the size of the fork overrides hundreds of forms. Hashes are strict, so it drops out of the build whenever core changes any of them.
- **Experiments spread to people who didn't opt in.** Data carries its requirement through shared files and libraries. A paste carries it only when the user pasting has the experiment active, but a user who never turned an experiment on can still end up, through a shared file or a library sync, with files that depend on it, and that won't open if it breaks.
- **Files that won't open.** Core changes quickly. If an overridden function or a required experiment breaks, the experiment drops out of the build and files that require it stop opening until the author fixes it. Small overrides and splitting large experiments limit this. The daily weave against `develop` warns authors before a release.
- **Silent breakage.** Failing conformance tests don't take an experiment out, so a core change that breaks how an experiment saves or migrates its data can damage files until the owner fixes it or an operator uses the kill switch. Version history is the way back.
- **Flaky core tests.** Off-means-core leaves experiments out on a failing core test. A flaky one leaves out an innocent experiment and stops its files from opening. Comparing with core alone limits this, but flaky tests have to be fixed or marked.
- **Large experiments are hard to throw away.** A project the size of the fork has users, files and data that depend on it. Removing it takes the same care as removing a core feature.
- **Collaborators see different apps.** Two people in the same file can have different UI-only experiments on. That is intended, but it can confuse them and muddle bug reports. Bug reports should include the active set.
- **Rendering experiments that forget the marker.** If an experiment changes rendering without marking the file, the file looks different depending on who opens it, and thumbnails and exports disagree with what its author sees. Visual parity catches it only for what core's fixtures cover.
- **Untested combinations.** The all-on and pair runs cover experiments that share code or data. A bad combination that shares neither can still slip through until someone finds it and adds it to `incompatible-with`.
- **Dispatch cost.** Every overridden form gains a check per call. The render benchmark enforces a budget with every experiment off; the cost with experiments on is only reported.
- **Debugging in the generated tree.** Stack traces and source maps point to woven files, not the experiment's own files.

## Open questions

None for now.
