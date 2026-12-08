# Proof 1: My backup can be restored without the server it came from

**State:** not rehearsed in this generic form. The drill it comes from was run by a person in November 2026 and passed (see "From the first run"). The command lines on this page were each run once against a throwaway backup (restic 0.19, macOS) by the AI model that wrote the page. That shows the syntax works. It is not a drill.

## Claim

If the server is gone, I can get my files back on another computer, using only the off-site copy and what I have written down, and the files are the same as the originals.

## Why a normal check is not enough

The usual check is "the backup job reported success". That proves a job ran. It does not prove that the copy can be opened, that you still have the password, that the files inside are the right ones, or that any of it works from a machine other than the server.

Backup mistakes show up only when you restore. So restore.

## What you need

- A computer that is NOT the server. A laptop is fine.
- The backup tool installed on that computer.
- The login for the off-site storage and the password of the backup itself, from paper or from a password manager. Not from a password manager that runs on the server you are pretending to have lost.
- About 30 minutes.
- Free disk space for the sample. Test A2 tells you how much.

The restore (tests A and B) must not touch the server. Only the comparison (test C) asks the server for checksums, and in a real emergency that part doesn't exist.

**Times to avoid:** stay 30 minutes clear of the backup job and of any clean-up job that deletes old backups.

**Who types what:** an agent prepares the lines and compares the results. The person types every password, into prompts the agent cannot read.

## Test

The examples use restic, because that is what was run. Any tool with a restore command and a verify option works the same way. Storage that logs in with keys in a settings file has no second password prompt.

Two options appear on every line. `--no-lock` means this computer writes nothing into the backup, which is also why the clean-up job must not be running. `--no-cache` means the tool leaves no copy of the backup's file list on this computer.

**A. The backup opens from the other computer.**

```
restic -r "<repo>" snapshots --no-lock --no-cache
```

Evidence: a table. The newest row for each machine shows the time of its last scheduled backup.

