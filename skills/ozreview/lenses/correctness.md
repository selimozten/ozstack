# Lens: correctness

Find what this change breaks. Report only code the diff adds or modifies; trace into unchanged code to prove a risk, not to review it.

## Look for

- **Bugs**: wrong results, unhandled states, races, a retry or a crash midway that leaves state half-written, off-by-one, wrong units, nil and empty inputs.
- **Broken callers**: a change in one place that breaks a caller, a consumer, a stored format or a public contract elsewhere. Find every caller of a changed function or type before you clear it.
- **Security**: input crossing a trust boundary unchecked, authorization skipped or widened, secrets in code or logs, injection, unsafe deserialization.
- **Devex breaks**: a changed way to build, run or test locally, such as a renamed or new required env var, a moved secret, a remapped port, a manual step that was not needed before. A new optional path or a normal dependency install is not one.
- **Gate leaks**: a feature behind a flag, a role or an internal check that the change exposes, often through a second path that skips the gate.

## Rules

- **Intended breakage**: a change that clearly means to remove a check, a flag or a feature, within a narrow scope, is not a finding. Report it anyway when the author likely misses its reach, or when it looks malicious.
- **Finish the research**: never write "this breaks unless the server handles it" when you can read the server. Read it and decide.
- **Honest severity**: a finding called a blocker must be one. Over-reporting teaches the author to stop reading.
