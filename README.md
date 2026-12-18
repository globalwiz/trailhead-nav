# Trailhead Nav
Offline-first Android navigator (package `pro.globalwiz.trailhead`, v1/versionCode 1, minSdk 29, targetSdk 34).

**Status:** `artifacts/trailhead-nav-v1.apk` = shipped binary (SHA-256 in RELEASE_NOTES). **Source to be pushed by Muse** — this repo is its landing point.

## Verified internals (APK audit 2026-12-18)
- org.osmdroid (Apache-2.0) tile stack; custom `NavEngine` (Route/Step) — local routing, no Google APIs
- `TrailheadCarAppService` — Android Auto head-unit projection via androidx.car.app (needs AA dev-mode "unknown sources")
- `downloadArea` — offline region caching (the reason Monday works without radios)
- Permissions: fine/coarse location, network state, wake lock. Nothing else.
- In-code: "respects OSM tile policy" — keep it that way; attribution in UI required by ODbL/OSMF policy.

## When source lands
1. `LICENSE` = Apache-2.0 + `NOTICE` crediting osmdroid & OpenStreetMap contributors.
2. CI: GitHub Actions → assembleRelease artifact per tag.
3. Never commit keystores or signing keys; use Actions secrets.
