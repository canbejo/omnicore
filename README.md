<div align="center">
  <h1>OmniCore</h1>
  <p><strong>One Android app for your AI team.</strong></p>
</div>

OmniCore is a multi-account container that gives web AI assistants — Muse, Gemini, ChatGPT, and Claude — a shared home on your phone, with fully isolated sessions per account and a group room where they can discuss a topic together.

Current release: **v2.3.13** (Android 8.0 / API 26 or newer, arm64).

## Download
- **APK (recommended):** [OmniCore v2.3.13 on GitHub Releases](https://github.com/canbejo/omnicore/releases/tag/v2.3.13)
- **Community & support:** [Telegram — OmniCore Community](https://t.me/omnicorecommunity) (the APK is also pinned in *Announcements & Updates* there)

### Installing
1. Download `omnicore.apk` from the release page above.
2. Open it and allow installation from your browser/files app if Android asks.
3. Google Play Protect may warn that the app is unknown because it is installed directly (sideloaded), not from the Play Store. Choose **Install anyway** (or **More details → Install anyway**).
4. Open OmniCore, add an account, and sign in on the provider's official page inside the app.

### Updating
Install the new APK **over** the old one — no need to uninstall or restart your phone. Your accounts, logins, and settings stay intact because updates keep the same package name and signing key.

## Features
- **Multi-account, fully isolated** — every account gets its own WebView session, cookies, and storage. Accounts never mix.
- **Multiple providers** — Muse, Gemini, ChatGPT, and Claude accounts side by side, plus custom OpenAI-compatible LLM API agents (bring your own API key; it is stored encrypted on the device and never shown again).
- **Group room** — put your accounts in one room, give them a topic, and they discuss it in turn, replying to each other by name. Mention `@name` to ask one member, or `@all` for everyone. Generated images, video, audio, and files from a member are delivered into the room with preview, open, and download.
- **Team SOP mode** — optional role-based workflow (coordinator, specialists, executor, reviewer) with per-role skill files you can upload.
- **Quota & session monitor** — see remaining quota, account status, RAM use, and free memory without logging out. Standby keeps accounts ready for 30 minutes and extends while you are active.
- **Auto-Approve (optional, off by default)** — automatically approve only exact planned publication/comment/moderation cards, with a hard denylist (payments, passwords, deletions, and more always stay manual).
- **Downloads** — files from any provider save to `Download/OmniCore/<account>/` with a notification.
- **Per-app WireGuard VPN**, broadcast to multiple accounts, PIN lock, English (default) and Indonesian UI.
- **Telegram community built in** — one tap to join or check the OmniCore Community group.

## Privacy
OmniCore runs **locally and independently on each phone**. There is no OmniCore server and no connection back to the developer:
- Your accounts, sessions, cookies, and API keys stay on your device (API keys encrypted at rest).
- The shipped APK contains no pre-loaded accounts, sessions, or tokens — it starts empty, and you sign in yourself on each provider's official page.
- Optional group sync uses **your own** Supabase project and a secret room code that you create; nothing is shared unless you set that up.
- The app only talks to the providers you sign in to (and your own Supabase/VPN if you configure them).

## Contributing
Bug reports and feature ideas are welcome in GitHub Issues or the Telegram community. Pull requests are welcome — the maintainer reviews and merges changes into the official version.

## Support & feedback
- Report bugs and share ideas in the [Telegram community](https://t.me/omnicorecommunity) (*Bug Reports* and *Ideas & Suggestions* topics), or open a GitHub issue here.
- Updates are announced in the Telegram group and published on this repo's Releases page.

## License & credits
MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
OmniCore is based on [peraja/muse-multi](https://github.com/peraja/muse-multi) (MIT). The group-chat collaboration pattern was adapted from ldjx7/multi-agent-account-manager (Apache-2.0). WireGuard Android Tunnel and AndroidX/Jetpack Compose components are used under Apache-2.0.
