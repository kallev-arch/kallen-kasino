# Project memory

## Product intent & audience

- Project is a browser-based game built as a single large `index.html` (big inline style block + game logic).
- User communicates in Finnish; UI content is Finnish (pelipaneelit, kauppa, tehtävät, pelihistoria, leaderboard).
- User wants to iterate visually on a `testing` branch without touching game logic; explicitly separates "ulkoasu" (appearance) from "toimintaperiaatteet" (behavior).

## Brand personality & voice

- Premium/luxury casino-like game aesthetic: gold accents, glass effects, deep greens/reds — brand colors include green, gold, red.
- Assistant replies in Finnish, friendly and practical.

## Visual design & UX direction

- Typography: Cinzel (serif) for headings/brand, Inter for body text — loaded via web fonts in head.
- Style patterns: frosted-glass top bar with soft shadow, animated gold shimmer on brand, glassy framed panels/cards with large rounded corners and strong depth.
- Buttons: saturated green/gold/red with tactile press feedback.
- Hover affordances: stats cards, shop items, and quest cards lift on hover; table rows (history, leaderboard) highlight on row hover.
- Custom colored scrollbars and text selection to match brand.
- Preferred approach for visual-only changes: add a CSS "skin" layer / final override pass before the style block closes; no markup or logic edits.

## Decisions, constraints & rationale

- Bolt has no native in-app branching; real branching requires GitHub integration. User created a `testing` branch via the Git path, chosen over Version History bookmarking.
- Workflow: experiment on `testing`, merge back to `main` when satisfied. Version History bookmarking remains a token-free rollback fallback.
- Constraint from user: visual updates must not change game logic or functionality.

## Open questions & assumptions

- Assumption: `main` stays the protected primary branch; merges only after testing.
- Unknown whether the user will merge via PRs or direct merges.
- Not yet known which views the user wants refined after reviewing the visual pass.