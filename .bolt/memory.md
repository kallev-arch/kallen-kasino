# Project memory

## Product intent & audience

- User wanted a way to create a "testing branch" in a Bolt project; goal is safely experimenting with changes without affecting the main state.
- User may not be deeply familiar with git workflows; explanations leaned on simple alternatives (bookmarks/restore).

## Brand personality & voice

- (No brand/product identity inferred yet; project content not established.)

## Visual design & UX direction

- (No visual design context yet — no UI/design work performed this turn.)

## Decisions, constraints & rationale

- Project is not connected to GitHub; Bolt has no native in-app branching feature.
- Preferred interim approach: use Bolt's Version History — bookmark the current version as a restore point, experiment, restore if needed (token-free rollback).
- Real branching requires GitHub integration via Bolt's Git option; project would start on `main` and a `testing` branch could be created there with PR-based merges.
- User has not yet chosen between Version History rollback vs. GitHub branching.

## Open questions & assumptions

- Does the user want true git-based branching (requires GitHub connection) or is version-history bookmarking sufficient?
- Unknown what the project actually builds or what changes the user intends to test.