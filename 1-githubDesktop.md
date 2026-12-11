# GitHub Desktop: Contribute to a Repo

## One-time setup
1. Install GitHub Desktop and sign in.
2. **File → Clone repository** → pick the repo → **Clone**.

## Every time you start coding (stay in sync with main)
1. **Current Branch → main** → **Fetch origin** → **Pull origin**.
2. Switch back to your feature branch.
3. **Branch → Update from main** (this merges latest main into your branch).
4. If there are conflicts, see the Conflicts section below.
5. Start coding.

> Do this at the start of every session, and again before raising a PR.

## Create a branch
- **Current Branch → New Branch**
- Name it by task: `feature/login-page`, `fix/navbar-bug`
- Base it on `main`
- Never code directly on `main`

## Commit
1. Changed files show on the left. Tick the ones you want.
2. **Summary** (required): short, e.g. `Add login form validation`
3. **Description** (optional): extra details
4. Click **Commit to your-branch**
5. Click **Push origin** (or **Publish branch** the first time)

Tip: small, frequent commits.

## Raise a PR
1. After pushing: **Branch → Create Pull Request** (opens GitHub in browser).
2. Check: **base: main** ← **compare: your-branch**
3. Fill in the title and description.
4. Click **Create pull request**.
5. Add a reviewer (e.g. CTO) if needed.

## PR title and description

**Title:** short, starts with a verb.
- `Add login page validation`
- `Fix cart total calculation`

**Description template:**
```
## What
Added validation to the login form.

## Why
Users could submit empty fields.

## How to test
1. Open /login
2. Submit with empty fields -> error shows

## Screenshots
(if UI change)

Closes #12
```

## Merge conflicts
1. GitHub Desktop lists the conflicted files.
2. Click **Open in Visual Studio Code**.
3. Find the markers and keep the correct code:
   ```
   <<<<<<< HEAD
   your code
   =======
   incoming code
   >>>>>>> main
   ```
4. Delete the markers, save the file.
5. Back in GitHub Desktop: **Continue merge** → **Push origin**.

## After PR is merged
1. Switch to `main` → **Pull origin**.
2. Delete the old branch: **Branch → Delete**.
3. Create a new branch for the next task.

## Rules
- Never commit directly to `main`.
- One branch per task.
- Update from `main` before you start and before you raise a PR.
- Pull before you push.