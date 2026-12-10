# Cruze firmware

Release images for Cruze LED boxes, served by GitHub Pages.

To update a board: open `http://<board>.local/update` while its update window
is open (the first 90 minutes after boot), then press **Check**. The page reads
`stable/manifest.json`, downloads the image for the board's chip, and installs it.

Published with `tools/atc.py publish` from the (private) source repo.
