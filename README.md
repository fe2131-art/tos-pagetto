# pagetto for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pagetto 1.6.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/letreset/PaGetto
Help / documentation: https://letreset.github.io/PaGetto/
Source repository: https://github.com/fe2131-art/tos-pagetto
Publisher: fe2131-art

## Package contents

The submitted package (`pagetto-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pagetto-fe2131art.lang`, `pagetto-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pagetto#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pagetto (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: PaGetto started as a fork of BaGetter, a NuGet-only server, and is a separate multi-format product (16 package ecosystems). No feed mirror is configured by default, the daily GitHub release check and the OSV vulnerability scan are disabled, and there is no telemetry, so by default nothing is sent outside the NAS. If you add a read-through mirror to a feed, PaGetto contacts that upstream registry with the package names and versions clients request and downloads the OpenSSF malicious-package data from the OSV export; feed webhooks you set POST package events to your URL. On first start sign in at http://<NAS>:18967/ as admin with the password admin immediately and choose a new password when forced; until then anyone on the LAN could claim the administrator account. Keep the port on a trusted LAN only and never forward it: plain HTTP, and the server runs in the ASP.NET Development environment so its session cookie works over plain HTTP on a LAN address, so error pages may show technical details.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: PaGetto started as a fork of BaGetter, a NuGet-only server, and is a separate multi-format product (16 package ecosystems). No feed mirror is configured by default, the daily GitHub release check and the OSV vulnerability scan are disabled, and there is no telemetry, so by default nothing is sent outside the NAS. If you add a read-through mirror to a feed, PaGetto contacts that upstream registry with the package names and versions clients request and downloads the OpenSSF malicious-package data from the OSV export; feed webhooks you set POST package events to your URL. On first start sign in at http://<NAS>:18967/ as admin with the password admin immediately and choose a new password when forced; until then anyone on the LAN could claim the administrator account. Keep the port on a trusted LAN only and never forward it: plain HTTP, and the server runs in the ASP.NET Development environment so its session cookie works over plain HTTP on a LAN address, so error pages may show technical details.
