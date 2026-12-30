# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Keep owned Kubernetes client cleanup running when a caller cancels `aclose()`; cancellation is
  re-raised after active lookups drain and the client closes.
- Replace sibling-workspace installation steps with package-source guidance and remove the
  implementation file inventory from the architecture guide.
- Link directly to the Orbit Gateway deployment guide from standalone checkouts.
- Clarify that the Go process-plugin adapter requires a compatible host supplied by the application;
  the current Core package and `orbit-discovery[process]` bridge do not provide process supervision.
