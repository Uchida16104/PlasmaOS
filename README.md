# PlasmaOS

**A visual-first, multilingual, browser-based computing environment**

- **Repository:** `PlasmaOS`
- **Project:** `PlasmaOS`
- **Release:** `1.0.0` (single-file browser prototype)
- **Primary interface languages:** English and Japanese
- **Required repository files:** exactly `index.html` and `README.md`

Plasma is both a state of matter and a major constituent of many astronomical environments. The name therefore connects the project's physical-science and astronomy themes with its goal of unifying browser-based computing capabilities.

> **Implementation status:** This repository is a functional browser-side prototype and an integration architecture, not a complete operating system, a security product, or an implementation of every item in the technology catalog. The catalog is deliberately broader than the runtime dependency set. Integrations are selected by capability, compatibility, security, licensing, and execution boundary; overlapping frameworks are not initialized simultaneously.

---

## 1. Scope and engineering contract

PlasmaOS presents a desktop-like workspace inside a browser tab. Its first implementation concentrates on functions that can be performed safely and portably by a web page:

1. Responsive desktop shell, module navigation, command palette, and constrained terminal.
2. English/Japanese interface switching and dark/light themes.
3. Procedural plasma-inspired background and visual canvas, with reduced-motion handling.
4. User-selected file metadata inspection and JSON backup export.
5. Browser-origin records stored in IndexedDB, with localStorage fallback.
6. Bounded arithmetic and a capped prime-number demonstration job.
7. Browser-exposed network status and feature diagnostics.
8. Browser-side security baseline checks and runtime capability inventory.

### Explicit non-goals for the browser-only build

A browser page cannot silently become a privileged host operating system. The current prototype does **not**:

- capture raw packets, enumerate all host network interfaces, sniff traffic, scan remote hosts, or inspect other processes;
- install kernel drivers, load eBPF programs, control OS services, or manage processes outside its own browser execution context;
- claim that browser-exposed connection metadata is a packet-level network monitor;
- run arbitrary shell commands from the terminal panel;
- run arbitrary imported JavaScript, HTML, WebAssembly, or documents;
- guarantee access to cameras, microphones, Bluetooth, USB, serial ports, NFC, geolocation, or notifications without browser support and user permission;
- guarantee GPU access, WebGPU availability, WebNN availability, or a particular device performance level;
- guarantee that a third-party CDN, server, browser, or operating system is free of vulnerabilities.

Host-level monitoring and security products belong in a separately deployed, signed, authenticated, least-privilege agent. A production agent needs its own threat model, update mechanism, transport authentication, audit log, and administrator authorization. It is not emulated by the browser dashboard.

## 2. Repository structure

The repository has exactly two tracked project files:

```text
/PlasmaOS/
├── index.html   # complete application: markup, styling, component registry and runtime logic
└── README.md    # architecture, catalog, mathematical models and operating instructions
```

No local `.css`, `.js`, `.json`, image, worker, manifest, build, or configuration file is required. The current prototype has no third-party runtime dependency and does not fetch remote scripts. Its inline CSS and JavaScript are contained in `index.html` to satisfy the two-file constraint.

```mermaid
flowchart TB
    Repo[PlasmaOS repository]
    Repo --> HTML[index.html<br/>Application shell + styles + runtime]
    Repo --> DOC[README.md<br/>Architecture + catalog + operations]
    HTML --> DOM[HTML5 component tree]
    HTML --> CSS[Embedded CSS design tokens]
    HTML --> JS[Embedded component registry and services]
    JS --> APIs[Browser APIs]
    JS --> UI[Desktop interface]
    DOC -. describes .-> HTML
```

## 3. Quick start

### Option A — direct open

Open `index.html` in a modern browser. The core interface works without a build step. Some APIs are deliberately reported as unavailable when the page is not in a secure context or the browser restricts the feature.

### Option B — local HTTP server

From the `PlasmaOS` directory, run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

Stop the server with `Ctrl+C`. The server command does not create a project source file. For deployment, publish these two files using a static HTTPS host. Do not expose a development server directly to the public internet.

### Basic operation

- Use the left navigation to open modules.
- Use `⌘ K` on macOS or `Ctrl K` on other platforms to open the command palette.
- Use the language and theme controls in the top bar, or change them in **Settings**.
- In **Files & Storage**, explicitly select files to inspect their metadata. Imported files are not executed.
- Save text records to browser-origin storage and use **Export backup** to download a JSON backup.
- In **Compute studio**, use the calculator or run a prime-counting job with an enforced maximum input of 250,000.
- In **Network Center**, inspect only values exposed by the browser.
- In **Security Center** and **System Monitor**, review feature detection and the stated limits.
- In **Terminal**, use the documented PlasmaOS commands. It is not an operating-system shell.

### Terminal command set

```text
help
status
apps
open overview
open files
open compute
open visual
open network
open security
open monitor
open settings
theme dark
theme light
lang en
lang ja
storage
clear
```

Unknown commands are rejected. Shell metacharacters, pipes, redirects, arbitrary JavaScript, and operating-system commands are not interpreted.

## 4. Declarative HTML5 architecture

The user-facing configuration vocabulary is based on HTML structure and metadata:

- semantic HTML5 elements define the document and accessible controls;
- `id` provides stable element identity;
- `class` provides visual and behavioral grouping;
- `data-*` attributes identify components, operations, modes, themes, and language;
- browser APIs and the internal component registry provide execution semantics.

Example component boundary:

```html
<div
  id="plasma-os"
  class="plasma-system desktop workspace"
  data-component="system"
  data-language="en"
  data-theme="dark"
  data-mode="visual">
  <header id="system-header" data-component="header"></header>
  <main id="system-workspace" data-component="workspace">
    <section id="input-system" data-operation="input"></section>
    <section id="storage-system" data-operation="storage"></section>
    <section id="computation-system" data-operation="computation"></section>
    <section id="output-system" data-operation="output"></section>
  </main>
  <footer id="system-status" data-component="monitor"></footer>
</div>
```

