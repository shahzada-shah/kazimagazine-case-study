# Publishing checklist

Settings for this repository on GitHub. None of this is code; it is done once in the browser.

| Setting | Value |
|:--|:--|
| Repository name | `kazimagazine-case-study` |
| About, description | KAZI Magazine: an independent music magazine rebuilt as a product. React 19, Sanity, Cloudflare Workers. Case study. |
| Website | https://kazimagazine.com |
| Topics | `react` `typescript` `vite` `tailwindcss` `sanity` `cloudflare-workers` `durable-objects` `edge-computing` `seo` `web-performance` `case-study` `music` |
| Social preview | Settings, General, Social preview: upload `docs/readme/social-preview.png` (1280x640) |
| Pin | Pin the repository on your GitHub profile |

## Make the reel play inline

GitHub plays an MP4 inline only when it was uploaded through its editor. To do that:

1. Open `README.md` on GitHub and click the pencil to edit.
2. Drag `docs/readme/kazi-reel.mp4` from your computer into the editor, under the hero GIF. GitHub uploads it and inserts a `https://github.com/user-attachments/...` line.
3. Commit. The reel then plays in the page; the GIF stays as the poster for anyone who scrolls past.

## Before each update

- Keep keys, tokens, CMS project IDs, preview URLs, emails and local paths out of every file.
- Numbers carry the date they were counted.
