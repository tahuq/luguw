# luguw design notes

These design notes explain why luguw keeps its c14n map report sorted, small and free of runtime dependencies.

Goal: c14n map for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Namespace prefixes are arbitrary; only the URI identifies the namespace, so this case is handled explicitly.
