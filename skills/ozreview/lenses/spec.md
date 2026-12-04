# Lens: spec

Check the change against what was asked: the PR body, the linked issues and any spec you were given. No spec: report "no spec" and stop.

Report, quoting the spec line for each:

1. **Missing or partial**: a requirement with no implementation, or only part of one.
2. **Built wrong**: a requirement that looks done, but the code does something else. Check it against the code's behaviour, not the PR's description.
3. **Scope creep**: behaviour in the diff that nothing asked for. Say whether it is needed and whether it is safe.
4. **Wrong premise**: the spec asks to fix something that is not broken, or already fixed. Show the evidence.

Acceptance criteria are checked one by one, each marked met or not with `file:line`.
