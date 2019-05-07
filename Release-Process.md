This is a planning document for developers to provide some structure to making more frequent planned releases.

The official release process is [documented in the BUILD.md inside the repo.](https://github.com/micahflee/onionshare/blob/develop/BUILD.md#making-releases).

- [Release frequency/scenarios](#release-frequencyscenarios)
 * [New Tor security release/other security issue](#new-tor-security-release-contains-security-fixes-that-affect-v2-onion-services-or-other-onionshare-security-issue)
   * [Action](#action)
   * [Timeframe](#timeframe)
 * [General bug fixes, new Tor stable release if available, and minor features](#general-bug-fixes-new-tor-stable-release-if-available-and-minor-features)
   * [Action](#action-1)
   * [Timeframe](#timeframe-1)
 * [Major new features](#major-new-features)
   * [Action](#action-2)
   * [Timeframe](#timeframe-2)
 * [Announcement channels](#announcement-channels)
 * [Security issues](#security-issues)

# Release Frequency/Scenarios

## New Tor security release contains security fixes that affect v2 Onion Services, or other OnionShare security issue

### Action

Make a new release containing the updated Tor, and only other minor bug fixes already in the master branch (or, make a new branch from the last tagged release *just* for the new Tor release (without any other other fixes) and merge that branch into master branch

### Timeframe

~ 72 hours

## General bugfixes, new Tor stable release if available, and minor features.

### Action

Make a new release as a point release e.g. 1.2.1, 1.2.2, etc.

### Timeframe

Review once a month

## Major New Features

### Action

Make a new major release e.g. 1.3, 1.4. 'General' point releases from this point on (see above) use the new major release version going forward e.g. 1.3.1, 1.3.2

### Timeframe

Review every three months

# Announcement Channels

Website, Twitter

@TODO register @OnionShareApp on ~~Twitter~~ Mastodon? Add a ~~Google Groups~~ Mailman mailing list? Total overkill?

# Security Issues

To be reported via e-mail to @TODO (PGP encrypted if possible).

To be fixed as per the '72 hour' security-related release cycle above.

Commit an advisory notice into a security/ folder of OnionShare that is PGP signed by at least the core developer (similar to QubesOS?)

Announce via the usual announcement channels.