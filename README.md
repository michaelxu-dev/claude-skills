# claude-skills

Skills for [Claude Code](https://claude.com/claude-code) that I use on my own apps.

**macOS only**: they need Xcode and the Keychain.

| Skill | What it does |
| --- | --- |
| [`apple-testflight`](skills/apple-testflight) | Runs your checks, raises the build number, archives, commits, uploads to TestFlight and keeps a record of every build sent |
| [`apple-release`](skills/apple-release) | Makes the new version on App Store Connect, fills in What's New in every language, uploads screenshots, chooses the build, and checks nothing is missing |

They work one after the other: `/apple-testflight` sends the build, you try it,
`/apple-release` prepares the App Store page, and you press **Submit for Review**.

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

On Windows, `/plugin marketplace add` can stop with `EPERM: operation not permitted, rename`
when another program, such as an editor with the `.claude` folder open, holds the files.
Close it and try again. (These two skills still need a Mac to run.)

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
