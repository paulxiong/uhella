<div align="center">

<img src="hero_en.png" alt="Uhella — free up your iCloud space" width="640" />

# Uhella

### Stop paying for iCloud storage — keep every photo, on your own Mac.

[![Download](https://img.shields.io/github/v/release/paulxiong/uhella?label=Download&color=0A84FF)](https://github.com/paulxiong/uhella/releases/latest)
![macOS 13+](https://img.shields.io/badge/macOS-13%2B-black?logo=apple)
![Apple Silicon and Intel](https://img.shields.io/badge/Mac-Apple%20Silicon%20%7C%20Intel-555)
![100% local AI](https://img.shields.io/badge/AI-100%25%20local-34C759)
![Free](https://img.shields.io/badge/Price-Free-34C759)

**[⬇️ Download for Mac](https://github.com/paulxiong/uhella/releases/latest)** &nbsp;·&nbsp; **[▶️ Watch the demo](https://www.youtube.com/watch?v=K22UKcL3UnM)** &nbsp;·&nbsp; **[中文说明](README_zh.md)**

</div>

---

## What is Uhella?

Uhella is a free Mac menu-bar app that solves the "iCloud storage full" problem — without deleting a single memory.

It safely moves your **older photo originals out of iCloud and onto your own Mac or external drive**, and only removes anything from iCloud after a verified copy exists on your disk. On top of that, it gives you **private AI photo search** — ask for *"lions"*, *"Nairobi 2025"*, or *"sunset at the beach"* from your phone, and the AI that answers runs entirely on your Mac.

On your phone, use the free **[Uhella iPhone app](https://apps.apple.com/us/app/uhella/id6737429973)** — it finds your Mac on your Wi-Fi by itself.

You can also turn your photos into a home that family and friends visit from a link: see **[Home Design](#home-design)**.

## Why Uhella?

|  | Cloud photo services | **Uhella** |
|---|---|---|
| Your photos uploaded to someone's servers | Yes | **Never — they stay on your Mac** |
| AI search works without internet | No | **Yes — 100% local AI** |
| Monthly fee | $3–$12 / month, forever | **Free** |
| Who owns the storage | Them | **You** |

iCloud 2 TB costs about **$120 every year**. A hard drive you probably already own holds the same photos — forever, for free. Uhella is not a replacement for iCloud or Google Photos; it's a companion that sits on top of what you already use and keeps the bill small.

## How it works

<img src="overview_en.png" alt="How Uhella frees iCloud space" width="640" />

1. **Local AI learns your library.** A vision model on your Mac looks at every photo and writes a description; nothing is uploaded anywhere.
2. **Originals are archived to your drive.** Full-quality originals are continuously exported into monthly folders (`~/uhella_archives/2026-07/ …`) on the disk you choose, and each file is **verified** against the archive.
3. **You free iCloud space — your way.**
   - Open **Free Up iCloud Storage** from the menu bar, set how many of your newest photos to keep, and let it run itself, or
   - Drag photos into the **Move Now** album to archive them immediately.

> **Safety first 🛡️**
> Nothing is ever removed from iCloud until a verified copy exists on your drive. Photos in your **Keep Forever** album are never touched.

## Features

- 🔍 **Search by memory, not keywords** — "kids at the beach last summer" just works, powered by local Gemma + vision models
- 🗂️ **Browse results by date or place** — jump straight to "everything from this trip" or "everything from this month," no typing required
- 📱 **iPhone app included** — the free [Uhella app](https://apps.apple.com/us/app/uhella/id6737429973) connects straight to your Mac, zero setup on your home Wi-Fi
- 🏠 **Home Design** — put photos on display in the rooms of a home, and send family a link to decorate a room themselves ([more below](#home-design))
- 🖼️ **Find Similar** — paste a screenshot or pick a photo, and find photos like it across your libraries (needs a Mac with Apple silicon)
- 🔗 **Share For You Cards** — send anyone a link + QR code to one of your photo cards; it opens on their phone or computer with no app install and no account, served straight from your Mac. Card links stop working after 3 days
- ✏️ **Edit For You cards** — add or remove photos anytime, paste text onto a card, or delete the card entirely
- 📌 **Pin photos into Groups** — rate shots Love / Like / Neutral as you browse, and pin the best ones into one of several Groups, ready to turn into a video or collage
- 🎬 **Generate Video** — turn a Group into a photo-slideshow video, with per-photo display duration (1–10 seconds) and an optional recorded voiceover
- 🧩 **Generate Collage** — combine a Group's photos into a single collage image
- 🔎 **Multi-stop pan & zoom** — pinch to zoom and drag to set a start point and multiple stops, for a Ken-Burns-style moving shot across each photo in the video
- 🗄️ **Free Up iCloud Storage** — keep your newest photos in iCloud; the oldest move off automatically
- ⚡ **Move Now / Keep Forever / Uhella Download albums** — drag photos into **Move Now** to archive them immediately, into **Keep Forever** so they're never moved; whenever you download a photo from within the Uhella app, it's auto-tagged into **Uhella Download** so the backend doesn't re-download and re-archive an old photo all over again — remove it from that album yourself if you no longer want that protection
- 📚 **Multiple Photos libraries** — switch between libraries from the menu bar
- 💾 **Any drive, movable anytime** — archive to an external disk and migrate later with *Copy Storage to New Drive*, or pick where Uhella keeps its own data with *Choose App Data Location*. Thumbnails and video previews can live on another drive too, under *Photo & Video Cache*
- 🔄 **Auto-updates** — Auto Upgrade is on by default; Uhella checks for updates in the background and installs them

## Home Design

Give your photos a home. Uhella sets up a house for you with an entry hall, a living room, family room, dining room and library, plus five bedrooms you can rename.

1. **Fill a room.** Open any photo or For You card in the iPhone app and choose **Show in a room**.
2. **Choose what guests see.** In **Me → Home Design**, open a room and check the photos to display.
3. **Send the room's link.** Choose **Get share link** in the room's menu. Whoever gets it can decorate that room right in their browser, with no app and no password. From the room's page they can share a view-only link with anyone else.

<table>
<tr>
<td align="center"><img src="screenshot_cardmenu_en.png" alt="Card menu with Show in a room" width="220" /><br>A card's menu: <b>Show in a room</b></td>
<td align="center"><img src="screenshot_homedesign_en.png" alt="Home Design room list" width="220" /><br>Your rooms in <b>Me → Home Design</b></td>
</tr>
</table>

Good to know before you send a link:

- Every room link also shows what's on display in the entry hall and the four public rooms. Other bedrooms stay locked.
- Someone with a decorating link sees all the photos you added to that room, not only the ones on display, and can remove them from the room. Your originals aren't touched.
- Room links work until you choose **Turn off links** in the room's menu.
- Your Mac serves the photos, so it has to be on. If it isn't, visitors see "The host isn't home right now."

Home Design needs iPhone app 2.5.4 or later, and the one-time [link sharing setup](uhella_link_sharing_guide.md) before you can send links.

## Screenshots

<table>
<tr>
<td align="center" width="33%"><img src="screenshot_ask_en.png" alt="Ask — search your library" width="200" /><br><b>Ask</b><br>Search by memory, not keywords</td>
<td align="center" width="33%"><img src="screenshot_browse_en.png" alt="Browse results by date or place" width="200" /><br><b>Browse</b><br>By date or place, no typing needed</td>
<td align="center" width="33%"><img src="screenshot_foryou_en.png" alt="For You — AI-curated cards" width="200" /><br><b>For You</b><br>AI-curated cards from your own photos</td>
</tr>
<tr>
<td align="center" width="33%"><img src="screenshot_editcard_en.png" alt="Edit a For You card" width="200" /><br><b>Edit a Card</b><br>Change its photos, add text, or remove it</td>
<td align="center" width="33%"><img src="screenshot_share_en.png" alt="Share For You Cards" width="200" /><br><b>Share</b><br>Turn any card into a link + QR code</td>
<td align="center" width="33%"><img src="screenshot_me_en.png" alt="Me — settings and control" width="200" /><br><b>Me</b><br>Everything stays under your control</td>
</tr>
<tr>
<td align="center" width="33%"><img src="screenshot_albums.png" alt="Keep Forever, Move Now, Uhella Download albums" width="200" /><br><b>Your Albums</b><br>Keep Forever, Move Now, and Uhella Download (auto-tagged on download, so it isn't re-archived) — all in the Photos app</td>
<td align="center" width="33%"><img src="screenshot_group.png" alt="Pin photos into a Group" width="200" /><br><b>Pin & Group</b><br>Rate and pin photos into a Group</td>
<td align="center" width="33%"><img src="screenshot_createvideo.png" alt="Create Video or add a voiceover" width="200" /><br><b>Generate Video</b><br>Photos to Video, with an optional voiceover</td>
</tr>
<tr>
<td align="center" width="33%"><img src="screenshot_videoduration.png" alt="Set per-photo duration and taste" width="200" /><br><b>Duration & Taste</b><br>Rate each photo, set how long it's on screen</td>
<td align="center" width="33%"><img src="screenshot_videozoom.png" alt="Multi-stop pan and zoom" width="200" /><br><b>Pan & Zoom</b><br>Multi-stop Ken-Burns-style zoom per photo</td>
<td align="center" width="33%"><img src="screenshot_quickcreate.png" alt="Generate Video or Collage" width="200" /><br><b>Video / Collage</b><br>Turn a Group into a video or a collage</td>
</tr>
</table>

## Install (about 10 minutes — most of it is waiting)

**You need:** a Mac running **macOS 13+** (Apple Silicon or Intel), ~8 GB free disk for the AI models, and ideally a Mac that stays on — a **Mac mini** is perfect.

1. **[Download the DMG](https://github.com/paulxiong/uhella/releases/latest)** — pick `…_arm64.dmg` for Apple Silicon (M-series) or `…_x86_64.dmg` for Intel Macs.
2. Open it and **drag Uhella Backend to Applications**, then launch it.
3. A **step-by-step setup window** takes over: it downloads the local AI models (~7 GB, one time, with progress bars). No terminal, no config files.

   <img src="setup_en.png" alt="Uhella setup window" width="360" />

4. In the **Photos** app, open **Settings → iCloud** and choose **Download Originals to this Mac**, so Uhella has full-quality files to archive.
5. When macOS asks, allow **Photos access**, **Full Disk Access**, and **Accessibility** — Uhella shows you exactly where to click for each.

That's it — Uhella keeps itself updated automatically from then on, and the iPhone app already works over your home Wi-Fi with zero extra setup.

> **Remote access (below) is entirely optional.** You don't need to touch it — Uhella works fully at home either way, and **Auto Archive and everything else running on your Mac keep working regardless of whether you ever set up remote access.** Set it up only if you also want to reach your photos in the iPhone app when you're away from home.

## Using it

Uhella lives in your **menu bar**:

<img src="menu_en.png" alt="Uhella menu bar" width="360" />

- **Photo Library** — switch libraries, manage libraries & archives, reset the index, set the photo & video cache, clean the photo cache, turn Smart Search and Photo Content Search on or off
- **Copy Storage to New Drive…**, **Choose App Data Location…**
- **Free Up iCloud Storage** — set how many of your newest photos stay in iCloud, or leave it off. Until you've decided, it appears near the top of the menu as **⚠️ Confirm iCloud Cleanup: On or Off…**
- **Local Access…** — look up your Mac's name/IP for a same-Wi-Fi phone connection
- **Quick Setup** — connect your iPhone and test the archive with one sample photo
- **Remote Access** — a submenu that holds Tailscale/PGY setup and link sharing (see below)
- **Auto Upgrade**, **Check for Updates**, **Start at Login**, **Keep Awake**

### On your phone

**At home, on the same Wi-Fi as your Mac, the [Uhella iPhone app](https://apps.apple.com/us/app/uhella/id6737429973) just works** — open it and it **finds your Mac automatically**, nothing to configure. (You can also open **Local Access…** in the menu bar to copy your Mac's name or IP and paste it in once, if you prefer.)

Want to reach your photos when you're **away from home**, or share a card or a room with someone else entirely? That's what the **Remote Access** submenu is for. Pick whichever of these fits you — or skip all of them and keep using Uhella at home only:

**① Tailscale (or PGY) — the full app, from anywhere.** In the menu bar, open **Remote Access → Set Up Remote Access…** and install either the free **[Tailscale](https://tailscale.com)** app, or — if Tailscale doesn't work well where you are — the free **贝锐蒲公英 (PGY)** alternative Uhella also tests against. Sign in with the same account on your iPhone and Mac and that's the whole setup; the Uhella app then reaches your Mac securely from anywhere.

Full walkthrough: **[Tailscale setup guide](uhella_tailscale_guide.md)**

**② Link sharing — send a card or a room, no app needed for the other person.** Still in **Remote Access**, open **Set Up Link Sharing…** (a one-time, ~2 minute setup on top of Tailscale). After that, sharing a photo card or a [Home Design](#home-design) room from the app gives you a link and QR code that opens right in a browser — nothing to install, no account, nothing uploaded anywhere but your own Mac.

Full walkthrough: **[Link sharing setup guide](uhella_link_sharing_guide.md)**

**③ Local Access — a manual fallback, home Wi-Fi only.** In the menu bar app, open **Local Access…** to see your Mac's name and address, and type it into the iPhone app's server picker if auto-discovery ever doesn't find it on its own.

Full walkthrough: **[Local Access setup guide](uhella_static_ip_guide.md)**

<sub>There is also an older, text-only Telegram bot. It still works but is no longer the recommended way to use Uhella: [Telegram guide](uhella_telegram_guide.md).</sub>

## FAQ

<details>
<summary><b>Is it safe? Could I lose photos?</b></summary>

A photo becomes eligible for removal from iCloud only after its original has been exported to your drive **and verified**. Photos in the **Keep Forever** album are never removed.
</details>

<details>
<summary><b>What data leaves my Mac?</b></summary>

Your photos are **never uploaded to any AI or cloud service** — all models run locally. Other people can see photos only when *you* share them: a card link, a [Home Design](#home-design) room link, or photos you send to another app. If you set up the older Telegram bot, the photos it sends you go through Telegram.

Two things that aren't photos also leave your Mac: GPS coordinates go to OpenStreetMap to look up place names, and if you allow notifications, their short text goes through OneSignal and Apple.
</details>

<details>
<summary><b>Is link sharing safe?</b></summary>

A card link opens only that card. A room link opens that room, plus what's on display in the entry hall and public rooms. Both are served directly from your Mac over a Tailscale Funnel connection, and the rest of your library stays private. Anyone who has a link can open it, so send it only to people you trust. See the **[link sharing guide](uhella_link_sharing_guide.md)** for details.
</details>

<details>
<summary><b>Do I need Telegram?</b></summary>

No. The **Uhella iPhone app** talks directly to your Mac, and on your home Wi-Fi it connects with zero setup.
</details>

<details>
<summary><b>Does it cost anything?</b></summary>

No. The app is free, the AI models are free and run on your hardware. There is no account and no subscription.
</details>

<details>
<summary><b>Can I move the archive to a bigger drive later?</b></summary>

Yes — *Copy Storage to New Drive…* in the menu bar migrates everything, and you can plug or unplug archive drives anytime.
</details>

---

<div align="center">

**Get the Uhella app** — search your library and enjoy an AI photo discovery feed, right from your phone:
[iOS / iPadOS](https://apps.apple.com/us/app/uhella/id6737429973) · [macOS](https://apps.apple.com/my/app/uhella/id6737429973?platform=mac)

Questions or problems? **[Open an issue](https://github.com/paulxiong/uhella/issues)**

</div>
