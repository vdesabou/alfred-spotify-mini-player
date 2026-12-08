---
layout: article
permalink: /known-issues/
title: "Known Issues"
modified: 2026-12-08
excerpt: "List of Known Issues."
image:
  feature:
  teaser:
  thumb:
share: false
toc: true
noindex: false
---

{% include toc.html %}

This is the list of current known issues:

## Authentication issues

* **`redirect_uri: Not matching configuration`** in the browser when you authenticate: your Spotify app still has the old Redirect URI `http://localhost:15298/callback.php`, which Spotify no longer accepts (see [#640](https://github.com/vdesabou/alfred-spotify-mini-player/issues/640)). Open the [Spotify developer dashboard](https://developer.spotify.com/dashboard), select your app, then **Settings** ▹ **Edit**, add `http://127.0.0.1:15298/callback.php` to **Redirect URIs**, click **Save**, and run **Authenticate to Spotify** again.

* Since February 2026, Spotify requires the account that owns the Spotify app to have **Spotify Premium**.

* Make sure to **disable** *Mac OS http proxy settings for scripts* option in Alfred advanced preferences during time of authentication.

* **Wappalyzer** browser extension interfere with authentication process: make sure to disable it during time of authentication.

* Safari [does not work](https://github.com/vdesabou/alfred-spotify-mini-player/issues/341) with authentication, if it is default on your system, the workflow will try to launch (in this order) Google Chrome, Firefox, Brave, Chromium, Microsoft Edge or Vivaldi instead.


## Spotify WEB API limitations

* The special playlists like _Daily Mix_ or _Discover Weekly_ are not supported by the workflow, there is no API available to do that.

## Mopidy

* Mopidy support in the workflow is deprecated, see reasons [here](https://github.com/vdesabou/alfred-spotify-mini-player/issues/340).

## Sonos

* Sonos speakers are not appearing in the workflow due to a Spotify issue, see [bug](https://github.com/vdesabou/alfred-spotify-mini-player/issues/207)

## Install PHP (MacOS Monterey and above)

PHP is no more installed by default starting from MacOS Monterey, so you need to install `php` from [brew](https://brew.sh) before using the workflow:

* Install brew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

* Install PHP: `brew install php`


Note:

PHP 5.5.0 or later is required for authentication. This is because I am using the PHP CLI [built-in web server](http://php.net/manual/en/features.commandline.webserver.php) for Oauth process. If you use an older version, install php from brew as explained above.

## Fuzzy search returns no results (fzf not installed)

**Fuzzy Search** (*Enable Fuzzy Search* in the workflow configuration) relies on [fzf](https://github.com/junegunn/fzf), which is not installed by default on macOS. The workflow also uses fzf for search while the library is being created, even when Fuzzy Search is disabled. Without fzf, search returns no results, which looks like a library or Spotify Web API problem.

* Install fzf: `brew install fzf`

The workflow now shows a *Fuzzy search needs fzf, which is not installed* row when this happens. If search used to work and suddenly stopped, check whether fzf was removed (for example by a Homebrew cleanup or a migration to a new Mac): `command -v fzf` in Terminal must print a path.
