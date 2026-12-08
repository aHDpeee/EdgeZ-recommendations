# Archived: EdgeZ Recommendations

The active recommendations catalog has moved to [EdgeZ-catalog/recommendations.json](https://github.com/aHDpeee/EdgeZ-catalog/blob/main/recommendations.json).

This repository retains its original index for historical compatibility. Do not update it.

# EdgeZ Recommendations & Inspiration

Independent software and design references curated for EdgeZ. This is informational content, not the plugin directory, an installer, a security endorsement, or a record of anyone's installed applications.

## Updating

Edit `index.json` and increment `revision` for every change, including formatting. Keep `format` at 1. Do not reuse a revision or publish a lower revision. EdgeZ reads both groups from this file, retains the last valid snapshot locally and has a bundled fallback for offline use.

- `inspiration`: name, description, inspiration and official HTTPS URL.
- `openSource`: name, description, Android package ID, canonical GitHub repository, pinned icon repository/revision/path/SHA-256, optional reviewed download page (null for repository releases).
- Keep descriptions plain text and entries unique within each group. Maximum 128 editorial references, 64 open-source entries and 128 KiB for the file. Verify official links before committing. Do not include private data, tracking links, APKs, secrets or executable code.
- GitHub verification of open-source entries and icon integrity checks remain separate. The catalog is unsigned HTTPS metadata; it never grants permissions or installs applications.

In EdgeZ, open Settings → About → Recommendations & Inspiration → Refresh catalog. No APK update is required for subsequent valid catalog revisions.
