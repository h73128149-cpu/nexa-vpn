# NEXA Website

A responsive, animated, English-language landing page for the NEXA Android app.

## Publish with GitHub Pages

1. Upload `index.html` and `.nojekyll` to the **root** of `main` in:
   https://github.com/h73128149-cpu/nexa-vpn
2. Open repository **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then Save.
5. Wait for deployment. The expected URL is:
   https://h73128149-cpu.github.io/nexa-vpn/

## Automatic latest APK display

The page checks the public GitHub Releases API for:
`h73128149-cpu/nexa-vpn`

When you publish a release and attach an `.apk` file, the site automatically displays:
- release tag
- release date
- APK file size
- direct download link

No website edits are needed for future releases. Publish each new APK as an asset in a GitHub Release.

## Important Android update requirement

For Android to install an update over an existing installation, the APK must use the **same applicationId and signing key** as the installed app. Do not lose the original keystore or passwords. A different signing key requires uninstalling the old app (which can erase app data) or using a separate application ID for testing.

## Notes

- The website is static; it does not store user data.
- GitHub Pages is public. Do not upload keystores, passwords, private subscription URLs, or other secrets.
- The site links directly to the APK asset attached to the latest public release.
