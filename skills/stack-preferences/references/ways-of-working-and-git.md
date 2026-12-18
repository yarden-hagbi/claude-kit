# Ways of working and git

## Preferences

- **`main` is protected:** nobody pushes to it directly, the owner included. Every change goes through a PR, even solo, so it has one place for its checks, its description and its review.
- **Merging:** squash only, so `main` has one commit per PR and a revert is one click.
- **Approval:** commit, push and open PRs freely on any branch that isn't `main`. A PR can open at any point, as a draft while its work isn't finished. Merging waits for the user's approval of that PR, unless they approved it in advance.
- **Branch and PR names:** when the work has a ticket or a task number, both start with it, so the work can be traced back to its task.
- **PR size:** one thing that can be reviewed and reverted on its own. Work that needs more is split before building, not after.
- **Commit messages:** no fixed format and no `feat:` or `fix:` prefixes. A clear imperative subject, and a body when the change doesn't explain itself.
- **Roadmap and decisions:** in Notion, a page per project. Planning stays out of the repo, so it can change without a PR and stays private if the repo is public. The README links to the roadmap and the other essential documents, so whoever opens the repo can find them.

## A new GitHub repo

The rules above are enforced by the repo's settings, not by memory. Set them up when the repo is created, before the first PR:

- Private. Making it public later is easy; taking back what was exposed isn't.
- A ruleset on `main` that requires a PR and allows only squash. 0 required approvals, since you can't approve your own PR, and nobody on the bypass list, or it won't apply to the owner.
  *Private repo* → whether the ruleset is enforced depends on the GitHub plan. Check, and say so if it isn't.
- Squash is also the only merge method in the repo's settings, with the PR's title and description as the commit message. Otherwise the branch's work-in-progress commits end up in `main`'s history.
- Branches are deleted on merge.
