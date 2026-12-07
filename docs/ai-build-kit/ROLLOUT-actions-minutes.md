# Rollout: fewer billed GitHub Actions minutes (Substrate and Ops)

Tracking issue: https://github.com/stereooooooo/ai-build-sandbox/issues/17

## In plain words

- **What changes:** Three kinds of wasted runs stop. The sign-off checker no longer starts
  for every pull request comment, only for comments that mention `/signoff`. Substrate stops
  checking each push twice. Substrate stops starting a test job only to skip it.
- **What stays the same:** Every check that actually tests something still runs. Sign-off
  works exactly as before, including editing or deleting a `/signoff` comment.
- **What you'd notice:** Ordinary comments no longer start a job in the Actions tab. In
  Substrate, the "test" check shows as *skipped* until you turn on the dev database tests, and
  a branch is checked once it has a pull request rather than on every push.

## Expected savings (baseline: December 1–7, 2026)

Counted from every job GitHub ran that week, billed per job and rounded up to the minute.

| Change | Substrate (890/week) | Ops (2,090/week) |
|---|---|---|
| Sign-off job only for comments that mention `/signoff` | ~200 (208 runs; ~7 were sign-offs) | ~200 (212 runs; ~10 were sign-offs) |
| `check.yml` on pull requests and pushes to main only | ~239 (duplicate branch pushes) | none (Ops CI already works this way) |
| `test` job not started without dev secrets | ~99 | none |
| **Per week** | **~540 (about 60%)** | **~200 (about 10%)** |

About **740 of 2,980 minutes a week (~25%)**. The sandbox is public, so its runs were never
billed. Savings start only when each project merges its own copy.

What remains in Ops (~1,900 a week) is its CI workflow (`checks`, `db-tests` and `image`
on every pull request push and every push to main) and the sign-off job on pull request
pushes. This rollout does not change those.

## Order

1. Merge the sandbox pull request, then wait for the live check below to pass.
2. Ops: one small task (step A).
3. Substrate: one small task (step B).

Each is Tier 2 (it changes how checks run) and touches `.github/workflows/`, so each needs your
`/signoff` in that project before it can merge.

## A. Ops (`aitask ops trim-actions-minutes`)

Ops's `signoff-guard.yml`, `scripts/signoff-guard.sh` and `tests/ai-build-kit/run-tests.sh` are
identical to the sandbox's before this change, so the rollout is a straight copy from the
sandbox's `main` after merge:

| Sandbox file | Ops file |
|---|---|
| `.github/workflows/signoff-guard.yml` | `.github/workflows/signoff-guard.yml` |
| `tests/run-tests.sh` | `tests/ai-build-kit/run-tests.sh` |

Before copying, confirm that Ops's copies still match the sandbox's pre-change files (commit
`46daa92`). If they differ, stop and compare first. Then run `bash tests/ai-build-kit/run-tests.sh`.

## B. Substrate (`aitask fuel trim-actions-minutes`)

