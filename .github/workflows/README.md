# The shared review workflows

Claude's code review and security audit of a pull request, as two reusable workflows. A caller stays thin — its
triggers, its permissions and its own review rules — and everything else lives here, so changing the review
everywhere is one pull request.

The rules below are observed behaviour, not advice from documentation, and several are the opposite of what you
would expect.

## The workflows

| File | What it is |
| --- | --- |
| `code-review.yml` | Code review of a pull request's diff. |
| `security-review.yml` | Full security audit of a pull request, following `cloudflare/security-audit-skill`. |

Both are `on: workflow_call` only. Neither runs on a pull request here.

## Calling them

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
      checks: read
      actions: read
      id-token: write
    uses: Trifecta-Technology-Services/github-actions/.github/workflows/security-review.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

`code-review.yml` is called the same way, without `actions: read`.

The concurrency group has to be in the caller: a called workflow's own concurrency would not cancel the run it
belongs to.

Name the secret rather than using `secrets: inherit`, which only reaches a workflow in the same organisation or
enterprise.

A caller also needs:

- the Claude GitHub App installed on it, and its own `CLAUDE_CODE_OAUTH_TOKEN` secret — a caller cannot pass a
  secret it does not have;
- `.github/code-review/review-instructions.txt` — what the repository is, which documents hold its rules, what
  to check in it;
- `.github/security-review/scan-instructions.txt` — what it is, who can attack it, what to look for and what to
  leave out.

Both instruction files are read from the base branch, so a pull request is never reviewed under rules it changed
itself.

## Pin to `@main`, never to a tag or a SHA

`claude-code-action` refuses to start when the workflow file driving it differs from the copy on its own default
branch, and that covers the caller and this called workflow both. `@main` satisfies it by construction, because
the content at that ref *is* the default branch's content. A tag or a SHA that lags the default branch is
untested and may be refused. This is the one place where the usual advice — pin by SHA — is the wrong advice.

Two consequences worth knowing before they surprise you:

- **A pull request that edits a caller gets no review of itself.** Both review checks on it go red, with a
  message blaming default-branch validation. That is expected, not a fault in the change. Once it has merged,
  re-run the failed job: the branch head now matches the default branch, so the action runs and posts a real
  review without needing another pull request.
- **A pull request here that changes either workflow leaves every caller unreviewed until it merges.**

## A new permission goes into the callers first

A called workflow cannot exceed its caller's permissions, and one that asks for more than the caller grants ends
in a `startup_failure` — no jobs, no check runs, no log. So when these workflows need a new permission, every
caller grants it first and these files ask for it second. Granting one in a caller alone is safe: it only widens
the cap. The other order stops the review starting in every caller that has not caught up, with nothing in the
log to say why.

## A review that did not run must go red, not green

Two mechanisms turn a review that never happened into a passing check.

**A refused action exits successfully**, leaving the step green having reviewed nothing. Both workflows
therefore end in a gate step that fails when the action produced no conclusion, and says why. That gate belongs
here, never in a caller: a caller cannot see the action's outputs, and a gate left out of one turns a silent
skip into a pass with nothing to notice it. Same for every allow and deny rule — keep them where the work is.

**A job skipped by its own `if` publishes a check too**, with conclusion `skipped`, which GitHub counts as
satisfied. A condition on a job is not a way to refuse a pull request; it is a way to let one through quietly.
Both jobs carry one anyway, for pull requests from forks, which get none of the caller's secrets and so have no
token to review with. **A fork's pull request is unreviewed — review it by hand.** That clause can live here
because `github.repository` inside a called workflow is the *caller's* repository.

`if: ${{ !cancelled() }}` on a reporting step is what lets it run after a failed step and explain the failure.

## `outcome` and `outputs.conclusion` answer different questions

- `steps.<id>.outcome` — did the step run at all? `success` even when the action refused to start.
- `steps.<id>.outputs.conclusion` — did Claude actually run? Empty when it did not.

A gate needs both, or it reports the wrong reason: a failure in an earlier step of the job is a different
message from a validation refusal.

## A permission rule may not contain a comma

`--allowedTools` and `--disallowedTools` take a "Comma or space-separated list of tool names", and the split
happens before the rules are parsed. So

```
Bash(gh pr view 42 --json title,body,baseRefName)
```

becomes four fragments — `Bash(gh pr view 42 --json title`, `body`, `baseRefName)` — and the rule never matches
anything. Nothing warns you: the command is refused at review time, or, worse, a *deny* rule written that way
silently stops denying. Write rules that need no comma; `code-review.yml` asks for `gh pr view <PR>`, which
prints the title and body, rather than a `--json` field list, for this reason. To check a change to either list,
split the value on commas and make sure every fragment has balanced parentheses.

## Check names

A called job's check is named `<the caller's job name> / <the called job's name>`:

- `Security Review / Audit`
- `Claude Code Review / Review`

Those are the contexts to require in branch protection. Neither workflow's own `name:` reaches the check. Before
requiring one, read the skipped-check trap above: on the pull requests that skip these jobs, a required check
would be satisfied without anything having been reviewed.

## If you copy these files instead of calling them

Keep them byte-identical and make a change here a change there — and remember the pull request that brings a
new copy gets no review of itself. To compare, from a checkout of this repository:

```bash
copies=<owner/name of the repository holding copies>
for file in security-review.yml code-review.yml; do
  gh api "repos/$copies/contents/.github/workflows/$file" --jq .content | base64 -d \
    | cmp - ".github/workflows/$file" && echo "$file: in step"
done
```

Exclude those paths from Dependabot where the copies live, so the pinned actions in them change here first.

## One more thing

`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS: "1"` is set in both workflows. A background subagent that outlives
Claude's turn is killed, which looks like an audit stalling part-way through.
