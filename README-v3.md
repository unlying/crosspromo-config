# CrossPromo lazy delivery (v3 client)

The existing `config-v2.json` metadata and publisher-owned `assets/source/...` WebP files remain the public wire format. Legacy `config-v1.json` is unchanged. No migration or asset-bundle download is required.

## Host contract

1. Wait until **every** configured paid provider returns terminal no-fill or unavailable. While any provider is pending, ready or showing, do not request the crosspromo manifest or any creative.
2. Reuse an unexpired manifest cached locally; otherwise request `https://raw.githubusercontent.com/unlying/crosspromo-config/main/config-v2.json` once (metadata only).
3. Filter locally by verified store/platform, current language and storefront market, confirmed adult-audience eligibility, and host app ID/bundle ID exclusion. No user/account identifier or geolocation goes into the request.
4. Select one eligible asset path, verify its declared SHA-256, byte count and WebP dimensions. For a full-screen or rectangular placement, choose only an authentic screen asset from the exact selected locale and platform; if unavailable, that campaign is ineligible for larger formats. Banners may use their verified icon. Render the single downloaded image with local text, close and explicit store CTA; full-screen art is screenshot-first, never an enlarged icon.
5. Fetch **one** chosen WebP at the fixed raw GitHub HTTPS origin. Do not fetch any other assets during that slot. Cache a successful verified image locally with bounded size, TTL and eviction. A verified cache hit needs no GET. No redirects, cookies, trackers or impression beacons.
6. If the selected image cannot be fetched or validated, choose randomly among currently eligible, unexpired, previously verified local cached images. Never issue a second creative GET for that slot. If none are available, use a small verified bundled fallback or leave the slot empty. No paid impression is attributed to house promotion.
7. On a new paid ready/showing signal, suppress the pending or mounted house placement. Always recheck the active context and exact verified URL before user-initiated store navigation.

Catalog: 176 active campaigns, 228 active store paths. Larger formats are eligible only where the corresponding exact-locale genuine screenshot exists; currently 153 products / 198 paths. Unknown or unpublished routes do not become eligible by fallback. The SHA map is content-integrity metadata; authenticity trusts this owner-controlled repository over HTTPS.
