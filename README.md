# Proof kit

Tests and drills that show a self-hosted setup works, whoever or whatever built it.

An AI agent can build a home server in an afternoon. It can't give you a reason to believe the result. This kit is that missing part: for each thing your setup claims to do, one page that says how to prove it, and a drill that you run yourself.

The kit builds nothing. It works on a setup you already have, and next to any kit that builds one.

**This is a first draft.** Three proofs are written. None has been run by anyone outside the setup it comes from. Read "Where it comes from" before you rely on a page.

## Start here

1. Copy the kit to the computer you manage your setup from. Not onto the server you want to prove you can lose.
2. Pick one proof. Proof 1 is the one most setups fail.
3. Either hand `AGENTS.md` and that proof page to the AI you work with, or fill the page in yourself. Then run the drill by hand.

## What a proof is

Every page in `proofs/` has the same four parts.

1. **Claim.** One sentence your setup should be able to say about itself, in the owner's words. Example: "My backup can be restored without the server it came from."
2. **Test.** What a machine or an AI agent can check, and the evidence a pass leaves behind.
3. **Drill.** What a person does by hand, from written steps, while the AI only watches.
4. **Record.** The date, who ran it, what didn't go as written, and what was changed afterwards.

Until a page has a record, treat its claim as untested.

A proof page is a blueprint. Its drill becomes a **card** written for your own machines, one action per step. [cards/example-restore-card.md](cards/example-restore-card.md) shows a finished one.

## Who it is for

- You run a home server or a small-office setup and want to know whether it holds up.
- You let an AI agent build or manage it, and you want a check that doesn't rest on that agent's word.
- You publish a project that was built with AI, and you want to show what was verified and by whom.
- You want the people around you to be able to get in when you can't.

## How it plugs in

- **Into a setup you already have.** Give `AGENTS.md` to the AI you work with. It looks at your setup without changing it, fills in the test on each proof page for your machines, and prepares the drill card for you.
- **After a build kit.** Run the proofs when the build is finished. A build is done when its proofs have records, not when the installer exits.
- **Into a project's own README.** Link your ledger. It shows what was proven, when, and by whom.
- **With no AI at all.** Fill in the pages and write the cards yourself, from the templates.

## Keep your filled pages private

A filled proof page holds your storage address, your paths and your recovery chain. Put filled pages, cards and saved output in a folder named `local/`. The kit's `.gitignore` keeps that folder out of anything you publish. If you publish a ledger, check that it names no host, path or provider.

## The proofs

| # | Claim | State of the page |
|---|---|---|
| 1 | [My backup can be restored without the server it came from](proofs/01-backup-restore.md) | Written. Comes from one full drill, run by a person |
| 2 | [Paper alone gets me back in](proofs/02-paper-recovery.md) | Written. Comes from a drill that was run in part |
| 3 | [An AI can't quietly read what it shouldn't](proofs/03-ai-boundary.md) | Written. Comes from an install test; the page's own tests are not yet run |
| 4 | An alert reaches me, and a dead alert path gets noticed | Planned |
| 5 | A change I didn't make gets noticed | Planned |
| 6 | After a power cut it comes back, or tells me what to do | Planned |
| 7 | Private text doesn't leave the house | Planned |
| 8 | Losing one device doesn't lock me out | Planned |
| 9 | A session that reads outside text has no shell | Planned |

The rules behind every page are in [METHOD.md](METHOD.md). To write a proof of your own, start from [TEMPLATE.md](TEMPLATE.md) and [CARD-TEMPLATE.md](CARD-TEMPLATE.md).

## What this kit is not

- It is not an installer. It holds no script that changes a machine.
- It is not a security audit. It proves the claims on its pages and nothing else.
- It comes with no support.

## Where it comes from

The written pages come from real work on one home setup in late 2026: one full drill (proof 1), one partial drill (proof 2) and one install test (proof 3). The pages were then rewritten without that setup's details, and changed again after a second reader's review. Nobody outside that setup has run the generic pages yet.

If you run one, the most useful thing you can send back is the list of what didn't go as written. Open an issue on this repository.

## How this was made

With AI, and openly. A person ran the drills and made the decisions. AI models wrote the scripts on the original setup and the text of this kit. Who did what is in [HOW-THIS-WAS-MADE.md](HOW-THIS-WAS-MADE.md).

## Licence

Text: CC BY 4.0. Code and command lines: MIT. See [LICENSE.md](LICENSE.md).
