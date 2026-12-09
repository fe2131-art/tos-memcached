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
