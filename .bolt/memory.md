# Project memory

## Product intent & audience

- Browser-based game built as a single large `index.html` (big inline style block + game logic).
- User communicates in Finnish; UI content is Finnish (pelipaneelit, kauppa, tehtävät, pelihistoria, leaderboard).
- User explicitly separates "ulkoasu" (appearance) from "toimintaperiaatteet" (behavior/feature set); iterates visually without touching game logic.

## Brand personality & voice

- Current theme is "Noir & Neon": deep midnight blue-black background, neon mint-green primary accent, gold for wallet/stock elements, blue-purple secondary accents. Replaced the earlier green-gold-red classic casino look.
- Assistant replies in Finnish, friendly and practical.

## Visual design & UX direction

- Typography: Sora (geometric) for headings/brand, Manrope for body — replaces Cinzel/Inter.
- Neon glow effects on brand text, active menu buttons, XP bar, and roulette button.
- Game tables: dark night-blue felt with gold railing and mint glow (previously green felt).
- Each mini-game theme (slots, diamantti, space, pharaoh, candy) has its own cold neon color variant.
- All components (panels, buttons, forms, tables, shop, quests, achievements, modals) re-themed consistently.
- Preserved interaction patterns: hover lift on cards/shop/quests, row hover highlights, tactile button press feedback, custom scrollbars/selection — recolored to new palette.
- Established pattern for visual-only changes: comprehensive CSS theme/override layer appended before the style block closes; no markup or logic edits.

## Decisions, constraints & rationale

- Bolt has no native in-app branching; user created a `testing` branch via GitHub integration path (chosen over Version History bookmarking).
- Workflow: experiment on `testing`, merge to `main` when satisfied; Version History bookmarking as token-free rollback fallback.
- Hard constraint: visual updates must never change game logic or functionality. The Noir & Neon reskin followed this — only fonts/colors/effects changed.
- Full re-theme strategy chosen over incremental tweaks when user asked for "a completely new look, same games and features".

## Open questions & assumptions

- Assumption: `main` stays the protected primary branch; merges only after testing.
- Unknown whether user merges via PRs or direct merges.
- Pending: user is reviewing the new theme in-browser; possible follow-up tweaks on specific games or views (e.g., lighter/softer variant requested per game).
- Unknown whether old green-gold theme should be kept as an alternative/option or fully discarded.