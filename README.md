# Lixx Tag Backend (Vercel)

Flask backend for Lixx Tag (PlayFab title `423D0`). Files: `app.py`, `requirements.txt`, `vercel.json`.

## Environment variables (Vercel -> Project -> Settings -> Environment Variables)

| Name | What to put |
|------|-------------|
| `PLAYFAB_SECRET_KEY` | PlayFab -> your title -> Settings -> Secret Keys. |
| `META_API_KEY` | Your App Lab / Meta app token, formatted `OC\|APP_ID\|APP_SECRET`. (`META_ACCESS_TOKEN` also works.) |
| `DISCORD_WEBHOOK_URL` | Discord webhook for the auth/attestation logs. Leave empty to turn logs off. |

Optional: `EXTRA_APP_IDS` (extra App IDs the game may send, comma separated; `423D0`, `63FDD` and your Meta app ID are already accepted).

Optional (all default to off): `INTEGRITY_REQUIRED`, `INTEGRITY_REQUIRE_APP`, `LIBS_REQUIRED`, `EXTRA_ALLOWED_LIBS`.

Redeploy after changing any variable. Then open `/api/status` on your Vercel URL to check it is running.

The MOTD is in `app.py` under `"MOTD"` (returned by `/api/TitleData`).
