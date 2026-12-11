# Sonora for Android: language packs

Sonora for Android carries six languages of its own (繁體中文, 简体中文, English, 日本語, 한국어, Español).
Every other language is a pack in this repository. The app lists them under
**Settings → Language → More languages…** and downloads one only when it is picked, so the app stays small.

Sonora 手機版只內建 6 種語言，其他語言是這裡的語言包：在 App 的「設定 → 語言 → 更多語言…」看到清單，選了才下載。

## Files

- `index.json`: the list the app reads, with each pack's name, file, size and SHA-256. The app checks the SHA-256 of what it downloaded.
- `<tag>.json`: one language, `{"tag", "name", "strings": {key: text}}`. The text is as the app shows it. A key a pack leaves out shows in English.

The packs are written in the app's own repository and copied here when they change, so this repository is not edited by hand.
