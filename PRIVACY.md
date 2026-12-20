# Desandhiri Privacy Policy

_Last updated: 18 December 2026_

Desandhiri is a personal, open-source Android app (GPLv3) that converts music links and playlists
between streaming services. It has no accounts, no servers of its own and no advertising.

## What stays on your phone
- **History, favourites and settings**: stored only in the app's private storage.
- **YouTube Music session**: if you connect YouTube Music, the session cookie is encrypted with a key
  held in the Android Keystore and never leaves the device. It is excluded from Android backups.
  "Disconnect" deletes it.
- **Synced playlists**: which source playlist was saved to which YouTube Music playlist, so updates do
  not create duplicates. Included in Android backups so a new phone keeps them; contains no passwords
  or cookies. The account is recorded only as a one-way hash, not your e-mail address.
- **Diagnostic log**: a short local log of batch conversions. Cookies, auth tokens and e-mail addresses
  are removed before anything is written. It leaves the phone only if you tap
  "Copy Diagnostic Log" and paste it somewhere yourself.

## What is sent over the network
To convert a link, the app requests public pages and APIs of the services involved: Spotify, Apple
Music / iTunes Search, Deezer, YouTube / YouTube Music, Tidal, Qobuz, Amazon Music, SoundCloud and
the song.link (Odesli) API. These requests contain the song, album or playlist you are converting.
Once a day (on Wi-Fi) the app asks GitHub (api.github.com) for the latest Desandhiri release and,
with automatic updates on, downloads it from GitHub; those requests contain no personal data. When you save playlists to YouTube Music, the app talks to YouTube Music on your behalf using your
session. Each service's own privacy policy applies to those requests.

## Analytics and crash reports
Builds published at https://github.com/Krish-03/desandhiri-releases do not include an analytics key, so no
usage analytics are sent. There is no third-party crash reporting.

## Feedback
"Feedback" opens your e-mail app with a message addressed to the maintainer. Nothing is sent until you
press send in your e-mail app.

## Contact
hkkrishtin348@gmail.com · https://github.com/Krish-03/desandhiri-releases
