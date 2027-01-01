# apple-release

**Prepare an iOS app version on App Store Connect from Claude Code, and stop before
Submit for Review.**

Part of [claude-skills](../../README.md). It picks up where
[`apple-testflight`](../apple-testflight) ends: with a build that Apple has processed.

## Commands

| Command | What it does |
| --- | --- |
| `/apple-release` | Prepare the project's current version, with your approval |
| `/apple-release status` | Show what is live, in review or being prepared; changes nothing |
| `/apple-release setup` | Connect this Mac to App Store Connect, once |

## What happens

1. **Look.** Claude checks App Store Connect, the Git status and what has changed since
   the live version. If another version is still open or in review, it stops.
2. **Write.** It drafts What's New in every language your app has, in
   `release/<version>.json`.
3. **Preview.** It shows you the full plan and waits for your OK.
4. **Apply.** It creates the version, fills in What's New, selects the build and uploads
   the screenshots you named.
5. **Verify.** It reads everything back from Apple and compares it with the plan.
6. **Commit and push** the release file and any new screenshots.
7. **Hand over.** You get the link. **Add for Review** and **Submit for Review** are yours.

## Set up

You need Node.js 20 or later and an App Store Connect API key, once on each Mac.

1. In App Store Connect, open **Users and Access › Integrations › App Store Connect API ›
   Team Keys** and make a key with the role **App Manager**.
2. Download the `.p8` file. Apple gives it only once, so keep a copy in a password
   manager. Never commit it or paste it in a chat.
3. Run `/apple-release setup` and give Claude the path of the file and the Issuer ID
   shown on the same page.

If you copied the skill into `~/.claude/skills`, you can also run it yourself:

```bash
node ~/.claude/skills/apple-release/release.mjs setup ~/Downloads/AuthKey_XXXXXXXXXX.p8 <Issuer ID>
```

Setup stores the key in the Keychain, tests it, and lists the apps it can see. The Key ID
and Issuer ID, which are not secret, go in
`~/.config/claude-skills/app-store-connect.json`.

### Choose how versions go out

Add `"release"` to that same file:

| Value | After Apple approves |
| --- | --- |
| `"automatic"` | The version goes live by itself |
| `"manual"` | It waits for you to press Release |
| Not set | The same as your last version; a scheduled one becomes manual |

## The release file

The words and pictures for a version live in your repo, in `store/release/<version>.json`
(or `docs/release/`, or `release/`):

```json
{
  "whatsNew": {
    "en-US": "• iPad: the app now fits the full screen",
    "zh-Hans": "• 支持 iPad 全屏"
  },
  "screenshots": {
    "APP_IPAD_PRO_3GEN_129": {
      "en-US": ["store/ipad-01.png", "store/ipad-02.png"],
      "zh-Hans": ["store/ipad-01.png", "store/ipad-02.png"]
    }
  }
}
```

- `whatsNew` needs every language the app has on the App Store, up to 4,000 characters each.
- `screenshots` is optional. Each set takes 1 to 10 pictures, in the order you list them,
  and replaces that set in the new version. Sets you don't name are carried over by Apple.
- `supportUrl` and `marketingUrl` are optional: `https` addresses, set for every language.
  Without them, the last version's are carried over.
- Picture paths start from the root of the repo.
- `APP_IPAD_PRO_3GEN_129` is Apple's name for the 13-inch iPad size.

The version, build number and bundle ID come from your Xcode project.

## Example

The preview reads from Apple and changes nothing:

```
$ release.mjs prepare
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

After your OK, `release.mjs prepare --apply` prints the plan again, does it, and shows
what Apple has now:

```
  uploaded en-US ipad-01.png
  uploaded en-US ipad-02.png
  uploaded zh-Hans ipad-01.png
  uploaded zh-Hans ipad-02.png

1.1.0: PREPARE_FOR_SUBMISSION, release AFTER_APPROVAL, build 27
  en-US: APP_IPHONE_61 1, APP_IPAD_PRO_3GEN_129 2
    • iPad: the app now fits the full screen
  zh-Hans: APP_IPHONE_61 1, APP_IPAD_PRO_3GEN_129 2
    • 支持 iPad 全屏

Ready, not submitted: https://appstoreconnect.apple.com/apps/<app id>/distribution/ios/version/inflight
```

Only `Ready, not submitted` means it is done. Anything else ends with `STOP:` and the
reason. You don't need to run `release.mjs` yourself; the skill does.

## Safeguards

**In the script**

- It has no command to submit or release. Its one function for calling Apple rejects any
  write outside versions, their texts, screenshot sets and screenshots.
- A write without `--apply` is refused.
- A version that is in review or already live is not touched.
- The API key is read from the Keychain only when needed and never printed. During setup
  it is passed through standard input, so it does not show in the list of running commands.
- After applying, it compares What's New, the build, the release type and the checksums
  and order of the pictures it sent. It also reports a missing description, keywords,
  support URL, encryption answer, or iPhone and 13-inch iPad screenshots.
- It can be run again after an interruption: what is already right is left alone.

**In the skill's instructions**

- Claude waits for your OK between the preview and `--apply`.
- What's New may only mention what is in the build.
- A refusal by Apple is shown to you, not worked around.

The key itself has the App Manager role, which can do more than this script does. Treat
the `.p8` file like a password, and revoke the key in App Store Connect if it leaks.

## Limits

- iOS and iPadOS updates only. The first version of an app is made by hand.
- One Xcode project per repo, with a single `MARKETING_VERSION` and
  `CURRENT_PROJECT_VERSION` in the project file.
- It does not change prices, subscriptions, privacy answers, the description or keywords.

## Troubleshooting

| Message | What to do |
| --- | --- |
| `no App Store Connect key on this Mac` | Run `/apple-release setup` |
| `Apple refused … (401)` | The key was revoked or the Issuer ID is wrong: set it up again |
| `no release/<version>.json …` | Let the skill draft it, or write it yourself |
| `… has no What's New for <language>` | Add that language to the release file |
| `build … cannot be chosen yet` | Apple is still processing it, or it was never uploaded |
| `<version> is still …: finish or remove that one first` | Another version is open on App Store Connect |