`id`, `class`, and `data-*` are descriptive metadata; they do not independently execute a computation or implement a programming language. A component registry, JavaScript, browser APIs, WebAssembly, or a remote service must implement the behavior. PlasmaOS keeps the configuration visible in HTML while avoiding the false claim that HTML attributes replace runtime semantics.

### Component registry contract

| Contract | Current prototype behavior | Extension rule |
|---|---|---|
| `data-component` | Identifies shell/header/workspace/status roles | Register a known component name and lifecycle |
| `data-view-panel` | Names a navigable workspace view | Keep one canonical view ID per module |
| `data-open-view` | Requests navigation to a known view | Validate against the local allow-list |
| `data-i18n` | Resolves text from the language dictionary | Unknown keys fall back to English/key text |
| `data-theme` / root theme | Selects CSS design tokens | Theme names are validated before application |
| `data-operation` | Documents I/O/computation roles | Route operations through explicit service adapters |

No dynamic `eval`, `Function` constructor, arbitrary HTML injection, or arbitrary imported-code execution is used. DOM text is written through `textContent` where dynamic data is displayed.

## 5. System architecture

```mermaid
flowchart TB
  subgraph Presentation[Presentation layer]
    Desktop[Desktop shell]
    Views[Workspace views]
    Palette[Command palette]
    Terminal[Constrained terminal]
    I18N[Language and theme service]
  end
  subgraph Registry[Declarative component layer]
    RegistryCore[Component and view registry]
    Validation[Allow-list validation]
    Events[Event and lifecycle routing]
  end
  subgraph Services[Browser-side service layer]
    FileSvc[File intake and metadata]
    StoreSvc[IndexedDB / localStorage adapter]
    ComputeSvc[Bounded computation jobs]
    NetSvc[Browser network diagnostics]
    SecuritySvc[Security and capability checks]
    RenderSvc[Canvas visualization]
  end
  subgraph Platform[Browser platform boundary]
    DOM[DOM / HTML5]
    Storage[IndexedDB and localStorage]
    Runtime[JavaScript runtime]
    APIs[Feature-gated browser APIs]
    Canvas[Canvas 2D]
  end
  Desktop --> RegistryCore
  Views --> RegistryCore
  Palette --> Validation
  Terminal --> Validation
  I18N --> Views
  RegistryCore --> Events
  Events --> FileSvc
  Events --> StoreSvc
  Events --> ComputeSvc
  Events --> NetSvc
  Events --> SecuritySvc
  Events --> RenderSvc
  FileSvc --> DOM
  StoreSvc --> Storage
  ComputeSvc --> Runtime
  NetSvc --> APIs
  SecuritySvc --> APIs
  RenderSvc --> Canvas
```

### Component relationships

```mermaid
flowchart LR
  Shell[PlasmaOS shell] --> Header[Header]
  Shell --> Side[Navigation]
  Shell --> Main[Workspace]
  Shell --> Footer[Status monitor]
  Header --> Search[Command palette]
  Header --> Prefs[Theme / language]
  Main --> Input[Input]
  Main --> Storage[Storage]
  Main --> Compute[Computation]
  Main --> Output[Output]
  Input --> Files[User-selected files]
  Storage --> DB[IndexedDB / local fallback]
  Compute --> Jobs[Bounded job scheduler]
  Output --> Charts[Canvas / charts / reports]
  Side --> Main
  Footer --> Monitor[Feature / connection status]
```

## 6. Input, storage, computation, output model

The four subsystems form the primary workflow model:

| Subsystem | Browser-side implementation | Boundary |
|---|---|---|
| Input | File input, keyboard, mouse, touch, browser-exposed device APIs | Device APIs require feature support and often a user gesture/permission |
| Storage | IndexedDB, localStorage fallback, explicit JSON backup download | Origin-scoped; not a general filesystem or cloud backup |
| Computation | Validated numeric operations and capped prime-count demonstration | Main-thread demo only; production jobs should use a Worker or remote sandbox |
| Output | Canvas visualization, charts, text reports, downloaded backup | No native OS window manager or system-wide notifications |

```mermaid
flowchart LR
  Input[INPUT<br/>user selected data] --> Validate[Validate type / size / structure]
  Validate --> Store[STORAGE<br/>IndexedDB / fallback]
  Validate --> Queue[COMPUTATION<br/>bounded jobs]
  Store --> Load[Load saved record]
  Queue --> Results[OUTPUT<br/>charts / reports / files]
  Load --> Results
  Results --> Export[Explicit export / download]
```

### File handling policy

- Files are only read after an explicit user selection.
- The current UI stores imported file metadata in memory; it does not silently persist the original file bytes.
- File names and metadata are displayed as text.
- The application does not execute imported content, interpret imported HTML as markup, or automatically upload files.
- A future import adapter must enforce file-size limits, type validation, parser limits, and decompression limits.

### Storage model

Records use this logical shape:

```json
{
  "id": "browser-generated-record-id",
  "name": "Research notes",
  "content": "User-authored text",
  "updatedAt": 1790000000000
}
```

`IndexedDB` is the preferred store; `localStorage` is a fallback. Both are scoped to the browser origin and can be cleared by the user, browser policy, or private-browsing lifecycle. The backup is a user-triggered JSON download. It is not encrypted, synchronized, or automatically uploaded.

## 7. Network operations architecture

### Browser-only telemetry

The current Network Center may display:

- `navigator.onLine`;
- the Network Information API fields when exposed by the browser, such as effective connection type, downlink estimate, round-trip estimate, and data-saving hint;
- platform and language metadata exposed by the user agent;
- secure-context status.

