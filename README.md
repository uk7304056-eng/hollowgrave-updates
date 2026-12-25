# Hollowgrave Updates

This public repository contains the automatic update manifest and update
packages for Hollowgrave.

The installed game checks `hollowgrave-update.json` when it starts. When a
newer build is available, it downloads only the changed game files from the
overlay ZIP in `updates/`, verifies the size and SHA-256, and installs the
update inside the already-installed game. Players do not need to download a
new installer for a normal game update.

Current update: build 2, version 1.0.1, "Bathroom walls fixed".
