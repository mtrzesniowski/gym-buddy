# Native iOS app in SwiftUI

The app is a native iOS app written in SwiftUI, even though TypeScript is the author's main stack. The rest timer is used dozens of times per Session. It has to count down on the lock screen and in the Dynamic Island (a Live Activity), and it has to alert when rest ends while the phone is locked and offline, for example in a gym basement. On iOS, a PWA cannot reliably run timers or schedule local notifications in the background. React Native or Expo would still need native Swift for the Live Activity.

## Consequences

- The app is iOS-only at launch. An Android app, when it comes, will be a second native client of the same API. Android is not a reason to go cross-platform now: the Live Activity and a future Apple Watch app need Swift anyway, and React Native does not run on watchOS.
- Running the app on a personal device and publishing it both need a paid Apple Developer account.
