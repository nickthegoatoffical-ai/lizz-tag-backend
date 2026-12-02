# Lixx Tag Backend (Vercel)

Flask backend for Lixx Tag: Meta/Oculus attestation, PlayFab login, anti-lib (mod menu) detection,
name filter, MOTD, and Discord logs.

## Files

```
app.py             the whole backend (Vercel finds the Flask `app` here automatically)
requirements.txt   python packages
```

## Environment variables (Vercel -> Project -> Settings -> Environment Variables)

### Required

| Name | What to put |
|------|-------------|
| `PLAYFAB_SECRET_KEY` | PlayFab -> your title -> Settings -> Secret Keys. |
| `META_ACCESS_TOKEN` | Your App Lab / Meta app access token, formatted `OC\|APP_ID\|APP_SECRET` (from the Meta developer dashboard -> your app -> API). |
| `DISCORD_WEBHOOK_URL` | Discord channel -> Edit Channel -> Integrations -> Webhooks -> Copy URL. Gets attest success/fail logs and anti-lib logs. |
| `EXPECTED_PACKAGE_ID` | Your Android package id, e.g. `com.yourname.lixxtag`. Attestation only passes for this app. |
| `SESSION_SECRET` | Any long random string (30+ characters). Used to sign attestation sessions. Don't share it or change it while players are online. |

The PlayFab title ID (`423D0`) is set inside `app.py`. The SHA/signing certificate check has been removed.

### Optional

| Name | Default | What it does |
|------|---------|--------------|
| `MOTD_TEXT` | built-in MOTD | Overrides the MOTD. Use `\n` for new lines, `<color=#RRGGBB>text</color>` for colors. Delete it to use the default MOTD in the code. |
| `REQUIRE_ATTESTATION` | `true` | Set `false` to turn attestation off while testing. |
| `ALLOW_BASIC_DEVICE` | `true` | `false` = only "Advanced" integrity devices. |
| `MIN_APP_VERSION` | `0` | Minimum Android version code (0 = off). |
| `ANTI_LIB_MODE` | `enforce` | `off`, `log` (only log detections), or `enforce` (reject + temp block). |
| `ANTI_LIB_ALLOWLIST` | empty | Comma list of libraries to trust, e.g. `utilla`. |
| `ANTI_LIB_SIGNATURES` | empty | Extra cheat signatures, comma separated (min 5 chars). |
| `MAX_NAME_LEN` | `12` | Max player name length. |
| `EXPOSE_REASONS` | `false` | Show failure reasons to clients (debug only). |

## Deploy

1. Make a GitHub repo and upload everything in this folder. `app.py` must sit in the root of the repo, not inside a folder.
2. Vercel -> Add New Project -> import the repo -> Deploy.
3. Add the environment variables above, then redeploy (Deployments -> ... -> Redeploy).
4. Open `https://YOUR-PROJECT.vercel.app/api/status`. It should show `"online": true` and `"titleId": "423D0"`.

## Endpoints your game uses

`/api/attestation/challenge`, `/api/attestation/verify`, `/api/PlayFabAuthentication`, `/api/TD` (MOTD),
`/api/CheckForBadName`, `/api/CachePlayFabId`, `/api/ConsumeOculusIAP`, `/api/photon`.

## Notes

- Rate limits, strikes and temp blocks are kept in memory per Vercel instance, so they can reset between instances.
- Never commit secrets to GitHub; set them only in Vercel.
