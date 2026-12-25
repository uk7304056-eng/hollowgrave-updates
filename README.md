# Hollowgrave Updates

This public repository contains the automatic update manifest for Hollowgrave.

The installed game checks `hollowgrave-update.json` when it starts. Build 1
(version 1.0.0, "Hide flashlight safe") is bundled with the installer, so no
update package is downloaded for build 1.

For a future update, the changed game files will be published as an overlay
ZIP in a GitHub Release, and `hollowgrave-update.json` will be updated with
the new build number, package URL, size, and SHA-256. Players will then
receive the update inside the installed game without downloading a new
installer.
