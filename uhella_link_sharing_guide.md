# Uhella — Share For You Cards (Link Sharing)

Share a photo card with anyone — they get a link and a QR code that opens right on their phone or computer. No app to install, no account to create, nothing uploaded anywhere but your own Mac.

---

## What You Need First

Link sharing is built on top of Tailscale, so you need Tailscale (or the PGY alternative) already set up on your Mac. If you haven't done that yet, start with the **[Tailscale setup guide](uhella_tailscale_guide.md)** — it's a one-time, few-minutes step.

Once Tailscale is signed in, link sharing itself is a second one-time setup, about 2 minutes.

---

## Setting It Up

In the Uhella menu bar app, open **Remote Access → Set Up Link Sharing…**.

<img src="link_sharing_en.png" alt="Set Up Link Sharing" width="420" />

Follow the three steps shown in that window — you don't need to understand what any of it means, just click through:

1. Click **Open Tailscale Admin Console →**. Sign in, go to the **DNS** page, and turn on both **HTTPS Certificates** and **MagicDNS**.
2. On the same site, go to **Access Controls** and turn on the **Funnel** sharing permission for this Mac.
3. Make sure your Tailscale plan supports **Funnel** — the free plan usually does.

Click **Check / Enable Link Sharing** once you've done the above. Uhella verifies everything is turned on and is ready to share.

---

## Sharing a Card

Once link sharing is enabled, sharing any photo card from the Uhella app gives you a link and a QR code. Send either one to anyone:

- They open it in any phone or computer browser — no Uhella app required on their end.
- It's served directly from your Mac over your Tailscale Funnel connection; nothing is copied to a third-party server.
- Nothing else on your Mac or in your library is exposed — only the specific card you chose to share.

---

## Is It Safe?

Funnel only exposes the one URL Uhella serves for a shared card — not your whole backend, not your Photos library, not your Telegram bot. Turning off **Set Up Link Sharing** (or just not sharing anything) means nothing is ever exposed publicly.

---

*Uhella keeps everything local on your Mac. Link sharing only publishes the specific card you choose to share — your library and everything else stay private.*
