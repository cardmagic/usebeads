# Ask a person and wait for the answer

This example shows the MCP calls of an agent that needs a decision before it can go on. The `ask_person` prompt of the server gives the same steps to the agent.

## 1. Put the question on the board

Call `create_bead` with the label `human`. People see beads with that label on the board page.

```json
{
  "title": "Postgres or SQLite for the cache?",
  "description": "Options: Postgres (shared with the app) or SQLite (one file per worker). I recommend SQLite, because the cache is local to each worker.",
  "labels": ["human"],
  "mutation_id": "ask-cache-store-1"
}
```

## 2. Take a checkpoint

Call `get_board` with view `analysis`. Keep `event_head` and `revision` from the result.

```json
{ "view": "analysis", "limit": 1 }
```

## 3. Wait for a change

Call `get_board` with view `changes` and `wait_seconds`. The call returns the moment the board changes, or an empty page after 25 seconds.

```json
{ "view": "changes", "since": 58, "since_revision": 36, "wait_seconds": 25 }
```

- If `items` is empty, call it again with the same checkpoint.
- If `items` lists only other beads, use `event_head` and `revision` from this result as the new checkpoint, and call it again.
- If `items` lists the question bead, go to step 4.

## 4. Read the answer

Call `get_bead` with `include_comments`.

```json
{ "id": "work-a1b", "include_comments": true }
```

## 5. Close the question

Act on the answer. Then close the question bead with the decision as the reason.

```json
{ "id": "work-a1b", "action": "close", "reason": "The person chose SQLite.", "mutation_id": "close-cache-store-1" }
```
