# Diff Tour for VS Code

Diff Tour captures AI coding-agent prompts and presents each completed code-changing turn as a local review with file diffs and applicable database, class, dependency, API, and sequence views.

## Download

Download a prebuilt VSIX from the [latest GitHub Release](https://github.com/creately/vscode-diff-tour/releases/latest).

Available build:

- macOS Apple Silicon: `vscode-diff-tour-0.1.8-macos-arm64.vsix`

Release assets are platform-specific because the extension contains a native Diff Tour executable. Do not install an asset built for another operating system or architecture.

## Install

In VS Code:

1. Open the Command Palette.
2. Select **Extensions: Install from VSIX...**.
3. Choose the downloaded file.
4. Reload VS Code when prompted.

Or use the command line:

```bash
code --install-extension /path/to/vscode-diff-tour-0.1.8-macos-arm64.vsix --force
```

## Start

1. Open a Git repository in VS Code.
2. Run **Diff Tour: Open Dashboard in Browser**.
3. Select the setup button for the coding agent used in that repository.
4. Restart or reload that agent and begin a new repository chat.
5. Develop normally. Code-changing tasks should finish with an embedded Diff Tour review in MCP App-compatible clients.

## Codex

1. Select **Add Codex** in the dashboard.
2. Restart Codex or open a new chat for the repository.
3. Open `/hooks` and trust both Diff Tour project hooks if prompted.
4. Run a code-changing prompt. The completed response should include **Turn review**.
5. To verify manually, ask: `Call diff_tour_status, then call diff_tour_show_review.`

## Claude

1. Select **Add Claude** in the dashboard.
2. Restart Claude Code or Claude Desktop and open a new repository chat.
3. Approve the project hooks and `diff_tour` MCP server if prompted.
4. Run a code-changing prompt. The completed response should include **Turn review**.
5. If automatic display is missed, ask: `Call diff_tour_status, then call diff_tour_show_review.`

## Cursor

1. Select **Add Cursor** in the dashboard.
2. Trust the workspace, reload Cursor, and start a new Agent chat.
3. Confirm `diff_tour` under **Cursor Settings > Tools & MCP**.
4. Confirm `beforeSubmitPrompt` and `stop` under **Customize > Hooks**.
5. Run a code-changing prompt. If the review is missed, check **Output > Hooks** and ask: `Call diff_tour_status, then call diff_tour_show_review.`

## Google Antigravity

1. Select **Add Antigravity** in the dashboard.
2. Reload Antigravity and start a new conversation in the repository.
3. Under **Settings > Customizations > Installed MCP Servers**, open the MCP configuration and confirm the repository's `.agents/mcp_config.json` contains `diff_tour`.
4. Run a code-changing prompt. Compatible Antigravity App releases display **Turn review**; IDE and CLI releases without MCP Apps return a text result and browser fallback.
5. If turns are captured but no embedded review appears, select **Add Antigravity** again to repair an older hooks-only installation, then reload Antigravity.

The browser dashboard remains available for setup, manual review refresh, and optional Creately System Design handoff. The extension defaults that handoff to `https://ai.creately.com`.

## Source and releases

This repository is the public binary distribution surface. Extension source, tests, runtime source, and build scripts are maintained in Creately's private `creately-ai` repository. Creately maintainers build each platform artifact there and attach it to a GitHub Release here.

External developers only need the matching VSIX, Git, VS Code, and a supported coding agent. They do not need local `creately-ai`, `rdm`, Bun, or Node checkouts.

## License

[MIT](LICENSE) © [Creately](https://creately.com)
