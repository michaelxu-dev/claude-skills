# apple-testflight

**Send an iOS build to TestFlight from Claude Code, and keep a record of every upload.**

Part of [claude-skills](../../README.md). The next step after it is
[`apple-release`](../apple-release).

## Commands

| Command | What it does |
| --- | --- |
| `/apple-testflight` | Check, build, commit, push, upload and record |
| `/apple-testflight iPad: full-screen layout` | The same, with your own note on what is new |
| `/apple-testflight list` | Show the builds sent so far; changes nothing |
| `/apple-testflight retry` | Upload the same build again after a failure |

Without a note, Claude writes one from the commits since the last build.

## What happens

1. **Look.** Claude reads the Git status, the recent commits and the upload record. It
   asks before including changes it did not make, or when nothing in the app has changed.
2. **Build.** `./run-ipa.sh --bump` runs your checks, raises the build number, archives
   and exports. If a check fails, it stops there.
3. **Commit and push** the new build number, with a title such as
   `1.1.0 (27): iPad: full-screen layout`.
4. **Upload** the archive to App Store Connect with `xcodebuild`.
5. **Record** the result in `uploads.md`, then commit and push that too.
6. **Report** what was sent and what is left for you.

Typing the command is the go-ahead for all of these steps. It is not the go-ahead to
submit for App Review, add the build to a TestFlight group or release anything.

## Set up

Your project needs a `run-ipa.sh` in the root of its repo. If there is none, the skill
offers to add one from [the template](templates/run-ipa.sh). The template:

- finds the one Xcode project in the root or one folder down
- uses the project's name as the scheme (set `SCHEME` if yours differs)
- can build through a workspace (set `WORKSPACE`, for example with CocoaPods)
- runs `./run-checks.sh` first, if that file exists and is executable

To keep a failing build from being sent, put your tests in `run-checks.sh`:

```bash
#!/bin/zsh
set -e
xcodebuild test -scheme MyApp -destination "platform=iOS Simulator,name=iPhone 17"
```

```bash
chmod +x run-ipa.sh run-checks.sh
```

Without a `run-checks.sh`, the template says `packaging without tests` and goes on.
Add the `build/` folder beside your Xcode project to `.gitignore`.

Signing and uploading use the Apple account in **Xcode › Settings › Apple Accounts**.
The skill never asks for a password.

## Example

Before uploading, Claude checks what would be sent. This sends nothing:

```
$ upload.sh --check
app:     com.example.MyApp
build:   1.1.0 (27), archived 2026-12-29 14:01
record:  store/uploads.md (new)
sent:    not in the record
```

Then it uploads and adds a row to the record:

```
$ upload.sh "iPad: full-screen layout"
Uploading com.example.MyApp 1.1.0 (27)
| 2026-12-29 14:01 | 1.1.0 (27) | uploaded | iPad: full-screen layout | 0424522 |
```

Sending the same build again is refused:

```
$ upload.sh "iPad: full-screen layout"
1.1.0 (27) is in store/uploads.md as sent already.
```

You don't need to run `upload.sh` yourself; the skill does.

## The record

The record is the first of `store/uploads.md`, `docs/uploads.md` or `uploads.md` that
exists. If none does, a new one goes in `store/` or `docs/` when your project has that
folder, or in the root.

| Result | Meaning |
| --- | --- |
| `uploaded` | Apple has the file and is processing it |
| `already there` | Apple already had this build number |
| `FAILED: <reason>` | Not sent, with the first error from `xcodebuild` |

## Safeguards

**In the script**

- An archive whose build number differs from the project's is refused.
- A build already recorded as sent is refused.
- Failed uploads are recorded too, and the path of the full log is shown.
- It has no code to submit a version for review.

**In the skill's instructions**

- Unfamiliar uncommitted changes are shown to you before they are included.
- Raising the version, such as 1.1.0 to 1.2.0, is left to you.
- Rows in the record are never edited or deleted. A correction is a new row.

## Limits

- One Xcode project per repo, with `CURRENT_PROJECT_VERSION` as a single whole number in
  the project file. Values kept only in `.xcconfig` files are not read.
- `uploaded` means Apple received the file. TestFlight can still reject it during
  processing, so App Store Connect has the last word.

## Troubleshooting

| Message | What to do |
| --- | --- |
| `No run-ipa.sh here` | Let the skill add the template |
| `The archive is … but the project is at build …` | Run `./run-ipa.sh` again |
| `Expected one Xcode project, found: …` | The repo has none, or more than one, where it looks |
| `No DEVELOPMENT_TEAM` | Choose a team in Xcode › Signing & Capabilities |
| `FAILED`, about an account or sign-in | Sign in again in Xcode › Settings › Apple Accounts, then `/apple-testflight retry` |
