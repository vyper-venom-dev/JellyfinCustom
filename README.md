# JellyfinCustom

## Vyperflix Neon 1.0

The approved Vyperflix custom theme for Jellyfin Web. Includes the borderless cinematic home banner, horizontal Modern header styling, cut-corner poster artwork, red-only playback progress, branded sign-in, and a compact TV banner with a thin crimson remote-focus frame.

### Install the stable version

In Jellyfin go to **Dashboard → Branding → Custom CSS**, back up the existing CSS, then paste:

```css
@import url("https://cdn.jsdelivr.net/gh/vyper-venom-dev/JellyfinCustom@5c73703c996991be52106e2c104f1102f2d7cd56/vyperflix-neon.css");
```

Save and refresh the web browser. Fully close/reopen the TV app if necessary. The version is pinned to the approved stylesheet to avoid branch-cache surprises. The original `jellyfin-vyper-venom.css` is preserved unchanged.

### Branding assets and documentation

- [Stable stylesheet](vyperflix-neon.css)
- [Labelled branding assets](VYPERFLIX-PREVIEW.md)
- [Branding gallery source](branding-gallery.html) (open locally to view)
- [Windows favicon and startup logo guide](WINDOWS-BRANDING.md)

The desktop browser favicon and startup splash use a separate, reversible Windows web-client HTML customization. Samsung Tizen may package its own web interface and startup sequence, so the Windows startup logo may not appear there. The server's optional splash-screen image setting is a login/background asset, not a guaranteed app startup logo. No TV app rebuild is required for the theme.

Tested by the server owner on desktop Jellyfin Web and Samsung TV for the home layout, poster focus and playback controls. The theme does not change the underlying server name, media or users. Other clients and versions may differ.

### Rollback

Restore the previous pinned import or return to the original theme:

```css
@import url("https://cdn.jsdelivr.net/gh/vyper-venom-dev/JellyfinCustom@8e312a80dfbe9b7c3eac5c2b28e6ae12fe078b04/jellyfin-vyper-venom.css");
```
