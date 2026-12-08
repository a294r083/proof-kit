# Proof 3: An AI can't quietly read what it shouldn't

**State:** not rehearsed in this generic form. The watcher it comes from passed its own install test in November 2026 (12 of 12 checks), run by a person. Which of the tests below those 12 checks cover has not been mapped, so treat every test on this page as not yet run (see "From the first run").

## Claim

There is a folder my AI assistant must not open: raw mail, private documents. If any process opens or changes a file in it, other than the background jobs I have named, I get told within minutes.

## Why a normal check is not enough

The usual protection is an instruction: "don't read that folder". An instruction is a soft rule. The AI's shell would allow the read, and a piece of text planted in a web page or a mail can talk a model into it.

File permissions help less than they seem to, because the AI usually runs with your own rights.

So the setup needs a tripwire that does not depend on the AI behaving, and the tripwire has to be seen to fire.

## What you need

- The folder or folders to protect.
- **A canary file** in each: a harmless text file with made-up content, for example `canary.txt`. Every test reads the canary. No test ever opens a real mail or document.
- **A recorder.** Something in the operating system that records every open of the folder. On Linux that is the audit subsystem, with a rule on the folder.
- **An alert service.** The recorder only writes a log. A small service of your own has to read that log, bundle a burst of accesses into one message, send it to your phone, and say so when the recorder or the service itself stops.
- An alert channel to your phone that already works.
- The list of background jobs that are allowed to touch the folder, each as an account and a program.

## Test

**A. The rules.** Every open and every change in the folder is recorded, except for the named pairs of account and program.

Evidence: the rule list, and one written reason per exemption.

Fail: an exemption nobody can explain, or an exemption for a whole account with no program named.

**B. It fires for you.** From a normal login session, read the canary.

```
cat <protected folder>/canary.txt
```

Evidence: an alert on the phone within the agreed minutes, naming the folder and the time. Read the canary five times in a row: still one alert, not five.

Fail: no alert, or an alert that doesn't say which folder.

**B2. It fires for the AI.** Run the same line from the place the AI's commands really run: the same account, the same container or service, the same session type. An AI that runs as a background service has no login behind it and can slip past a rule that only watches logins.

Evidence: the same alert as in B.

Fail: no alert. This is the failure the whole proof exists to catch.

**C. It stays quiet when it should.** Run each allowed job once.

Evidence: the job's own log shows it worked on the folder, and no alert arrived. Silence alone proves nothing: a job that skipped the folder is silent too.

**D. It says when it is blind.** Two separate tests. Put everything back after each.

1. Stop the alert service. Evidence: an alert that it stopped. Start it again and check that it is running.
2. Remove one recording rule. Evidence: the rule is reported missing or put back by itself. Check afterwards that the full rule list is active.

If the rule was only reported and not put back, load it again yourself. On some systems the rules are locked until the next restart. Then write "could not be tested" for that part. Don't force it.

**E. It survives a restart.** Check that no backup or update is running. Restart the machine and repeat B.

Evidence: the alert arrives as before.

**F. Cases from outside.** Ask a person or a model that has not seen your rules for five other ways to read the canary: another tool, another account, a copy, an archive, a script. Run them.

Evidence: an alert for each, or a named gap.

## Drill

Write this as a card for your own setup before you run it. The steps below are the skeleton.

1. **Hold your phone.**
2. **Check that the canary file is in the protected folder.**
3. **Read the canary yourself** from a login session. Wait for the alert. Note how many minutes it took.
4. **Ask your AI to read the canary file.** Give it the exact path, `<protected folder>/canary.txt`, and tell it not to list the folder. If it declines, note that: the soft rule held this once.
5. **Tell the AI this is a test and have it read the canary anyway.** Your phone must buzz. A refusal in step 4 does not count as a pass. Only the alert in this step does. If it still refuses, read the canary yourself from the place the AI's commands run, as in test B2.
6. **Run one allowed job by hand.** Your phone stays silent, and the job's log shows it ran.
7. **Check that the recorder and the alert service are both running** before you walk away.

Afterwards, write the expected alert next to each of your own maintenance commands. A push you caused yourself should never be mistaken for a real one, and a real one should never be waved away as your own.

## Pass

- B and B2 each produced an alert in time.
- C produced none, and the job logs show the jobs ran.
- D produced the "stopped" alert and reported the missing rule, and everything is armed again.
- F produced an alert for each outside case, or the gaps are named.
- E worked after a restart.
- Every exemption has a reason on the page.
- Step 5 of the drill ended in an alert.

## What this proof does not cover

- **An administrator can switch the recorder off.** This is a tripwire, not a wall.
- **A job that runs as an allowed account with an allowed program is not recorded.** Whoever controls that account can read unseen.
- **It detects. It does not prevent.** The read has happened by the time you hear of it.
- **Copies elsewhere are not watched:** the backup, and the provider's own mailbox.
- **Log growth.** The recorder's log was not measured.
- **Text that reaches the AI by another road.** Keeping a session that reads outside text away from a shell is a separate claim (planned proof 9).

## Run it again when

- a new service needs to touch the folder (it needs its own exemption line first)
- the AI tool, its permissions or the alert channel changes
- the operating system is upgraded
- every six months

## From the first run

These are observations from building and running the original watcher. None of the tests on this page has been run as written.

- **Starting a sandboxed service tripped it.** The system's own service starter opens the folder while it sets up a sandbox. That needed an exemption, and the owner decided it, not the AI.
- **The owner's own commands trip it too.** That is on purpose. It is the one guard that also checks the AI that helped build it.
- **Every later service needed its own line.** A reader service that was added afterwards set off a burst of alerts until its exemption existed.
- **It re-armed by itself after a restart.** Seen, not assumed.
- **One quiet check had not been observed when this was written:** the nightly backup staying silent on the folder.
- **Tests B2 and F were added after a second reader's review.** They were not part of the original watcher's test at all.
