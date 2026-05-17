# Manga Extensions Repository

Tachiyomi/Mihon repository with my personal manga extensions (FR).

## 🚀 Quick install

<table>
<tr>
<th align="center">Install on Mihon / Tachiyomi</th>
</tr>
<tr>
<td align="center">
<a href="https://intradeus.github.io/http-protocol-redirector/?r=tachiyomi://add-repo?url=https://raw.githubusercontent.com/goddivor/manga-extensions-repo/repo/index.min.json">
<img src="https://img.shields.io/badge/Click%20here%20to%20install%20repo-7C4DFF?style=for-the-badge" alt="Install on Mihon"/>
</a>
</td>
</tr>
</table>

> Tap the button from your phone to add the repo automatically.

## ➕ Manual install

If the button above does not work:

1. Open **Mihon** (or **Tachiyomi**)
2. Go to **More → Settings → Browse → Extension repos**
3. Paste this URL:

```
https://raw.githubusercontent.com/goddivor/manga-extensions-repo/repo/index.min.json
```

4. Go to **Browse → Extensions** and install/update the sources you want.

## 📦 Included extensions

| Extension | Language | Site |
|---|---|---|
| <img src="https://raw.githubusercontent.com/goddivor/manga-extensions-repo/repo/icon/eu.kanade.tachiyomi.extension.fr.scanmanga.png" width="48" align="middle"/> **Scan-Manga** 🔞 | 🇫🇷 fr | [www.scan-manga.com](https://www.scan-manga.com) |

## ⚙️ Repo structure

Single branch `repo` (default) containing:
- `index.min.json` — manifest consumed by Mihon/Tachiyomi
- `index.json` — pretty-printed version (debug)
- `apk/*.apk` — extension binaries
- `icon/*.png` — extension icons

## 🤝 Sources

The source code of each extension lives in its own repo:
- https://github.com/goddivor/scan-manga-ext

## ⚠️ Disclaimer

These extensions are provided for educational purposes. No affiliation with Tachiyomi, Mihon, or the scraped sites.
