# anistroz.com

Personal brand website of **Aniket (@an1stroz)**: founder, creator, builder.

A single static page (`index.html`), no build step. Open it in a browser to preview.

## Edit content
All links, videos, ventures and tools live in the `CONFIG` object near the bottom of `index.html`:

- `socials`: Instagram, YouTube, Telegram, WhatsApp, X links (empty = hidden / points to newsletter)
- `videos`: YouTube video IDs (the part after `v=`), titles and placeholder thumbnail text
- `ventures`: brands, tag, one-line description, link
- `tools`: AI tools directory (name, category, description, link, logo file)
- `formEndpoint`: Brevo (or other) form URL to collect emails

Photo: add `aniket.jpg` next to `index.html` and it replaces the placeholder automatically.

## Folders
- `assets/logos/`: tool logos, from [LobeHub Icons](https://github.com/lobehub/lobe-icons) (MIT). Logos are trademarks of their owners.
- `previews/`: screenshots
- `archive/`: earlier design versions

## Deploy
Netlify / Vercel / Cloudflare Pages: point it at this repo, no build command, publish directory `/`.
