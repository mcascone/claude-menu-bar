# Claude Usage menu bar

Shows your Claude plan limits (5-hour session, weekly) in the macOS menu bar, e.g. `5h 12%  7d 35%`. Turns orange at 75%, red at 90%. Click for reset times, per-model weekly limits and monthly usage credits spent (e.g. `$48.17 / $100.00 (48%)`), or to switch to horizontal or vertical bars. **Show Usage Credits** adds the credits as a third meter (`$`) in the menu bar.

| Choice | Display |
| --- | --- |
| Vertical Bars | <kbd><img width="69" height="28" alt="Screenshot 2026-11-19 at 2 13 30 PM" src="https://github.com/user-attachments/assets/2ab40575-d260-4c31-9b7e-53d498dfbe8e" /></kbd> |
| Vertical w/percent | <kbd><img width="90" height="28" alt="Vertical bars with percent" src="docs/vertical-percent.png" /></kbd> |
| Horizontal Bars | <kbd><img width="131" height="27" alt="Screenshot 2026-11-19 at 2 15 02 PM" src="https://github.com/user-attachments/assets/48f53e7d-4b0a-498b-8b47-3fcdacfd2851" /></kbd> |
| Horizontal w/percent | <kbd><img width="129" height="29" alt="Screenshot 2026-11-19 at 2 17 22 PM" src="https://github.com/user-attachments/assets/e6671681-86a2-4c05-9397-c62489cf5a3d" /></kbd> |
| Percentage | <kbd><img width="112" height="26" alt="Screenshot 2026-11-19 at 2 15 35 PM" src="https://github.com/user-attachments/assets/1f30fd1b-108a-4bd1-a478-ca1cd61d1543" /></kbd> |
| Show Usage Credits | <kbd><img width="129" height="28" alt="Vertical bars with percent and the usage credits meter" src="docs/usage-credits.png" /></kbd> |


## How it works

Reads the OAuth token Claude Code keeps in the `Claude Code-credentials` Keychain item and polls `https://api.anthropic.com/api/oauth/usage` (the same data as `/usage` in Claude Code) every 5 minutes. It never refreshes the token itself; if it expires, opening Claude Code refreshes it.

## Install

```sh
brew install --cask mcascone/tap/claude-usage
```

Or download `ClaudeUsage-<version>.zip` from [Releases](https://github.com/mcascone/claude-menu-bar/releases), unzip, and move `ClaudeUsage.app` to `/Applications`. Releases are signed with a Developer ID and notarized.

## Build and run from source


```sh
./build.sh
```

This compiles, installs to `/Applications/ClaudeUsage.app`, and relaunches it, so the same command works for every change. To start it at login, check **Launch at Login** in its menu.

No dependencies beyond the Xcode command-line tools (`swiftc`).

## Releasing

Push a version tag:

```sh
git tag v0.2.0 && git push origin v0.2.0
```

`.github/workflows/release.yml` builds a universal app, signs it with the Developer ID Application certificate, notarizes and staples it, and attaches `ClaudeUsage-<version>.zip` to a GitHub release. A tag with a `-` (e.g. `v0.2.0-beta.1`) is a prerelease. Stable releases also write `Casks/claude-usage.rb` in [`mcascone/homebrew-tap`](https://github.com/mcascone/homebrew-tap).

Repository secrets it uses (a step is skipped with a warning when its secrets are missing):

| Secret | For |
| --- | --- |
| `MACOS_APPLICATION_CERT`, `MACOS_APPLICATION_CERT_PWD` | Signing: base64 Developer ID Application `.p12` and its password |
| `APPLE_ID`, `APPLE_APP_PASSWORD`, `APPLE_TEAM_ID` | Notarization |
| `HOMEBREW_TAP_TOKEN` | Pushing the cask to `mcascone/homebrew-tap` |
