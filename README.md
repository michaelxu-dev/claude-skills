# iOS Release Automation for Claude Code

**Two Claude Skills that take an iOS app from Xcode to TestFlight to a finished
App Store Connect page. You approve the plan, and you press Submit.**

[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin%20%C2%B7%202%20skills-D97757?logo=claude&logoColor=white)](#install)
[![macOS only](https://img.shields.io/badge/macOS-only-000000?logo=apple&logoColor=white)](#requirements)
[![Xcode](https://img.shields.io/badge/Xcode-147EFB?logo=xcode&logoColor=white)](#requirements)
[![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white)](#requirements)
[![dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](skills)

```
/apple-testflight      run checks, bump the build, archive, commit, push, upload
/apple-release         prepare the App Store version, then stop before Submit
```

```mermaid
flowchart LR
    A["/apple-testflight<br/>checks, builds,<br/>uploads"] --> B["You test<br/>the build"]
    B --> C["/apple-release<br/>shows its plan"]
    C --> D["You<br/>approve"]
    D --> E["It applies<br/>and verifies"]
    E --> F["You press<br/>Submit"]
    F ~~~ G[" "]
    classDef skill fill:#D97757,stroke:#D97757,color:#fff
    classDef space fill:none,stroke:none
    class A,C,E skill
    class G space
```

## The problem

Every iOS update repeats the same chores: raise the build number, archive, upload,
create the version, paste What's New into each language, replace screenshots, pick
the build. None of it is hard, but it is tedious, and it is easy to upload an old
archive or miss a language.

These skills hand the chores to Claude Code and leave the decisions with you.

## The two skills

| | [`apple-testflight`](skills/apple-testflight) | [`apple-release`](skills/apple-release) |
| --- | --- | --- |
| **Use it to** | Send a build to TestFlight | Prepare a version on App Store Connect |
| **It handles** | Checks, build number, archive, commit, push, upload | Version, What's New, screenshots, build selection |
| **You decide** | When to send, and who tests it | Whether the plan is right, and when to submit |
| **Signs in with** | The Apple account in Xcode | An App Store Connect API key, kept in the Keychain |
| **Leaves behind** | A row in `uploads.md` for each upload attempt | A `release/<version>.json` file in your repo |
| **Read-only mode** | `/apple-testflight list` | `/apple-release status` |

## Manual and automated

| Step | By hand | With these skills |
| --- | --- | --- |
| Run the tests | Remember to | Your `run-checks.sh` runs first; a failure stops the build |
| Raise the build number | Edit it in Xcode | Raised for each new build |
| Archive and upload | Xcode Organizer or Transporter | One command |
| Know what was sent | Memory, or App Store Connect | Date, build, result, note and commit in `uploads.md` |
| Write What's New | Paste it into each language | Drafted by Claude, reviewed by you, kept in Git |
| Replace screenshots | Drag and drop for each language | Uploaded from your repo, then compared by checksum |
| Check nothing is missing | Click through the pages | Read back from Apple and reported |
| **Submit for Review** | **You** | **Still you** |

## Install

In Claude Code:

```
/plugin marketplace add michaelxu-dev/claude-skills
/plugin install apple@michaelxu-dev
```

Then type `/apple-` and choose a skill from the list.

<details>
<summary>Install without the plugin system</summary>

```bash
git clone https://github.com/michaelxu-dev/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/skills/apple-testflight claude-skills/skills/apple-release ~/.claude/skills/
```

</details>

<details>
<summary><code>EPERM: operation not permitted, rename</code> on Windows</summary>

Another program, such as an editor with the `.claude` folder open, may be holding the
files. Close it and try again. These two skills still need a Mac to run.

</details>

### Requirements

- A Mac with Xcode, signed in to your Apple Developer account
- Node.js 20 or later, for `apple-release`
- A Git repo with a remote and one Xcode project
- An app already on the App Store, for `apple-release`: the first version is made by hand

### Set up

- **`apple-testflight`** needs a `run-ipa.sh` in your project. If there is none, it
  offers to add one. [Details](skills/apple-testflight#set-up)
- **`apple-release`** needs an App Store Connect API key, once on each Mac.
  [Details](skills/apple-release#set-up)

## What it looks like

`/apple-release` shows its plan before it changes anything on App Store Connect:

```
MyApp (com.example.MyApp)

Plan for 1.1.0 (27), from store/release/1.1.0.json:
- make version 1.1.0
- once Apple approves it: released automatically
- What's New, en-US:
    • iPad: the app now fits the full screen
- What's New, zh-Hans:
    • 支持 iPad 全屏
- APP_IPAD_PRO_3GEN_129 en-US: 2 pictures
- APP_IPAD_PRO_3GEN_129 zh-Hans: 2 pictures
- build 27: VALID

Nothing changed. Add --apply to do it.
```

You say yes, and Claude runs it again with `--apply`. When Apple's copy matches the
plan, it ends with:

```
Ready, not submitted: https://appstoreconnect.apple.com/apps/<app id>/distribution/ios/version/inflight
```

`/apple-testflight` adds a row to the project's `uploads.md`:

| Time (this Mac) | Build | Result | What is new | Commit |
| --- | --- | --- | --- | --- |
| 2026-12-29 14:01 | 1.1.0 (27) | uploaded | iPad: full-screen layout | 0424522 |

## Safeguards

An AI agent with access to your App Store account should have firm limits. The ones
that matter most are in the scripts, not only in the prompt.

| Principle | How it works | Enforced by |
| --- | --- | --- |
| **Human in the loop** | No submit or release command exists. The release script rejects any write outside versions, their texts and their screenshots | Script |
| **Preview before execution** | `prepare` only reads. A write without `--apply` is refused | Script |
| **Explicit approval** | Claude shows the plan and waits for your OK before using `--apply` | Skill instructions |
| **Credential protection** | The API key is kept in the macOS Keychain and never printed. Uploads use Xcode's own sign-in | Script |
| **Post-execution verification** | Texts, build, release type and the screenshots it sent are read back from Apple and compared | Script |
| **Traceability** | Each upload attempt is recorded with its commit, including failures | Script |
| **Reliability** | An archive older than the project is refused. An interrupted release run can be repeated | Script |

Typing `/apple-testflight` is itself the go-ahead to commit, push and upload. It asks
first if it finds uncommitted changes it did not make. For a look without changes, use
`/apple-testflight list`.

## Why I built this

I built these two skills while developing and releasing my own iOS apps. Each update
meant the same manual steps, and they took time I wanted to spend on the apps, so I
automated them.

I have worked in cybersecurity and security automation for over 15 years. There, you
don't give automation more access than it needs, you look before you change anything,
and you check the result afterwards. I wanted AI-powered developer tools to work the
same way.

## Feedback

If this saves you a trip through App Store Connect, a ⭐ helps other iOS developers
find it. Bug reports, questions and ideas are welcome in
[Issues](https://github.com/michaelxu-dev/claude-skills/issues). I would especially
like to hear about project setups where it does not work yet.

## License

[MIT](LICENSE). Not affiliated with Apple or Anthropic.
