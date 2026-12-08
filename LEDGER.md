# Ledger

One row per run. Newest first. The person who ran the drill confirms the row; an AI may draft it.

A row is never edited after the fact. A later run gets a new row.

Before you publish a ledger, check that it names no host, path or provider.

| Date | Proof | Run by | Watched by | Result | What didn't go as written | What was changed |
|---|---|---|---|---|---|---|
| (yyyy-mm-dd) | (number and claim) | (a person) | (AI model, another person, or nobody) | pass / fail / partly / test only, no drill | (short, or "nothing") | (page, card or setup; or "nothing") |

## How to read it

- **Run by** is always a person. If an AI ran the checks alone, the row says "nobody" under Run by and "test only, no drill" under Result.
- **Fail is a useful row.** It shows the proof can fail. A ledger with no fails and no notes deserves a second look.
- **Built by** belongs in the notes when the watcher also built the thing: "watched by the model that wrote the backup script".

## Example row

Delete this example once you have a row of your own.

| Date | Proof | Run by | Watched by | Result | What didn't go as written | What was changed |
|---|---|---|---|---|---|---|
| 2026-11 | 1, backup restores without the server | the owner | the AI model that also wrote the compare script | pass | The file search looked stuck. The compare step said FAIL twice although the backup was fine. | Card step now says when to interrupt the search. Compare script fixed. |
