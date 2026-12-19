# Project memory

## Product intent & audience

- User's goal: safely experiment with changes in a "testing branch" without affecting the main state.
- User may not be deeply familiar with git workflows; explanations leaned on simple alternatives (bookmarks/restore) before moving to real branching.

## Brand personality & voice

- (No brand/product identity inferred yet; project content not established.)

## Visual design & UX direction

- (No visual design context yet — no UI/design work performed.)

## Decisions, constraints & rationale

- Bolt has no native in-app branching; real branching requires GitHub integration.
- User has now created a `testing` branch — implying the project is (or is being) connected via the GitHub/Git path, chosen over the Version History bookmarking alternative.
- Interim fallback previously discussed: Bolt Version History bookmarking as a token-free rollback option.
- Workflow now: experiment on `testing`, merge back to `main` (e.g., via PR) when satisfied.

## Open questions & assumptions

- Assumption: `main` remains the protected primary branch; merges back happen only after testing.
- Unknown what the project builds or what changes the user intends to test first.
- Not yet confirmed whether the user will merge via PRs or direct merges.