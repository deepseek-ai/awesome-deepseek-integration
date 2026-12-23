# BelliedMonkey Translator × DeepSeek

**BelliedMonkey Translator (大肚猴翻译)** is a GPL-3.0-or-later open-source bilingual translation app and browser extension for **Safari (iPhone, iPad, Mac)**, **Chrome**, and **Firefox**.

- **Website**: https://belliedmonkey.cc
- **Read It, Keep It (Forgetting-Curve Review Cards)**: https://belliedmonkey.cc/read-it-keep-it
- **Source Code**: https://github.com/belliedmonkey/belliedmonkey-translator
- **App Store (iPhone / iPad / Mac + Safari)**: https://apps.apple.com/app/belliedmonkey-translator/id6787190032
- **Chrome Web Store**: https://chromewebstore.google.com/detail/ilnmffeejeohomjelipejdldhkjeoinf
- **Firefox Add-ons**: https://addons.mozilla.org/en-US/firefox/addon/%E5%A4%A7%E8%82%9A%E7%8C%B4%E7%BF%BB%E8%AF%91/

## Features

- **Side-by-side bilingual webpages**: Keeps every original paragraph intact with the translation directly underneath.
- **Sentence-matched YouTube dual subtitles**: Fetches the full transcript, merges cues into complete sentences, and translates ahead of playback in a 60-second sliding window — including in Safari on iPhone.
- **Read It, Keep It**: Sentences you actually pause to read (≥ 2.5s visible or subtitle played through, opt-in) become forgetting-curve review cards (Chunk mode + FSRS-style SRS) on your phone.
- **App-level Live Subtitles & Conversation Interpreter**: On-device speech recognition with floating bilingual captions (iOS 26 / macOS 26).

## How to configure DeepSeek

1. Install BelliedMonkey Translator from the App Store, Chrome Web Store, or Firefox Add-ons.
2. Open **Settings → Translation Engine** (browser extensions work with no account required).
3. Select **DeepSeek** from the built-in provider list (`https://api.deepseek.com/v1/chat/completions`, default model `deepseek-v4-flash`, or switch to `deepseek-chat`).
4. Paste your DeepSeek API key from https://platform.deepseek.com/api_keys.
5. Tap **Test Connection**. With your own key, requests go directly from your device to DeepSeek without passing through our servers.
