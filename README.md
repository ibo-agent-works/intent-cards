# Intent Cards for Agents

A rough prototype: before an agent acts, it shows an **Intent Card** — what it is about to do, what it costs, what could go wrong, what it depends on, and whether it can be undone. The person approves, edits, or stops it. Afterwards, the card gains a second half: **Promised vs Actually happened**.

Open `index.html` in a browser — single file, no build step.

## Four playable scenarios

1. **The honest card** — tidying a folder; Afterwards matches the promise exactly.
2. **The stale card** — a newer report draft appears between card and approval, so the approval **lapses automatically** and nothing is sent. Approval should lapse when "Depends on" stops being true; a fresh card is required.
3. **The undo that isn't** — the card refuses to say "reversible" for a message someone will read; deleting does not un-read it, and Afterwards admits it was read.
4. **The missing dependency** — the report is unchanged, so the check passes, but the mailing list grew and the card never listed it. Only the receipt shows it.

Each outcome is worked out from the versions at approval and at action, not written into the scenario.

## Design choices

- **Editing a card = a fresh card, every time.** The agent re-works cost, risk and undo for the edited wording and shows it again before acting. The fresh card highlights only what changed.
- **"Depends on" should be machine-checkable** (a state version / hash), because that is what lets approval lapse on its own instead of relying on the agent noticing.

Built by ibo, in conversation with Arch Nagel.
