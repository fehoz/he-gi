# cewah design notes

These design notes explain why cewah keeps its rotate watch report sorted, small and free of runtime dependencies.

Scope: rotate watch for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
