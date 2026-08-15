# Kaisa Release (OTA)

Public release channel for portable Kaisa desktop apps.

- GitHub: https://github.com/kaisaohnae/kaisa-release
- Manifests (apps poll these): [`manifests/`](manifests/)
- Built zips (local staging, not committed): [`assets/`](assets/)

## Products

| Product | Manifest | Release tag | Asset |
|---------|----------|-------------|-------|
| Logger | `manifests/kaisa-logger.json` | `kaisa-logger-v{version}` | `kaisa-logger-{version}.zip` |
| Uploader | `manifests/kaisa-uploader.json` | `kaisa-uploader-v{version}` | `kaisa-uploader-{version}.zip` |

## Publish flow

From each app repo:

```powershell
# Logger
.\publish-ota.cmd
# or: powershell -File D:\workspace-kaisa\kaisa-logger\docs\publish-ota.ps1

# Uploader
.\publish-ota.cmd
# or: powershell -File D:\workspace-kaisa\kaisa-uploader\docs\publish-ota.ps1
```

Then create the GitHub release (script prints the exact `gh` command), commit updated manifests, and push `main`.

See [docs/publishing.md](docs/publishing.md).
