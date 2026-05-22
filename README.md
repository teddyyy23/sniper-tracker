<<<<<<< HEAD
# ⚡ SNIPER // TRACKER

> Memecoin PNL Intelligence Dashboard — real-time tracking of Telegram alpha channels.

![Preview](snt-favicon.png)

## Features

- 🔴 **Live monitoring** — polls API every second, shows active tokens with countdown timer
- 📊 **PNL tracking** — 10s / 30s / 1m / 2m / 3m / 4m / 5m snapshots per coin
- 📱 **Responsive** — desktop table view + mobile card feed
- 📲 **PWA** — installable on Android & iOS (Add to Home Screen)
- 🔍 **Channel filter** — filter by specific Telegram channel
- 🧹 **Auto-clear** — hidden coins (`/clear` command) are removed from view but still counted in monthly stats

## Stack

- Vanilla HTML / CSS / JS (zero dependencies)
- Google Fonts: Orbitron, Rajdhani, Share Tech Mono
- PWA via `manifest.json`

## Setup

1. Clone the repo
2. Set your API endpoint (see **Configuration** below)
3. Serve `index.html` via any static host (Vercel, Netlify, GitHub Pages, Nginx)

## Configuration

Before deploying, replace the hardcoded API URL in `index.html`:

```js
// Find this line:
const res = await fetch('YOUR_API_ENDPOINT_HERE/api/status', { cache: 'no-store' });
```

The API should return a JSON object keyed by contract address (CA):

```json
{
  "CA_ADDRESS": {
    "channel": "ChannelName",
    "postTime": 1718000000000,
    "startTime": 1718000001000,
    "isMonitoring": true,
    "isHidden": false,
    "mcap": 95000,
    "pnl": {
      "pnl_10s": 12.5,
      "pnl_30s": 8.2,
      "pnl_1m": -3.1,
      "pnl_2m": 0,
      "pnl_3m": 0,
      "pnl_4m": 0,
      "pnl_5m": 0
    }
  }
}
```

## Project Structure

```
sniper-tracker/
├── index.html       # Main app (single file)
├── manifest.json    # PWA manifest
├── snt-favicon.png  # App icon
└── README.md
```

## ⚠️ Security Note

**Never commit your real API URL to a public repo.** Use an environment injection approach or keep the repo private if your API has no auth layer.

## License

MIT
=======
# sniper-tracker
>>>>>>> 0a6df20fb1d093507dec52a81814b61bda306611
