---
description: Audit git diff + live code, sync docs/, and emit the next self-contained milestone delta
---

Audit the current workspace and `git diff` since the last milestone, then execute a clean milestone freeze:

1. **Reconcile Living Truth:**
   - Read the actual CSS, frontend components, and Rust files (do not rely on memory).
   - Update `docs/SPEC.md` so every Look, Feel, and Behavior rule matches the **actual verified browser output**.
   - Update `docs/CONTRACTS.md` so every `Cargo.toml` crate, Rust struct/enum, Tauri command signature, and event payload matches the **actual compiling code**.
   - Update `docs/ARCHITECTURE.md` and `docs/PLAN.md` if any structural decisions changed.

2. **Generate Self-Contained Milestone Delta:**
   - Create `docs/milestones/mXX-<short-slug>.md` (incrementing `XX`) containing:
     - **Goal & Files to Create / Modify:** Exact relative paths.
     - **1. LOOK:** Exact CSS tokens, layout grid/flex rules, spacing, and responsive/overflow boundaries for this milestone.
     - **2. FEEL:** Exact transition timings/curves, hover/active/focus states, drag/resize bounds, and keyboard shortcuts.
     - **3. BEHAVIOR:** Complete state matrix (`default`, `loading`, `empty`, `error`, `disabled`), trigger → result flows, and persistence/recovery rules.
     - **4. FUNCTIONALITIES & Contracts:** Feature inventory, non-goals, verbatim Rust structs, Tauri IPC signatures, and testable Acceptance Criteria.
     - **Performance Guardrails:** Verbatim snippets for every hot path (binary IPC, concurrency/locking, render loops, virtualization, buffer handling) with a 1-line `// DO NOT SIMPLIFY: <reason>` note explaining the performance constraint it solves.
     - **Step-by-Step Build Order:** Ordered checklist (Backend/Contracts -> UI Shell -> Wiring -> Verification) tailored for a smaller model to execute without ambiguity.

3. **Drift & Completeness Check:**
   - Verify there are zero vague adjectives ("nice", "clean", "smooth", "modern") left in `mXX-*.md`. Replace any with exact numbers or verbatim snippets.
   - Verify that all 4 pillars (**Look, Feel, Behavior, Functionalities**) are populated, all hot paths have `DO NOT SIMPLIFY` snippets, and every Functionality has at least one testable Acceptance Criterion.
