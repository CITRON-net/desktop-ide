# Working on the Klisson desktop IDE

This repository holds the design, and later the code, of the Klisson desktop app: the shared workspace assembled with a TypeScript bridge and a Rust host for folders, sandboxed runs and trusted native tools. These are its local instructions. They add to the project-wide policy and never replace it.

## Read the central policy first

The project-wide instructions for every assistant (Claude, Codex, ChatGPT and others) are in the handbook repository:

- [Shared agent instructions (AGENTS.md)](https://github.com/Klisson-net/project-info/blob/main/AGENTS.md): stack, reading order, rights and handoff rules. Read it before changing anything.
- [Incremental development policy](https://github.com/Klisson-net/project-info/blob/main/docs/development-workflow.md): the mandatory "one brick at a time" workflow.
- [Implementation checklist (TODO.md)](https://github.com/Klisson-net/project-info/blob/main/TODO.md): task IDs and their "done when" criteria.

If you cannot open these links, stop and ask for the handbook instead of guessing its rules. Where this file and the central policy differ, the central policy wins.

In short: one checklist task per change and per commit, with its tests and documentation; the task ID in the commit subject, as in `docs(F-01b): …`; no unrelated refactoring, renaming, reformatting or dependency upgrades; commit and push only when the founder authorizes it.

## Build and checks

**There is no code to build yet.** The repository is at the architecture review stage (F-01) and contains Markdown only. For a documentation change, check links, Mermaid diagrams, claims and terminology by reading the rendered page, and report what you checked.

When the first runnable shell lands, its task adds the pinned toolchain versions and the setup, build and check commands to this section. The [browser IDE repository](https://github.com/Klisson-net/website_ide/blob/main/README.md) shows the expected form.

## Repository rules

- **Start with the design.** Read [Repositories and shared TypeScript packages](docs/repositories-and-packages.md) to see where a change belongs, and [Desktop workspace and Rust host](docs/desktop-host.md) before touching the bridge, the IPC contract or the host.
- **Portable code lives elsewhere.** The shared workspace, editor and core packages are owned by `website_ide`. This repository supplies the desktop adapters and the Rust host, and the shell SDK stays inside the adapter.
- **Rust is for the host.** Use Rust for native integration and benchmark-justified modules only, and review every new dependency, as the central policy says.
- **Targets.** Windows, macOS and Linux are supported from the start, with the versions listed in the handbook's [first targets](https://github.com/Klisson-net/project-info/blob/main/docs/architecture.md#first-targets). Verify behavior on the target you advertise.
- **Licence.** Platform code is AGPL-3.0-or-later, as the handbook's [licences and permissions page](https://github.com/Klisson-net/project-info/blob/main/docs/source-and-permissions.md) states.
