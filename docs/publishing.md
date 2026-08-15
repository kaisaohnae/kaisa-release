# Publishing OTA builds

## Prerequisites

- .NET 8 SDK
- `gh` CLI logged in (`gh auth login`)
- This repo remotes to `https://github.com/kaisaohnae/kaisa-release.git`

## Steps

1. Bump `<Version>` in the app `.csproj` (start: `1.0.0`).
2. Run the app's `publish-ota.cmd` (or `powershell -File docs\publish-ota.ps1`).
3. Script will:
   - `dotnet publish` (self-contained `win-x64`)
   - zip into `kaisa-release/assets/`
   - update `manifests/{product}.json` (version, downloadUrl, sha256)
4. Create GitHub Release with the printed `gh release create ...` command.
5. Commit & push manifests:

`winget install --id GitHub.cli` 설치하고

```powershell

gh release create kaisa-logger-v1.0.0 "D:\workspace-kaisa\kaisa-release\assets\kaisa-logger-1.0.0.zip" --repo kaisaohnae/kaisa-release --title "kaisa-logger 1.0.0" --notes "Release 1.0.0"
gh release create kaisa-uploader-v1.0.0 "D:\workspace-kaisa\kaisa-release\assets\kaisa-uploader-1.0.0.zip" --repo kaisaohnae/kaisa-release --title "kaisa-uploader 1.0.0" --notes "Release 1.0.0"

cd D:\workspace-kaisa\kaisa-release
git add manifests
git commit -m "release: kaisa-logger 1.0.0"
git push origin main
```

Apps read manifests from:

`https://raw.githubusercontent.com/kaisaohnae/kaisa-release/main/manifests/{product}.json`
