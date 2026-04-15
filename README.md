# agent-counter-scan

Watches the live camera at the agent counter and reports one decision per customer per cooldown window.

Usable as a starting point; not hardened for production.

## Run it

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Before you use this for real

- [ ] Get consent and write down how long you keep each customer's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Agents are not security staff. Keep the screen to two outcomes and a clear next step for each.

## Credits

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
