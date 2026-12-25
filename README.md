# zPantry for Android

An app that tracks the food in your fridge, freezer and pantry, and shows what you can cook with it.
This repository holds the signed APKs only, for Obtainium and for direct download. The source code and
the server are private.

The shelf works on its own and stays on the phone. Recipes come from a private server and need its
address and API key. Use them only if the person who runs the server gave you both.

## Install

You need Android 16 or newer on a 64-bit ARM phone (`arm64-v8a`).

**With [Obtainium](https://github.com/ImranR98/Obtainium)**, which also finds updates: add this address as an app.

```text
https://github.com/JevonThompsonx/pantry-releases
```

**With the APK:** download it from the
[latest release](https://github.com/JevonThompsonx/pantry-releases/releases/latest), open it, and allow
your browser to install apps when Android asks. To update, install the newer APK over the old one.
Uninstalling deletes your shelf, so save a backup file in *Settings* first.

## Check the APK

`apksigner verify --print-certs <file>.apk` must show this SHA-256 certificate digest:

```text
b060446bd038f4dfacf3e7ca4ffa51a4625cde16a93af0a5894f8b70b201482a
```
