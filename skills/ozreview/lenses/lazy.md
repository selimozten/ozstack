# Lens: lazy

Ask of every piece the diff adds: does it need to exist, at this size? Read `~/.ozstack/standards/engineering.md` section 3 and `~/.ozstack/standards/signal.md` in full first.

## For each added function, type, file, dependency, config or test

Climb the ladder and stop at the first rung that holds:

1. Nothing needs it today: delete it.
2. The codebase already has it: reuse that.
3. The standard library or the platform does it.
4. An installed dependency does it; a new dependency for a few lines is a finding.
5. It can be one line, or far fewer lines.

Report the rung it should have stopped at and the shorter version. Also flag:

- an abstraction with one call site, a factory for one product, config for a value that never changes;
- scaffolding for later;
- comments, docs and tests that are noise as `signal.md` defines them;
- a fix at the symptom where one fix at the shared cause covers every caller.

## Never flag

Input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility, and anything the spec asks for. A shorter version that skips the cause is not lazier, it is a second bug.
