# wafem design notes

These design notes explain why wafem keeps its link summary report sorted, small and free of runtime dependencies.

Goal: link summary for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
