# Project Engineering & Blueprint Protocol

## Core Objective
Every UI iteration, wireframe change, and backend feature MUST be captured in structured documentation with enough precision that an independent developer or a smaller coding model (e.g., Gemini Helium, DeepSeek, GLM) can rebuild this app from scratch and achieve the **exact same look, feel, behavior, and functionalities** without seeing the original source code.

## Folder Structure
- `poc/` — Lightweight frontend-only wireframe + `mockApi.ts` for fast browser iteration. Delete screens from `poc/` once their real Tauri counterparts are verified.
- `docs/PLAN.md` — High-level roadmap, milestone checklist (`m01`–`mXX`), and non-negotiable Must-Have requirements.
- `docs/ARCHITECTURE.md` — System topology, Tauri v2 process model, Rust state ownership, data flow, and exact directory tree.
- `docs/SPEC.md` — Living UI/UX truth across Look, Feel, and Behavior. Always **overwrite** to reflect current verified truth; never leave stale or contradictory notes.
- `docs/CONTRACTS.md` — Exact `Cargo.toml` dependencies + pinned versions, Rust `struct`/`enum` definitions, `serde` rules, Tauri `#[tauri::command]` signatures, and emitted event payloads.
- `docs/milestones/mXX-<slug>.md` — Self-contained, sequential build deltas verified against the live app.

## The 4-Pillar Blueprint Standard (Mandatory in `docs/SPEC.md` & every `mXX-*.md`)
Every screen, component, and milestone MUST be documented across all four pillars using concrete, machine-executable values—never vague adjectives ("clean", "modern", "smooth", "responsive"):

### 1. LOOK (Visual & Layout Geometry)
- **Design Tokens:** Exact CSS custom properties (`--bg-surface`, `--text-muted`, `--accent`), hex/rgba values, font family, size, weight, line-height, border-radius, shadows, and z-index scale.
- **Layout Grid:** Exact CSS Grid/Flex templates (`260px 1fr 320px`), fixed vs. fluid dimensions, min/max widths, padding/gap in `px`/`rem`, and explicit `overflow` / scroll container boundaries.
- **Visual Hierarchy:** Exact icon library + sizes, active/selected indicator styles, and surface contrast rules.

### 2. FEEL (Motion, Ergonomics & Responsiveness)
- **Transitions & Timing:** Exact durations and easing curves (`150ms cubic-bezier(0.2, 0, 0, 1)`), hover/active/focus-visible states, and skeleton/spinner thresholds.
- **Direct Manipulation:** Drag/drop zones, panel resize min/max snap points, scroll inertia/virtualization rules, and debounce/throttle timings (in `ms`).
- **Keyboard & Perceived Speed:** Full keyboard shortcut map (`Cmd/Ctrl+K`, `Esc`, arrow nav, focus traps) and where optimistic UI updates occur before Rust IPC resolves.

### 3. BEHAVIOR (States, Flows & Edge Cases)
- **State Matrix:** Explicit `default`, `loading`, `empty`, `error`, `disabled`, and `offline/disconnected` states for every view and control.
- **User Journeys:** Step-by-step trigger → condition → observable result flows (e.g., *When user presses Enter with invalid input → keep focus, highlight border `--danger`, show inline message without clearing input*).
- **Persistence & Recovery:** What survives app restart (window bounds, active tab, filters, unsaved drafts) and how partial failures or mid-flight cancellations behave.

### 4. FUNCTIONALITIES (Logic, Data & Tauri/Rust Contracts)
- **Feature Inventory & Non-Goals:** Numbered list of exact capabilities implemented in this milestone, plus what is explicitly out of scope.
- **Business Logic & Algorithms:** Verbatim rules, formulas, validation regexes, sorting/filtering precedence, and rate limits.
- **Backend Contracts:** Exact `Cargo.toml` crates (pinned versions), Rust `struct`/`enum` definitions, `#[tauri::command]` input/output signatures, and emitted Tauri event payloads.
- **Critical & High-Performance Snippets (Verbatim):** Include exact, copy-pasteable code snippets for any hot path or precision boundary that a smaller model would otherwise implement naively:
  - **IPC & Data Transport:** Binary/zero-copy `tauri::ipc::Response`, `ipc::Channel` streaming, or custom URI-scheme protocol handlers (never let a rebuild fall back to JSON-serialized `Vec<u8>` or giant base64 strings).
  - **Rust Concurrency & State:** Tokio task/channel topologies, lock-free/`RwLock` patterns, `rayon` parallel loops, and `serde` custom serializers.
  - **UI Hot Paths:** Virtualized list/scroll math, `requestAnimationFrame` / canvas render loops, `TypedArray` / `ArrayBuffer` buffer handling, and tricky CSS grid/stacking-context rules.
  - **Rule:** Include the *exact* hot-path function or block with a 1-line `// DO NOT SIMPLIFY: <reason>` comment explaining the performance constraint it solves. Do NOT dump routine boilerplate or CRUD files.
- **Acceptance Criteria:** Observable pass/fail checks (mapped 1:1 to `cargo test` / UI checks) that must pass before the milestone is marked done.

## Workflow Rules
1. **Wireframe First:** Do not scaffold `src-tauri/` until explicitly instructed via `/start-app`. Iterate on UI/UX in `poc/` first.
2. **Browser Verification:** After any UI change, inspect the rendered app in the built-in browser preview (DOM + screenshot + console). Do not mark a visual task done until verified.
3. **Doc Sync:** Whenever an approved change alters Look, Feel, Behavior, or Functionalities, update `docs/SPEC.md` and `docs/CONTRACTS.md` in the same turn before stopping.
4. **Mock-to-Rust Parity:** Every function in `poc/mockApi` must mirror the exact name, argument shape, and return type of its future Tauri `#[tauri::command]`.
