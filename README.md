# ReleaseStage CLI & GitHub Release Video Helper (`https://releasestage.com`)

Zero-dependency CLI & CI/CD helper for ReleaseStage — turn any webpage or GitHub release URL into 60fps widescreen (16:9) and vertical (9:16) launch videos.

- **Website & Live App:** https://releasestage.com
- **OpenAPI 3.1 Spec:** https://releasestage.com/openapi.json
- **Health Endpoint:** https://releasestage.com/healthz

## Quick Start (Zero Dependencies, Node >= 20)

```bash
git clone https://github.com/anthonymorey/releasestage-cli.git
cd releasestage-cli
node index.mjs --help
node index.mjs health
```

## Available Commands

| Command | Endpoint | Description |
| --- | --- | --- |
| `health` | `GET /healthz` | Check live ReleaseStage API health |
| `sandbox` | `POST /v1/auth/sandbox` | Provision an instant trial workspace & Bearer key |
| `renders` | `GET /v1/release/renders` | List workspace rendered 16:9 and 9:16 launch videos |
| `render` | `POST /v1/release/render` | Render a 60fps dual-format launch video from a URL (pass --url https://yoursite.com) |

## Automate Launch Videos on Every Release

Turn a product page or GitHub Release URL into ready-to-post 16:9 widescreen and 9:16 vertical videos:

```bash
RELEASESTAGE_API_KEY=rs_live_... node index.mjs render --url https://yoursite.com
```

## Authentication

Set `RELEASESTAGE_API_KEY` in your environment using the Bearer workspace key from **https://releasestage.com** (or mint a trial sandbox key with `node index.mjs sandbox`).

## License

MIT