1. Copy the same two files as Ops (Substrate's copies also match `46daa92`).
2. Apply this change to `.github/workflows/check.yml`:

```diff
@@ -10,8 +10,12 @@
 
 name: check
 
+# Runs on pull requests and on pushes to main only. A push to a branch with an
+# open pull request already runs the pull_request copy; also running on push
+# billed every check twice. A branch is checked once it has a pull request.
 on:
   push:
+    branches: [main]
   pull_request:
 
 concurrency:
@@ -59,11 +63,15 @@
   test:
     # About 22 test files run against the live DEV Supabase project
     # (vitest.global-setup.ts loads .env.development.local locally). Without
-    # credentials 16 of them fail, so this job runs only once the three secrets
-    # below exist (Settings → Secrets and variables → Actions). Until then it
-    # passes with a notice instead of going red for the wrong reason.
+    # credentials 16 of them fail, so this job starts only when the repository
+    # variable DEV_SUPABASE_TESTS is "true" (Settings → Secrets and variables →
+    # Actions → Variables). Turn it on after adding the three secrets below. A
+    # job's start condition cannot read secrets, so the variable stands in for
+    # them; while it is off the job shows as skipped and bills nothing. If it is
+    # on but a secret is missing, the job fails instead of passing.
     # Caveats when enabled: substrate-dev auto-pauses after ~1 week idle, and
     # CI runs can overlap Ray's local runs against the same dev DB.
+    if: vars.DEV_SUPABASE_TESTS == 'true'
     runs-on: ubuntu-latest
     timeout-minutes: 15
     env:
@@ -73,18 +81,14 @@
     steps:
       - name: Check for dev Supabase secrets
         run: |
-          if [ -z "$NEXT_PUBLIC_SUPABASE_URL" ] || [ -z "$SUPABASE_SERVICE_ROLE_KEY" ]; then
-            echo "::notice title=Tests skipped::DEV_SUPABASE_* secrets are not set, so the Vitest suite did not run in CI. Run npm test locally."
-            echo "SKIP=1" >> "$GITHUB_ENV"
+          if [ -z "$NEXT_PUBLIC_SUPABASE_URL" ] || [ -z "$NEXT_PUBLIC_SUPABASE_ANON_KEY" ] || [ -z "$SUPABASE_SERVICE_ROLE_KEY" ]; then
+            echo "::error title=Missing secrets::DEV_SUPABASE_TESTS is true but a DEV_SUPABASE_* secret is not set."
+            exit 1
           fi
       - uses: actions/checkout@v4
-        if: env.SKIP != '1'
       - uses: actions/setup-node@v4
-        if: env.SKIP != '1'
         with:
           node-version: 22
           cache: npm
-      - if: env.SKIP != '1'
-        run: npm ci --legacy-peer-deps --no-audit --no-fund
-      - if: env.SKIP != '1'
-        run: npm test
+      - run: npm ci --legacy-peer-deps --no-audit --no-fund
+      - run: npm test
```

3. Leave the repository variable `DEV_SUPABASE_TESTS` unset for now. When you add the three
   `DEV_SUPABASE_*` secrets, set it to `true` (Settings → Secrets and variables → Actions →
   Variables). If you set it without the secrets, the job fails, so you notice.
4. `test` is not one of the checks `main` requires (those are `owner-signoff`, `typecheck` and
   `kit-tests`), so a skipped `test` blocks nothing.

## Checking it worked (each project, after merge)

On any open pull request:

1. Post an ordinary comment. In the Actions tab, `signoff-guard` shows a run whose
   `evaluate` job is **skipped**, with no billed time.
2. Post `/signoff <commit>` as usual. `evaluate` runs and `owner-signoff` updates.
3. Edit that comment, or delete it. `evaluate` runs again. On a pull request that changes
   sign-off paths, deleting your only sign-off turns `owner-signoff` red.

Substrate only: push to a pull request branch. `check` runs once, for the pull request event,
not twice, and `test` shows as skipped.

## What makes this safe

- The sign-off script is unchanged and still reads every comment from GitHub. Only the
  decision *whether to start the job* changed, and a comment that never mentions `/signoff`
  cannot change the script's result.
- GitHub's `contains()` ignores capital letters, so the filter also catches `/SignOff` and
  the `/sign-off` typos the script treats as a revoke. `tests/run-tests.sh` checks this
  against the script's own command pattern, and checks that edits and deletes still trigger.
- The script deletes carriage returns (an invisible line-ending character) before reading a
  command, so a comment containing one also starts the job. None of a week's ~255 comments in
  Substrate and Ops had one, so this costs nothing in practice.
- Only runs that evaluate share a pull request's concurrency group (the queue GitHub keeps
  per pull request, where a newer waiting run replaces an older one). An ordinary comment's
  skipped run gets a group of its own, so it can never replace a waiting re-evaluation, for
  example one that would apply a `/signoff revoke`. The same test checks this.
- Re-running sign-off by hand: edit a comment that mentions `/signoff`, or close and reopen
  the pull request. Editing any other comment no longer re-runs it.
