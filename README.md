# ZETTEL Companion downloads

This public repository contains compiled ZETTEL Companion tester releases. It
does not contain the private application source or user vault data.

Tester builds are signed with the ZETTEL Tauri update key. Apple has not signed
or notarized them. Use them only for invited testing.

- For the first installation, open the latest release and download only the
  file that ends in `.dmg`.
- Do not download the source archives, `.app.tar.gz`, `.sig`, or `.json` files.
  These files support automatic updates and release checks.
- The installed Companion reads `releases/latest/download/latest.json`.
- Later updates use the signed `.app.tar.gz` archive.

The private source workflow stages one checked release through a repository-only
deploy key. This repository then creates the public GitHub Release with its own
short-lived workflow token.
Compiled ZETTEL Companion tester downloads and signed update manifests
