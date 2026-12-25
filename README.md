# Codex Pusula

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

See how much Codex usage you have left and when it resets. Switch personal accounts and export the chats you choose to an encrypted backup.

**[Windows x64 installer · 0.5.6](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/Codex-Pusula-0.5.6-Windows-x64-Setup.exe)** · [Portable ZIP](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/Codex-Pusula-0.5.6-Windows-x64.zip) · [Release notes](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.5.6) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/SHA256SUMS.txt)

The Windows app is unsigned. To receive release notifications on GitHub, select **Watch → Custom → Releases**.

<img src="assets/limits.png" width="780" alt="App preview using sample accounts" />

## Install on Windows x64

1. Exit any older copy. Use Setup for Start menu and desktop shortcuts and automatic updates. For portable use, extract the ZIP and open `Codex-Pusula.exe`.
2. Requires Microsoft Edge WebView2 Runtime. Choose English or Turkish in the top-right menu. Open **Settings** to start in the tray with Windows.
3. Sign in to Codex for live readings. Pusula uses the bundled Codex CLI or `codex.exe` on your PATH.

**Settings → Check automatically for updates** is on by default. Pusula checks GitHub 15 seconds after launch and every six hours. Failed checks are retried after 5 minutes, then 30 minutes. Installed copies apply verified updates when you **Quit** or click **Update now**. X only hides the window. Portable ZIP copies show a notification. The installer is verified against the GitHub SHA-256 digest. No chats or account details are sent to GitHub.

### WebView2 on Windows

At launch the app skips setup if Microsoft Edge WebView2 Runtime is available. If missing, it asks for permission, downloads Microsoft’s small bootstrapper, verifies the digital signature and runs it silently. Startup continues after the runtime is detected. No WinGet dependency for WebView2.

For an offline PC, get the [Microsoft x64 standalone installer](https://go.microsoft.com/fwlink/?linkid=2124701) on another computer, transfer and run it, then reopen the app.

## Account pool

**0.5.6** · If you wait more than 10 seconds after a usage limit error and a simple “continue” also hits the limit, Pusula can resume the verified chat once after switching accounts with an empty queue. It does not send your retry as a separate task.

**0.5.5** · With automatic detection enabled, Pusula sends one continuation after switching accounts when it verifies a single chat interrupted by a usage limit. This works even if no messages are queued and the chat is absent from the account-specific queue list.

In **Overview → Account pool**, your active sign-in stays at the top. Compare saved personal accounts without switching. **Refresh** checks their limits in separate Codex profiles. The pool shows remaining usage, local reset times and the last check. **Previous reading** marks an older result if a check fails. If **Close and switch** leaves Codex running in the tray, quit it there and close any separate CLI sessions within 60 seconds. You can cancel while waiting. These readings are cleared when you quit Pusula. Search appears when at least three other entries are listed.

Use **Add account** to sign in to each personal account once in the browser. In local mode, adding an account leaves your current sign-in active. Quit Codex Desktop and its CLI, click **Switch** when enabled, wait for verification, then reopen Codex. Expired sessions may need a new sign-in.

**Auto switch** is off by default. With at least two local personal accounts, Pusula checks the active one about every 90 seconds. When the allowance runs out, it selects the first saved account with freshly verified usage available. Keep Pusula running. **Close and reopen Codex when switching** uses Windows Restart Manager to ask a single verified Codex desktop process to exit. Pusula waits for Codex and its CLI sessions to exit before switching accounts. An automatic close requires a recent quota stop. An open window, other CLI sessions or an uncertain result can delay switching. Pusula never forces a quit. After switching it asks Windows to open Codex.

When automatic detection is monitoring usage, clicking **Switch** also resumes a single verified quota stop from the past hour on the account you selected. Pusula does not automatically retry old work that stopped while it was closed.

**Auto switch → Send queued messages in order** defaults to off. When enabled, Pusula checks the Codex Desktop queue before a manual or automatic local account switch. If a chat is verified for automatic continuation, Pusula uses only that chat and resumes the unfinished task first. A manual switch starts sending only when one chat has queued messages. Adding an account never starts delivery.

Keep Pusula running and Codex Desktop and other CLI sessions closed. Once Pusula verifies the new account’s usage allowance, project, latest turn and queue order, Codex processes its native queue. The account pool shows progress. If enabled, desktop restart happens after processing. Using the history and messages with the new account may consume quota and change project files. Drafts are excluded.

**Account pool → Last switch** shows a separate status for the interrupted task and each message. Pusula checks the completed turns and their message IDs in order. Continuation also works outside Git repositories under the existing Codex permissions.

When both automatic resume and queue delivery are enabled under **Auto switch**, Pusula also checks for consecutive text submissions rejected at the usage limit in the same chat. The interrupted task comes first, followed by verified rejected messages and the remaining native queue. This can use the new account’s quota and chat history and modify project files. Pusula keeps short fingerprints in memory. Messages remain in Codex’s own local storage.

Experimental Codex queue support is required. Pusula checks up to 100 pending messages. Recovery from history is limited to identified text submissions without tool activity or a response. Pusula never grants approvals or automatically retries uncertain deliveries. Codex may advance its own queue after a failure. Review the chat before resending.

In **Auto switch → Resume after switching**, save **Detect the chat stopped by the limit** once. Leave Pusula running so it can observe the same account go from available usage to an exhausted quota. If exactly one current Codex Desktop chat stopped at the usage limit within the last hour, Pusula attempts to resume it once with the Codex app server in the same project after switching. The setting stays on for future switches.

Another running job, a newer turn or an ambiguous match prevents automatic continuation. Old failures from before Pusula started are skipped. Detection defaults to off. Resuming uses the chat history with the new account, can consume quota and may change project files.

To **Resume the selected chat once**, choose a local chat and save. At the next automatic switch, Pusula uses the Codex app server in the same project only if the latest turn stopped at the usage limit after selection and within the last hour. The new account uses the chat history and may spend quota and modify files. Check the result in your chat. Encrypted backups can travel between computers and open as text. They do not create live Codex chats.

Local switching supports personal accounts with one workspace and file-based sign-in.

## Using Pusula

After 90 seconds hidden or minimized, Pusula asks WebView2 to use less memory. Restoring the window returns the same view to normal mode. Savings vary by system.

- **Overview** shows remaining usage and local reset times. **Previous reading** marks the last successful check. Closing the window keeps the app in the system tray.
- **Chat backup** supports up to 100 chats and 96 MiB of text. Use a unique passphrase of at least 12 characters. Opening a backup writes an unencrypted text file and leaves Codex history unchanged. Lost passphrases cannot be recovered.

## Privacy

Local switching changes the active Codex sign-in file on your PC. Keep session files private. Backups contain selected chat titles and user and assistant messages. They exclude sign-in files, images and pending work. Codex connects to its services for sign-in and usage checks.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256` on Windows.

Independent software, unaffiliated with OpenAI. This repository hosts downloads and support. Keep account details, conversations and raw logs out of public issues.
