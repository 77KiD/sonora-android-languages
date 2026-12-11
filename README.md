# Sonora for Android: language packs

Sonora for Android carries six languages of its own (繁體中文, 简体中文, English, 日本語, 한국어, Español).
Every other language is a pack in this repository. The app lists them under
**Settings → Language → More languages…** and downloads one only when it is picked, so the app stays small.

Sonora 手機版只內建 6 種語言，其他語言是這裡的語言包：在 App 的「設定 → 語言 → 更多語言…」看到清單，選了才下載。

## Languages

| Tag | File | Language | In English | Translated |
|---|---|---|---|---|
| `ca` | `ca-catalan.json` | Català | Catalan | 558 / 558 |
| `cs` | `cs-czech.json` | Čeština | Czech | 558 / 558 |
| `de` | `de-german.json` | Deutsch | German | 558 / 558 |
| `fa` | `fa-persian.json` | فارسی | Persian | 558 / 558 |
| `fr` | `fr-french.json` | Français | French | 558 / 558 |
| `id` | `id-indonesian.json` | Bahasa Indonesia | Indonesian | 558 / 558 |
| `it` | `it-italian.json` | Italiano | Italian | 558 / 558 |
| `pl` | `pl-polish.json` | Polski | Polish | 558 / 558 |
| `pt-BR` | `pt-BR-portuguese-brazil.json` | Português (Brasil) | Portuguese (Brazil) | 558 / 558 |
| `pt-PT` | `pt-PT-portuguese-portugal.json` | Português (Portugal) | Portuguese (Portugal) | 558 / 558 |
| `ru` | `ru-russian.json` | Русский | Russian | 558 / 558 |
| `sq` | `sq-albanian.json` | Shqip | Albanian | 558 / 558 |
| `tr` | `tr-turkish.json` | Türkçe | Turkish | 558 / 558 |
| `uk` | `uk-ukrainian.json` | Українська | Ukrainian | 558 / 558 |
| `vi` | `vi-vietnamese.json` | Tiếng Việt | Vietnamese | 558 / 558 |

語言對照：

| 代碼 | 檔名 | 語言 | 中文名稱 | 已翻譯 |
|---|---|---|---|---|
| `ca` | `ca-catalan.json` | Català | 加泰隆尼亞語 | 558 / 558 |
| `cs` | `cs-czech.json` | Čeština | 捷克語 | 558 / 558 |
| `de` | `de-german.json` | Deutsch | 德語 | 558 / 558 |
| `fa` | `fa-persian.json` | فارسی | 波斯語 | 558 / 558 |
| `fr` | `fr-french.json` | Français | 法語 | 558 / 558 |
| `id` | `id-indonesian.json` | Bahasa Indonesia | 印尼語 | 558 / 558 |
| `it` | `it-italian.json` | Italiano | 義大利語 | 558 / 558 |
| `pl` | `pl-polish.json` | Polski | 波蘭語 | 558 / 558 |
| `pt-BR` | `pt-BR-portuguese-brazil.json` | Português (Brasil) | 葡萄牙語（巴西） | 558 / 558 |
| `pt-PT` | `pt-PT-portuguese-portugal.json` | Português (Portugal) | 葡萄牙語（葡萄牙） | 558 / 558 |
| `ru` | `ru-russian.json` | Русский | 俄語 | 558 / 558 |
| `sq` | `sq-albanian.json` | Shqip | 阿爾巴尼亞語 | 558 / 558 |
| `tr` | `tr-turkish.json` | Türkçe | 土耳其語 | 558 / 558 |
| `uk` | `uk-ukrainian.json` | Українська | 烏克蘭語 | 558 / 558 |
| `vi` | `vi-vietnamese.json` | Tiếng Việt | 越南語 | 558 / 558 |

## Files

- `index.json`: the list the app reads, with each pack's name, its name in English, file, size and SHA-256. The app checks the SHA-256 of what it downloaded.
- `<tag>-<language>.json`, such as `de-german.json`: one language, named after its tag and its name in English, `{"tag", "name", "strings": {key: text}}`. The text is as the app shows it. A key a pack leaves out shows in English.

The packs are written in the app's own repository and copied here when they change, so this repository is not edited by hand.
