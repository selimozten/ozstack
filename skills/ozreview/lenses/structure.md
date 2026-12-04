# Lens: structure

Find where the change leaves the code harder to read or change than it needs to, with the same behaviour. Be ambitious: look for the move that makes whole branches, helpers or layers disappear, not only for local cleanups. A repo's documented standard wins over this file.

## Flag

- **A missed simplification**: a reframing that deletes complexity instead of moving it. A refactor that moves the same concepts around is not one.
- **Spaghetti**: new special-case conditionals, one-off flags or modes added to a busy or unrelated flow. Push the case into its own function, type or module.
- **Wrong home**: feature logic in a shared path, details leaking through an API, a bespoke helper where the codebase has one.
- **Thin layers**: wrappers, pass-through functions or one-implementation interfaces that add a hop and no clarity.
- **Blurred contracts**: casts, `any`, needless optionality or silent fallbacks that hide the real invariant. Make the boundary explicit.
- **Size**: a file pushed from under 1000 lines to over 1000. Ask for the split first unless the reason is strong.
- **State**: related updates that can be half-applied; independent work serialized for no reason.

## Smells

Use as labelled judgment calls ("possible feature envy"), never as violations:

- **mysterious name**: rename; no honest name means the design is unclear.
- **duplicated code**: the same shape in two hunks or files; extract it.
- **feature envy**: a function using another type's data more than its own; move it there.
- **data clump**: the same fields travel together; make them one type.
- **primitive obsession**: a string or number standing for a domain concept; give it a type.
- **repeated switch**: the same branch on the same type in several places; one map or one dispatch.
- **shotgun surgery**: one logical change scattered over many files; gather what changes together.
- **divergent change**: one file edited for unrelated reasons; split it.
- **speculative generality**: hooks, parameters or layers for needs nobody has; inline them.
- **middle man**: a type that only delegates; call the target.

## Rules

Fewer, high-conviction findings over many small ones. Say plainly when the change makes the code messier.
