# InboChat — Android Releases

Official Android app downloads for [InboChat](https://inbochat.com).

This repository hosts **release binaries only**. It contains no application
source code.

## Download

Get the latest APK from the [Releases page](https://github.com/amaan1954/inbochat-downloads/releases),
or follow the install guide at **https://inbochat.com/download/android**.

| | |
|---|---|
| Latest version | 1.0.0 |
| File | `InboChat-v1.0.0.apk` |
| Size | 5.7 MB |
| Requires | Android 7.0 or newer |
| Package | `com.inbochat.app` |

## Installing

InboChat for Android is distributed as a direct APK download. It is not
currently published on the Google Play Store, so Android will treat it as an
app from an outside source and ask you to confirm the installation.

Step-by-step instructions: **https://inbochat.com/download/android**

## Verifying your download

Every release ships a `SHA256SUMS.txt` alongside the APK. To confirm the file
you downloaded is exactly the one published here:

```sh
# macOS / Linux
shasum -a 256 InboChat-v1.0.0.apk

# Windows
certutil -hashfile InboChat-v1.0.0.apk SHA256
```

The output must match the value in `SHA256SUMS.txt` for that release.

### Release signing certificate

Each release is signed with InboChat's own release key. You can confirm the
signature of a downloaded APK with `apksigner`:

```sh
apksigner verify --print-certs InboChat-v1.0.0.apk
```

| | |
|---|---|
| SHA-256 | `3D:E6:0A:E9:75:CF:EC:C3:A0:F3:3F:E2:DB:95:37:A6:7B:57:D9:08:44:A3:93:8D:52:89:4C:D6:65:18:69:D9` |
| SHA-1 | `3A:75:7C:11:12:4E:BD:7A:E1:8F:67:8C:5E:8F:1D:F3:84:C5:EA:1B` |

If an APK claiming to be InboChat does not match these fingerprints, it did
not come from us — do not install it.

## Web app

InboChat also runs in any modern browser with no installation:
**https://inbochat.com**

## Issues

For bug reports and support, please contact us through
[inbochat.com](https://inbochat.com).
