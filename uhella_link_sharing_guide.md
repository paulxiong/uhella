# Uhella — Link Sharing (Cards and Home Design Rooms)

Share a photo card, or a room from **Home Design**, with anyone — they get a link and a QR code that opens right on their phone or computer. No app to install, no account to create, nothing uploaded anywhere but your own Mac.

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
- Nothing else in your library is exposed — only the card you chose to share.
- The link stops working after 3 days. The end date is shown with the link.

---

## Sharing a Home Design Room

In the iPhone app (2.5.4 or later), open **Me → Home Design**, open a room's menu, and choose **Get share link**. A room link works differently from a card link:

- Whoever has it can **decorate that room**: choose which of its photos are on display, or remove photos from the room. No password is needed, and your originals aren't touched.
- They see all the photos you added to that room, not only the ones on display.
- They also see what's on display in the entry hall and the four public rooms. Other bedrooms stay locked.
- From the room's page they can share a **view-only** link with anyone else.
- It doesn't expire. To end every link to a room, choose **Turn off links** in the room's menu.

---

## If Your Mac Is Off

Your Mac serves the photos, so it has to be on and connected. If it isn't, visitors see "The host isn't home right now" and can try the same link again later.

---

## Is It Safe?

Funnel only reaches the separate page server Uhella uses for shared cards and rooms — not your whole backend and not your Photos library. If you never create a link, none of your photos can be opened this way. Anyone who has a link can open it, so send it only to people you trust.

---

*Uhella keeps everything local on your Mac. Link sharing only opens the cards and rooms you choose to share — the rest of your library stays private.*
