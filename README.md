# sg-addons

Native feature patches for [Swiftgram](https://github.com/Swiftgram/Telegram-iOS).

## Download

<p align="center">
  <a href="https://altdirect.app/?url=https://github.com/Applone/sg-addons/releases/latest/download/altsource.json"><img src="https://altdirect.app/assets/png/AltSource_Blue.png" alt="Add AltSource" width="200"></a>
  &nbsp;
  <a href="https://github.com/Applone/sg-addons/releases/latest"><img src="https://altdirect.app/assets/png/Download_Blue.png" alt="Download IPA" width="200"></a>
</p>

- **Lite** (`Swiftgram-lite.ipa`) includes the native add-ons and displays HTML
  message widgets as unsupported media. Its `.lite` bundle ID suffix lets it
  install alongside Full.
- **Full** (`Swiftgram-full.ipa`) includes the native add-ons, HTML message
  widgets, and Python plugins. It keeps the existing bundle ID.

## Features

- **Swiftgram feature settings** are available in Full and Lite without a
  subscription. Open **Settings → Swiftgram → Feature Settings** for session
  backups, keyword filtering, the input toolbar, notification controls, app
  icons, and screenshot badges.
- **Falling snow in chats** animates the wallpaper behind messages. Enable it
  under **Additional functions → Appearance**. Accounts inherit Default snow
  until you change their snow switch. The effect respects iOS Reduce Motion.
- **Additional functions → Content restrictions** controls what Full and Lite
  display locally. Both editions ignore Swiftgram's remote chat blocklists,
  exceptions and content settings. By default, they show delivered content
  marked for iOS, additional platforms or all platforms, including sensitive
  media previews where age verification is not required. Telegram's server
  access, age checks and copy protection still apply.
  Accounts inherit the Default content settings until you customize the section
  for that account. Reopen the chat after changing settings. Enable **Show
  restriction details in menu** to inspect the original rules on a message
  through its Swiftgram menu.
- **Ghost mode** hides read receipts, story views, online status, typing, and
  upload activity, with per-chat exceptions.
- **Local message history** retains edits and deletions. **Save disappearing media**
  can also retain observed timed or view-once cloud photos, videos, and voice
  messages. Secret chats are excluded.
  **Clear all archives** also checks personal chats with deletions in the last
  five minutes. If Telegram confirms that the history was cleared on another
  device, Swiftgram removes the remaining cached messages locally. Without
  confirmation it clears only saved deletions and edit history. This action
  never deletes messages on Telegram's servers.
- **Forward** sends retained deleted messages and posts from channels marked
  SPAM or SCAM as copies without the original sender header. Use the chat menu
  or open a saved revision in Deleted Messages. Archive sharing uses plain text
  and supports photos, files, contacts and static locations. Media needs cached
  data or a valid Telegram reference. Copy protection still applies.
- **Message filters** support per-account settings and JSON import/export.
- **Telegram ad blocking** hides sponsored messages and search ads without Premium.
- **Local Premium** adds on-device Saved Messages tags and local profile and badge
  customization. Server features still require Telegram Premium.
- **Python plugins** in Full support per-account settings, message hooks, and menu
  actions. Import `.py` or `.plugin` files under **Additional functions → Plugins**.
  See the [plugin SDK guide](PLUGINS.md) and [example](examples/plugins/uppercase.py).

## Versions

Full and Lite show the installed version under **Additional functions → Diagnostics**.
The first three numbers match Swiftgram. Increment the fourth for each add-on
release and start at 1 again when Swiftgram changes. For example, Swiftgram
13.2.1 starts at `13.2.1.1` with release tag `v13.2.1.1`.

Run `uv version 13.2.1.2` (substitute the new version) to update
`project.version` in `pyproject.toml` and refresh `uv.lock`. Both `prepare` and
`apply` verify `patched_tree` with the upstream version, then set and stage
`versions.json` using `project.version`. A release bump alone requires no
changes to patches or `upstream.json`. AltSource reads the version from each
IPA and checks it against the tag.

## Build manually

Requires macOS 27, Xcode 27.1, Git, and [uv](https://docs.astral.sh/uv/).

```sh
uv run --frozen python tools/patches.py prepare build/source --submodules
```

Save this template as `build/configuration.json`. Set `bundle_id` to your app
identifier, `team_id` to your Apple Developer Team ID, and `api_id` and `api_hash`
to your [Telegram API credentials](https://my.telegram.org/apps).

```json
{
  "bundle_id": "org.applone.sgaddons",
  "api_id": "12345678",
  "api_hash": "0123456789abcdef0123456789abcdef",
  "team_id": "ABCDE12345",
  "app_center_id": "",
  "is_internal_build": "true",
  "is_appstore_build": "false",
  "appstore_id": "0",
  "app_specific_url_scheme": "tg",
  "premium_iap_product_id": "",
  "enable_siri": false,
  "enable_icloud": false,
  "sg_config": ""
}
```

The prepared sources build Full. For Lite, run
`git -C build/source apply --index ../../variants/lite.patch` and append `.lite`
to `bundle_id`.

```sh
sudo xcode-select -s /Applications/Xcode_27.1.app/Contents/Developer
cd build/source
python3 build-system/Make/Make.py build \
  --configurationPath=../configuration.json \
  --xcodeManagedCodesigning \
  --disableProvisioningProfiles \
  --configuration=release_arm64 \
  --buildNumber=1 \
  --outputBuildArtifactsPath=../artifacts
```

The unsigned IPA is written to `build/artifacts/`. Sign it before installing it on a device.

## Run tests

From the repository root, prepare Full sources with `just prepare` if `build/source`
does not exist, then run:

```sh
just test
```

For the Apple integration suite, use the manual build setup on an Apple Silicon
Mac with the iOS 27.0 simulator runtime and an iPhone 17 simulator:

```sh
just test-apple
```
