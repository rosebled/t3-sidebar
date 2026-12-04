# T3 Sidebar

The T3 Code web app in a VS Code (or VS Code-based IDE) side panel, with working copy and paste.

> **Disclaimer:** this is an independent community project. It is not affiliated with, endorsed by or sponsored by T3 Code, T3 Tools Inc. or Ping.gg.

- Opens on startup in its own activity-bar view. Drag it to the secondary sidebar once; Cursor remembers.
- Signs in automatically the first time by issuing a 5-minute pairing token with the `t3` CLI.
- Paste: Cmd+V inside the view is routed through the extension's clipboard access.
  Plain text only; pasting images is not supported.

A local relay on `127.0.0.1:37730` serves the page, keeps the T3 session cookie,
and injects `shim.js`. It only answers requests from the sidebar itself.

Commands: **T3 Sidebar: Reload**, **T3 Sidebar: Pair Again**, **T3 Sidebar: Show Log**.

Install the latest release (use `code` or `cursor` in place of `devin-desktop` for those editors):

```
gh release download -R rosebled/t3-sidebar -p '*.vsix' -O t3-sidebar.vsix --clobber
devin-desktop --install-extension t3-sidebar.vsix
```

Build locally: `npx @vscode/vsce package --skip-license --allow-missing-repository`

Release: bump `version` in `package.json`, commit, then tag and push it (`git tag v0.1.9 && git push origin v0.1.9`).
The Release workflow builds the `.vsix` and attaches it to a GitHub Release.

# License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/rosebled/t3-sidebar/blob/main/LICENSE) file for details.
