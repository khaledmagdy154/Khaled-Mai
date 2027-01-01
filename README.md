# Khaled & Mai — Wedding Invitation

A single-page animated wedding invitation: a floating 3D card that opens to an invitation on white torn paper with real flowers, embossed frames, drifting sparkles, a flip countdown, a 3D photo gallery, the order of the evening, the venue with a map link, notes for guests, and music (Farha) that starts when the card is opened.

## Editing

Open `index.html` and change the `CFG` block (between the `WEDDING DETAILS` lines). Nothing else needs touching:

- `groom`, `bride`, `date` (YYYY-MM-DD), `time` (24h, e.g. `'18:30'`)
- `venue`, `address`, `mapUrl`
- `music` — file next to `index.html`, or `''` for none
- `gallery` — your photos in `img/`, each as `{src:'img/photo.jpg', pos:'50% 40%'}` (`pos` keeps faces in frame); `[]` hides the gallery
- `timeline` — the order of the evening
- `notes` — messages to guests (`[]` hides the section)
- `families` — two family names to show under the invitation text (`[]` hides it)
- `rsvpWhatsApp` — a number like `'201001234567'` shows an RSVP form that opens WhatsApp; `''` hides it
- `autoScroll` — the page glides down by itself after opening

## Publishing

Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save.
After a minute or two the invitation is live at `https://khaledmagdy154.github.io/Khaled-Mai/`.

Flower, paper and peony images are free Pexels photos (pexels.com/license).
