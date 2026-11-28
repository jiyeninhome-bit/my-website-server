# PixelForge server

One small Node server that powers the parts of the website a web page cannot do alone:

1. **Real verification emails** sent from your Gmail (jiyeninhome@gmail.com).
2. **Public reviews** (stars and comments) that every visitor sees.
3. **Community feed**: people post photos, videos and designs. Only photos can be downloaded.
4. **Sign in with Google** (login without a password).

## 1. Get a Gmail App Password (for emails)
1. Google Account > Security > turn on **2-Step Verification**.
2. Search for **App passwords**, create one called "PixelForge" and copy the 16-letter password.
3. Never paste it into the website or share it. It goes only in the server settings below.
(If you shared one in a chat, delete it and make a new one.)

## 2. Run the server
```
npm install
GMAIL_USER=jiyeninhome@gmail.com GMAIL_APP_PASSWORD="xxxx xxxx xxxx xxxx" \
ALLOWED_ORIGIN=https://your-site.example ADMIN_KEY=choose-a-secret npm start
```
Try it without sending real email: `DRY_RUN=1 npm start` (codes are printed in the terminal).

To keep it online, deploy this folder to a Node host (Render, Railway, Fly.io...). Add the same values as
environment variables there. **Use a persistent disk** and point `DATA_DIR` and `REVIEWS_FILE` at it, otherwise
uploads and reviews disappear when the host restarts.

| Variable | Meaning |
|---|---|
| GMAIL_USER / GMAIL_APP_PASSWORD | Gmail address and App Password that send the codes |
| ALLOWED_ORIGIN | your website address (stops other sites from using the server) |
| ADMIN_KEY | secret that lets you delete any review or feed post |
| CODE_SECRET | any long random text (recommended) |
| DATA_DIR | folder for feed posts and uploads (default `./data`) |
| REVIEWS_FILE | where reviews are saved (default `reviews.json`) |
| MAX_IMAGE_MB / MAX_VIDEO_MB / MAX_POSTS | upload limits (defaults 8 / 60 / 500) |
| GOOGLE_CLIENT_ID | your Google web client ID (for Sign in with Google) |

## 3. Connect the website
1. Host `pixelforge.html` on your own site (Netlify, Vercel, GitHub Pages...). The claude.ai preview blocks
   requests to other servers, so the real features only work on a site you host yourself.
2. In `pixelforge.html`, near the top of the script, set **one** value:
   `const SERVER_URL = 'https://your-server.example';`
   Emails, public reviews and the feed all switch on together.

## 4. Sign in with Google
1. Open Google Cloud Console > APIs & Services > **Credentials** > Create credentials > **OAuth client ID** > Web application.
2. Under "Authorized JavaScript origins" add your website address (for example `https://liman.netlify.app`).
3. Copy the **Client ID**. Put it in the server as `GOOGLE_CLIENT_ID`, and in the page as
   `const GOOGLE_CLIENT_ID = '...apps.googleusercontent.com';`
4. The Google button then appears on the Log in / Sign up window. The server checks Google's token, so nobody can fake it.

## About the feed rules
- **Photos**: anyone can download them.
- **Videos and designs**: can be watched or viewed, but the server refuses to send them as a download, and the page
  removes the download button, the right-click menu and the browser's video download control.
- Be honest with yourself: anything a browser can display can still be captured with a screenshot or screen recording.
  These steps stop casual saving; they cannot stop a determined person.
- Posts need a logged-in account, are limited to 10 per hour per connection, and a post reported by 3 different devices is
  hidden automatically. Review reported posts and delete anything illegal or abusive with your ADMIN_KEY.
  You are responsible for what people upload to your site.
