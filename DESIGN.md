# mubik design notes

These design notes explain why mubik keeps its pin scan report sorted, small and free of runtime dependencies.

Goal: pin scan for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Fallback chains decide what a user sees when a translation is missing, so this case is handled explicitly.
