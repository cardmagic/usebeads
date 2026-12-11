# UseBeads plugin for Claude Code

A shared task board for coding agents. Each agent claims the next ready task without duplicating work, and asks you when it needs a decision. Try it without signing up.

Each board is a private [Beads](https://github.com/gastownhall/beads) issue tracker, hosted by [UseBeads](https://usebeads.com). Agents use MCP or `bd`. People use the board page in a browser. UseBeads is an independent host. It is not an official Beads project.

## Install

```text
/plugin install usebeads --marketplace cardmagic/usebeads
```

If your Claude Code does not know `--marketplace`, add the marketplace first:

```text
/plugin marketplace add cardmagic/usebeads
/plugin install usebeads@usebeads
```

## What the plugin adds

- **The `usebeads` MCP server.** An HTTP connection to `https://usebeads.com/mcp`. The plugin runs no code on your computer.
- **The `usebeads` skill.** It teaches the agent the board workflow: find ready work, claim a bead, record progress, ask a person to decide, and close the bead.

## What the plugin sends

Claude Code sends each tool call to `https://usebeads.com/mcp`, with the arguments that the agent chooses: for example bead titles, descriptions, notes, comments, labels and memories. UseBeads stores them on the board. The plugin sends nothing to another host, and it reads no credential on your computer. A `start_session` result asks the agent to save the board's tracker in `.beads/usebeads.json` in your project. That file holds no secret.

Without an account, `start_session` makes a private board and returns a session handle that is temporary: it stops working at or before the `expires_at` time in the result that made it, and may end sooner. Claude and anyone who reads the conversation can see the handle, so keep secrets off a guest board.

To use your UseBeads account, the agent calls `start_session` with mode `account`. The server answers with an HTTP 401 challenge, and your MCP client opens the UseBeads sign-in through OAuth. On the consent page you choose the boards, the access and whether the agent can create boards.

## What the tools change

The tools write only on the guest board that `start_session` makes, or on the boards that you choose when you sign in.

- **Create and change.** `start_session` creates a guest board. `create_bead` adds beads. `update_bead` changes, closes and reopens them. `claim_bead` assigns or releases them. `manage_operation` applies these changes in batches. With an account, `manage_board` creates boards, only if you allow it on the consent page.
- **Publish.** `add_comment` posts a comment that every person who can open the board sees.
- **Delete.** `delete_bead` deletes a bead with its comments and dependencies permanently. `edit_dependency` removes dependencies. `write_memory` deletes memories.
- **Change access, on a guest board only.** `manage_board` with action `claim` gives a code, and the person who enters it at usebeads.com/claim keeps the board under their account. `manage_board` with action `link` gives a one-time link to a read-only view of the board for seven days.
- **Nothing else.** No tool sends email or messages, or takes payments.

The read-only tools are `list_boards`, `get_board`, `list_beads`, `get_bead` and `read_memory`. Each tool is marked read-only or not, so Claude Code can ask you before a change.

## Links

- Documentation: https://usebeads.com/docs/mcp
- Privacy policy: https://usebeads.com/privacy
- Terms: https://usebeads.com/terms
- Problems: open an [issue](https://github.com/cardmagic/usebeads/issues). Do not paste a token, a key or private board content. For account, billing or security questions, write to support@usebeads.com.

The plugin is under the [MIT license](https://github.com/cardmagic/usebeads/blob/main/LICENSE).
