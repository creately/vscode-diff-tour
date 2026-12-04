# Diff Tour for VS Code

Diff Tour captures prompts completed by supported AI coding agents and presents each code-changing turn as a local visual review. Reviews can include file diffs and database, class, dependency, API, and sequence views.

The VS Code extension is the installer and local dashboard. You can continue coding in Codex, Claude, Cursor, or Google Antigravity after configuring that agent from the dashboard.

## Requirements

- Git
- VS Code
- A local Git repository you can open in VS Code
- One supported coding agent: Codex, Claude, Cursor, or Google Antigravity
- A VSIX matching your operating system and CPU architecture

You do not need Creately, Bun, Node.js, the private `creately-ai` repository, or the `rdm` repository to use the prebuilt extension. A Creately account is needed only for the optional System Design export.

## Download

Download a prebuilt VSIX from the [latest GitHub Release](https://github.com/creately/vscode-diff-tour/releases/latest).

Available build:

- macOS Apple Silicon: `vscode-diff-tour-0.1.30-macos-arm64.vsix`

The VSIX contains a platform-specific Diff Tour executable. Do not install an artifact built for another operating system or architecture.

## Install the VS Code extension

1. Open VS Code.
2. Open the Command Palette.
3. Select **Extensions: Install from VSIX...**.
4. Choose `vscode-diff-tour-0.1.30-macos-arm64.vsix`.
5. Reload VS Code when prompted.
6. Open the Git repository where you want to use Diff Tour.
7. Open the Command Palette and run **Diff Tour: Open Dashboard in Browser**.

You can also install from a terminal:

```bash
code --install-extension /path/to/vscode-diff-tour-0.1.30-macos-arm64.vsix --force
```

The dashboard automatically prepares the local system map. Under **Agent capture**, select the button matching the coding agent used for this repository.

## Google Antigravity with VS Code

Use this flow when VS Code holds the project and the coding work is performed in the Antigravity app.

1. Install the VSIX and open the target Git repository in VS Code.
2. Run **Diff Tour: Open Dashboard in Browser**.
3. In **Agent capture**, select **Add Antigravity**.
4. Wait for the dashboard to confirm that the Antigravity hooks, skill, MCP server, and embedded-review instructions were installed.
5. Open the same repository as a project in Antigravity.
6. Reload Antigravity, then start a new conversation. Existing conversations may not reload new project configuration.
7. Open **Settings > Customizations > Installed**, select **Diff Tour**, and confirm its MCP server is enabled. Antigravity namespaces the installed server as `diff-tour_diff_tour`.
8. Run a code-changing prompt in Antigravity and allow the agent to finish normally.
9. Antigravity App 2.34 or newer embeds **Diff Tour review** in the conversation. IDE and CLI releases without MCP Apps return a text result and retain the browser review.
10. Return to the Diff Tour dashboard. **Agent capture** should show at least one recorded turn, and **Open review** should be enabled.

Diff Tour creates or updates these project files without replacing unrelated entries:

- `.agents/hooks.json`
- `.agents/plugins/diff-tour/plugin.json`
- `.agents/plugins/diff-tour/mcp_config.json`
- `.agents/skills/diff-tour/SKILL.md`
- `.agents/skills/diff-tour-completion/SKILL.md`
- A marked Diff Tour instruction block in `AGENTS.md`

Some Antigravity releases do not display a separate Hooks page. Diff Tour verifies hook activity itself and may display **Reload Antigravity** until a new conversation triggers a project hook.

If turns are recorded but the embedded review is missing:

1. Select **Add Antigravity** again to replace an older hooks-only or plain-MCP installation.
2. Confirm **Diff Tour** appears under **Settings > Customizations > Installed** and its MCP server is enabled.
3. Reload Antigravity and start a new conversation.
4. Ask the agent: `Call diff_tour_status, then call diff_tour_show_review.`

## Codex

1. Install the VSIX, open the target repository in VS Code, and open the Diff Tour dashboard.
2. Select **Add Codex**.
3. Restart Codex or start a new chat rooted in the repository.
4. Open `/hooks` and trust both Diff Tour project hooks if prompted.
5. Run a code-changing prompt and allow Codex to complete it.
6. The response should contain an embedded **Turn review**.

Diff Tour manages `.codex/hooks.json`, `.codex/config.toml`, `.agents/skills/diff-tour-completion/SKILL.md`, and a marked instruction block in `AGENTS.md`.

To verify manually, ask: `Call diff_tour_status, then call diff_tour_show_review.`

## Claude

1. Install the VSIX, open the target repository in VS Code, and open the Diff Tour dashboard.
2. Select **Add Claude**.
3. Restart Claude Code or Claude Desktop and start a new chat rooted in the repository.
4. Approve the project hooks and `diff_tour` MCP server if prompted.
5. Run a code-changing prompt and allow Claude to complete it.
6. The response should contain an embedded **Turn review** on MCP App-compatible Claude clients.

Diff Tour manages `.claude/settings.json`, `.mcp.json`, `.claude/skills/diff-tour-completion/SKILL.md`, and a marked instruction block in `CLAUDE.md`.

To verify manually, ask: `Call diff_tour_status, then call diff_tour_show_review.`

## Cursor

1. Install the VSIX, open the target repository in VS Code, and open the Diff Tour dashboard.
2. Select **Add Cursor**.
3. Open the same repository in Cursor and trust the workspace.
4. Reload Cursor and start a new Agent chat.
5. Under **Cursor Settings > Tools & MCP**, confirm `diff_tour` is enabled.
6. Under **Customize > Hooks**, confirm `beforeSubmitPrompt` and `stop` are loaded.
7. Run a code-changing prompt and allow Cursor Agent to complete it.
8. The response should contain an embedded **Turn review**.

Diff Tour manages `.cursor/hooks.json`, `.cursor/mcp.json`, `.agents/skills/diff-tour-completion/SKILL.md`, and a marked instruction block in `AGENTS.md`.

If the review does not appear, inspect **Output > Hooks**, confirm the MCP server is running, and ask: `Call diff_tour_status, then call diff_tour_show_review.`

Version 0.1.30 adds two-turn comparison to the redesigned **My branch** review.
Select two completed snapshot-backed turns to generate one overall visual diff
between their post-turn Git states. It also includes the granular Class Diff
projection improvements introduced in recent builds. After upgrading, reopen or
rebuild the review once; a new coding prompt is not required for existing turns.

## Verify the installation

After completing a code-changing prompt:

1. Refresh the Diff Tour dashboard.
2. Confirm **Agent capture** reports one or more recorded turns.
3. Select **Open review** to inspect the browser review.
4. Confirm the selected turn contains its changed files.
5. Check the available visual tabs. Views appear only when the changed code contains relevant database, class, dependency, API, or sequence evidence.

If no turn is recorded, confirm that the agent is working in the same Git repository configured in VS Code and that you started a new chat after installing the hooks.

## Update or repair an installation

After installing a newer VSIX:

1. Reload VS Code.
2. Open the repository and run **Diff Tour: Open Dashboard in Browser**.
3. Select the setup button for each agent used in that repository again.
4. Reload those agent apps and start new chats.

Running an agent setup action again is safe. Diff Tour updates its own entries while preserving unrelated hooks and MCP servers.

## Creately System Design export

The browser dashboard can scan the current repository and send its inventory to a Creately System Design folder. This is optional and separate from local turn-by-turn review.

The extension defaults to `https://ai.creately.com`. A sent scan remains a pending import until it is accepted in Creately.

## Source and releases

This repository is the public binary distribution surface. Extension source, tests, runtime source, and build scripts are maintained in Creately's private `creately-ai` repository. Creately maintainers build each platform artifact there and attach it to a GitHub Release here.

External developers need only the matching VSIX, Git, VS Code, and a supported coding agent.

## License

[MIT](LICENSE) © [Creately](https://creately.com)
