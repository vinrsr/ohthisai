# Oh, This AI

A click-through explainer of how AI works, in Indonesian and English. Seven topics, a short quiz, no login, no AI calls.

It is a plain static site. There is no build step and no dependency to install.

| File | What it is |
|---|---|
| `index.html` | The whole site: text, styles, drawings, quiz |
| `rubik.woff2` | The font (Rubik, SIL Open Font License 1.1) |
| `preview.png` | Picture shown when the link is shared |
| `icon.svg`, `icon-32.png`, `apple-touch-icon.png` | Tab and home screen icons |

## Put it online

Goal: `https://ohthisai.vinrsr.com`

1. Create a new repo named `ohthisai` and commit these files at its root.
2. Deploy it as a static site on the same host as vinrsr.com. No framework, no build command, output folder is the repo root.
3. Add the custom domain `ohthisai.vinrsr.com` and the DNS record the host asks for. Do not change the records of `vinrsr.com` or `www`.
4. Check that these open on the live address: `/`, `/preview.png`, `/icon.svg`, `/rubik.woff2`.

If the address is ever different, change it in the `canonical`, `og:url` and `og:image` tags at the top of `index.html`.

## Visitor counter (optional)

Make a free site at goatcounter.com, then set its code in `index.html`:

    const COUNTER="your-code"

It counts: `start`, `read-<topic>`, `result`, `finish`, `share`. Quiz answers and scores are never sent. While it is empty, nothing is sent.

## Change text

All text is in `TX.en` and `TX.id` in `index.html`. Steps are in `cap`, in the order they are shown. `*word*` makes a word blue. Every step in `cap` needs a picture at the same place in `SC` and a duration in `ED`, so do not add or remove one without the others.
