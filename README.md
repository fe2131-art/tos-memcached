# Memcached for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Memcached](https://github.com/memcached/memcached)
— an open-source in-memory object caching system —
for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from
the official Memcached container image,
`memcached:1.6.46`. The cache holds up to 64 MB in
memory and is not stored on disk, so cached data is
lost when the app restarts. Only the Memcached
protocol port is published; there is no web interface.

## License

Memcached is licensed under the **BSD 3-Clause
License**; see `upstream-LICENSE.txt`.

## First run

Point any Memcached client at the app port on your
NAS. There is no authentication and the connection is
unencrypted, so anyone who can reach the port can
read, write, delete and flush cached data. Use it
only on a trusted LAN, never expose it to the
internet. The first download is about 36 MB.

## Package contents

The submitted package
(`memcached-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `memcached-fe2131art.lang`
and `memcached-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/memcached/memcached
- Official site: https://memcached.org/

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-memcached#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
