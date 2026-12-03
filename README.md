# HESHLIARA (PVT) LTD — website

A small, static marketing website for **HESHLIARA (PVT) LTD**, featuring the
**SuRamya** property available for rent. Plain HTML, CSS and vanilla JavaScript —
no build step, so it can be hosted free (GitHub Pages, Netlify, Cloudflare Pages, etc.).

## Structure

```
index.html            # the whole page (single-page site)
favicon.ico
assets/
  css/styles.css      # all styles
  js/main.js          # nav, lightbox gallery, enquiry form
  img/                # logo, favicons
    full/             # large images (gallery lightbox)
    thumb/            # gallery thumbnails
```

## Preview locally

```bash
cd web-site        # the folder containing index.html
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder's contents to the repository root (already done).
2. In the repository: **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
4. The site goes live at `https://<username>.github.io/heshiara-website/` within a minute or two.

## Before you go live — fill in the placeholders

Three contact values are placeholders and need real details:

| What | Where |
|------|-------|
| **Phone number** | `index.html` — search `data-placeholder="phone"` (two links: the “Phone” row and the “Call” button). Update the `tel:` numbers. |
| **WhatsApp number** | `index.html` — search `data-placeholder="whatsapp"` (the `https://wa.me/…` link). |
| **Email address** | `index.html` — the “Email” row (`data-placeholder="email"`), **and** `assets/js/main.js` — the `ENQUIRY_EMAIL` constant at the top (used by the enquiry form). |

The enquiry form opens the visitor's email app with the message pre-filled (no server
needed). If you'd rather collect submissions directly, connect the form to a free
service such as [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com).

## Notes

- Images are resized and compressed for the web; originals are kept separately.
- The map in the Contact section points to the Thalangama South, Battaramulla area.