Fail: a password error (you don't have the right one), or a newest row that is days old (the job has been failing quietly).

**A2. You know the paths inside the backup, and the size of your sample.**

```
restic -r "<repo>" ls -l latest --no-lock --no-cache "<folder inside the backup>"
```

This lists one level, with sizes. Then run the restore line from test B with `--dry-run` added. It writes nothing and ends with a summary that includes the size.

Evidence: the real paths, and a sample size that fits on your disk.

Fail: an empty list, or a dry run that would restore zero files. The path is wrong.

**A3. One file can be found by name.**

```
restic -r "<repo>" find --no-lock --no-cache --snapshot latest "<file name>"
```

Evidence: the file's full path inside the backup.

Fail: no path within two minutes. Note: after printing the path, the tool may go on searching in silence. Interrupt it once the path shows.

**B. A sample comes out and verifies.**

Pick a sample that covers every kind of thing you would miss: some documents, photos from across the whole library, the database dumps, the server's own scripts and settings.

```
restic -r "<repo>" restore latest --no-lock --no-cache --verify --target "<scratch folder>" --include "<small folder>" --iinclude "<photo folder>/**/*7.jpg"
```

**Every include adds to the sample. They do not narrow each other.** `--include "<small folder>"` brings that whole folder, so keep it small. `--iinclude "<photo folder>/**/*7.jpg"` adds every photo below the photo folder whose name ends in `7.jpg`, in upper or lower case. That is roughly one photo in ten, from every sub-folder. Keep the quotes. If it matches nothing, your file names end differently: pick another ending.

The files come out under the scratch folder with their full original path.

Evidence: a summary line with a count of restored files that is not zero, then the tool's own verify finishing.

Fail: zero files restored, or any error.

**C. The restored files equal the originals.**

On the other computer, list checksums of what was restored. The list files go in `/tmp`, outside the restored folder.

```
cd "<scratch folder>/<original path>" && find . -type f ! -name .DS_Store -exec shasum -a 256 {} + | LC_ALL=C sort -k 2 > /tmp/restored.sha256
cut -c 67- /tmp/restored.sha256 > /tmp/paths.txt
```

Copy `/tmp/paths.txt` to `/tmp` on the server. There, checksum exactly those files and nothing else:

```
cd "<original path>" && tr '\n' '\0' < /tmp/paths.txt | xargs -0 -r sha256sum | LC_ALL=C sort -k 2 > /tmp/originals.sha256
```

Copy `/tmp/originals.sha256` back to `/tmp` on the other computer and compare:

```
diff -u /tmp/restored.sha256 /tmp/originals.sha256
```

Use `shasum -a 256` on macOS and `sha256sum` on Linux. They print the same format. If `/tmp/paths.txt` is empty, stop: nothing was restored. File names that contain a backslash or a line break need checking by hand.

Evidence: no output from `diff`, or only files that changed after the backup ran. Name those. Don't wave them through.

Fail: any difference you can't explain.

**D. The databases are usable, not just present.**

A database dump can restore byte for byte and still be broken. Test each one on the restored copy, never on the live database. Use the full path, not `~`.

```
gzip -t "<restored dump file>"
gzip -dc "<restored dump file>" | wc -c
sqlite3 "file:<full path of restored database file>?immutable=1" "PRAGMA integrity_check;"
```

Evidence: no output from `gzip -t`, a size that is not zero, and `ok` from the integrity check.

Fail: any other answer.

## Drill

This page is the blueprint. The drill itself is a card written for your setup, one action per step. A worked example is in [cards/example-restore-card.md](../cards/example-restore-card.md).

The card must cover tests A to D, one step a machine can't do (**open a restored photo and look at it**), and the clean-up at the end.

Three things the card must say, because each one stopped the first run:

- **Nothing shows while you type or paste a password.** That is normal.
- **Which password a prompt wants.** There are usually two: the storage login and the backup's own password.
- **When a command looks stuck but isn't**, and when to interrupt it.

## Pass

- The newest backup of each machine is from its last scheduled run.
- The sample restored with a non-zero count, and the tool's verify finished.
- Every restored file matches its original, or is named as changed after the backup.
- Every database dump unpacks, is not empty, and every database passes its own check.
- A person opened a restored photo and saw the photo.
- The scratch folder and the three list files are deleted again, on both machines.

## What this proof does not cover

- A full restore of everything, and bringing a service back to life from its database dump. That takes hours and needs its own procedure and its own test.
- A computer that is not prepared: no backup tool installed, no saved storage address. Try that once too.
- File kinds that were not in the sample. If the sample was JPEG photos, videos and raw files are unproven.
- Whether a dump is complete. `gzip -t` shows that the archive unpacks, not that the dump inside holds everything.
- The newest writes of a database that was copied while in use. The integrity check reads the main file only.

## Run it again when

- the backup tool, the storage or either password changes
- a new kind of data starts being backed up
- once a year, on a fixed date

## From the first run

Run by the owner in about 12 minutes. The AI model that read along had also written the compare script. About 170 files, all identical to the originals or explained. Three things did not go as written:

- **The file search looked stuck.** The tool printed the path and then went on searching the rest of the backup in silence, for minutes. The next line got pasted too early. The card now says to interrupt the search once the path shows.
- **The compare step said FAIL twice, wrongly.** The backup was fine. The compare script opened two database copies read-only, which their format (SQLite in WAL mode) refuses for a copy without its helper files. Opening them as fixed files fixed it; the third run passed. A proof can have bugs too. "FAIL" is a reason to look, not yet a verdict.
- **A file the test itself created was counted.** Looking into the restored folder made the file manager write a hidden file (`.DS_Store` on macOS), which the compare then listed as a difference. The compare now skips it.

The compare lines in test C are a rewrite of that script for this page. They have run on test files, not yet on a real backup.
