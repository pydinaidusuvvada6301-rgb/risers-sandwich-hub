# Antigravity Project Instructions — RISERS Sandwich Hub

## Project architecture
- This is a multi-page Vite application using HTML, CSS, JavaScript modules, and Supabase.
- Preserve the existing customer ordering, order tracking, admin, kitchen display, cashier, reporting, and export page boundaries.
- Treat customer-facing pages and admin operations as separate security surfaces.

## Commands and verification
- Install dependencies with `npm install` at the repository root.
- Start local development with `npm run dev`.
- Build production assets with `npm run build`.
- The repository includes `test_suite.mjs`; inspect the installed dependency state and run the suite with Node only when dependencies are present. Do not claim manual checklist items are automated tests.
- Use the existing Vite multi-page build configuration. Do not replace it with a single-page configuration.

## Security and business integrity
- Treat Supabase credentials, admin access codes, customer data, order tracking hashes, payment references, and staff data as sensitive.
- Never place privileged keys or admin secrets in browser code, client-side environment variables, committed files, logs, or screenshots.
- Preserve Row Level Security, server-side price validation, role-based access restrictions, and order idempotency.
- Do not change payment flows, pricing, cash reconciliation formulas, UPI handling, staff permissions, or order status transitions without explicit approval.
- Never run database migrations, seed/reset commands, or production data operations without explicit approval.

## Change workflow
- Start with a read-only audit. Report findings and the exact proposed file allowlist before editing.
- Wait for explicit approval before implementation. Modify only approved files; preserve unrelated user changes.
- Do not deploy, change hosting configuration, or alter production data without separate explicit approval.
- After approved changes, report changed paths, commit/PR references, SHA-256 hashes where locally available, and tests/builds actually run. Never claim an unrun check passed.
- Prefer the smallest targeted change. Do not reformat or refactor unrelated code.
