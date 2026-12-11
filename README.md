# CloudBeaver for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[CloudBeaver](https://github.com/dbeaver/cloudbeaver) — a web-based
database manager: connect to MySQL, PostgreSQL, SQLite and many
other databases, browse tables, run SQL queries and edit data from
any browser — for TerraMaster NAS devices running TOS 7.0+.

Single container with its own embedded management database. Packaged
from the official CloudBeaver Docker image on Docker Hub,
`dbeaver/cloudbeaver:26.3.0` (Apache License 2.0). The first run
opens a setup wizard that creates the administrator account; there
is no default password. Anonymous access is on by default but cannot
see or create any database connection until the administrator grants
access.

## Package contents

The submitted package (`cloudbeaver-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `cloudbeaver-fe2131art.lang` | Multilingual listing text (26 languages) |
| `cloudbeaver-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`dbeaver/cloudbeaver:26.3.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a bash `/dev/tcp`
probe of the server's own `/status` servlet (the image ships no
curl/wget/python3/nc, only bash and java).

Web UI port: **18109** (host) → 8978 (container). The package mounts
one folder: the TOS data folder as the server workspace
(`/opt/cloudbeaver/workspace`, holding the embedded H2 management
database, user accounts, saved connections and server metadata).
The image drops privileges to its own `dbeaver` user (uid 8978) via
its entrypoint, so the compose sets no `user:` field.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/cloudbeaver/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-cloudbeaver#privacy-policy

## Licence

Upstream licence: Apache-2.0 (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
