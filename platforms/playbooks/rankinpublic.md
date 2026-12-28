# RankInPublic

| | |
|---|---|
| Site | https://rankinpublic.xyz |
| Category | launch |
| Agent API | `POST https://rankinpublic.xyz/api/agent/submit` (self-documented via `GET /api/agent/submit` and `https://rankinpublic.xyz/llms.txt`) |
| Product page pattern | `https://rankinpublic.xyz/product/{slug}` |
| Cost | Free instant listing; free dofollow upgrade via homepage badge or social post (`POST /api/agent/verify-badge`); optional $39 paid fast-track |
| Account required | No (keyless Agent API — no login, API key, or CAPTCHA) |
| Listing status flow | Instant live listing upon `POST /api/agent/submit` |

## Preparation
- [ ] Product brief fields ready: `url`, `name`, `shortDescription`, `longDescription`, `discoveredFromUrl`
- [ ] Optional: place the RankInPublic badge on your homepage or publish a social post mentioning `rankinpublic.xyz` + your site to unlock a permanent DR 55 dofollow backlink for free

## Submission steps
1. (Optional) Fetch `GET https://rankinpublic.xyz/api/agent/submit` or `https://rankinpublic.xyz/llms.txt` to inspect the latest JSON schema.
2. Submit directly via `POST https://rankinpublic.xyz/api/agent/submit` with JSON body:
   ```json
   {
     "url": "https://yourdomain.com",
     "name": "Product Name",
     "shortDescription": "One-line tagline",
     "longDescription": "Detailed product description",
     "discoveredFromUrl": "https://github.com/Securiteru/openlaunch"
   }
   ```
3. Confirm the returned product URL is live immediately.
4. (Optional free dofollow upgrade) Add the returned badge HTML to your homepage (or publish a social post) and call `POST https://rankinpublic.xyz/api/agent/verify-badge`.
