# BDO Loot Studio — parser feed

Public parser feed for **BDO Loot Studio** (`Bosiaangel/bdo-loot-studio`).

The desktop client checks `manifest.json` over HTTPS on startup and from
**Settings → Network → Check parser update**, verifies the SHA-256 of the profile
and only then installs it.

| File | Purpose |
|---|---|
| `manifest.json` | Latest profile version, profile URL and SHA-256 |
| `eu-current.json` | The EU ground-loot parser profile served to clients |
| `VALIDATION.md` | What was verified before publishing a profile |

## Publishing an update

1. Update `eu-current.json` (signature/offsets/ground-loot checks) and bump
   `profileVersion` inside it.
2. Compute the SHA-256 of the file **as it will be served** (LF line endings):
   ```powershell
   (Get-FileHash .\eu-current.json -Algorithm SHA256).Hash.ToLower()
   ```
3. In `manifest.json` set `latestProfileVersion` to the same version and
   `profileSha256` to the hash above.
4. Commit and push. Clients pick it up on the next check; local calibration
   profiles keep priority when their version is newer.

The client rejects non-HTTPS profile URLs, SHA-256 mismatches, version
mismatches and structurally invalid profiles.
