# Security

## Supported versions

Fixes go into the latest [release](https://github.com/dawg-io/noaa_it_all/releases). Older
versions don't get their own.

## Reporting a problem

Please don't open a public issue for a security problem. Use
[**Report a vulnerability**](https://github.com/dawg-io/noaa_it_all/security/advisories/new) on the
repository's Security tab, which only the maintainers can see. Say which version of NOAA It All and
Home Assistant you use, and how to reproduce it. Leave your coordinates out of logs you attach.

## What the integration connects to

It only reads public data from NOAA, over HTTPS. It has no account, key or password, and it sends
NOAA the coordinates you set up, since its forecasts and alerts are looked up by location. See
[Data Sources](docs/data-sources.md).
