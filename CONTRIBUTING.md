# Contributing — Vibe Marketing app

How we ship changes to **app.vibemarketing.in** safely. Two people work on this:
**Benazir** (builds features) and **Shiju** (reviews, merges and deploys).

## Roles

- **Benazir** works in her fork **`vibedubenazir-cyber/vibemarketing-app`**. She has
  **read-only** access to the main repo `vibedu/vibemarketing-app`, so she **cannot
  merge or push to it** — and that's intentional.
- **Shiju** has write access to `vibedu/vibemarketing-app` and runs the Hostinger
  deploy. **He is the only one who merges.** Merging into `main` triggers Hostinger's
  Git deploy automatically.

## The workflow (every change)

1. **Sync first.** Before starting new work, update the fork's `main` from upstream
   (`vibedu/vibemarketing-app`) so you build on the latest live code. Skipping this
   makes PRs drift and risk conflicts.
2. **Branch per change.** Make a new, descriptively named branch for each feature or
   fix (e.g. `invoice-fixes`, `lead-dedup`) — not everything on one branch.
3. **Keep it focused and small.** Small PRs can actually be reviewed. Avoid one giant
   PR that bundles many unrelated changes.
4. **Open a PR into `vibedu:main` and stop.** Do **not** try to merge — Benazir's
   account can't, and merging is Shiju's gate.
5. **Ping Shiju with the real PR number:** "PR #N is ready for review."

## What every PR description must state

So Shiju can merge safely:

- **What it changes and why**, in plain terms.
- **Database:** does it need a `db/*.sql` script run in phpMyAdmin? Schema changes are
  **not** automatic.
- **Secrets / config:** anything to set in `api/config.php` on the server (e.g.
  Razorpay live vs test keys). **Describe the keys — never commit the values.**
- **How it was tested**, and any **known gaps**.

## Never commit

- `api/config.php`
- Passwords, tokens, or live API keys (Razorpay, etc.)
- Local dev data (the `.claude/local-server/` store is gitignored)

## Deploy

Shiju merges the reviewed PR into `main` → Hostinger pulls `main` and deploys to
app.vibemarketing.in (~1–2 min). Verify by loading the site (bypass any PWA
service-worker cache with a hard refresh).
