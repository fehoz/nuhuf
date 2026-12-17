# nuhuf design notes

These design notes explain why nuhuf keeps its srv diff report sorted, small and free of runtime dependencies.

Goals: srv diff for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- CIDR blocks with host bits set are accepted by some tools and rejected by others, so the parser treats that case explicitly.
