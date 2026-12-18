# Hestia releases

Release builds and update files for Hestia, the smart home tablet app. Finished app files only, no source code.

- `latest.json`: the newest version, the addresses of its parts and the SHA-256 of the whole app.
- `Hestia-<version>/part-NN`: the app file, split into parts because GitHub limits files to 100 MB.

The app joins the parts and installs the update only if its SHA-256, version and signing key all check out.
To install by hand on a computer, join the parts in order (for example `cat part-* > Hestia.apk`).
