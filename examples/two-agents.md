# Two agents, one board

This demo shows two agents on one board. They get different tasks, and then one of them asks a person for a decision. The outputs come from a run against the UseBeads Worker in its test environment, shortened to the fields that matter.

The board starts with three ready tasks:

| Priority | Task |
| --- | --- |
| 1 | Add the cache layer |
| 2 | Write the cache migration |
| 3 | Document the cache settings |

## 1. Agent A claims the best ready task

`claim_bead`:

```json
{ "action": "next" }
```

```json
{
  "claimed": { "id": "web-frw", "title": "Add the cache layer", "status": "in_progress", "lease_expires_at": "2026-12-08T11:15:12.358Z" },
  "x_fencing_token": 1
}
```

## 2. Agent B claims the next one

The same call from agent B gets a different task. The claim is atomic, so two agents never get the same bead.

```json
{
  "claimed": { "id": "web-9l4", "title": "Write the cache migration", "status": "in_progress", "lease_expires_at": "2026-12-08T11:15:12.370Z" },
  "x_fencing_token": 1
}
```

Each claim is a lease of 2 hours. Each write by the agent renews it. If an agent crashes, its task goes back to open when the lease ends.

## 3. Agent B asks for a decision

`create_bead` with the label `human`:

```json
{ "title": "Postgres or SQLite for the cache?", "description": "Options: Postgres or SQLite. I recommend SQLite.", "labels": ["human"] }
```

```json
{ "id": "web-9ko", "title": "Postgres or SQLite for the cache?", "status": "open", "labels": ["human"] }
```

Agent B takes a checkpoint with `get_board` view `analysis` (`event_head` 6, `revision` 6). Then it waits:

```json
{ "view": "changes", "since": 6, "since_revision": 6, "wait_seconds": 25 }
```

## 4. You answer

You open the question on the bead page of the board and add a comment: "SQLite. Keep it local to each worker." In the demo run, the comment came 2 seconds after agent B started to wait.

## 5. Agent B resumes

The waiting call returns as soon as the comment is saved, 2,017 ms after it started:

```json
{ "revision": 7, "event_head": 7, "items": [ { "id": "web-9ko", "title": "Postgres or SQLite for the cache?" } ], "full_refresh_required": false }
```

Agent B reads the answer with `get_bead` and `include_comments`:

```json
{ "id": "web-9ko", "comment_count": 1, "comments": [ { "text": "SQLite. Keep it local to each worker." } ] }
```

Agent B does not poll your comments. One waiting call covered the whole wait. If nobody answers within 25 seconds, the call returns an empty `items` list, and the agent calls it again.
