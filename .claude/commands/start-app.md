---
description: Lock the poc/ wireframe into docs/ and initialize Milestone 01 of the real Tauri v2 app
---

The wireframe in `poc/` is now stable enough to begin real Tauri v2 development. Execute this transition cleanly:

1. **Lock the Wireframe Truth:**
   - Inspect the live `poc/` frontend, CSS, and `poc/mockApi`.
   - Update `docs/SPEC.md` with the exact final **Look, Feel, and Behavior** values verified in the browser preview.
   - Update `docs/CONTRACTS.md` so every `poc/mockApi` function is mapped 1:1 to a Rust `#[tauri::command]`, `serde` struct/enum, and pinned `Cargo.toml` dependency.

2. **Initialize the Real App (`Milestone 01`):**
   - Scaffold the real Tauri v2 project (`src-tauri/` + real frontend) following `docs/ARCHITECTURE.md`.
   - Implement ONLY `m01` first (app shell, layout, design tokens, and core IPC wiring)—do not port every screen at once.
   - Keep `poc/` untouched for screens not yet built; delete a screen from `poc/` only after its real Tauri counterpart is verified in the browser preview.

3. **Verify & Freeze:**
   - Run `cargo check` and frontend build/typecheck.
   - Launch the app preview, verify visually against `docs/SPEC.md`, and run `/freeze-milestone` to emit `docs/milestones/m01-*.md`.
