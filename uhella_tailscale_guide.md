# Uhella — Full Access From Anywhere, With Tailscale

Chatting with your photos over Telegram is great, but sometimes you want the *real* app — the full gallery, the timeline, the search UI — not just a chat window. Tailscale is how you get that, from anywhere in the world.

> **Prefer a Chinese alternative?** Uhella also tests against **贝锐蒲公英 (PGY)** as a drop-in alternative to Tailscale, useful if Tailscale doesn't work well where you are. It's offered side-by-side with Tailscale in the same setup window described below.

---

## What Tailscale Adds

Telegram gives you a conversation with your photos. Tailscale (or PGY) gives you the whole app.

| | Telegram | **Tailscale / PGY** |
|---|---|---|
| Full Uhella app (gallery, timeline, search UI) | ❌ No — chat only | ✅ Yes |
| Works away from home | ✅ Yes | ✅ Yes |
| One-time setup | Create a bot, paste a token | Install + sign in (once each, on Mac and iPhone) |
| What it feels like | Texting a friend about your photos | Using Uhella exactly like you would at home |

Of Uhella's remote-access options, Tailscale is the richest — it's a private, encrypted network between your own devices, so your iPhone can reach your Mac's full backend as if it were sitting on your home Wi-Fi, no matter where you actually are. It's also the foundation for **[Share For You Cards link sharing](uhella_link_sharing_guide.md)**, if you want to send a card to someone who doesn't use Uhella at all.

It's not a zero-click process — there's a one-time install-and-sign-in on the Mac, plus a one-time App Store install and sign-in on the iPhone. After that, it just works, from anywhere.

---

## Mac-Side Setup

In the Uhella menu bar app, open **Remote Access → Set Up Remote Access…** (the **Remote Access** submenu also holds **About Remote Access…**, link sharing, and Telegram configuration — all of Uhella's remote-access options now live together there). A window opens, headed **"Remote Access"**, offering both **Tailscale** and **贝锐蒲公英 (PGY)** as tested options, and adapts to your current status — there's no forced multi-step wizard, and you can reopen it anytime to check where things stand.

<img src="remote_access_setup_en.png" alt="Set Up Remote Access" width="420" />

### Installing

Click **Download & Install Tailscale →** in the window above (or **Open 贝锐蒲公英 (PGY) →** for the alternative) — Uhella downloads the official installer directly from the vendor and runs it for you. This may ask for your Mac password once — that's normal.

Once it's done, open the Tailscale (or PGY) app it just installed and **sign in with your own account** — Google, Microsoft, GitHub, or email all work, whichever Tailscale offers you. This part is a one-time, hands-on step by Tailscale's own design — Uhella can open the installer for you, but can't finish the sign-in on your behalf.

### Once you're signed in

Close and reopen the **Remote Access** submenu in Uhella's menu bar. It now shows **"✓ Remote Access Ready — `<your-hostname>`"** — something like `macbook-air-6.tail069b1b.ts.net`. That's your Mac's MagicDNS hostname, and the address your iPhone will use to reach it. Check **About Remote Access…** in the same submenu for more detail, including how to copy the full address.

> Never use a numeric `100.x.x.x` address — only the `.ts.net` hostname is guaranteed to work from your iPhone. (More on why below.)

---

## iPhone-Side Setup

1. **Install Tailscale from the App Store** on your iPhone — it's free.
2. **Sign in with the exact same Tailscale account** you used on the Mac in the sign-in step above. Both devices need to be on the same tailnet for this to work.
3. **Open Uhella**, tap the server icon, and paste the address you copied from your Mac's "All Set" step into the manual entry field.

That's it — Uhella now talks to your Mac over Tailscale, wherever you are.

> **Important:** Always paste the hostname (the one ending in `.ts.net`), never the numeric `100.x.x.x` address, even if you see both somewhere in Tailscale's own apps. iOS's built-in network security settings only make an exception for the hostname form — the numeric IP will silently fail to connect from the iPhone even though it works fine on other platforms.

---

## Is My Mac Exposed to the Internet?

**No.** This is the question most people quietly worry about, so let's be direct about it.

Tailscale doesn't open your Mac up to "the internet" in the way a public web server would. It builds a private mesh network — think of it as an invitation-only Wi-Fi network that happens to work over any internet connection, anywhere in the world, instead of just one room.

- Only devices signed into *your own* Tailscale account (your tailnet) can ever reach your Mac this way — a stranger who somehow learns your MagicDNS hostname still can't connect without being signed into your tailnet.
- The trust model is the same shape as being on your home Wi-Fi — it's just no longer limited to your home's physical range.
- Uhella's backend itself doesn't change at all when you turn on Tailscale — it's the exact same server you already trust on your LAN. Tailscale just widens who can reach it, from "anyone on my Wi-Fi" to "anyone on my tailnet" — and your tailnet only ever has the devices you personally signed in.
- Your photos, notes, and search index all still live only on your Mac. Tailscale carries the connection; it doesn't see or store your data.

If you're comfortable trusting your own home Wi-Fi with your photos, you can be equally comfortable trusting your own tailnet — it's the same circle of trust, just not tied to one room anymore.

This trust model depends on keeping your tailnet exactly as private as your home Wi-Fi is: don't share this Mac with another person's Tailscale account — that would let someone outside your own circle of devices reach Uhella's backend, which has no login or access control of its own beyond "being on the tailnet."

The one deliberate exception is Tailscale **Funnel**, which Uhella's own **[link sharing feature](uhella_link_sharing_guide.md)** asks you to turn on. Funnel does expose something to the public internet — but only the one URL Uhella serves for a card you've chosen to share, never your backend, your Photos library, or your Telegram bot. Don't turn Funnel on for anything else unless you understand what it exposes.

---

## Troubleshooting

**Can't sign in / sign-in seems stuck.** Check the Tailscale icon in your Mac's menu bar to confirm it shows you as logged in. If not, reopen **Remote Access → Set Up Remote Access…** and try again — it's safe to repeat.

**MagicDNS hostname isn't resolving on the iPhone.** Confirm both devices are signed into Tailscale and connected (open the Tailscale app on each and check its status screen). A device that's been asleep or just restarted can take a few seconds to reconnect.

**Not working over cellular data.** This is rare, and usually a NAT/carrier network edge case rather than anything wrong with your setup. Open the Tailscale app on your iPhone and check its own connection status/diagnostics — Tailscale will usually tell you directly whether it's connected and how (direct connection vs. relayed).

---

*Uhella keeps everything local on your Mac. Tailscale only carries the connection between your own devices — your photos and conversations never pass through anyone else's servers.*