These values are partial, may be stale or rounded, and are not equivalent to packet counters or interface statistics. The Network Information API is not consistently available across browsers.

### Host-agent architecture for future packet analysis

```mermaid
flowchart TB
  UI[PlasmaOS Network Center]
  Auth[User authentication + device pairing]
  Policy[Authorization policy / scope allow-list]
  Gateway[Authenticated local or remote gateway]
  Agent[Signed least-privilege host agent]
  Collector[Authorized telemetry collector]
  Tools[Zeek / Suricata / Wireshark / tcpdump / eBPF]
  SIEM[Wazuh / OSSEC / SIEM / XDR]
  UI --> Auth --> Policy --> Gateway
  Gateway <--> Agent
  Agent --> Collector
  Collector --> Tools
  Collector --> SIEM
```

The future agent boundary must include mutual authentication, explicit device pairing, operation allow-lists, scope and duration limits, rate limits, signed updates, audit trails, secure transport, and revocation. Do not expose a generic browser-to-agent shell or arbitrary command endpoint.

### Network analysis integration requirements

| Capability | Browser page | External integration |
|---|---|---|
| Connection online/offline state | Partial | Optional richer telemetry |
| RTT / throughput estimates | Browser-dependent estimates | Active probes or collector, if authorized |
| Packet capture | Not available to ordinary pages | OS-level capture agent |
| Interface enumeration | Not generally available | OS-level agent |
| DNS / TLS metadata | Only for connections the page itself can observe | Authorized proxy or sensor |
| IDS / IPS | Dashboard only | Zeek, Suricata, managed IDS/IPS |
| Flow analytics | Not from arbitrary host traffic | NetFlow/IPFIX collector |
| Kernel telemetry | Not available | eBPF/Falco/OS-specific agent |
| SIEM / XDR | Presentation and API client only | Authenticated server integration |

### Authorization workflow

```mermaid
sequenceDiagram
  actor Operator
  participant UI as PlasmaOS UI
  participant Policy as Scope policy
  participant Agent as Paired host agent
  participant Sensor as Authorized sensor
  Operator->>UI: Select an authorized diagnostic task
  UI->>Policy: Submit requested scope and duration
  Policy->>Operator: Show exact target, impact, and permission request
  Operator->>Policy: Approve or reject
  alt Approved
    Policy->>Agent: Issue scoped short-lived authorization
    Agent->>Sensor: Collect only permitted telemetry
    Sensor-->>Agent: Structured event metadata
    Agent-->>UI: Authenticated, schema-validated results
    UI-->>Operator: Visualize and record audit reference
  else Rejected
    Policy-->>UI: Deny operation
    UI-->>Operator: Show denial; no collection occurs
  end
```

## 8. Security architecture

Security is layered; no single client-side check proves that a system is secure.

```mermaid
flowchart TB
  User[User intent / explicit gesture]
  Permission[Browser permission gate]
  UI[PlasmaOS interface]
  Validate[Input validation / schema validation]
  Sanitize[Context-safe output handling]
  Store[Origin-scoped storage]
  Compute[Bounded computation]
  Remote[Authenticated remote service, if configured]
  Audit[Audit and error record]
  User --> Permission --> UI
  UI --> Validate
  Validate --> Sanitize
  Sanitize --> Store
  Sanitize --> Compute
  Sanitize --> Remote
  Store --> Audit
  Compute --> Audit
  Remote --> Audit
```

### Implemented controls

- A Content Security Policy is declared in a meta element. It limits default resource loading to the same origin, denies objects, constrains connections to the same origin, and allows inline scripts/styles because the required application code is embedded in `index.html`.
- There are no third-party script or stylesheet dependencies in the prototype.
- Dynamic labels and imported metadata are inserted as text, not interpreted as HTML.
- The command interface maps a small fixed command vocabulary to known local actions.
- Arithmetic inputs are parsed as numbers and validated; the prime job has a hard upper bound.
- Browser APIs are feature-detected before use.
- Device or notification permissions are not requested automatically.
- Backup export is initiated by the user.

### Production hardening checklist

1. Move CSP into an HTTP response header. Meta-delivered CSP has limitations and cannot express every directive.
2. Replace `'unsafe-inline'` with nonce- or hash-based script/style policy when the deployment pipeline supports it. A strict nonce must be generated per response; do not hard-code a reusable nonce.
3. Add `frame-ancestors`, HSTS, `X-Content-Type-Options`, `Referrer-Policy`, and an appropriately restrictive `Permissions-Policy` as response headers.
4. Pin external dependencies to reviewed versions and verify Subresource Integrity (SRI) hashes. Do not load an unbounded `latest` URL in production.
5. Add dependency provenance, license checks, vulnerability scanning, and an update/rollback process.
6. Validate all uploaded file types and sizes before parsing. If ZIP or office-document support is added, limit entry count, expanded size, compression ratio, and recursion depth.
7. Use a dedicated Worker for CPU-heavy tasks and a disposable sandbox for untrusted workloads. A Worker is not equivalent to an OS security sandbox.
8. Do not store passwords, API keys, private keys, or long-lived bearer tokens in localStorage or IndexedDB.
9. Authenticate every remote API, validate response schemas, use TLS, rate-limit requests, and avoid leaking sensitive data into logs.
10. Conduct threat modeling, accessibility testing, browser compatibility testing, and independent security review before production release.

### Security checks are not a certification

The Security Center checks observable properties such as secure context, Web Crypto availability, IndexedDB, CSP metadata, Trusted Types, credentials support, and cross-origin isolation. It does not perform penetration testing, validate server-side policy, prove supply-chain integrity, inspect browser extensions, or certify device security.

## 9. Job scheduling and mathematical models

### Parallel workload model

