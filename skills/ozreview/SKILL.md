---
name: ozreview
description: Reviews one or more PRs, or the current branch, through four independent lenses (correctness, structure, spec, lazy) and reports verified findings by severity. Use when asked to review a PR, a group of PRs or a branch.
disable-model-invocation: true
---

# OZ review

Four fresh reviewers read the same change through different lenses; you verify what they find and report it. A **lens** is one file that tells a reviewer what to look for. A **finding** is a defect with a `file:line`, a scenario and a fix. The output is one report per target.

| lens | asks |
|---|---|
| [correctness](lenses/correctness.md) | does it break anything: behaviour, callers, security, devex, feature gates? |
| [structure](lenses/structure.md) | does it leave the code harder to change than it needs to? |
| [spec](lenses/spec.md) | does it do what was asked, all of it, and nothing else? |
| [lazy](lenses/lazy.md) | does every added piece need to exist, at this size? |

## 1. Scope

Take what the user named: PR numbers or URLs, or the current branch. For each PR, `gh pr view <n> --json number,title,body,baseRefName,headRefOid,files,closingIssuesReferences,url`. Review committed state at the head SHA: `gh pr checkout` in a worktree, or the branch as it is. The diff is `git diff <base>...<head>`.

Done when each target has a base, a head SHA and a non-empty diff. A bad ref or an empty diff stops here.

## 2. Context

Gather once per target, for every lens:

- **Spec**: the PR body, the issues it closes or names (`gh issue view`), and a spec or plan file the PR or the user points to. None found: the spec lens reports "no spec" and skips. Do not ask.
- **Standards**: the repo's `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or coding standards file. A repo standard wins over every lens.
- **Intent**: two or three sentences, in your words, on what the change is for.

Do not read the PR's review comments yet.

## 3. Run the lenses

Start one fresh subagent per lens, all in parallel. Each gets: the target, the head SHA, the diff command, the context from step 2, and the absolute path of its lens file (`~/.ozstack/skills/ozreview/lenses/<lens>.md`) to read in full. Tell each to read the changed files in full and trace callers before it reports, and to stay read-only.

Several PRs: one set of four per PR, at most three PRs at a time. Where subagents are not available, run the lenses one after another and finish each before you read the next lens file.

Each lens returns findings as: severity, `file:line`, the failing scenario or the cost, the fix. Or "none found".

Done when every lens has reported for every target.

## 4. Verify and merge

Check every finding in the source yourself. Drop what you cannot reproduce or trace; a finding with "if X, then" that you can check is checked, not reported. Merge duplicates and tag each finding with the lenses that raised it: two lenses on one line raise its confidence.

Then read the PR's discussion (`gh pr view --comments`, `gh api repos/{owner}/{repo}/pulls/<n>/comments`). Add a valid finding you missed, marked with who raised it. Skip what is already fixed on the head SHA.

Severity:

- **blocker**: wrong behaviour, data loss, a security hole, a broken caller or build, a leaked gated feature.
- **major**: a structural regression, a missing requirement, code that should not exist.
- **minor**: a real cost that can wait.

No nits when a blocker or a major is open. Never raise a severity to be heard.

Done when every kept finding is traced in the source and carries its lenses and severity.

## 5. Report

One report per target, findings first:

```
## <repo>#<n>: <title>  (head <sha7>)
<intent, one line>

### blocker
1. file:line [correctness, structure]: <scenario>. Fix: <fix>.
### major
### minor

Spec: <met | gaps listed above | no spec>
VERDICT: approve | changes | reject
```

Several targets: the reports, then one line per PR with its verdict.

The report stays local. Post to a PR only when the user says so, as the inline comments they approve.

Done when every target has a report ending on its verdict.
