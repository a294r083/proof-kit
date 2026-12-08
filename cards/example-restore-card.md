# Example drill card: prove the backup restores, on the laptop

This is a worked example of a card for [proof 1](../proofs/01-backup-restore.md). It is written for one common shape: a macOS or Linux laptop, restic, off-site storage reached over SFTP with a password, and a Linux server that the laptop reaches as `<server>`. Your card will have your own names in place of every `<angle bracket>`.

**State:** example, not rehearsed in this form. Adapted from a card that a person ran in November 2026.

**Use this card when:** you want to prove the backup restores, while the server is still there to compare against.

**Not this card when:** the server is really gone and you need your files back. That needs its own card: the same steps 1 to 5, no compare, and **no delete at the end**. Also not when the server runs and you only need one deleted file; restore that on the server.

**Takes:** 30 minutes.

**You need:**

- the laptop, with restic installed
- the storage login password and the backup password, from paper or the password manager
- this card with your own values filled in

**Never run this while the backup or its clean-up job is running.**

## Steps

1. **Do:** make an empty folder for the test.
   **Where:** on the laptop, in a terminal window.
   **Type:** `mkdir "$HOME/restore-test"`
   **You should see:** nothing, just a new prompt.
   **If not:** `File exists` means a folder is left from an earlier run. Stop and look at what is in it. Don't delete it blind.

2. **Do:** open the backup.
   **Where:** same window.
   **Type:** `restic -r "<repo>" snapshots --no-lock --no-cache`
   **You should see:** first a question for the storage login password, then `enter password for repository:`, which wants the backup password. Nothing shows while you type either one. That is normal. Then a table. The newest row for each machine shows last night's backup time.
   **If not:** `Permission denied`: the storage password was wrong, it asks again. `wrong password or no key found`: the backup password was wrong, run the line again. Newest row is days old: the backup has been failing. Note the date and go on.

3. **Do:** look at the paths inside the backup.
   **Where:** same window.
   **Type:** `restic -r "<repo>" ls -l latest --no-lock --no-cache "<folder inside the backup>"`
   **You should see:** the folders and files one level down, with their sizes and full paths. Check that the paths in step 5 start the same way.
   **If not:** an empty list: the folder name is wrong. Try the folder above it.

4. **Do:** find one file by its name.
   **Where:** same window.
   **Type:** `restic -r "<repo>" find --no-lock --no-cache --snapshot latest "<file name>"`
   **You should see:** a line `Found matching entries` and under it the file's full path. **Then press Ctrl+C.** After printing the path the search may go on in silence for many minutes. Interrupting it is safe; it was only reading. Wait for the prompt to come back before the next step.
   **If not:** no path within two minutes: press Ctrl+C and check the spelling of the file name.

5. **Do:** get the sample out.
   **Where:** same window.
   **Type:** `restic -r "<repo>" restore latest --no-lock --no-cache --verify --target "$HOME/restore-test" --include "<small folder>" --iinclude "<photo folder>/**/*7.jpg"`
   **You should see:** a progress line for up to a few minutes, then a line starting `Summary: Restored` with a number that is not zero, then `finished verifying`.
   **If not:** zero files restored: a path doesn't match. Go back to step 3. It runs longer than 15 minutes: leave it running and note what the progress line says.

6. **Do:** list checksums of the restored files.
   **Where:** same window.
   **Type:** `cd "$HOME/restore-test/<original path>" && find . -type f ! -name .DS_Store -exec shasum -a 256 {} + | LC_ALL=C sort -k 2 > /tmp/restored.sha256`
   **You should see:** nothing, just a new prompt.
   **If not:** `No such file or directory`: the original path is wrong. Look inside `restore-test` to see where the files came out.

7. **Do:** make the list of file names.
   **Where:** same window.
   **Type:** `cut -c 67- /tmp/restored.sha256 > /tmp/paths.txt`
   **You should see:** nothing, just a new prompt.

8. **Do:** send the list of names to the server.
   **Where:** same window.
   **Type:** `scp /tmp/paths.txt <server>:/tmp/paths.txt`
   **You should see:** one line with `paths.txt` and `100%`.
   **If not:** a login error: fix the server login first. Nothing has changed on the server so far.

9. **Do:** have the server checksum exactly those files.
   **Where:** same window.
   **Type:** `ssh <server> 'cd "<original path>" && tr "\n" "\0" < /tmp/paths.txt | xargs -0 -r sha256sum | LC_ALL=C sort -k 2 > /tmp/originals.sha256'`
   **You should see:** nothing, or lines saying `No such file or directory` for files that were deleted on the server since the backup.
   **If not:** `Permission denied` for many files: the server login may not read them. Stop and note it.

10. **Do:** fetch the server's list.
    **Where:** same window.
    **Type:** `scp <server>:/tmp/originals.sha256 /tmp/originals.sha256`
    **You should see:** one line with `originals.sha256` and `100%`.

11. **Do:** compare the two lists.
    **Where:** same window.
    **Type:** `diff -u /tmp/restored.sha256 /tmp/originals.sha256`
    **You should see:** nothing at all. No output means every file is identical.
    **If not:** ignore the two header lines starting `---` and `+++`. Below them, each line starting with `-` or `+` names a file that differs. Files changed after last night's backup are expected. Anything else: stop, change nothing, delete nothing.

12. **Do:** check that a packed database dump unpacks.
    **Where:** same window.
    **Type:** `gzip -t "$HOME/restore-test/<path of a dump file>"`
    **You should see:** nothing at all.
    **If not:** any message: note the file and stop.

13. **Do:** check a restored database file.
    **Where:** same window.
    **Type:** `sqlite3 "file:$HOME/restore-test/<path of a database file>?immutable=1" "PRAGMA integrity_check;"`
    **You should see:** `ok`
    **If not:** any other answer: note the file and stop.

14. **Do:** open a restored photo.
    **Where:** in the file manager, in `restore-test`.
    **You should see:** the photo, shown normally.
    **If not:** no photo there: none matched the name ending. Go back to step 5 with another ending.

15. **Do:** delete the test files and lists on the laptop. Only after steps 11 to 14 are done.
    **Where:** same window.
    **Type:** `cd "$HOME" && rm -r "$HOME/restore-test" /tmp/restored.sha256 /tmp/paths.txt /tmp/originals.sha256`
    **You should see:** nothing, just a new prompt.
    **If not:** it asks about a write-protected file: answer `y`.

16. **Do:** delete the lists on the server.
    **Where:** same window.
    **Type:** `ssh <server> 'rm /tmp/paths.txt /tmp/originals.sha256'`
    **You should see:** nothing, just a new prompt.

17. **Do:** close the terminal window.
    **You should see:** the window gone.

## Done when

Step 11 showed no unexplained difference, steps 12 and 13 passed, a photo opened in step 14, and the test files and lists are gone on both machines.

## Stuck

- The laptop has no restic and no saved storage address: that is a different card, and it may not exist yet. Say so in the ledger.
- You need everything back, not a sample: this card doesn't cover a full restore.