The target architecture can distribute independent work across workers. The current prime demonstration is chunked on the main thread, and should not be mistaken for a worker pool.

For a workload with a parallel section:

\[
T_{\mathrm{total}} =
T_{\mathrm{setup}} +
\frac{T_{\mathrm{parallel}}}{N_{\mathrm{workers}}} +
T_{\mathrm{communication}} +
T_{\mathrm{finalization}}
\]

Where:

- \(T_{\mathrm{setup}}\) is dispatch, allocation, and initialization overhead;
- \(T_{\mathrm{parallel}}\) is the ideally parallelizable work;
- \(N_{\mathrm{workers}}\) is the number of active workers, limited by browser and device resources;
- \(T_{\mathrm{communication}}\) is message passing, synchronization, and transfer overhead;
- \(T_{\mathrm{finalization}}\) is reduction, validation, and output generation.

Real workloads also suffer load imbalance, memory-bandwidth limits, scheduling overhead, thermal throttling, and contention. Increasing worker count does not guarantee lower total time.

### Amdahl's law

\[
S(N) = \frac{1}{(1-P)+\frac{P}{N}}
\]

Here \(P\) is the parallelizable fraction and \(N\) is the number of workers. The serial fraction limits maximum speedup.

### Memory budget

A practical job must remain below an application-defined memory budget:

\[
M_{\mathrm{job}} = M_{\mathrm{input}} + M_{\mathrm{working}} +
M_{\mathrm{transfer}} + M_{\mathrm{output}} \le M_{\mathrm{budget}}
\]

Large typed arrays, duplicate copies, decompression, model weights, and GPU buffers must be accounted for. Device memory availability is not reliably exposed in all browsers.

### Bounded job lifecycle

```mermaid
stateDiagram-v2
  [*] --> Created
  Created --> Validating
  Validating --> Rejected: Invalid input / over limit
  Validating --> Queued: Valid
  Queued --> Running
  Running --> Progress: Chunk complete
  Progress --> Running: Work remains
  Progress --> Completed: Final chunk
  Running --> Failed: Exception / resource error
  Running --> Cancelled: User cancellation
  Rejected --> [*]
  Completed --> [*]
  Failed --> [*]
  Cancelled --> [*]
```

### Scheduling contract for future workers

- Every job receives an ID, operation type, validated inputs, resource limit, and cancellation signal.
- Workers receive structured-cloneable data; large buffers may use transferable ownership.
- Shared memory and Atomics require cross-origin isolation and browser support.
- GPU work must feature-detect an adapter/device and recover from device loss.
- Worker count must adapt to `navigator.hardwareConcurrency` conservatively; it is a hint, not a guaranteed CPU core allocation.
- The scheduler must support cancellation, bounded queues, progress, timeouts, and cleanup.

## 10. Visualization and animation model

The background and Visual Lab use Canvas 2D. The visual field is procedural decoration, not a plasma physics simulation. It is independent of WebGL and WebGPU, and therefore degrades gracefully when GPU APIs are unavailable.

Recommended progression:

1. Keep Canvas 2D as the lowest-common-denominator renderer.
2. Add WebGL/WebGL2 adapters for broad GPU-based graphics where supported.
3. Add WebGPU only after requesting an adapter/device and handling permission, unsupported hardware, device loss, and fallback.
4. Use Three.js, Babylon.js, regl, TWGL.js, or Deck.gl only for a specific renderer, not all at once.
5. Honor `prefers-reduced-motion`, a user motion setting, document visibility, device pixel ratio limits, and frame-rate budgets.

### Animation budget

A rough per-frame budget at 60 frames per second is:

\[
T_{\mathrm{frame}} \le \frac{1000}{60} \approx 16.67\;\mathrm{ms}
\]

This budget includes JavaScript, layout, paint, compositing, and GPU work. Background animation should be paused when hidden and reduced or disabled for users who request less motion.

## 11. GUI / CUI / CLI relationship

```mermaid
flowchart TB
  Intent[User intent]
  GUI[GUI: buttons, panels, forms, visual modules]
  CUI[CUI: command palette and structured prompts]
  CLI[CLI-inspired: constrained PlasmaOS commands]
  Router[Validated action router]
  Services[Local services and approved adapters]
  Results[Status, visualization, report]
  Intent --> GUI
  Intent --> CUI
  Intent --> CLI
  GUI --> Router
  CUI --> Router
  CLI --> Router
  Router --> Services --> Results
```

All three interaction styles route through the same allow-listed actions. The CLI-inspired panel intentionally does not expose the host shell.

## 12. Error handling and recovery

```mermaid
flowchart TD
  Start[User action / browser event]
  Guard[Validate state, input, and capability]
  Supported{Capability available?}
  Execute[Execute bounded operation]
  Success{Operation successful?}
  Report[Show result and update state]
  Fallback[Use documented fallback]
  Error[Normalize error and show safe message]
  Recover[Release resources / reset operation state]
  Start --> Guard --> Supported
  Supported -->|Yes| Execute --> Success
  Supported -->|No| Fallback --> Report
  Success -->|Yes| Report
  Success -->|No| Error --> Recover
  Recover --> Report
```

| Failure class | Recovery behavior |
|---|---|
| API missing | Mark capability unavailable; keep unrelated modules usable |
| IndexedDB blocked/fails | Use localStorage fallback where possible; notify if writes fail |
| Storage quota exceeded | Preserve in-memory view; show export/cleanup guidance |
| Invalid numeric input | Reject before calculation |
| Prime job limit exceeded | Reject before scheduling |
| Browser offline | Show offline state; do not imply remote service availability |
| WebGPU device/adapter failure | Keep Canvas 2D path available |
| Imported file is malformed | Never execute it; reject parser operation and report safe error |
| Unexpected exception | Normalize user-facing message; preserve diagnostic details only in controlled logs |

