# WhatsApp Web on iPhone

A tiny static GitHub Pages site that walks through the only reliable way to run
WhatsApp Web in Safari on an iPhone:

1. Enable **Request Desktop Website** for `web.whatsapp.com`.
2. Open the real WhatsApp Web app.
3. Choose **Log in with phone number** and enter the 8-character code in the
   WhatsApp iOS app under **Linked Devices → Link a Device**. No QR/second phone.
4. Keep the Safari tab open.

## Why it's static

GitHub Pages can only serve static files. It cannot proxy requests or change the
User-Agent Safari sends to WhatsApp, so it cannot by itself force the desktop
site. The site gives the exact steps and a one-tap launcher instead.

## Deploy

Already deployed at <https://hasan-ayub.github.io/whatsapp-web-iphone/>.

To update:

```bash
git add .
git commit -m "Update guide"
git push
```

Pages serves the `main` branch from the repository root. `.nojekyll` is included
so nothing is filtered out.
