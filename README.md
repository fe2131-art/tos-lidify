# lidify for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lidify 0.2.13,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/TheWicklowWolf/Lidify
Help / documentation: https://github.com/TheWicklowWolf/Lidify
Source repository: https://github.com/fe2131-art/tos-lidify
Publisher: fe2131-art

## Package contents

The submitted package (`lidify-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lidify-fe2131art.lang`, `lidify-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lidify#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lidify (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: your Lidarr address and API key are used only against your own Lidarr server. In the seeded ListenBrainz mode, artist names and MusicBrainz IDs from your Lidarr library are sent to ListenBrainz (api.listenbrainz.org and the experimental labs.api.listenbrainz.org similar-artists service), with your user token if you set one; artist images come from Deezer, previews may query Wikidata and Wikipedia, and adding an artist may search MusicBrainz by name. If you switch mode in the settings file, Last.fm or Spotify receive the artist names and the credentials you entered instead. Your browser loads Bootstrap, Font Awesome, Socket.IO and DOMPurify from the jsDelivr and cdnjs CDNs. Nothing is searched automatically and there is no telemetry. Settings, including stored API keys, stay in the app data folder only. Root-start exemption: Root is used only at startup: the wrapper seeds the settings file if missing and keeps it mode 600, and the upstream entrypoint chowns the app folders to uid 1000, then drops privileges with su-exec; Lidify itself runs as 1000:1000, not root.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: your Lidarr address and API key are used only against your own Lidarr server. In the seeded ListenBrainz mode, artist names and MusicBrainz IDs from your Lidarr library are sent to ListenBrainz (api.listenbrainz.org and the experimental labs.api.listenbrainz.org similar-artists service), with your user token if you set one; artist images come from Deezer, previews may query Wikidata and Wikipedia, and adding an artist may search MusicBrainz by name. If you switch mode in the settings file, Last.fm or Spotify receive the artist names and the credentials you entered instead. Your browser loads Bootstrap, Font Awesome, Socket.IO and DOMPurify from the jsDelivr and cdnjs CDNs. Nothing is searched automatically and there is no telemetry. Settings, including stored API keys, stay in the app data folder only.
