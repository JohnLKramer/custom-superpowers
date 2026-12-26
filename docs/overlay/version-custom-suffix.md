# Overlay: fork version suffix

Reapply by hand if a rebase onto upstream conflicts.

- `scripts/bump-version.sh`: add the `--custom` flag, the `cmd_custom` function above `# --- main ---`, its `case` arm and usage lines, and change the error text to `expected X.Y.Z or X.Y.Z-N`. `cmd_custom` reads the first declared manifest, requires `X.Y.Z` or `X.Y.Z-N`, and calls `cmd_bump` with `N+1` (`-1` when there is no suffix).
- `tests/version-bump/test-bump-version.sh`: add the `custom_repo` and `drift_repo` cases before the final `echo`.
- `skills/customizing-superpowers/SKILL.md`: Track 1 step 4 (the bump), the renumbered steps 5 to 7, the "Forgetting the version bump" mistake, and the version bump in the quick-reference row.
- Version fields in the 12 manifests listed in `.version-bump.json`: after an upstream merge take upstream's `X.Y.Z`, then run `bash scripts/bump-version.sh --custom`.
