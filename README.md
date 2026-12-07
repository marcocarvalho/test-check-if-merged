# test-check-if-merged

Dummy repo to test `CareMessagePlatform/check-if-merged@v3-beta` by hand.

Branches: `master` (default, PR target) and `staging` (destination branch of the action).

## Optional: make the check block PRs

Settings → Branches → add a rule for `master` → "Require status checks to pass" → pick `check-if-merged`.

## Scenario 1: merge to staging turns the PR green

```bash
git checkout -b feature-1 master
echo "feature 1" >> app.txt && git commit -am "feature 1"
git push -u origin feature-1
```

Open a PR `feature-1` → `master`. Expected: `check-if-merged` fails with `... is not merged to staging`.

```bash
git checkout staging && git pull
git merge --no-ff feature-1 -m "Merge feature-1 into staging"
git push
```

Expected:
- The `staging` run prints `Re-run: <sha> (feature-1) is merged to staging, re-running its failed check`.
- The failed `feature-1` run gets a second attempt, which passes.
- The PR check turns green without re-running it by hand.

## Scenario 2: unmerged branches stay red

```bash
git checkout -b feature-2 master
echo "feature 2" >> app.txt && git commit -am "feature 2"
git push -u origin feature-2
```

Then push something unrelated to `staging` (or merge another branch). Expected: the `staging` run does not re-run `feature-2`; its check stays red.

## Scenario 3: only the latest run of a branch counts

Push a second commit to `feature-2`, then merge only the *first* commit to staging
(`git merge <first-sha>`). Expected: nothing is re-run, because the branch's latest commit is still not in staging.

## Scenario 4: fast-forward merge

```bash
git checkout -b feature-3 staging
echo "feature 3" >> app.txt && git commit -am "feature 3"
git push -u origin feature-3        # fails: not merged yet
git checkout staging && git merge --ff-only feature-3 && git push
```

Expected: `feature-3` re-run passes (its commit is now staging's head).

## Squash merges do not count

Squash-merging to staging creates a new commit, so the branch commit is never in staging's history and the check stays red (same as v2).
