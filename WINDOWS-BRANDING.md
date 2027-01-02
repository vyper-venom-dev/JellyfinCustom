# Vyperflix — Windows 11 browser favicon and startup logo

The existing Custom CSS cannot replace the icon declared by the HTML document, or reliably affect the first splash before custom CSS loads. This optional local web-client customization does both. It makes no changes to Jellyfin's database, server name, media files, or server configuration.

## Before starting

- Finish any active playback. Close the Jellyfin browser tab.
- The usual installer web directory is `C:\Program Files\Jellyfin\Server\jellyfin-web`. If yours is different, check the Jellyfin startup log for "Web resources path". Do not edit the data directory.
- Windows may require administrator rights when copying files or saving index.html. Do not change folder permissions to work around this.
- Jellyfin updates may overwrite web-client files. Reapply these steps to a **fresh backup of the updated version**. Never restore an index file from an older Jellyfin version.

## 1. Download the branding assets

Save the actual image files (not GitHub HTML previews):

- [Transparent horizontal logo](https://raw.githubusercontent.com/vyper-venom-dev/JellyfinCustom/fcb52b6d8d65f4549629d6a53c89105f612abdc8/assets/01-vyperflix-header-logo.png)
- [Browser favicon](https://raw.githubusercontent.com/vyper-venom-dev/JellyfinCustom/fcb52b6d8d65f4549629d6a53c89105f612abdc8/assets/05-vyperflix-favicon.ico)
- [Cinematic splash background](https://raw.githubusercontent.com/vyper-venom-dev/JellyfinCustom/fcb52b6d8d65f4549629d6a53c89105f612abdc8/assets/03-vyperflix-cinematic-background.jpg) (optional)

Create a new folder named `vyperflix-branding` inside the web directory. Copy the PNG and ICO into it, keeping the original asset filenames.

## 2. Back up index.html

Find `index.html` inside the web directory and copy it to Documents as `jellyfin-index-before-vyperflix.html`. If the file has been customized by other plugins, this preserves those edits as well. Save it outside the web directory.

## 3. Change the tab icon

Open Notepad as administrator and open the web directory's index.html (choose All Files in the Open dialog). Find the existing link tag with `rel="shortcut icon"` or `rel="icon"`. Replace only that tag with:

```html
<link rel="icon" type="image/x-icon" href="vyperflix-branding/05-vyperflix-favicon.ico">
```

Do not replace the apple-touch-icon, manifest, script tags or entire index file.

## 4. Change the first loading screen

In the same file insert this small style block immediately before the closing head tag (`</head>`).

```html
<style id="vyperflix-startup">
#reactRoot > .splashLogo {
    background-color: #08070a !important;
    background-image: url("vyperflix-branding/01-vyperflix-header-logo.png") !important;
    background-repeat: no-repeat !important;
    background-position: center !important;
    background-size: min(65vw, 520px) auto !important;
}
</style>
```

Save the file. Open a fresh private browser window and load Jellyfin. The initial splash may appear only momentarily. Browsers sometimes cache tab icons, so close old tabs and test the private window first. If needed, restart Jellyfin when no one is using it.

## Rollback

If anything fails, restore your exact backup as index.html **only if Jellyfin has not been upgraded since you made it**, then refresh. The additional branding folder can be removed if you no longer need it. The dashboard Custom CSS theme is independent and remains unaffected.

## Optional server splash image

The Dashboard Branding splash-screen image is a different setting: it is a server-provided background used by some clients. Where the upload control is available, you may upload the cinematic splash background from step 1. It is not a substitute for the initial web loading logo.

Official reference: https://jellyfin.org/docs/general/administration/configuration.html/