## 13. Browser API dependency map

```mermaid
flowchart LR
  subgraph Core[Core page]
    HTML[HTML5 / DOM]
    JS[JavaScript]
    CSS[CSS3]
    Canvas[Canvas 2D]
  end
  subgraph Persistence[Storage]
    IDB[IndexedDB]
    LS[localStorage]
    Blob[Blob / URL download]
  end
  subgraph Compute[Computation]
    WASM[WebAssembly]
    Worker[Web Workers]
    GPU[WebGPU optional]
    NN[WebNN optional]
  end
  subgraph Network[Network]
    Online[navigator.onLine]
    Conn[Network Information API optional]
    WS[WebSocket / WebTransport optional]
    RTC[WebRTC optional]
  end
  HTML --> JS --> Canvas
  JS --> IDB
  JS --> LS
  JS --> Blob
  JS --> WASM
  JS --> Worker
  JS --> GPU
  JS --> NN
  JS --> Online
  JS --> Conn
  JS --> WS
  JS --> RTC
```

| API / capability | Current status | Conditions and notes |
|---|---|---|
| DOM, HTML5, CSS3, JavaScript | Core | Required by the application |
| Canvas 2D | Core | Used for decorative animation and chart rendering |
| IndexedDB | Core with fallback | Origin storage; quota and private browsing behavior vary |
| localStorage | Fallback/preferences | Origin storage; synchronous and quota-limited |
| Blob / object URL | Core export | Revoke object URLs after use |
| Web Crypto | Detected | Secure context for many cryptographic operations; not a key vault by itself |
| WebAssembly | Detected | Module provenance, memory bounds, and worker isolation still matter |
| Web Workers | Detected | Separate JS execution context, not OS-level sandboxing |
| SharedArrayBuffer / Atomics | Detected | Commonly require cross-origin isolation headers |
| WebGL / WebGL2 | Detected | GPU, driver, and browser-dependent |
| WebGPU | Optional | Secure context; limited browser/device availability |
| WebNN | Optional | Implementation and hardware support vary |
| Network Information API | Optional | Not consistently implemented; values are estimates |
| WebSocket / WebRTC / WebTransport | Optional | Requires a compatible remote endpoint and transport security |
| File System Access API | Optional | Secure context, browser support, and user permission vary |
| Serial / USB / HID / Bluetooth / NFC | Optional | Browser support, secure context, user gesture, and device permission required |
| Camera / microphone / geolocation | Optional | Permission-gated; not accessed automatically |
| Notifications / Push | Optional | User permission and, for push, service worker/server setup required |
| Service Worker / Background Sync | Future integration | Requires an appropriate origin and lifecycle design |

## 14. Integration catalog and compatibility matrix

The following is the **consolidated catalog of technologies named in the PlasmaOS proposal and follow-up inventory**. Repeated spellings and duplicate mentions are consolidated here, but names and aliases are retained. Inclusion means *catalogued for evaluation*, not that the package is bundled, loaded, configured, or production-certified.

### Integration states

| State | Meaning |
|---|---|
| **Core** | Implemented by the current `index.html` prototype |
| **Native / detected** | Browser API or platform facility; feature detection and permissions required |
| **Adapter candidate** | Can be integrated for a well-defined use case |
| **Build / server / host** | Requires compilation, service, OS privileges, an agent, or a backend |
| **Verify** | Name, extension, project identity, API surface, or compatibility must be verified before adoption |

### A. Frontend frameworks, components, interaction, and IDE support

**Catalog:** HTMX (`htmx`), Datastar, Alpine.js, Unpoly, Stimulus, Turbo, Vue.js, Petite-Vue, React, SolidJS, Preact, Svelte, Lit, Web Components, Custom Elements, Shadow DOM, HTML Templates, DOM, DOMParser, hyperscript (`_hyperscript`), jQuery, Webix, Redux, Zustand, Pinia, Jotai, Recoil, XState, RxJS, Immer, TanStack Query, SWR, hx-see, hx-ws, hx-multipart, hx-live, hx-pending, hx-preload, hx-history-cache, hx-head, hx-download, hx-targets, hx-upsert, hx-csp, hx-alpine-compat, Alpine.js Collapse, Focus, Intersect, Mask, Morph, Persist, Resize, Sort, Anchor, Bootstrap Components, UIkit Components, Emmet, Tailwind CSS IntelliSense, Visual Studio Code Marketplace, Datastar IDE Support, VS Code Extensions, and JSrb.

**Compatibility guidance:** Select one main interaction strategy for each view. HTMX and Datastar are server-mediated/HTML-update approaches; Alpine.js and hyperscript are lightweight DOM behavior layers; Vue/React/Svelte/Solid/Preact are application UI runtimes. Multiple competing DOM owners can conflict. Custom Elements/Web Components are the preferred interoperability boundary where framework independence is required.

**Verification notes:** `hx-ws` is associated with the HTMX WebSocket extension naming convention. Several `hx-*` entries in the supplied proposal (including `hx-see`, `hx-live`, `hx-pending`, `hx-upsert`, `hx-csp`, and `hx-alpine-compat`) are retained as requested catalog identifiers, but their package identity and official extension status must be checked before implementation. The same applies to `JSrb` and specific IDE extension names.

### B. CSS, design systems, UI kits, icons, motion, and authoring tools

