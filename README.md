# Codex Pusula

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

See how much Codex usage you have left and when it resets. Switch personal accounts and export the chats you choose to an encrypted backup.

**[Download Codex Pusula 0.2.3 for Windows x64 (ZIP)](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.2.3/Codex-Pusula-0.2.3-Windows-x64.zip)** · [Release notes](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.2.3) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.2.3/SHA256SUMS.txt)

The Windows app is unsigned. To receive release notifications on GitHub, select **Watch → Custom → Releases**.

<img src="assets/limits.png" width="780" alt="App preview using sample accounts" />

## Install on Windows x64

1. Under Releases, choose the file ending in `Windows-x64.zip`. Exit any running copy before updating.
2. Extract the archive and run `Codex-Pusula.exe`. Microsoft Edge WebView2 Runtime is required. Select **English** in the top-right menu.
3. Sign in to Codex for live readings. Pusula uses the bundled Codex CLI or `codex.exe` on your PATH.

## Using Pusula

- **Overview** shows remaining usage and local reset times. **Previous reading** marks the last successful check. Closing the window keeps the app in the system tray.
- **Add account** opens the browser for your second personal account. For local switching, quit Codex and its CLI, click **Switch**, wait for confirmation and reopen Codex. Local profiles support file-based sign-in with one personal workspace.
- **Chat backup** supports up to 100 chats and 96 MiB of text. Use a unique passphrase of at least 12 characters. Opening a backup writes an unencrypted text file and leaves Codex history unchanged. Lost passphrases cannot be recovered.

## Privacy

Local switching changes the active Codex sign-in file on your PC. Keep session files private. Backups contain selected chat titles and user and assistant messages. They exclude sign-in files, images and pending work. Codex connects to its services for sign-in and usage checks.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256` on Windows.

Independent software, unaffiliated with OpenAI. This repository hosts downloads and support. Keep account details, conversations and raw logs out of public issues.
