# MONK OS – PC Playwright Bridge

A small Windows-friendly companion service that runs Playwright Chromium on your laptop and exposes a LAN HTTP API for a MONK OS client.

## Requirements

- Windows 10/11
- Node.js 20 or newer
- MONK OS and the laptop on the same trusted Wi-Fi/LAN

## Install

Open PowerShell in this folder:

```powershell
npm install
npx playwright install chromium
Copy-Item .env.example .env
```

Generate a token and put it into `.env`:

```powershell
[guid]::NewGuid().ToString("N")
notepad .env
```

Replace `BRIDGE_TOKEN=replace-this-with-a-random-token` with the generated value.
Keep the token private. Do not commit `.env` to Git.

## Configure website allowlist

By default, `.env` permits `*.mbusa.com`, `mbusa.com`, `localhost` and `127.0.0.1`.
Add other approved test hosts to `ALLOWED_HOSTS`, comma-separated. Avoid `*` unless you understand the security implications.

## Start

```powershell
npm start
```

The console prints your LAN URL, for example `http://192.168.1.50:4321`.

Open `http://localhost:4321/health` on the laptop. You should see JSON with `"ok": true`.

In MONK OS, enter the LAN URL in **PC Playwright Bridge**. If the MONK OS panel supports an access token, enter the `BRIDGE_TOKEN` value too. If the panel only supports a URL and cannot send an `Authorization` header, its health check can still work, but protected browser actions will need a client-side token/header setting added to that integration. This companion script does not assume an undocumented MONK OS API contract.

## API

All endpoints except `/health` require:

`Authorization: Bearer YOUR_BRIDGE_TOKEN`

- `GET /health` – health check
- `GET /info` – configuration and endpoint list
- `POST /session/start` – launch Chromium
- `POST /navigate` – navigate, JSON body: `{"url":"https://www.mbusa.com/en/all-vehicles"}`
- `GET /snapshot` – title, text, links, buttons, viewport and image metadata
- `GET /images` – loaded/failed image checks
- `GET /events?limit=200` – console, page errors, failed requests and HTTP errors
- `POST /screenshot` – returns PNG; JSON body may include `{"fullPage":true}`
- `POST /session/close` – close Chromium

## PowerShell smoke test

Replace the token below with your `.env` value:

```powershell
$token = "YOUR_BRIDGE_TOKEN"
$headers = @{ Authorization = "Bearer $token" }
Invoke-RestMethod http://localhost:4321/session/start -Method Post -Headers $headers
Invoke-RestMethod http://localhost:4321/navigate -Method Post -Headers $headers -ContentType "application/json" -Body '{"url":"https://www.mbusa.com/en/all-vehicles"}'
Invoke-RestMethod http://localhost:4321/snapshot -Headers $headers
Invoke-RestMethod http://localhost:4321/events -Headers $headers
```

## Windows Firewall

If another device cannot reach the laptop, allow Node.js on **Private networks** in Windows Defender Firewall. Do not expose this service to public Wi-Fi or the internet. Keep the token private and stop the service when finished.

## Notes / limitations

- This is a documented standalone companion API, not a guarantee of compatibility with an existing MONK OS panel. The panel must call these routes and send the bearer token for protected actions. If your panel expects a different route/schema, its integration adapter must be aligned to this API.
- Chromium runs headless by default. It is a real Chromium browser engine, but it is not the user's visible Chrome window.
- The bridge does not bypass WAF, bot checks, login, CAPTCHA, access restrictions, or rate limits. Use authorized test environments and normal access.
- Network failures and HTTP 4xx/5xx responses are recorded; browser cache, service workers and third-party tracking may affect results.