**Catalog:** Tailwind CSS (`TailWind CSS`, Tailwind Browser, Tailwind Play CDN), daisyUI (`DaisyUI`), EaseMotion CSS (`EaseMotionCSS`), Bootstrap, Bulma, Pure.css, UIkit, Flowbite, Semantic UI, Fomantic UI, Simple.css, Blades CSS, Open Props, Materialize CSS, Pico CSS (`Pico.css`, `Pico.css`), Animate.css, Hover.css, Magic Animations, Open Props Animations, transition.css, Web Awesome, Iconify (`Iconify Icon`), UnoCSS (`Uno CSS`, `Uno CSS Runtime`), Windi CSS, Water.css, MVP.css, new.css, dev.css, Sakura, Writ, Tacit, matcha.css, SCSS, SASS, LESS, CSSOM, PostCSS, Stylelint, Motion One, Motion, GSAP, Anime.js, Popmotion, AutoAnimate, Framer Motion, AOS, LottieFiles, Lucide, Heroicons, Font Awesome, Tabler Icons, Material Icons, Bootstrap Components, UIkit Components, Tailwind CSS IntelliSense, Emmet, Visual Studio Code Marketplace, Datastar IDE Support, and VS Code Extensions.

**Compatibility guidance:** Use one primary design-token and utility strategy per release. A production build should compile Tailwind/UnoCSS or another utility system into a reviewed static artifact; the current strict two-file prototype uses embedded CSS. Tailwind Play CDN / browser runtime is suitable for prototyping but not the recommended production deployment path. Motion libraries overlap; select one animation engine per component to avoid duplicate timelines and excessive work.

### C. Graphics, visualization, geometry, imaging, and rendering

**Catalog:** WebGL, WebGL2, WebGPU, WGSL, GLSL, Canvas API, OffscreenCanvas, ImageBitmap, p5.js (`P5.js`), Processing.js, Three.js, Babylon.js, Deck.gl, regl, TWGL.js, glMatrix, D3.js, Observable Plot, Plotly.js, Apache ECharts, Chart.js, OpenCV.js, MediaPipe, face-api.js, and WebGPU CTS.

**Compatibility guidance:** Canvas 2D is the current renderer. WebGL/WebGL2 and WebGPU are mutually selectable rendering backends, not assumptions. Three.js and Babylon.js are full 3D engines; Deck.gl is specialized for large geospatial visualization. Use glMatrix for math utilities where a dedicated math library is needed. Verify GPU feature support and provide a non-GPU fallback.

### D. Languages, runtimes, compilation, and computational libraries

**Catalog:** HTML5, CSS3, JavaScript, TypeScript, Rust, C, C++, C#, Python, SQL, WebAssembly, WAT, WASM, WebAssembly JavaScript API, `WebAssembly.instantiate`, `WebAssembly.compile`, `WebAssembly.Memory`, `WebAssembly.Table`, SIMD, Atomics, SharedArrayBuffer, Emscripten, Binaryen, AssemblyScript, wasm-bindgen, wasm-pack, Cython, Web Workers, PyScript (`pyscript`), php.js, sql.js, math.js, CheerpJ, Blazor WebAssembly, Uno Platform, WGSL, and GLSL.

**Python / ML / numerical catalog:** NumPy, SciPy, Pandas, scikit-learn, PyTorch, XGBoost, LightGBM, TensorFlow, TensorFlow.js, TensorFlow Lite, ONNX, ONNX Runtime Web, ONNX Runtime WebGPU, Transformers.js, Pyodide, and WebNN.

**Compatibility guidance:** HTML5 and JavaScript are the application shell/runtime. TypeScript, Rust, C/C++, C#, Python, SQL, and WGSL require the appropriate compiler, runtime, database, or GPU pipeline; they are not executed merely because their names appear in markup. Pyodide and Python ML stacks can be large. ONNX Runtime Web and TensorFlow.js should be loaded only for a specific supported inference workflow. Native GPU acceleration is optional and hardware/browser dependent.

### E. Storage, databases, dataframes, and office data

**Catalog:** IndexedDB (`indexeddb`), LocalStorage (`localStorage`), SessionStorage (`sessionStorage`), Cache API, CacheStorage, OPFS, File System Access API, SQLite, SQL.js (`sql.js`), CouchDB (`couchdb`), PouchDB (`pouchdb`), DuckDB-Wasm, Apache Arrow, Apache Parquet, Arquero, Danfo.js, SheetJS, ExcelJS, and SpreadJS.

**Compatibility guidance:** IndexedDB is the main transactional browser store. localStorage/sessionStorage are small synchronous key-value stores, not databases for large datasets. OPFS and File System Access have browser and permission constraints. SQLite/SQL.js and DuckDB-Wasm are local database engines with runtime and memory costs. CouchDB/PouchDB involve replication and conflict-resolution architecture. SheetJS/ExcelJS/SpreadJS are document/data import-export candidates requiring file validation.

### F. Communication, transports, serialization, APIs, and messaging

**Catalog:** Fetch API, XMLHttpRequest, Streams API, Compression Streams API, WebSocket, WebSocketStream, WebTransport, WebRTC, Server-Sent Events, EventSource, Socket.IO, Protocol Buffers, MessagePack, CBOR, Apache Avro, FlatBuffers, Cap'n Proto (`Capn Proto`), GraphQL, JSON-RPC, REST API, Axios, Ky, ofetch, PeerJS, SimplePeer, Comlink, Partytown, Broadcast Channel API, MessageChannel, MessagePort, Web Locks API, and Background Sync API.

**Compatibility guidance:** Prefer Fetch and standard streams for ordinary HTTP requests. Choose WebSocket, WebRTC, or WebTransport according to delivery semantics and server support. Serialization must be schema-versioned and validated. Compression must enforce expanded-size limits. Peer-to-peer connectivity requires a realistic signaling, NAT traversal, and consent model. Cross-tab messaging must not be treated as an authorization boundary.

### G. Security, cryptography, policy, sanitization, and validation

**Catalog:** Web Crypto API, SubtleCrypto, libsodium, OpenSSL, HTTPS, TLS, WSS, AES-GCM, ECDH, ECDSA, Ed25519, SHA-256, SHA-384, OWASP, CSP, Trusted Types, DOMPurify, Zod, Ajv, JSON Schema, Subresource Integrity, and Web Authentication API / WebAuthn.

