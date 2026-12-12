# Proof 2: Paper alone gets me back in

**State:** partly, and not rehearsed in this generic form. On the setup it comes from, a person typed the storage login and the backup passwords from paper in November 2026, and they worked. The password-manager lines on the sheet have not been tried (see "From the first run").

## Claim

With the paper sheet and a second device I trust, I can reach my backups and my passwords. Not my own phone, not my own laptop, nothing from memory.

## Why a normal check is not enough

The usual check is "I wrote the recovery codes down". Untested paper fails in dull ways:

- two characters that look the same on paper
- a password that was changed after the sheet was printed
- a login address that has moved since
- a second factor that lives on the phone you just lost
- a recovery route that leads back to the account you are locked out of

None of these shows until someone types from the sheet.

## What you need

- The paper sheet, fetched from where it really lives.
- **A second device you trust:** best a spare computer of your own (a clean user account on that spare is fine). The computer of someone you trust is second best, and only for the browser steps. Use a private browser window. **Never a public, shared or work computer.** You are about to type the keys to everything.
- The backup tool on that device, if you run step 4.
- 30 minutes.

The drill must not use your password manager, the authenticator on your phone, or anything you remember that is not on the sheet. If you had to remember something, write down what. It is either a gap or a decision. The one exception is in step 6.

## Test

An agent can do all four without ever seeing a secret. It works with names and dates, never values.

**A. Inventory.** List what the sheet is meant to unlock, by name. For each account: the address you log in at (some services have more than one region), the login name, the password, the recovery code, and anything extra the service asks for on a new device. Add each backup's own password, the password of any offline export, and where that export is kept. The sheet carries its print date.

Evidence: a saved list with no "missing" entries, or with the missing ones named.

**B. The recovery chain.** For each root account (password manager, mailbox, domain, storage, mobile contract), answer two questions. How do I get back in without the password? How do I get back in without the second factor? Write the answers as a table and look for two things:

- **a loop:** account A recovers through B, and B recovers through A
- **a single key:** one account that, once lost, takes the others with it

Evidence: a saved table with no loop, or with each loop named and accepted on purpose.

**C. Staleness.** For each line on the sheet, compare the date the secret last changed with the print date on the sheet. Most password managers show "last changed" without showing the value.

Evidence: no secret is newer than the sheet.

**D. What is left off on purpose.** Some things are better kept off paper. Write down which and why.

Evidence: a short list, each entry with its reason.

Keep the saved list and table in a private place. They hold no secrets, but they are a map.

## Drill

Write this as a card for your own services before you run it. The steps below are the skeleton.

1. **Fetch the sheet.** Note how long that takes. A sheet you can't reach within a day is a finding of its own.
2. **Open a private browser window** on the trusted second device.
3. **Log in to the off-site storage** with the address, name and password from the sheet. You should see your backup's files.
4. **Open the backup** with its own password, typed from the sheet. This is [proof 1](01-backup-restore.md), test A. Keep `--no-cache` on the line so the tool leaves nothing behind. On a device that is not your own, skip this step and record it as skipped.
5. **Log in to the password manager's web vault** with the address, name and master password from the sheet. It will ask for the second factor. If it also sends a check code to your mailbox, that mailbox is part of your recovery chain: log in to it from the sheet as well. If the sheet can't get you into the mailbox, that is a finding.
6. **Stop here and read what the recovery code does before you use it.** On at least one widely used password manager, entering the recovery code switches every two-step method off and replaces the code with a new one. Every other copy of your sheet then holds a dead code. Others behave differently; read your service's own help page.
   - If you decide not to run it, record this proof as **partly**. That is an honest result.
   - If you run it: have your authenticator and security keys at hand for this one step, switch every two-step method back on straight away, log out and in again to test them, and note the new code for the reprint in step 9.
7. **Open the offline export** with its password from the sheet, using the tool named on the sheet. On a device that is not your own, skip this step and record it as skipped.
8. **Clean up the second device.** Close the export, delete any unpacked copy, log out of the storage and the vault, close the private window and any terminal window.
9. **If anything changed:** correct the sheet, reprint it, type the changed lines once from the new print, replace every copy, and only then destroy the old ones.
10. **Put the sheet back.**

## Pass

- Every line on the sheet was typed by hand from paper and worked. If any line was skipped, the result is **partly**, and the ledger names the skipped lines.
- Nothing was needed that is not on the sheet, or the exception is written down as a decision.
- The recovery table has no loop that wasn't accepted on purpose.
- The inventory and the table are saved, with the date.
- The second device is cleaned up, and the sheet is current and back in its place.

## What this proof does not cover

- Setting up a replacement laptop or phone afterwards.
- Getting the second factor onto a new phone.
- Someone else doing it. If a partner or relative would have to, run the drill once with them typing.

## Run it again when

- any secret on the sheet changes
- the login address of any account on the sheet changes
- once a year, on a fixed date

## From the first run

- **One password had characters that can't be told apart on paper.** It was replaced with one that has none, written down, and typed from paper again.
- **A loop turned up.** The mailbox recovered through an address on a domain the owner controls, and that domain's account recovered through that mailbox. One login was the key to both. A separate recovery mailbox at a different provider broke the loop.
- **A login address had changed after printing.** The sheet named the old one. It is on the list for the reprint.
- **The sheet held no SSH key, and that was kept so on purpose.** The sheet already unlocks the password manager, which holds the key. In the case where only paper is left, the servers are gone anyway, so the paper route goes straight to the off-site storage.
- **The password-manager lines are still untested.** Step 6 is the reason. This page says "partly" until someone has run it.
