# AmbientServices.Async

## Branches and CI

- **CI is a backstop, not how we test** (James, 2026-12-05). Local testing is free; GitHub Actions minutes are expensive. Every change is tested locally
  before it is committed; CI exists to catch what someone missed, never to find out whether a change works. Never push to see what CI says, and never
  rerun CI to get a pass.
- **Work lands on `ready`, not `main`.** Commit (or merge a branch or pull request) into `ready`, which runs no CI. A pull request targets `ready`;
  pull requests run no CI at all.
- **`main` follows `ready`.** From time to time `ready` is promoted: merge `origin/main` into `ready` (main gains only CI's badge commits between
  promotions), push `ready`, then fast-forward `main` to it (`git push origin ready:main`). That push is the one CI run for everything promoted, and it
  publishes a release to nuget.org, as every push to `main` does: promote when a release is wanted. The `protect-main` ruleset blocks deleting or
  force-pushing `main` but takes a direct push, so a push to `main` is a release: only a promotion or a patch goes there. `protect-ready` blocks deleting
  or force-pushing `ready`.
- **A patch needed right away** may go straight to `main`; merge `main` back into `ready` in the same session, so the two never diverge in anything but
  the badge.
- When main's CI is red, the rule above still holds: the next change to main fixes it or reverts what broke it, landed through `ready` or as a patch.