**Compatibility guidance:** Use platform Web Crypto where it fits the browser execution model. Avoid custom cryptography. OpenSSL is typically a native/server-side library; libsodium may be compiled or bundled for a deliberate use case. Algorithm support varies; never assume that all curves and algorithms are available in every browser. Hashing does not provide confidentiality or authenticity. SRI verifies fetched resource bytes against a declared digest; it does not establish that a dependency is safe by itself.

### H. Host network monitoring, cybersecurity sensors, and security operations

**Catalog:** Zeek, Suricata, Wireshark, tcpdump, eBPF, NetFlow, IPFIX, Wazuh, OSSEC, Falco, YARA, Sigma, ClamAV, IDS, IPS, SIEM, and XDR.

**Compatibility guidance:** These are principally host-side sensors, packet analyzers, rules/formats, or security platforms. They do not become browser APIs when linked from `index.html`. Integrate only through an authenticated, authorized, least-privilege service/agent with scoped operations and auditability. The browser dashboard consumes summarized, validated results.

### I. Monitoring, observability, browser performance, and reporting

**Catalog:** Performance API, PerformanceObserver, Resource Timing API, Navigation Timing API, MutationObserver, IntersectionObserver, ResizeObserver, Reporting API, OpenTelemetry, Sentry, Prometheus, Grafana, Loki, Tempo, Jaeger, Web Vitals, and `web-vitals`.

**Compatibility guidance:** Browser Performance APIs can observe this document's own performance and selected resources subject to timing/security restrictions. Prometheus/Grafana/Loki/Tempo/Jaeger generally require exporters, collectors, or servers. Sentry/OpenTelemetry integrations require deliberate data scrubbing, sampling, consent, and destination configuration. Do not send private document contents, credentials, or full URLs by default.

### J. Testing, parsing, code editors, bundlers, and development tools

**Catalog:** Vitest, Jest, Playwright, Cypress, Web Test Runner, ESLint, Prettier, Semgrep, CodeQL, Property-Based Testing, Fuzz Testing, Monaco Editor, CodeMirror, Ace Editor, Shiki, Prism.js, Highlight.js, Acorn, Meriyah, esprima, esbuild, Rolldown, Vite, Rollup, Webpack, Parcel, SWC, Babel, TypeScript Compiler, PostCSS, Stylelint, Tailwind CSS IntelliSense, Emmet, Visual Studio Code Marketplace, Datastar IDE Support, and VS Code Extensions.

**Compatibility guidance:** Most test runners, linters, bundlers, code editors, and static-analysis engines are development/build tools, not runtime features. Playwright/Cypress/Web Test Runner should run in CI or a controlled test environment. CodeQL/Semgrep require repository scanning and policy configuration. Monaco/CodeMirror/Ace are substantial editors and should be loaded only if in-browser editing is an actual requirement. The two-file requirement does not prohibit running external development tooling outside the repository, but the prototype itself has no build dependency.

### K. Multimedia, device, identity, and browser integration APIs

**Catalog:** Web Audio API, WebCodecs, MediaStream API, MediaRecorder API, Web Animations API, Web Bluetooth API, Web Serial API, WebUSB, WebHID, Web MIDI API, Web NFC API, Geolocation API, Clipboard API, Notification API, Push API, Service Workers, Workbox, Background Sync API, Broadcast Channel API, MessageChannel, MessagePort, Web Locks API, Web Authentication API, WebAuthn, Credential Management API, File System Access API, and MediaDevices.

**Compatibility guidance:** These APIs vary significantly by browser and operating system. Sensitive APIs generally require HTTPS, a transient user activation, and explicit browser permissions. Do not prompt for permission on startup. WebAuthn is the preferred public-key authentication mechanism where available; it does not make browser-stored secrets safe by itself.

### L. Documents, markup, math, archives, and content templates

**Catalog:** Marked, markdown-it, KaTeX, MathJax, PDF.js, PDF-Lib, jsPDF, JSZip, fflate, pako, pako.js, Papa Parse, ExcelJS, SheetJS, Mustache, Handlebars, Nunjucks, lit-html, HyperHTML, Tesseract.js, and document-processing integrations mentioned above.

**Compatibility guidance:** Render Markdown as sanitized output. PDF and office-file parsing should be isolated where possible and subject to resource limits. ZIP decompression must defend against archive bombs. OCR is CPU/memory intensive and may require model assets; load it only when requested. Template engines must escape untrusted values in the correct output context.

### Duplicate spellings and aliases retained

The supplied inventory repeats several packages and uses variations such as `TailWind CSS` / `Tailwind CSS`, `Pico.css` / `Pico CSS`, `DaisyUI` / `daisyUI`, `Uno CSS` / `UnoCSS`, `P5.js` / `p5.js`, `sql.js` / `SQL.js`, `indexeddb` / `IndexedDB`, `couchdb` / `CouchDB`, and `pouchdb` / `PouchDB`. They are treated as aliases, not separate runtime dependencies. `EaseMotion CSS` / `EaseMotionCSS` and `Datastar` repeated mentions are likewise consolidated.

## 15. Internationalization and theme system

- English (`en`) and Japanese (`ja`) are included in the embedded dictionary.
- The document `lang` attribute and root `data-language` are updated when the language changes.
- Theme selection updates the root `data-theme` attribute and CSS custom properties without reloading.
- User preference values are stored under a versioned localStorage key.
- Future languages should be added as dictionaries using the same stable keys; never duplicate component markup for each language.
- A future theme system should use validated design tokens and maintain contrast checks for text, focus indicators, and status colors.

## 16. Accessibility and responsive behavior

