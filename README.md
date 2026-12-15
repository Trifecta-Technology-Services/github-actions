# github-actions

Shared GitHub Actions workflows: Claude's code review and security review of a pull request, and Claude's answer to
an `@claude` mention, held once here and called from every repository that runs them. This repository is public, so
any repository can call them, public or private, in any account or organisation.

| Workflow | What it does |
| --- | --- |
| [`code-review.yml`](.github/workflows/code-review.yml) | Code review of a pull request by `claude[bot]`. It reads whole files and their callers, not just the diff, and posts one inline comment per finding plus a summary. |
| [`security-review.yml`](.github/workflows/security-review.yml) | Security and privacy audit of a pull request, following Cloudflare's [security-audit-skill](https://github.com/cloudflare/security-audit-skill) at a pinned commit. It runs after the repository's other checks and doesn't repeat what the code review already posted. |
| [`mention.yml`](.github/workflows/mention.yml) | Answers `@claude` in an issue, a pull request comment or a review, by `claude[bot]`: Claude replies, and pushes a fix to the pull request's branch when asked. |

All three are `on: workflow_call` only and never run on this repository's own pull requests. Each file's
header comment is the full description of what it does, what it needs and when its check goes red.

## Calling a review

A caller is a short workflow in the repository under review. It sets the triggers, the concurrency group and the
calling job's permissions, and nothing else:

```yaml
name: Security Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

concurrency:
  group: security-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  security-review:
    name: Security Review
    permissions:
      contents: read
      pull-requests: read
      issues: read
      actions: read
      id-token: write
    uses: Trifecta-Technology-Services/github-actions/.github/workflows/security-review.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

For the code review, call `code-review.yml` the same way, without `actions: read`, and name the calling job
`Claude Code Review`.

The calling repository also needs:

- the [Claude GitHub App](https://github.com/apps/claude) installed, and a `CLAUDE_CODE_OAUTH_TOKEN` secret;
- `.github/code-review/review-instructions.txt`: what the repository is, which documents hold its rules and what
  to check;
- `.github/security-review/scan-instructions.txt`: what the repository is, who could attack it, what to look for
  and what to leave out.

Both reviews read these instruction files from the pull request's base branch, so a pull request can't change the
rules it is reviewed under.

## Calling the mention workflow

Without it, an `@claude` mention gets a 👀 from the Claude GitHub App, which reacts to every mention itself, and
nothing else. The caller is `.github/workflows/claude.yml`:

```yaml
name: Claude Mention

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]
  pull_request_review:
    types: [submitted]

jobs:
  mention:
    name: Claude Mention
    permissions:
      contents: read
      pull-requests: read
      issues: read
      actions: read
      id-token: write
    uses: Trifecta-Technology-Services/github-actions/.github/workflows/mention.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

It needs the App and the secret, but no instructions file. Give the calling job no `if`: the mention check is on the
called job's steps, so a review that doesn't mention `@claude` passes quietly instead of adding a "Skipped" check.
Give it no concurrency group either: bot review comments arrive in bursts, and each would cancel a waiting mention
run in the same group. In a private repository the called job lets the action fetch with the caller's token; a
public one needs nothing extra. It only takes effect once merged: top-level comments and issues run the default
branch's caller.

The review rules, the pinned action and skill SHAs, the audit budget and the gates all live here, so changing the
review everywhere takes one pull request in this repository.

### Things a caller must get right

- **Pin to `@main`.** `claude-code-action` won't start unless the workflow files driving it match the default
  branch. A cross-repository callee at `@main` passes that check by construction. A tag or SHA that lags `main`
  could be refused. Here, unlike most places, a SHA pin is the wrong choice.
- **Grant every permission listed above on the calling job.** A called workflow can't exceed its caller's
  permissions. If the caller grants too little, the run ends in a `startup_failure` with no jobs, no checks and no
  log — nothing to read, and nothing that looks like a failed review.
- **A new permission reaches the callers first.** When these workflows start asking for one, every caller grants
  it before this repository asks. Granting one in a caller early is safe: it only widens the cap. The other order
  stops the review starting in every caller that hasn't caught up, with no log to say why.
- **Require the right checks.** A called job's check is named `<caller job name> / <called job name>`, so branch
  protection should require `Security Review / Audit` and `Claude Code Review / Review`.

### What doesn't get reviewed

