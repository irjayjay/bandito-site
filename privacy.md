# Privacy

*Last updated: 18 August 2026*

Bandito is a chord sheet app. It holds work that, for a lot of people,
exists nowhere else. This page says exactly what stays on your device and
what leaves it.

Written from what the code actually does, not from what we intend it to do.

## The short version

Your songs, setlists, recordings of your timings, keys, layout and settings
are **stored on your device and are never uploaded to us**. We do not run a
server that holds your library. We have no account system. We cannot see
your songs, and there is nothing for us to lose if we are ever breached.

Four things do leave your device, and only these four:

1. **Crash reports and usage statistics** — on by default, one switch
   turns both off.
2. **Web pages you ask the app to import from.**
3. **Band sync**, when you turn it on — and only across your own WiFi.
4. **Purchases**, handled by Google Play.

Each is explained below.

## 1. Crash reports and usage statistics

**This is on by default. One switch in Settings turns both off.**

When the app crashes, a report is sent to Google Firebase Crashlytics so
the crash can be found and fixed. The report contains the technical
details of the failure — where in the code it happened, the app version,
your device model and Android version, and an anonymous install
identifier. To make a crash diagnosable, it also carries what STATE the
app was in: which screen was open, whether play mode was on, how many
songs and setlists the library holds (counts only), and the kinds of
action taken just before — "opened a song", "started the metronome" —
never their content.

The app also sends anonymous usage events to Google Firebase Analytics:
which KINDS of things get used — that a song was imported from a link,
that a band session was hosted, that a chord shape was looked up for a
ukulele. This exists to answer one question: which features are worth
keeping and improving.

**Neither ever contains your songs, your lyrics, your titles, your
setlists, your file names, the addresses you import from, or anything you
have typed.** Kinds and counts only. The app also fetches a small remote
configuration from Firebase (feature switches, a notice line) — that is a
download, and sends nothing of yours.

To turn it all off: **Settings → Send crash and usage reports**. Turned
off, nothing is sent — including no report for a crash that has already
happened.

We would rather have said "nothing leaves your device, full stop". This is
the one deliberate exception: an app that quietly breaks on a device we
have never held is an app that loses somebody's set on stage, and without
reports the first we would hear of it is a one-star review.

## 2. Importing from a web page

If you paste a link to a chord sheet, the app fetches that page **directly
from that website**, in order to read the sheet off it. That request goes to
the site you named and to nobody else — it does not pass through us.

The site you are fetching from will see the request as it would any visit:
your IP address and a browser user-agent string.

Nothing is fetched unless you paste a link and ask for it.

## 3. Band sync

Band sync is off unless you start it. When it is on, the phones and tablets
in your band talk **directly to each other over your local WiFi**. There is
no server in the middle, and nothing goes to the internet.

What travels between devices is what the feature is for: which song is open,
the key, the scroll position, and any song bundle you explicitly choose to
send. It only reaches devices on the same network that have joined your
session.

## 4. Purchases

Buying the full version goes through **Google Play billing**. Google handles
the payment; we never see or receive your card details, name or address. The
app receives only a receipt, which it verifies on the device itself, offline.

## Camera and photos

The app asks for the camera or your photo library **only** when you choose to
import a song by photographing a printed sheet or picking an existing image.

The picture is processed **on your device** to read the text off it. It is
not uploaded anywhere, not to us and not to Google. The text recognition
(Google ML Kit and Tesseract) runs entirely offline, on the phone.

If you say no to the permission, nothing breaks — the app will offer you the
other ways to bring a song in (a file, a link, or pasting the text).

## Files the app writes where you can see them

The app keeps a backup of your library in your device's **Documents/Bandito/**
folder, as dated `.zip` files. That folder is on your device, and it is
yours: nothing about it is uploaded by us.

If you have put a cloud service in charge of your Documents folder — Google
Drive, Dropbox, OneDrive, a sync app — then **that service** will sync those
files according to its own terms, not ours. That is your arrangement with
them, and it is worth knowing it is happening.

## Android's own backup

The app allows Android's built-in Auto Backup, so reinstalling on the same
Google account restores your songs. That backup is **between you and Google**;
it is stored in your own Google account's backup quota, and we have no access
to it. You can turn it off in your device's system settings.

## Children

The app is not directed at children and collects nothing about age.

## What we do not do

- No advertising, and no advertising identifiers.
- No reading of your music. We never see what your songs are called, what
  is in them, or where you got them — usage statistics carry kinds and
  counts, never content (see section 1).
- No selling or sharing of data with anybody. There is nothing to sell.
- No account, no email address, no sign-in.

## Changes

If this ever changes, this page changes with it, and the date at the top
moves. A change that means more data leaving your device will be said
plainly in the app, not slipped in here.

## Contact

Questions about any of the above: **irjayjay@gmail.com**
