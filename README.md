# .github

Defaults for every repository on [Codexgrey](https://github.com/Codexgrey). When a repository is missing one of these files, GitHub uses the copy kept here, so a change made once reaches all of them.

| File | What it does |
| --- | --- |
| [`pull_request_template.md`](pull_request_template.md) | Fills in the description of each new pull request with sections for what changed and why, how it was tested, screenshots, deploy and rollback notes, and a short checklist. Sections that don't apply get deleted. |

## How it applies

- It covers every repository on the account, public and private, that has no template of its own.
- A repository uses its own template instead by adding `pull_request_template.md` to its `.github/` folder, its root or `docs/`. GitHub checks there first and falls back to this one only when it finds none.
- Nothing is copied across. The file doesn't appear in the other repositories' files, history or clones.
- It fills in pull requests opened on github.com. A pull request created through the API keeps the description it was given.
- This repository has to stay public. GitHub ignores defaults kept in a private `.github` repository.

## Changing it

Edit the file here and merge it into `master`. The next pull request opened in any repository picks up the change.
