# Morphleap

**Morphleap** is a colorful shapeshifting platformer for iOS. Play as Morpho, a
friendly creature who transforms into different animals — each with its own
movement and ability — to dash, climb, glide, and fly across a world of puzzles
and collectibles.

© 2026 Onur Gün · All rights reserved.

---

## About the game

- **Shapeshift to solve every step.** Switch between forms on the fly; each form
  unlocks a different way to move through a level.
- **10 realms · 500 steps** of hand-tuned, multi-screen levels.
- **Daily Challenge** with a streak counter for a reason to come back each day.
- **Customization** — recolor Morpho, pick a hat, and choose a sparkle trail.
- **11 languages**: English, Türkçe, Bahasa Indonesia, हिन्दी, Español,
  Português, Deutsch, Français, Русский, 日本語, 한국어.

### Forms

| Form | Ability |
| --- | --- |
| Morpho | Glide (hold jump while falling) |
| Cheetah | Speed burst & long jumps |
| Frog | Double jump |
| Spider | Climb walls |
| Elephant | Push heavy blocks |
| Ant | Tiny — fit through gaps |
| Eagle | Fly |

---

## Privacy

**Morphleap does not collect, store, share, or transmit any personal user data.**

- There are **no accounts, no sign-in, and no analytics or tracking** built into
  the app by us.
- All game progress, customization choices, and settings are saved **only on
  your device** (local storage). This data never leaves your device and is never
  sent to us or anyone else.
- We, the developer, **receive no personal information** about you whatsoever.

### Advertising

The app's only monetization is **advertising** — Morphleap shows ads and nothing
else (no in-app purchases of user data, no subscriptions to your information).

Ads are served by **Google AdMob**, a third-party service. To deliver ads,
Google may process device-level information such as an advertising identifier in
accordance with Google's own privacy policy. This processing is handled entirely
by Google's SDK — the Morphleap app itself does not read, store, or collect this
information. On first use you may be asked (via Apple's App Tracking
Transparency) whether to allow personalized ads; choosing not to allow tracking
does not affect gameplay.

- Google's advertising privacy policy: https://policies.google.com/technologies/ads

If you have any privacy questions, contact **gunonur@gmail.com**.

---

## Technology

| Concern | Choice |
| --- | --- |
| Language | Kotlin (Kotlin Multiplatform) |
| UI / rendering | Compose Multiplatform (Jetpack Compose + Skia) |
| Platform | iOS (hosted in a SwiftUI app shell) |
| Audio | Procedurally synthesized at runtime (AVAudioEngine) |
| Local storage | `NSUserDefaults` (settings & progress, on-device only) |
| Ads | Google AdMob (via Swift Package Manager) |

The game logic and UI are written once in Kotlin and run on iOS through Compose
Multiplatform. Audio is generated on the fly, so no audio assets ship in the app.

---

## Contact

**Onur Gün** — [gunonur@gmail.com]
https://www.tiktok.com/@morpho7059
google.com, pub-6208974400211440, DIRECT, f08c47fec0942fa0

---

© 2026 Onur Gün. All rights reserved. Morphleap and its artwork, characters, and
code are the property of Onur Gün and may not be copied, redistributed, or used
without permission.
