# Desktop workspace and Rust host

The proposed desktop app assembles the shared TypeScript workspace with desktop implementations of its storage and execution interfaces. The Rust host owns the operating-system access. Tauri is the candidate for the desktop shell and its inter-process communication (IPC). Wasmtime is a candidate for the classroom sandbox.

```mermaid
flowchart TD
    accTitle: Desktop workspace and Rust host
    accDescr: The workspace uses portable interfaces. The desktop adapter implements them and sends typed messages to the Rust host for file access and execution.
    app["Desktop app"] --> workspace["Shared workspace"]
    app --> bridge["Desktop TypeScript adapter"]
    workspace --> ports["Portable storage and execution interfaces"]
    bridge --> ports
    bridge -. "Typed IPC" .-> host["Rust host"]
    host --> files["Selected project folder"]
    host --> sandbox["Disposable Wasm sandbox"]
    host --> native["Trusted native toolchain"]
```

Solid arrows mean “uses.” The dotted arrow crosses the process boundary. At startup the desktop app supplies the adapter to the workspace. The browser supplies its own adapter for the same interfaces.

## Who owns each side

| Component | Owner | Responsibility and dependencies |
| --- | --- | --- |
| Shared workspace | `website_ide` | Edits files by portable ID, tracks revisions and calls the storage and execution interfaces. Displays results for the matching run and source revision. |
| Desktop app and TypeScript adapter | `desktop-ide` | Assemble the workspace, translate requests to desktop messages and map replies and events back to the shared types. Keep the shell SDK inside the adapter. |
| IPC contract | `desktop-ide` | Define named operations such as save, run and cancel. The TypeScript adapter and Rust handlers check their implementations against the same versioned message fixtures. Messages carry serializable IDs, relative paths, revisions, source bytes or bounded results. |
| Rust handlers and OS adapters | `desktop-ide` | Validate each incoming message and check the requested operation against host-held grants. Own disk I/O, sandbox instances, toolchain discovery and native child processes. Return structured errors the workspace can act on. |

For example, the shared editor could ask for a definition by file ID and position. If the desktop prototype uses clangd, the Rust host would manage its process and the adapter would return a portable source range.

## Trace a two-file C17 project

| User action | Expected path through the design |
| --- | --- |
| Open a folder and edit `main.c` | The Rust host opens the picker and binds the selection to a session grant. The workspace sees project-relative files and edits a revision in memory. Selecting a folder grants no right to execute native code. |
| Save after an external edit | The adapter sends the file ID, expected revision and new bytes. The host checks the grant, resolves the target within the chosen folder (including symlinks) and checks the disk revision before replacing a file. On conflict or denied access, the editor keeps the unsaved draft and the disk copy stays intact. |
| Run with `main.c` and `helper.c` | An imported project opens idle with the sandbox selected. On **Run**, the workspace captures both files, their revision, the C17 profile and the inputs. The host builds the snapshot for Wasm, then runs the guest in a disposable virtual directory with bounded resources. Generated files need user approval before being written back. An unavailable sandbox or profile produces an error. |
| Stop or edit while a run finishes | Stop identifies the run to cancel. The host bounds output and reports the exit reason with the run ID and source revision. The editor keeps newer edits and associates late diagnostics with the revision that produced them. |
| Choose a native toolchain | The user explicitly trusts the project and selects an installed compiler. Only then may the host launch the compiler and its output with the user's OS permissions. A sandbox failure never selects native mode automatically. |

For review, trace the same project in both IDEs. An export should preserve file IDs, relative paths and the C17 profile. A diagnostic for `helper.c` should identify the same source range on either client. Folder grants, native trust and process handles stay out of the export. DESK-01 evaluates the shell and DESK-02 tests the bridge on an actual target.

[Execution targets and persistence](https://github.com/Klisson-net/project-info/blob/main/docs/architecture.md#execution-targets) · [Desktop security requirements](https://github.com/Klisson-net/project-info/blob/main/docs/security-and-quality.md#protect-the-users-machine-and-work) · [Desktop implementation tasks](https://github.com/Klisson-net/project-info/blob/main/TODO.md#4-desktop-ide)
