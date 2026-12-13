# Project memory

## Product intent & audience

- Study/flashcard PWA (Vite + React) used by two multi-user profiles: "CB" and "Guest".
- Existing feature set that must remain intact: offline PWA support, IndexedDB local storage, Google Sheets CSV sync, all study modes, per-profile stats/XP/streaks.
- No features may be removed without explicit user request.

## Brand personality & voice

- Not yet specified; conversational, plain-language explanations in assistant responses so far.

## Visual design & UX direction

- Home/navigation uses a tabbed app shell; a "Path" tab icon existed (icon import renamed to avoid shadowing JS built-in `Map`).
- Theme customization exists: theme hex color, display mode, custom shade index (stored inside Supabase `stats` JSON).
- Settings view is wrapped in an error boundary with a friendly fallback ("Settings are temporarily unavailable") so empty/new profiles never crash.

## Decisions, constraints & rationale

- App startup crash root cause was an icon import named `Map` shadowing JS built-in `Map`; fixed by renaming the icon import. Do not reintroduce imports shadowing globals.
- Lean-cleanup policy: only delete verified-dead files; all current components/helpers (sparkles, sound effects, charts, image caching, custom packs) are actively used — do not remove them.
- `.gitignore` must cover `node_modules`, `dist`, `.vercel`, and `.env*`.
- Settings/profile/theme/stats fields must have safe defaults for empty/new profiles.
- Supabase sync rules:
  - Config precedence: `import.meta.env.VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` first, hardcoded fallback values second.
  - On failure, show real HTTP status + server error message (never a hardcoded RLS message).
  - Upsert only guaranteed columns: `user_id`, `sheets_csv_url`, `cards_state`, `stats`, `xp`, `streak`, `last_study_date`, `updated_at`; `themeHex`, `displayMode`, `customShadeIndex`, and per-deck progress live inside `stats`.
  - Pull from Supabase on app open and profile switch before rendering zeroed stats; push after every completed study session and settings change.
- Authentication requirements and secure storage references must be preserved in memory; never store actual keys/tokens in memory.
- A stale duplicate `project/` folder was removed as dead weight.

## Open questions & assumptions

- Assumed Supabase anon key fallback is acceptable (public/client-side); confirm whether stricter env-only config or RLS hardening is desired later.
- Exact settings-crash scenarios beyond empty/new profiles not yet enumerated; error boundary is a safety net.
- No `.bolt/prompt` present this turn; no authoritative global instructions exist yet.