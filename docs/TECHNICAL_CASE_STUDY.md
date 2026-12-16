# Technical Case Study

## Context

People hand their phones to others. Applocker lets them keep chosen apps and private media behind a second lock.

## Goal

Lock reliably without getting in the owner's way, and never keep the unlock secret in readable form.

## Approach

Screens and state live in Flutter. Anything that must run while the UI is closed lives in Kotlin. Locking rules are isolated so they can be tested.

## Key decisions

- **Knowing when the user has really left.** a lock guard ignores backgrounding that the app itself caused, treats very short pauses as screen transitions, and always locks when the screen turns off.
- **Never storing the secret.** only a salted hash of the PIN, pattern and recovery answer is stored; entry is checked by hashing again.
- **Native services where Flutter cannot reach.** a Kotlin service and boot receiver handle locking, connected to the Flutter screens through platform channels.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| Native | Kotlin |
| Unlock | local_auth, salted hashing |
| Media | image_picker, file_picker, video_player, pdfrx |
| Services | Firebase (Firestore, Crashlytics), in_app_purchase, ad mediation |
