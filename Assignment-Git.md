# Assignment-Git -- Build the Chess Assignment Through a Professional Git Workflow

## Introduction

This assignment uses the existing chess code project from `assignment.md` as the technical work.
The focus of this version is how you deliver that work with Git and GitHub.

You may work **alone** or **in a team**. In both cases, you must use branches, Issues, Pull Requests, and a defined merge strategy.

## Core goal

Implement the chess assignment (pieces, board, movement logic, decorators, save/load board states) while proving a clean Git workflow:
- Plan work with GitHub Issues
- Build every task in branches
- Merge via Pull Requests only
- Follow the mandatory merge strategy
- Keep traceability from Issue -> branch -> PR -> merge

## What you are building (code scope)

Use `backend-at-home-01/assignment.md` as your source assignment.
Your repository work must include the core parts from that file:
- Chess pieces with inheritance and abstract methods (`BaseChessPiece`, child classes)
- Board setup with dictionary/list comprehensions
- Piece lookup/helpers and movement integration on the board
- Movement logic (`BoardMovement`/`BoardMovements`, directional and combined moves)
- Decorator usage for board output/logging around movement
- Saving board states to file
- Loading board states with a generator/static method

You can go further with optional chess improvements, but the Git process is the primary focus.

## Team mode or solo mode

### Team mode (2 students)
- Work in one shared GitHub repository
- At least each student must open Pull Requests
- Every PR requires review by the other student

### Solo mode
- You still use the same PR-based flow
- You review your own PR using the checklist before merging
- You still use Issues for planning and traceability

## Mandatory branch model

Use these branch types:
- `main`: stable release history only
- `develop`: integration branch
- `feature/<issue-number>-<short-title>`
- `fix/<issue-number>-<short-title>`
- `hotfix/<issue-number>-<short-title>` (only if needed)

Examples:
- `feature/7-piece-inheritance`
- `feature/11-board-setup`
- `fix/18-save-board-json`

### Branch rules

- No direct commits to `main`
- No direct commits to `develop`
- All changes go through Pull Requests
- Each branch links to exactly one Issue
- Issue number must be in the branch name

## Mandatory merge strategy

- PRs into `develop`: **Squash and merge**
- Release PR from `develop` into `main`: **Create a merge commit**
- Hotfix PR into `main`: **Create a merge commit**, then back-merge `main` into `develop`

## Issue requirements (map Issues to chess assignment tasks)

Create at least **8 Issues** that split the chess assignment into clear deliverables.
Suggested mapping:

1. Project setup + entrypoint (`main.py`)
2. Base class + inheritance skeleton in `pieces.py`
3. Implement piece classes (`Pawn`, `Rook`, `Bishop`, `Queen`, `King`, `Knight`)
4. Board class and board setup in `board.py`
5. Board helper methods (`print_board`, `find_piece`, etc.)
6. Movement system (`BoardMovement` static methods + integration)
7. Decorators for move logging/printing
8. Save/load board states (file + generator/static method)

Each Issue must include:
- Clear title
- Description
- Acceptance criteria checklist
- Label (`feature`, `bug`, `docs`, `refactor`)
- Assignee

## Pull Request requirements

Minimum required:
- 8 PRs into `develop` (one per Issue above)
- 1 release PR from `develop` into `main`

Each PR must include:
- `Closes #<issue-number>`
- What changed
- How it was tested
- Completed checklist:
  - [ ] Branch rebased/updated with target branch
  - [ ] No direct push to protected branches
  - [ ] Docs/comments updated where needed
  - [ ] Code runs locally

### Review requirements

Team mode:
- At least 1 approval before merge
- At least 2 PRs must show requested changes before approval

Solo mode:
- Complete the PR checklist as self-review
- At least 2 PRs must include a follow-up improvement commit after opening the PR

## Conflict requirement

Create and resolve at least one real merge conflict.

Evidence:
- Brief explanation in PR comment or commit message
- Final resolved code merged into `develop`

Code-based conflict scenario (recommended)

- Target file: `chess-01/chess_01/board.py` (the `save_board()` implementation).
- Goal: produce a real merge conflict by editing the exact same line in two branches so GitHub requires manual resolution.

Exact conflicting change:
- Both branches should edit the single line that defines the saved filename in `save_board()`:

  Original line in `board.py`:

  saved_file = 'board.txt'

  Branch A replacement (feature/99-conflict-A):

  saved_file = 'board_conflict_A.txt'

  Branch B replacement (feature/99-conflict-B):

  saved_file = 'board_conflict_B.txt'

Reproduction steps

1. Create two branches from `develop`: `feature/99-conflict-A` and `feature/99-conflict-B`.
2. On `feature/99-conflict-A` change the `saved_file` line to `board_conflict_A.txt`, commit and push, open a PR to `develop`, then merge it (Squash and merge).
3. On `feature/99-conflict-B` change the same `saved_file` line to `board_conflict_B.txt`, commit and push, open a PR to `develop`.
4. Attempt to merge PR from `feature/99-conflict-B` into `develop` — GitHub will report a merge conflict on `chess_01/board.py` for the modified line.

Resolution guidance (example)

- Locally on `feature/99-conflict-B`:

```
git fetch origin
git checkout feature/99-conflict-B
git merge origin/develop
# Resolve the conflict in chess-01/chess_01/board.py by choosing or combining the filename
# Example resolved line:
saved_file = 'board_conflict_resolved.txt'
git add chess-01/chess_01/board.py
git commit -m "fix(99): resolve merge conflict and use consolidated saved filename"
git push origin feature/99-conflict-B
```

- Update the PR with a commit message that includes the brief explanation required as evidence (for example: "Resolved conflict between feature/99-conflict-A and feature/99-conflict-B — chose consolidated filename and updated tests").

Notes

- Pick the exact same file and line to guarantee a true content conflict instead of a trivial metadata conflict.
- You can choose any other single-line change (function signature, constant, or docstring) instead — the key is both branches edit the same bytes.

## Workflow you must follow

1. Create repo and push initial commit on `main`
2. Create `develop` from `main`
3. Configure branch protection (`main` and `develop`)
4. Create all required Issues
5. For each Issue:
   - Create branch from `develop`
   - Implement only that Issue scope
   - Commit with meaningful messages
   - Open PR to `develop`
   - Review/self-review
   - Merge with **Squash and merge**
6. After all core chess Issues are merged into `develop`:
   - Open release PR: `develop` -> `main`
   - Merge with **Create a merge commit**
   - Tag release `v1.0.0`

## Commit message guideline

Use clear commit types:
- `feat: add BaseChessPiece abstract class`
- `feat: implement board setup with dict comprehension`
- `fix: prevent invalid column movement`
- `docs: explain generator-based board loading`

## Deliverables

Submit:
- GitHub repository link
- Links to all required Issues
- Links to all required PRs
- Link to release PR (`develop` -> `main`)
- Link to PR/commit showing conflict resolution
- Short reflection (`REFLECTION.md`, ~300 words):
  - What improved because of branches + PRs
  - Where your workflow broke down
  - What you would change next time

## Definition of done

The assignment is done when:
- The chess code assignment from `assignment.md` is implemented at core level
- Work is traceable through Issues, branches, and PRs
- Merge strategy is followed exactly
- `main` contains a release merge from `develop`
- Conflict resolution evidence is included
