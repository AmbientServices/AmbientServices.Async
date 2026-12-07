# AmbientServices.Async

## Branches and CI

- **CI is a backstop, not how we test** (James, 2026-12-05). Local testing is free; GitHub Actions minutes are expensive. Every change is tested locally
  before it is committed; CI exists to catch what someone missed, never to find out whether a change works. Never push to see what CI says, and never
  rerun CI to get a pass.
- **Work lands on `ready`, not `master`.** Commit (or merge a branch or pull request) into `ready`, which runs no CI. A pull request targets `ready`;
  pull requests run no CI at all.
- **`master` follows `ready`, through a pull request**, because the `protect-master` ruleset takes no direct push. From time to time `ready` is promoted: merge
  `origin/master` into `ready` (master gains only CI's badge commits between promotions), push `ready`, open a pull request from `ready` to `master` and merge it
  (a merge commit), then fast-forward `ready` to `master` so both hold that merge. That merge is the one CI run for everything promoted, and it publishes a
  release to nuget.org, as every push to `master` does: promote when a release is wanted. The repository deletes a pull request's branch when it
  is merged, so the merge deletes `ready` on GitHub: push it again at once (that fast-forward does it), before anything else targets it.
- **A patch needed right away** may go to `master` through its own pull request; merge `master` back into `ready` in the same session, so the two never
  diverge.
- When master's CI is red, the rule above still holds: the next change to master fixes it or reverts what broke it, landed through `ready` or as a patch.
