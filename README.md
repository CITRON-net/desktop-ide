# Klisson Desktop IDE

Klisson (pronounced /kli.sɔ̃/, "K-Li-SSON") is building a free, local-first C and C++ workspace. On desktop, the plan is to open a project folder, edit with the same controls as the browser IDE, and run in a classroom sandbox or with a native toolchain the user explicitly trusts.

**Current stage — architecture review (F-01).** This repository contains the design for the desktop integration. The first runnable shell is a later milestone.

| Start here | What you can review |
| --- | --- |
| [Repositories and shared TypeScript packages](docs/repositories-and-packages.md) | Where a change belongs, who reviews it and which components may depend on it. |
| [Desktop workspace and Rust host](docs/desktop-host.md) | Follow an edit, a save and a run from the shared editor to the user's machine. |

The [project handbook](https://github.com/Klisson-net/project-info) records Klisson's product decisions. The [implementation checklist](https://github.com/Klisson-net/project-info/blob/main/TODO.md#0-project-foundations-and-engineering-gates) defines F-01 and the follow-up tasks.
