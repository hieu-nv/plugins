# pstack in GitHub Copilot

pstack skills use Cursor terminology. Read this adapter before following an installed pstack skill. Where a skill conflicts with this adapter, use this adapter. `<pstack>` is the installed plugin folder containing `skills/` and `docs/`. Follow the current session's tool schemas, permissions, and instructions; do not assume every Copilot client has the same tools.

## Tools and delegation

| Cursor | GitHub Copilot |
| --- | --- |
| `Task` | Use the session's subagent tool when available and appropriate. Use only fields and agent types offered by that tool. If delegation is unavailable, do the work yourself and say so. |
| `AskQuestion` | Use the session's question tool when available; otherwise ask in chat. Respect the session's autonomy instructions. |
| todolist | Use the session's task or todo tool if available; otherwise track the steps in the response. |
| Run another pstack skill (`/name` or "the **name** skill") | Invoke the installed skill by its actual catalog name if available. Otherwise read `<pstack>/skills/<name>/SKILL.md` and follow it with this adapter. |
| `generalPurpose` | Use the general-purpose agent type offered by the session, if any. |
| `poteto-agent`, `comment-sicko` | Use the installed custom agent if the subagent tool offers it. Always include the absolute `<pstack>` path in its brief. Otherwise use a suitable available agent and include the absolute path to the corresponding `<pstack>/com.github.copilot/agents/<name>.agent.md` in its brief. If delegation is unavailable, follow the applicable instructions yourself. |
| `readonly: true` | Select a read-only agent or restrict its available tools when the session supports it. Otherwise do the read-only work yourself; a prompt alone is not a permission boundary. |
| `readonly: false` | Use an appropriate writable agent when available. |
| `environment: "cloud"` | No automatic equivalent. Use an isolated worktree only if the session supports it and the task calls for it; otherwise use the current environment and explain the limitation. |
| `cloud_base_branch` | Name the required base branch in the worker brief if isolation is available; do not change branches in a shared working tree. |
| `run_in_background: true` | Use background execution only if the session tool supports it. Wait for the result before relying on it. |
| `resume` | Resume or follow up only when the session's subagent tool supports it; otherwise start a fresh agent with the necessary context. |
| `file_attachments` | Put the relevant paths in the worker brief. |

## Models and setup

Cursor model identifiers such as `claude-`, `grok-`, and `gpt-` slugs, including their effort and fast suffixes, are not necessarily valid Copilot model identifiers. Use the model and reasoning controls supported by the current session. Omit model overrides unless the user requests one and the session supports it. `inherit-parent` means omit the override. Do not promise model diversity when it cannot be selected.

`pstack-models.mdc` and `~/.cursor/rules/` are Cursor configuration, not Copilot configuration. Ignore their role defaults and do not write them. For `/setup-pstack`, explain that Copilot uses the session's model controls and this adapter; do not follow the Cursor-specific detection, migration, or file-writing steps. No pstack model configuration file is required.

## Paths and unsupported features

| Cursor | GitHub Copilot |
| --- | --- |
| `.cursor/skills/` | Use the installed plugin's `skills/` directory, or the skill locations supported by the active Copilot client. |
| `~/.cursor/plugins/` | Use the actual installed plugin path supplied by the session; do not search Cursor's plugin cache. |
| `.cursor/rules/` | Use the active client's documented custom instructions. Never write Cursor `.mdc` files for Copilot. |
| `agent-transcripts` | Use session history tools if offered and authorized. Do not assume Cursor transcript paths or read unrelated sessions. |
| Cursor-only features | Cursor Automations, Bugbot, Cursor cloud agents, and Cursor's built-in PR tool are not provided by this plugin. Use an available equivalent only when it actually satisfies the step; otherwise report the skipped step and continue where possible. Use `gh` for GitHub operations when available and authorized. |

Use the local installed pstack files rather than fetching their Cursor repository URLs when the corresponding file exists. Do not assume optional `cursor-team-kit` skills are installed: invoke them only if they are available, otherwise report the limitation.
