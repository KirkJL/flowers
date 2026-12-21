# A Year in Bloom — deployment

Private flower journal for Hannah. GitHub Pages serves public static files; the Worker authorises every private request. QR is a permanent direct URL, not a subscription. Keep hosting active through at least 23 February 2028. No automatic deletion.

## Setup
1. Create or use KirkJL/flowers. Upload this repository's contents. In Settings > Pages choose Deploy from a branch, main, /docs. Enable HTTPS. Never commit secrets.
2. Install Node.js and run `cd worker`, `npm install`, `npx wrangler login`.
3. Run `npx wrangler r2 bucket create hannah-flowers-private` and `npx wrangler d1 create flowers-auth`. Copy the returned database ID into wrangler.toml. Keep R2 public access disabled.
4. Run `npx wrangler d1 execute flowers-auth --remote --file=schema.sql`.
5. Create a Resend account, verify a sending domain you control, and set FROM_EMAIL in wrangler.toml to a verified sender. Resend requires DNS setup; its test sender is not suitable for sending to Hannah unless she is the permitted test recipient.
6. Run `npx wrangler secret put HANNAH_EMAIL` and enter her email; `npx wrangler secret put RESEND_API_KEY` and enter the API key; `npx wrangler secret put OTP_SECRET` and enter a randomly generated secret of at least 32 bytes (e.g. `openssl rand -hex 32`).
7. Run `npm test`, then `npm run deploy`. Copy the HTTPS Worker URL into docs/config.js (no trailing slash). Commit and push that change.
8. Visit https://kirkjl.github.io/flowers/ on Hannah's phone. Verify email delivery, sign-in, sign-out, locked slots, and upload after 23 December. Test unauthorised access and confirm the bucket has no public URL. Print gift-card.png or qr-code.png only after the Pages URL works.

## Design and limitations
- Email codes expire in 10 minutes, five attempts per code, one send per two minutes. Sessions expire after 30 days; browser localStorage holds an opaque bearer token because cross-site cookies are unreliable. The GitHub Pages origin is shared by other KirkJL repositories: scripts on that same origin could access localStorage. Keep all sites on that origin trusted; for strong isolation use a dedicated custom domain for this project and update ORIGIN and the QR. The owner can access R2 directly. No admin UI exists.
- One object per slot, replacing a photo overwrites it. Browser re-encodes photos to JPEG (up to 2400px), removing metadata in ordinary uploads. Server checks size, type and JPEG markers, not full decoding. HEIC support depends on browser; use JPEG if needed. Archive contains processed photos, not originals. Notes are stored with photos. The collage is a PNG. Back up the archive periodically.
- No paid subscription is required for the QR itself. Cloudflare and Resend account quotas/terms apply. Live deployment and delivery must be verified by the owner; this source package has not been deployed.
- If an email changes or a device is lost, change HANNAH_EMAIL and revoke all sessions and codes using `npx wrangler d1 execute flowers-auth --remote --command="DELETE FROM sessions; DELETE FROM otp;"`.
