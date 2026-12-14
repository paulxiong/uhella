# Uhella — App Store Connect copy

Paste these into App Store Connect. Screenshots are in `en/` and `zh/` (1320×2868 px,
6.9"/"Dynamic Island large" size — Apple auto-scales this down to other iPhone sizes if
your UI is consistent across them; double-check against the live spec at
developer.apple.com/help/app-store-connect/reference/screenshot-specifications before
upload, since Apple's required/optional sizes have shifted over time).

---

## English (en-US)

**Subtitle** (30 char max, 29 used)
```
Free iCloud · AI Photo Search
```

**Promotional text** (170 char max, 162 used — editable anytime without a new build)
```
Free up iCloud space without deleting a thing. Search your library by memory, let AI curate For You cards, and share with a link or QR code — 100% local, private.
```

**Keywords** (100 char max, 99 used, comma-separated, no spaces)
```
icloud,photo backup,photo search,ai photos,free storage,telegram,declutter,archive,local ai,privacy
```

**Description** (4000 char max, ~2660 used) — see `description_en.txt`

**Screenshots** (`en/`, in upload order):
1. `01_screenshot_ask_en.png` — Search Your Photos by Memory
2. `02_screenshot_foryou_en.png` — AI Curates Your Best Shots
3. `03_screenshot_group.png` — Rate & Pin Your Favorites
4. `04_screenshot_createvideo.png` — Turn Photos Into a Video
5. `05_screenshot_share_en.png` — Share a Card, Not Your Library
6. `06_screenshot_browse_en.png` — Browse by Date or Place

---

## Simplified Chinese (zh-Hans)

**副标题** (30 字符以内，已用 22)
```
释放 iCloud 空间 · AI 照片搜索
```

**促销文本**（170 字符以内，已用 87 — 可随时更新，无需新版本审核）
```
不删一张照片，也能释放 iCloud 空间。按记忆搜索你的整个照片库，让 AI 自动帮你精选「为你推荐」卡片，一个链接或二维码就能分享— 100% 本地运行，100% 隐私。
```

**关键词**（100 字符以内，已用 53，逗号分隔，不加空格）
```
icloud,照片备份,照片搜索,ai相册,释放存储空间,telegram,清理相册,归档,本地ai,隐私
```

**应用描述**（4000 字符以内，约用 1160）— 见 `description_zh.txt`

**截图**（`zh/` 文件夹，按上传顺序）：
1. `01_screenshot_ask_zh.png` — 按记忆搜索你的照片
2. `02_screenshot_foryou_zh.png` — AI 自动为你精选好照片
3. `03_screenshot_group_zh.png` — 打分并固定你的最爱
4. `04_screenshot_createvideo_zh.png` — 把照片变成一段视频
5. `05_screenshot_share_zh.png` — 分享卡片，而不是整个图库
6. `06_screenshot_browse_zh.png` — 按日期或地点浏览

---

## Known caveats — please check before submitting

1. **Screenshot pixel size**: generated at 1320×2868 (iPhone 6.9"/Dynamic Island-large).
   This was the size Apple's spec page listed as the one that auto-scales to other
   iPhone sizes, per a web lookup done while preparing these — not independently
   confirmed against a live App Store Connect upload. Re-check the current required
   set in App Store Connect itself before submitting; dimensions have changed before.
2. **Source screenshot bug, not mine**: in the raw "For You" screenshots (used in
   slide 2 and on slide 5's background), the status bar clock ("11:09"/"11:10")
   visually overlaps the "For You" title text in the app itself. It shows through
   on the marketing slides too. Worth a fix in the app at some point, independent of
   this App Store work.
3. **Description is written for App Store Connect's plain-text field** — no markdown,
   just line breaks; copy it as-is.
