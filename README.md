# CybNate Messenger

An unofficial Android client built from Telegram Android sources. Messaging uses the Telegram API. CybNate is independent and is not endorsed by Telegram. A separate experimental server lives in [lab](lab) for work on our own network.

**Status** • Android source preview tested on Telegram Android 13.4.6. No signed release, Android compilation or live Telegram login has been verified. The browser demo runs on localhost with test data.

## Run the independent demo

With Python 3.12, run the following from the repository root.

```sh
python3 lab/server.py
```

Open http://127.0.0.1:8765/ in two separate browser windows. Create two dummy accounts, refresh the contact list and exchange text. Switch contacts to keep separate drafts. Sign out when done. Ctrl+C stops the service.

Only use test data. Every registered account is discoverable. SQLite stores messages as plain text in ~/.cybnate/chat.sqlite3 unless CYBNATE_HOME is set. No Telegram accounts, chat histories, or API credentials are used by this service. Keep it on loopback.

## Prepare the Android app

Use a dedicated build directory outside this repository. Python 3.12 and Git are required. The online command fetches a large source tree including nested dependencies.

```sh
python3 tools/prepare.py ../cybnate-src
python3 tools/debug.py ../cybnate-src
```

The first command checks out [Telegram Android revision 4a0740d](https://github.com/TelegramMessenger/Telegram-Android/tree/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7), verifies the 28 direct dependency revisions and applies the branding. The second reports missing toolchain components and configuration without printing credentials. Use a fresh destination for each new version. For the reviewed ZIP instead, use the offline command below. The ZIP omits the submodules and cannot produce a complete APK by itself.

```sh
python3 tools/prepare.py --preview-zip ../Telegram-Android-master.zip ../cybnate-offline
```

For a real build follow the [Android guide](android/README.md). Register your [own Telegram API application](https://core.telegram.org/api/obtaining_api_id), configure the correct Firebase package, refresh the overlay with `python3 android/apply.py ../cybnate-src`, supply credentials through private build environment variables and run the preflight with `--build` on a configured Linux x86_64 builder. Never put credentials or signing keys in issues, Git or chat. Build-time values may be recoverable from an APK. Review Telegram's [terms](https://core.telegram.org/api/terms) before distributing. No AI service has access to Telegram chats here.

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [ROADMAP.md](ROADMAP.md). The original code in this repository is released under [GPL-2.0-only](LICENSE). The upstream Android application and its third-party dependencies retain their respective licenses and notices. Before distributing binaries, provide the complete corresponding source for the actual build, including modifications, build instructions and required notices.
