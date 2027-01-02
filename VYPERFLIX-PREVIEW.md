# Vyperflix Neon — preview theme

This is the test edition for the approved Vyperflix branding: black graphite viper, silver V, filmstrip, red and purple glow. It preserves the existing theme and does not change the Jellyfin server name.

## Labelled asset set

| Asset | Purpose |
| --- | --- |
| [01 — Header logo](assets/01-vyperflix-header-logo.png) | Transparent 720 × 240 PNG for the existing Jellyfin logo slot. |
| [02 — Main brand artwork](assets/02-vyperflix-main-brand.jpg) | 1400 × 788 full logo for branding and desktop use. |
| [03 — Cinematic home banner / login background](assets/03-vyperflix-cinematic-background.jpg) | 1600 × 533 backdrop; CSS overlays the wordmark on home and darkens the background on login. |
| [04 — Server icon](assets/04-vyperflix-server-icon.jpg) | 512 × 512 square emblem for user/server branding where a client permits custom artwork. |
| [05 — Favicon PNG](assets/05-vyperflix-favicon.png) / [ICO](assets/05-vyperflix-favicon.ico) | 32 × 32 PNG and 16 × 16 ICO for browser tabs. |

## Try the theme, without replacing the production stylesheet

1. Use the commit-pinned import for `vyperflix-neon-preview.css` from this branch, not the existing main stylesheet. Copy your current Custom CSS before replacing it.
2. For a low-risk browser test, Jellyfin Web supports per-user CSS under Settings → Display. If you already have server-wide CSS, the preview includes the same base CSS plus a new layer. If you want to test globally, use Dashboard → Branding → Custom CSS.
3. In Settings → Home, choose **My Media Small** for the first home screen section. This exposes the existing library links as compact navigation buttons; the theme styles them when the native selector matches. Actual labels depend on your libraries and permissions.
4. Save and hard-refresh (Ctrl+F5). Try Home, Favourites, Movies, TV Shows and other existing library links, then test playback. Also reopen your TV app and check focus, seeking, subtitles and the top/bottom OSD.
5. If the banner or logo is not displayed, send a screenshot and the client/version; Jellyfin changes web selectors between releases. The CSS is for Jellyfin Web-based clients and is not guaranteed on native TV apps.

The mock-up's single-row top-level library navigation and rotating hero are not standard CSS features. This test uses native header tabs and the native small-library row instead of injecting fake links or JavaScript into server files. The decorative banner isn't a carousel. Favicon and server icon are supplied assets only; installing them globally requires a supported client setting or a separate web-client deployment step. These are not changed automatically.

## Rollback

Restore your previous Custom CSS import, or use the version immediately before this preview:

```css
@import url("https://cdn.jsdelivr.net/gh/vyper-venom-dev/JellyfinCustom@8e312a80dfbe9b7c3eac5c2b28e6ae12fe078b04/jellyfin-vyper-venom.css");
```

Your original main branch file is untouched. The preview also keeps the existing glow, cut corners, native fonts, red-only progress bars and player positioning.

Official guidance: https://jellyfin.org/docs/general/clients/css-customization/
