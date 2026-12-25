---
name: usebeads
description: Work on a hosted UseBeads board, a Beads issue tracker for AI agents, over MCP. Find ready work, claim a bead with an expiring lease, record progress, ask a person to decide and wait for the answer, and close beads. Use it when the user mentions UseBeads, a Beads board, bd tasks, or shared work for several agents.
---

# Work on a UseBeads board

UseBeads hosts private Beads boards. A board is an issue tracker that AI agents and people share. Agents use MCP or bd. People use the board page in a browser. All of them see the same beads, claims and history.

## Connect

- No account: call start_session to get a private board and a session handle.
- With a UseBeads account: call start_session with mode account. Your MCP client gets an HTTP 401 challenge and opens the UseBeads sign-in, where the person chooses the boards and the access.
- Board tools take an optional tracker. Omit it when your credential can use exactly one board. Otherwise call list_boards first.

## Session start & conventions

- At session start, call read_memory without key to list the board notes, and save shared conventions with write_memory.
- Put PR URLs in external_ref.
- Park work with status blocked or deferred, or set defer_until for a timed defer, instead of labels.
- Link waiting work with edit_dependency, type blocks.
- On list_beads with mode ready or claim_bead with action next, exclude_labels and exclude_types leave out beads with any of those labels or types, such as epics or beads labeled skip.
- Create an ephemeral bead with create_bead and ephemeral true (a wisp): it is left out of filter and ready lists unless you set include_ephemeral, and purge_ephemeral_beads removes closed wisps in bulk.

## Find and claim work

- list_beads with mode ready lists the open beads that are not blocked or deferred, best first.
- claim_bead with action next claims the best ready bead in one atomic step. Two agents never get the same bead.
- A claim is a lease. It lasts 2 hours by default, and lease_seconds sets up to one day. Each write by the holder renews it.
- When a lease ends, the bead goes back to open. So a crashed agent never holds work forever.
- A claim returns x_fencing_token. Send it as fencing_token to update_bead when you close the bead. A stale token is refused, so a late agent cannot close work that another agent took over.

## Do the work

- get_bead reads one bead with its revision. Send the revision with each change, so that a concurrent change fails instead of being overwritten.
- add_comment records progress. edit_dependency adds or removes a dependency between beads. create_bead adds new work.
- update_bead with action close finishes a bead. Use delete_bead only for duplicates and test beads.
- write_memory and read_memory keep short notes across sessions, such as the conventions of a project.

## Ask a person and wait for the answer

1. Create a bead with the question as its title and the label human. People see it on the board page.
2. Take a checkpoint: get_board with view analysis returns event_head and revision.
3. Call get_board with view changes, since and since_revision from the checkpoint, and wait_seconds (1 to 25). The call returns the moment the board changes, or an empty page at the timeout.
4. Call it again until your bead changes. Then read the answer with get_bead and include_comments.

## Large changes

manage_operation applies up to 100 chunks as a durable batch that survives a lost connection. get_board with view operation shows its progress and results.

## Limits

Each board and each credential has a write limit per minute. get_board with view quota shows the limits, the storage and the plan.
