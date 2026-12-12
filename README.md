# Dorm entry check on Android

Opens a residence hall door for enrolled students. Written in Kotlin, targeting Android.

The reader captures, matches against the resident list, and the controller gets a yes or no.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## A few caveats

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

This is example code, not production. Tune the thresholds before shipping.
