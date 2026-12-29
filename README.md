# claude-skills

**Ship an iOS app from Claude Code: one command to TestFlight, one more to a
finished App Store page. You press Submit.**

[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin%20%C2%B7%202%20skills-D97757?logo=claude&logoColor=white)](#install)
[![macOS only](https://img.shields.io/badge/macOS-only-000000?logo=apple&logoColor=white)](#you-need)
[![Xcode](https://img.shields.io/badge/Xcode-147EFB?logo=xcode&logoColor=white)](#you-need)
[![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white)](#you-need)
[![dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](skills)

```mermaid
flowchart LR
    A["Your code"] --> B["/apple-testflight"]
    B --> C["You try it<br/>on TestFlight"]
    C --> D["/apple-release"]
    D --> E["You press<br/>Submit for Review"]
    style B fill:#D97757,stroke:#D97757,color:#fff
    style D fill:#D97757,stroke:#D97757,color:#fff
```

| Skill | What it does |
| --- | --- |
| 🚀 [`apple-testflight`](skills/apple-testflight) | Runs your checks, raises the build number, archives, commits, uploads to TestFlight and keeps a record of every build sent |
| 📦 [`apple-release`](skills/apple-release) | Makes the new version on App Store Connect, fills in What's New in every language, uploads screenshots, chooses the build, and checks nothing is missing |

`/apple-release` shows its plan before it touches anything:

```
Plan for 1.1.0 (27), from store/release/1.1.0.json:
- make version 1.1.0
- once Apple approves it: released automatically
- What's New, en-US:
    • iPad: the app now fits the full screen
- APP_IPAD_PRO_3GEN_129 en-US: 6 pictures
- build 27: VALID

Nothing changed. Add --apply to do it.
```

## What they will not do

- **Submit or release.** `apple-release` has no code for it, and its script refuses
  any change outside versions, their texts and their screenshots.
- **Change anything unseen.** You see the plan first, and nothing is written until
  you agree. Afterwards everything is read back from Apple and compared.
- **Spread your key.** It stays in the macOS Keychain and is never printed.

## You need

- A Mac with Xcode, signed in to your Apple Developer account
- Node.js 20 or later
- An app that is already on App Store Connect. `apple-release` is for updates: the
  first version of an app is made by hand

## Install

In Claude Code:

```
/plugin marketplace add michaelxu-dev/claude-skills
/plugin install apple@michaelxu-dev
```

Or copy just the ones you want:

```
git clone https://github.com/michaelxu-dev/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/skills/apple-testflight claude-skills/skills/apple-release ~/.claude/skills/
```

<details>
<summary><code>EPERM: operation not permitted, rename</code> on Windows</summary>

Another program, such as an editor with the `.claude` folder open, may be holding the
files. Close it and try again. These two skills still need a Mac to run.

</details>

## Set up

**`apple-testflight`** needs a `run-ipa.sh` in your project. If there is none, it
offers to add one from [the template](skills/apple-testflight/templates/run-ipa.sh).
Put your tests in a `run-checks.sh` beside it, and no build is sent when they fail.

**`apple-release`** needs an App Store Connect API key, once on each Mac:

1. App Store Connect › Users and Access › Integrations › App Store Connect API ›
   Team Keys: make a key with the role **App Manager**.
2. Download the `.p8` file. Apple gives it only once, so keep a copy in a password
   manager. Never commit it or paste it in a chat.
3. Run this with the Issuer ID shown on the same page (adjust the path if you
   installed the plugin, or just ask Claude to run `/apple-release setup`):

```
node ~/.claude/skills/apple-release/release.mjs setup ~/Downloads/AuthKey_XXXXXXXXXX.p8 <Issuer ID>
```

## Use

```
/apple-testflight                 check, build, commit, push, upload
/apple-testflight list            the builds sent so far
/apple-release status             what is live, in review or being prepared
/apple-release                    prepare the version, then stop before Submit
```

The words for a version live in your repo, in `store/release/<version>.json`:

```json
{
  "whatsNew": {
    "en-US": "• iPad: the app now fits the full screen",
    "zh-Hans": "• 支持 iPad 全屏"
  },
  "screenshots": {
    "APP_IPAD_PRO_3GEN_129": { "en-US": ["store/ipad-01.png", "store/ipad-02.png"] }
  }
}
```

`screenshots` is optional. Pictures you don't name are carried over from the last version.

## License

[MIT](LICENSE). Not affiliated with Apple or Anthropic.
