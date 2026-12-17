# nunor design notes

These design notes explain why nunor keeps its type scan report sorted, small and free of runtime dependencies.

Goal: type scan for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers sniff content and may ignore a declared type unless nosniff is set, so this case is handled explicitly.