- **Pull requests from forks.** A fork's pull request gets none of the caller's secrets, so the job is skipped.
  GitHub counts a skipped check as passing, so the check shows green. Review these by hand.
- **Drafts.** They are reviewed once they're marked ready.
- **Pull requests opened by someone who can't push to the repository.** A first job, `Author access`, asks the
  repository for the author's permission, and the review runs only for admin, maintain or write. Anyone else's
  pull request is skipped even when a person pushes to it: a stranger's, or a bot's such as Dependabot's. The
  review reads the description, which such an author wrote. Like a fork's, the skipped check shows green, and the
  `Author access` job leaves a notice on the run. Review these by hand.
- **Runs started by Dependabot.** These runs get only Dependabot's secrets, so there is no token to review with.
- **A pull request that changes a review workflow**, here or in a caller. The action refuses to run until the
  change is on the default branch. The check goes red, not silently green, so the gap is visible. Once it has
  merged, re-run the failed job: the branch head now matches the default branch, so the review runs and posts for
  real without another pull request.

## Changing the workflows

- **Every skipped review must still fail.** When `claude-code-action` refuses to run, it exits successfully. Both
  reviews end with a gate step that turns an empty `steps.<id>.outputs.conclusion` into a red check. Keep that
  gate, and every allow and deny rule, in these files rather than in a caller, where they would be easy to leave
  out. `mention.yml` has no gate on purpose: the action skips a mention from someone without write access, and
  that is not a failure.
- **Keep the plugin list complete.** Each workflow's `--settings` turns off the plugins the calling repositories'
  `.claude/settings.json` files enable, so their hooks don't run next to the job's tokens. When a caller enables a
  new plugin, add it to every workflow that caller runs.
- **`outcome` and `outputs.conclusion` mean different things.** `steps.<id>.outcome` says whether the step ran.
  It is `success` even when the action skipped. `outputs.conclusion` is empty when Claude never ran. The gate
  needs both to give the right reason.
- **Don't put a comma in a permission rule.** `--allowedTools` and `--disallowedTools` are split on commas before
  the rules are parsed. A rule like `Bash(gh api repos/o/r/pulls/42 --jq .title,.body)` breaks into fragments that
  never match. An allow rule written that way blocks the command. A deny rule written that way stops denying. To
  check a change, split each list on commas and make sure every fragment has balanced parentheses.
- **Read a pull request with `gh api`, not `gh pr view`.** The default view, and `--comments`, ask GraphQL for
  `statusCheckRollup`, which spans check runs and commit statuses: that needs both `checks: read` and
  `statuses: read`, and no caller grants either. REST avoids it, carries the title and body in one call, and
  takes `--paginate`, so a pull request with many comments is read in full. Each call is allowed as an exact
  rule with no wildcard, because gh's `--jq` filter is gojq and would read the job's environment.
- **Gate on the repository's permission, not on `author_association`.** In an event payload GitHub reports an
  organization member whose membership is private as `CONTRIBUTOR`, not `MEMBER`. Gating the reviews on it
  (14/12/2026) skipped every pull request such a member opened, and the skipped checks read green. The
  workflows ask `repos/{repo}/collaborators/{login}/permission` instead, which counts access however it was given,
  and admit admin, maintain or write. The reviews' `Author access` job asks it for the author and for everyone who
  has commented, and lists those who can push as the only people whose comments the review reads. `mention.yml`
  asks it for the mention's author, the thread's author and the commenters. A failed lookup fails the job, so the
  run reads red rather than green.
- **`github.repository` is the caller's repository.** Inside a called workflow, `github.repository` names the
  repository under review, not this one. The fork condition and `actions/checkout` both rely on that.
- **Keep `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS: "1"`.** A background subagent still running when Claude's turn
  ends is killed, which looks like the audit stalling part-way.
- **Merging a change is what tests it.** A pull request here that changes either review can't run that review on
  itself. Every caller gets the change as soon as it lands on `main`.
- **Update the security skill by hand.** `SKILL_SHA` in `security-review.yml` pins Cloudflare's skill. Read the
  skill's changes before you move the pin, because they change how every pull request is reviewed.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The workflows may be used, changed and redistributed under those terms, by anyone, including commercially. The
Trifecta name is not part of that: section 6 grants no trademark rights, so a copy carries its own name.
