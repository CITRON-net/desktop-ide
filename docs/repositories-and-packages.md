# Repositories and shared TypeScript packages

On 7 December 2026, [Klisson-net](https://github.com/Klisson-net) listed the five repositories below. The three product repositories had no application code. Older handbook links to `Klisson-net/ide` resolve to `desktop-ide`.

An **owner** is the repository whose maintainers review a component and its compatibility fixtures. The source homes for future code are proposed for founder review.

## Repository map

| Repository | Owns | Dependency direction |
| --- | --- | --- |
| [desktop-ide](https://github.com/Klisson-net/desktop-ide) | Desktop app assembly, TypeScript bridge and Rust host for folders, sandbox runs and trusted native tools. | The app consumes the shared workspace and supplies desktop adapters. Only its bridge speaks to the Rust host. |
| [website_ide](https://github.com/Klisson-net/website_ide) | Browser IDE and notebook workspace, browser storage and worker adapters. Proposed source home for the portable IDE packages below. | The browser app composes shared packages with its own adapters. Each adapter implements a portable interface. |
| [website_courses](https://github.com/Klisson-net/website_courses) | Academy content, exercise definitions, translations and map assets. Proposed home for Academy contracts and the public site. | The Academy exercise view consumes the shared editor. IDEs consume versioned Academy content through its contracts. Public pages link to the IDE. |
| [project-info](https://github.com/Klisson-net/project-info) | Product decisions, engineering direction and the cross-project backlog. | Implementation repositories reference the handbook during development. It has no runtime dependencies. |
| [.github](https://github.com/Klisson-net/.github) | Organization profile and project navigation. | Links readers to the handbook and product repositories. It has no runtime dependencies. |

Keeping portable IDE code in one source home lets an editor fix reach desktop, browser and exercises. Each client imports the packages it uses and supplies its own host adapters. A desktop build should be able to consume the editor without building the browser application.

## Shared package map

These are logical TypeScript boundaries. Each row lists the other Klisson packages it may import. Package names, folders and the means of distribution are open.

| Component | Proposed source owner | Responsibility | May depend on |
| --- | --- | --- | --- |
| Core | `website_ide` | Portable project and file IDs, relative paths, source revisions, profiles, diagnostics, run records, notebook and exercise identities. | No other Klisson package. Its types and fixtures must work outside a browser or desktop host. |
| Compiler and runtime | `website_ide` | Interfaces for compiling an immutable snapshot, starting and stopping a run, and reporting bounded streams and results. A separate language-service interface handles editor queries against a source revision. | Core |
| Storage | `website_ide` | Interfaces for reading a project, saving a revision, reporting a conflict and exporting a portable copy. | Core |
| Internationalization (i18n) | `website_ide` | Shared interface messages and locale lookup. Lesson translations travel with the course content. | No other Klisson package |
| UI | `website_ide` | Shared theme tokens and accessible controls. | i18n |
| Editor | `website_ide` | Reusable editor, terminal views and workspace interaction for projects, notebook cells and exercises. The app supplies execution and storage. | Core, compiler and runtime, storage, UI, i18n |
| Academy contracts | `website_courses` | Lesson, exercise, dataset and progress schemas keyed by stable IDs. Content authors and IDE clients use the same definitions. | Core |

An application composes these packages. Core, compiler/runtime and storage contracts must be usable without a DOM, Node.js or a native SDK. The editor and UI may use browser rendering APIs. Shared packages never import an application or a host adapter. The browser compiler, WASI worker and OPFS/IndexedDB implementations belong to browser adapters. The [desktop host guide](desktop-host.md) covers the corresponding desktop adapters.

## Review before implementation

- **Ownership.** Review the proposed homes for portable IDE code, Academy contracts and the public site. A new diagnostic field belongs in core, a translated lesson in `website_courses`, and a Windows folder picker in `desktop-ide`.
- **Reuse.** F-11 should demonstrate that separate consumers can use the same versioned package and fixtures from a clean checkout. F-04 covers workspace layout and toolchain pins. This map can be reviewed before either decision.

[Technology stack and shared-source guidance](https://github.com/Klisson-net/project-info/blob/main/docs/technology-stack.md#website-routing-and-shared-source) · [Foundation tasks and acceptance criteria](https://github.com/Klisson-net/project-info/blob/main/TODO.md#0-project-foundations-and-engineering-gates)
