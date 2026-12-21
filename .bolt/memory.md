# Project memory

## Product intent & audience

- Browser-based casino game collection built as a single large `index.html` (big inline style block + game logic).
- User communicates in Finnish; UI content is Finnish (pelipaneelit, kauppa, tehtävät, pelihistoria, leaderboard).
- User explicitly separates "ulkoasu" (appearance) from "toimintaperiaatteet" (behavior/feature set); iterates visually without touching game logic.
- Games include blackjack, baccarat, slots, diamantti, space, pharaoh, candy, Three Card Poker, Dragon Tiger, roulette.

## Brand personality & voice

- Current theme is "Noir & Neon": deep midnight blue-black background, neon mint-green primary accent, gold for wallet/stock elements, blue-purple secondary accents. Replaced the earlier green-gold-red classic casino look.
- Playful, slightly flirtatious character content is welcome (e.g., dealer persona "Sofia" in card games).
- Assistant replies in Finnish, friendly and practical.

## Visual design & UX direction

- Typography: Sora (geometric) for headings/brand, Manrope for body.
- Neon glow effects on brand text, active menu buttons, XP bar, and roulette button.
- Game tables: dark night-blue felt with gold railing and mint glow.
- Each mini-game theme has its own cold neon color variant.
- Dealer persona "Sofia" added to blackjack and baccarat: avatar/name + speech bubble that animates per message, with randomized reactions (greeting, win congratulations, loss consolation, push/blackjack comments). Purely presentational — game rules untouched.
- Preserved interaction patterns: hover lift on cards/shop/quests, row hover highlights, tactile button press feedback, custom scrollbars/selection — recolored to palette.
- Established pattern for visual-only changes: comprehensive CSS/JS theme-override layer appended before the style block closes; no markup or logic edits. Character/dialogue additions also done as presentation-layer only.

## Decisions, constraints & rationale

- Bolt has no native in-app branching; user created a `testing` branch via GitHub integration path (chosen over Version History bookmarking).
- Workflow: experiment on `testing`, merge to `main` when satisfied; Version History bookmarking as token-free rollback fallback.
- Hard constraint: visual/character updates must never change game logic or functionality. The Noir & Neon reskin and Sofia dealer addition both followed this.
- Full re-theme strategy chosen over incremental tweaks when user asked for "a completely new look, same games and features".
- Assistant cannot test in-browser; user verifies changes in the `testing` branch.

## Open questions & assumptions

- Assumption: `main` stays the protected primary branch; merges only after testing.
- Unknown whether user merges via PRs or direct merges.
- Pending: user reviewing Noir & Neon theme and Sofia dealer in-browser; possible tweaks to dealer name, tone of lines, or specific games/views.
- Unknown whether old green-gold theme should be kept as an option or fully discarded.
- Possible future ask: dealer/persona for other games (e.g., Three Card Poker, Dragon Tiger).