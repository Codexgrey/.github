<!--
Title: say what the change does, in the imperative. "Cache pip downloads in CI", not "Updates".
Delete any section that doesn't apply, along with its comment. Comments like this one don't show in the pull request.
-->

## What and why

<!--
One or two sentences: the problem, and how this change answers it.
Write "Closes #123" to close an issue when this merges.
-->

## What changed

<!-- What a reviewer should know, one line each. Skip anything the diff already makes plain. -->

-

## How I tested it

<!-- The commands you ran and what you saw, or the steps a reviewer can follow to see it work. -->

-

## Screenshots

<!-- Before and after, or a short recording. Delete this section if nothing on screen changed. -->

## Deploy and rollback

<!--
New environment variables or secrets (names only, never values), migrations, infrastructure changes,
the order things have to ship in, and how to undo it.
Delete this section if it merges and deploys like any other change.
-->

## Checklist

- [ ] Lint and tests pass, locally and in CI
- [ ] No secrets, tokens, keys or personal data in the diff or the commits
- [ ] Any new dependency is needed, maintained and pinned in the lockfile
- [ ] Nothing breaks for current users, or the breaking change is spelled out above
- [ ] The README and docs match the new behaviour
- [ ] I read the whole diff myself before asking for a review
