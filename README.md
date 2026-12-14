# sacco-check-ui

## The problem

Confirms a savings-group member before a withdrawal at the monthly meeting. Treasurers hold the phone, not the member. Show the result on the side facing the treasurer.

## What this does

A small Compose app that walks a member through pick, check and result, with the state held in one ViewModel.

`CheckViewModel` exposes a `StateFlow<CheckState>` (Idle, Working, Passed, Failed). The Compose screen renders each state, and the engine call runs on `FaceEngine.worker`, posting back to the flow.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## Try it

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- [ ] Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## FAQ

**Is it ok for a group with no internet?**
Yes, that is the main case this is written for. Nothing needs a connection to run.

**Why Compose for something this small?**
Mostly so the state handling is easy to read. The same ViewModel works with Views.

## More from FaceOnLive

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for. More on-device and server SDKs are at https://solutions.faceonlive.si.
