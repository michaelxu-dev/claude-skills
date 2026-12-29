---
name: apple-testflight
description: Build an iOS app, upload it to TestFlight and record it in the project's uploads.md; or show which builds were uploaded. Use when the user types /apple-testflight, asks to send a build to TestFlight or App Store Connect, or asks which builds were sent. Not for making a build without uploading it, and never for submitting to App Review.
---

# Send a build to TestFlight

It works on the project this session is in; if that is not clear, ask which app.
Run commands from that repo's root, outside the sandbox: signing and Xcode's
account need it. Read the project's CLAUDE.md first if it has one; its rules come
before these. Answer in the user's language, keeping terms such as build, commit
and TestFlight in English.

The argument given: $ARGUMENTS

- `list`: only show the project's record, newest first: `uploads.md` in `store/`,
  `docs/` or the root. Change nothing.
- `retry`: the last upload failed. Go to step 4 with the same build.
- Anything else, or nothing: all the steps below. Text given says what is new;
  without it, take that from the commits and changes since the last build.

Being asked for this is the go-ahead to commit, push and upload. It is **not**
the go-ahead to submit for App Review, add the build to a TestFlight group,
release, change prices, deploy a server or touch a live database.

The upload script is `${CLAUDE_SKILL_DIR}/upload.sh`. What belongs to a project is
its own `run-ipa.sh` (checks, build number, archive) and its record.

## Steps

1. **Look.** `git status --short`, `git branch --show-current`, the recent
   commits, `upload.sh --check` (sends nothing), and the last rows of the record.
   - Uncommitted changes that this conversation did not make: say what they are
     and ask before including them.
   - No change to the app since the last build sent: say so and ask whether
     another is wanted.
   - The app relies on server changes that are not deployed: say so before
     uploading.
   - No `run-ipa.sh`: say so, and offer to add one from
     `${CLAUDE_SKILL_DIR}/templates/run-ipa.sh`, set to the project's scheme and to
     run its own tests. Upload nothing until the user agrees.
2. **Build.** `./run-ipa.sh --bump`: every check, then the next build number and
   the archive. It takes a few minutes. If a check fails, stop, show it, and
   upload nothing. If the current build is archived, was never sent, and nothing
   has changed since, skip this step. The version (1.0.1, 1.1.0) is the user's to
   raise: ask, if the current one is already released.
3. **Commit and push.** Follow the titles the repo's log uses for builds, such as
   `1.1.0 (18): <what is new>`. If the project keeps a list of versions, add this one.
4. **Upload.** `${CLAUDE_SKILL_DIR}/upload.sh "<what is new, one line>"`.
   It adds a row to the record, also when it fails.
   - `uploaded`: Apple has it and is processing it.
   - `already there`: Apple had that number already. Fine if this very build was
     sent before; otherwise a new number is needed.
   - `FAILED`: show Apple's reason. A closed version (it is on the App Store
     already) needs a higher version: ask. If the account's sign-in has run
     out, the user signs in again on the Mac: Xcode › Settings › Apple
     Accounts. Do not try passwords or other accounts.
5. **Commit the record** as `Uploads: <version> (<build>)`, and push.
6. **Report**, briefly: the app, the build, uploaded or not, what is new, and
   what is left for the user: once Apple has processed it, add it to the
   TestFlight group. `/apple-release` prepares the App Store version after that.
   While a version is in review, remind them not to swap the new build into it.

Never edit or delete rows already in the record; a correction is a new row.
