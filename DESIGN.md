# caxus design notes

These design notes explain why caxus keeps its zip slip report sorted, small and free of runtime dependencies.

Goal: zip slip for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The central directory at the end of a zip is the authoritative index, so this case is handled explicitly.
