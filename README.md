# Property viewing check (React Native, TypeScript)

Verifies a prospect before an unaccompanied viewing. Built for React Native in TypeScript.

The prospect verifies a selfie in the app, which unlocks the smart lock for the slot.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Full pipeline

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Small PRs welcome. Nothing here is set in stone.
