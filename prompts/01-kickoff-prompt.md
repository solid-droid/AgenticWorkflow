We are starting a new Tauri v2 (Rust backend + heavy interactive UI) project. Follow `CLAUDE.md` strictly.

### App Idea & Core Goals
[PASTE YOUR BRAINSTORM / ROUGH IDEA HERE]

### Must-Have Requirements (Look, Feel, Behavior, Functionalities)
- **Look:** [e.g., dense pro-tool dark UI like Linear/Blender, high-contrast minimal, etc.]
- **Feel:** [e.g., 60fps scrolling/canvas, zero layout shift, instant optimistic UI updates, keyboard-first navigation]
- **Behavior:** [e.g., auto-save drafts, preserve window/panel state on restart, graceful offline/error recovery]
- **Functionalities:** [List 3-5 non-negotiable core features]
- **Tech Stack Preferences:** Tauri v2, Rust (`src-tauri/`), Frontend: [e.g., Vanilla JS / TypeScript / Web Components / React]

### Step 1: Initialize Docs & Wireframe (Do NOT build `src-tauri/` yet)
1. Create `docs/PLAN.md` with a Must-Have Requirements checklist and a phased milestone breakdown (`m01` through `mXX`), where each milestone is a small, independently testable vertical slice.
2. Create `docs/ARCHITECTURE.md` detailing the Tauri v2 architecture, Rust state management, IPC/event boundaries, and exact directory structure.
3. Create `docs/SPEC.md` populated across **Look, Feel, and Behavior** (exact CSS design tokens, layout grid dimensions, interaction timings, keyboard shortcuts, and state matrix).
4. Create `docs/CONTRACTS.md` with initial pinned `Cargo.toml` crates, Rust `serde` structs, and Tauri IPC command signatures.
5. Scaffold a minimal, interactive wireframe inside `poc/` using `poc/mockApi` (mirroring `docs/CONTRACTS.md`) so we can launch it in the browser preview and iterate visually.

Stop after scaffolding and launch the `poc/` dev server so we can review the wireframe together.
