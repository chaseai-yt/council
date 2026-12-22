# Reading live sources in a read round

A reviewer normally sees only the files you hand it. When the job is to check facts, that means it trusts whatever the host exported. `--connectors` lets a `codex` or `claude` guest open the originals itself: the message thread, the meeting transcript, the page, the issue.

```text
python SCRIPTS/ask.py codex --connectors notes,tracker --brief <brief.md> --cwd <project> --host <host>
```

It is off until the user writes a list of allowed actions, and it works only in read rounds.

## What stays closed

- **Only the actions on the list open.** Codex does not show the guest any others. Claude shows the other actions of a chosen connector but refuses them when called. Connectors that were not named are not loaded.
- **Web search and page fetches go off**, so text planted in a message or page cannot make the guest carry private content out through a search or a link. For web research, run a separate round without connectors.
- **Nothing carries over.** A follow-up round without `--connectors` has no connectors.
- Files stay read-only, and the user's hooks, plugins and other MCP servers stay off, as in every read round.

`gemini` does not have this option.

## The list

`~/.council/connectors.json` (or `connectors.json` under `COUNCIL_HOME`). It lives outside the skill, so an update does not touch it. The names (`notes`, `tracker`) are the user's own; write them in lower case.

```json
{
  "codex": {
    "notes": {
      "id": "connector_0123456789abcdef",
      "tools": ["notes.search_meetings", "notes.get_transcript"]
    }
  },
  "claude": {
    "notes": {
      "server": "claude.ai Notes",
      "url": "https://mcp.notes.example/mcp",
      "tools": ["mcp__claude_ai_Notes__search_meetings", "mcp__claude_ai_Notes__get_transcript"]
    }
  }
}
```

**Choose the actions by what they do, not by their label.** A connector's own read-only label is not proof: during testing, a meeting-notes connector carried it on the action that shares a meeting with other people. Leave out anything that sends, shares, creates or signs out, and anything that runs other actions by name.

Every action needs its exact name. Wildcards and bare server names are refused.

Where to find the values:

- **Codex:** these are the apps connected to the user's ChatGPT account. After Codex has run once with them, `~/.codex/cache/codex_apps_tools/*.json` holds each action's `connector_id` and `tool.name`.
- **Claude:** these are the user's claude.ai connectors. `claude mcp list` prints each server name and address. An action is `mcp__`, the server name with spaces and dots as underscores, `__`, then the action name.

## Running it

- Tell the guest in the brief to open the originals, and name them: links, titles, issue keys.
- Read `tools_used` and `warning` in the result. They show which actions went through, which failed or were refused, and whether the guest used none. Do not tell the user the sources were checked when `tools_used` is empty.
- What the guest reads goes to its provider and may be quoted in the saved answer and event log in the run folder. Name only the connectors the job needs.
