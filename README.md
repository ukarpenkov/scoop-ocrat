# OCRat for Scoop

[Scoop](https://scoop.sh) bucket for [OCRat](https://github.com/ukarpenkov/ocrat), a local OCR app for Windows x64. No Microsoft Store, no MSIX, and no administrator rights.

## Requirements

- Windows 11 x64.
- Scoop. If it is not installed yet, run this in PowerShell (no elevation):

  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
  ```

- Git, because Scoop stores custom buckets as Git repositories. A clean Windows 11 does not include it. Install it once through Scoop:

  ```powershell
  scoop install git
  ```

## Install

```powershell
scoop bucket add ocrat https://github.com/ukarpenkov/scoop-ocrat
scoop install ocrat
```

Without Git, `scoop bucket add` fails with `ERROR Git is required for buckets. Run 'scoop install git' and try again.`

Scoop installs into the user profile:

- app: `%USERPROFILE%\scoop\apps\ocrat\current` with `ocrat.exe` and `ocrat-ocr.exe`;
- shim: `%USERPROFILE%\scoop\shims\ocrat.exe`;
- shortcut: Start menu → **Scoop Apps** → **OCRat**.

Open OCRat from the Start menu, or run `ocrat` in PowerShell. The app stores its data in `%APPDATA%\js.ocrat.app`.

## Update

```powershell
scoop update
scoop update ocrat
```

`scoop update` refreshes Scoop and the buckets. `scoop update ocrat` installs the version from `bucket/ocrat.json`.

## Uninstall

```powershell
scoop uninstall ocrat
```

This removes `ocrat.exe`, `ocrat-ocr.exe`, the shim, the Start menu shortcut, and the app directory. The app data in `%APPDATA%\js.ocrat.app` is intentionally kept. Remove it separately if you want a clean slate:

```powershell
Remove-Item -Recurse -Force "$env:APPDATA\js.ocrat.app"
```

## First launch and SmartScreen

OCRat is not code-signed. Windows may show a SmartScreen warning on the first launch.

English:

> **Windows protected your PC** → **More info** → **Run anyway**.

Русский:

> «Windows защитила ваш компьютер» → «Подробнее» → «Выполнить в любом случае».

If no warning appears, no action is needed.

Scoop downloads the portable zip and extracts it with 7-Zip. 7-Zip does not propagate the Mark-of-the-Web to extracted files by default, so a Scoop-installed copy often starts without SmartScreen. This has not been confirmed on a clean Windows 11 x64 installation. A zip downloaded through a browser carries the Mark-of-the-Web, and its `ocrat.exe` may trigger the warning. The bucket does not remove the Mark-of-the-Web and does not bypass SmartScreen. Do not disable SmartScreen to install OCRat.

Non-interactive install, update, and uninstall were exercised on `windows-2022` CI. Interactive install on Windows 11 x64, the GUI, and real OCR recognition were not tested because no Windows 11 machine was available.

If Windows 11 Smart App Control is enforcing, it may block an unsigned build with no "Run anyway" option. That is a Windows policy, not something this bucket works around.

## How the manifest is updated

`bucket/ocrat.json` is generated from the release assets; it is not edited by hand.

1. `v*.*.*` triggers [release.yml](https://github.com/ukarpenkov/ocrat/blob/main/.github/workflows/release.yml) in the OCRat repository.
2. The Windows job builds `ocrat-<version>-win-x64.zip` and `ocrat-<version>-win-x64-setup.exe`, then writes `win-manifest.json` with the version and both SHA-256 hashes.
3. The publish job runs `node packaging/scoop.mjs --manifest ... --out ...`, attaches `ocrat.json` to the release, and pushes the same file to `bucket/ocrat.json` here through `SCOOP_BUCKET_DEPLOY_KEY` or `SCOOP_BUCKET_TOKEN`.
4. If neither credential is available or the push fails, [sync.yml](.github/workflows/sync.yml) runs every 15 minutes, reads `ocrat.json` from the latest release with `gh api`, validates the version, URL, and hash format, refuses to downgrade the bucket, and commits `bucket/ocrat.json` only when the bytes changed.

`checkver` points at the GitHub repository. `autoupdate` can refresh the URL and hash through Scoop's own tooling, but the release workflow is the source of truth.

## License

The OCRat repository has no `LICENSE` file. The Scoop manifest therefore declares `"license": "Proprietary"`. This is not a license grant; contact the author for terms.
