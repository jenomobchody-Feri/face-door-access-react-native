# Notes on Secure Door Access Control, built with React Native TypeScript

Grant building and room access with on-premise face recognition and anti-spoofing.

Secure Door Access Control, built on the FaceOnLive SDK, for React Native (TypeScript) developers who want something concrete to extend.

## Project layout

```
face-door-access-react-native/
├── README.md
├── .gitignore
├── App.tsx
├── src/verifyApi.ts
└── package.json
```

## Requirements

- Node.js LTS
- React Native CLI or Expo tooling
- An Android or iOS test device
- The FaceOnLive React Native module

## Highlights

- Turnstile and door controller integration
- 1:N identification against an enrolled staff list
- Fully on-premise, no cloud dependency
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative), written in TypeScript
- Includes starter TypeScript source files for the app

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Quick start

1. Download the SDK files from [Face-Recognition-SDK-ReactNative releases](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
4. Open the project in VS Code and run it on a test device.

Tip: Test on a real device or a development build, since camera access is unreliable in some simulators.

## About this use case

Access decisions depend on an enrolment list. Keep that list on the on-premise server and make the allow or deny call there, not in the browser or on the door panel.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Reference: [Face-Recognition-SDK-ReactNative on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative) for the engine, and the [FaceOnLive organization](https://github.com/FaceOnLive) for other SDKs.
