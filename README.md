# Drivers and faces: audit trail

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Append-only JSON-lines decision log
- Never writes images
- Size-based rotation
- Purge by age

**Unreleased** — planned

- Daily summary screen
- Share the log as a file
- Hash-chain entries so tampering shows up
- Configurable retention in settings

## About

Logs every decision for the drivers to an append-only file, with no images, and can purge by age. A driver proves it is really them at the start of a shift, before they can take trips.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## Getting started

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Plug in an arm64 phone and run the `app` configuration. Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Links

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