The prototype includes semantic landmarks, button labels, keyboard-operable navigation, visible focus states, a command-palette shortcut, live result/status regions, responsive layouts, and a reduced-motion media query. This is a baseline, not a complete accessibility audit.

Before production, test with keyboard-only navigation, screen readers, 200% zoom, high-contrast settings, touch input, reduced-motion preferences, and a broad set of viewport sizes. Do not communicate state using color alone.

## 17. Performance and reliability targets

- Keep the initial dependency footprint at zero third-party packages.
- Avoid loading alternative framework runtimes simultaneously.
- Pause decorative animation when the page is hidden or reduced motion is requested.
- Cap canvas device-pixel ratio to reduce memory and GPU pressure.
- Bound user-configurable computation input.
- Keep file contents out of the DOM unless a validated viewer explicitly needs them.
- Use feature detection rather than browser-name inference.
- Keep failures local: an unsupported GPU feature must not disable file management or settings.

Suggested operational measurements:

| Measurement | Goal |
|---|---|
| First useful render | Fast on a current mid-range device, without remote dependencies |
| Animation | Approximately 60 FPS where practical; pause when hidden |
| Computation | Explicit caps, cancellation path, progress reporting |
| Storage | Recoverable export, explicit cleanup, quota failure handling |
| Accessibility | Keyboard support, semantic labels, reduced motion |
| Reliability | Feature-gated modules and graceful fallbacks |

These are engineering targets, not guaranteed measured results. Benchmark the exact deployed build on target browsers and hardware.

## 18. Roadmap

```mermaid
flowchart TD
  P1[1. HTML5 shell + declarative registry] --> P2[2. Desktop GUI + responsive workspace]
  P2 --> P3[3. Multilingual + theme services]
  P3 --> P4[4. File management + browser storage]
  P4 --> P5[5. Declarative visual workflows]
  P5 --> P6[6. Graphics + animation + visualization]
  P6 --> P7[7. Data processing + scientific computation]
  P7 --> P8[8. Authorized network/security integrations]
  P8 --> P9[9. Device APIs + multimedia]
  P9 --> P10[10. Optimization + testing + documentation]
```

### Phase acceptance criteria

1. **Shell and registry:** stable IDs, semantic sections, validated view routing, no dynamic code execution.
2. **Desktop GUI:** responsive layout, keyboard access, clear state, no overlapping navigation ownership.
3. **Localization/themes:** English/Japanese parity, live switching, contrast review.
4. **Storage:** IndexedDB and fallback tests, export/import validation, cleanup path.
5. **Visual workflows:** typed nodes, schema-validated edges, bounded execution, cancellation and error state.
6. **Graphics:** Canvas baseline, optional WebGL/WebGPU adapters, reduced-motion and resource budgets.
7. **Scientific computation:** worker scheduler, typed-array memory accounting, reproducible tests, documented algorithm limits.
8. **Network/security:** authorized agent protocol, mutual authentication, scope limits, audit events, no generic remote shell.
9. **Device/media:** per-API permission UX, permission revocation handling, explicit device selection.
10. **Release:** accessibility, browser matrix, dependency audit, CSP header, static analysis, end-to-end tests, rollback plan.

## 19. Validation checklist

Before committing a change:

- [ ] Repository contains exactly `index.html` and `README.md`.
- [ ] The application opens from a local server without a build step.
- [ ] No uncaught JavaScript errors occur on initial load in supported target browsers.
- [ ] Theme and language switching update the current view without reload.
- [ ] Reduced-motion preference disables decorative animation.
- [ ] The file picker does nothing until the user selects files.
- [ ] Imported names are rendered as text and are never executed as HTML.
- [ ] Saved records persist when IndexedDB is available and fallback behavior is tested.
- [ ] Export generates valid JSON and does not transmit data to a server.
- [ ] Calculator rejects non-finite numbers and division by zero.
- [ ] Prime workload rejects values above its hard maximum.
- [ ] Network screen describes only browser-exposed information.
- [ ] Security screen does not claim to certify the host.
- [ ] Unsupported APIs show unavailable status without breaking the application.
- [ ] The terminal rejects unknown commands and never invokes an OS shell.
- [ ] Keyboard, focus, reduced-motion, and responsive behavior are reviewed.

### Suggested manual browser matrix

| Platform | Test focus |
|---|---|
| Chrome / Edge desktop | Core UI, IndexedDB, canvas, optional WebGPU/advanced APIs |
| Firefox desktop | Core UI, IndexedDB, feature fallbacks, canvas |
| Safari macOS | Storage, canvas, keyboard, secure-context APIs |
| iOS Safari | Touch navigation, viewport, storage lifecycle, reduced motion |
| Android Chrome | Touch, memory/battery behavior, feature fallbacks |

Do not describe the application as error-free across every browser or device. No finite test matrix can prove that. Report the exact browsers, versions, and test cases used for each release.

## 20. Sources and standards to consult

Use primary documentation when promoting any catalog candidate from evaluation to implementation:

- HTML and browser platform APIs: [MDN Web Docs](https://developer.mozilla.org/)
- HTMX documentation: [htmx.org](https://htmx.org/docs/)
- Tailwind CSS installation and Play CDN guidance: [Tailwind CSS](https://tailwindcss.com/docs/installation/play-cdn)
- Three.js installation and CDN/import-map guidance: [Three.js Manual](https://threejs.org/manual/pages/installation.html)
- WebGPU API status and secure-context requirements: [MDN WebGPU API](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API)
- WebTransport API status and secure-context requirements: [MDN WebTransport](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport)
- Web Serial API support and security requirements: [MDN Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
- Web security practices: [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

Versions and browser support change. Recheck the upstream release and compatibility information when an integration is selected; do not infer current compatibility from this catalog.

---

**Generated via ChatGPT**
