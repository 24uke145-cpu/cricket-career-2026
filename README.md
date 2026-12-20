# Cricket Career 2027 – Ultimate Edition (Prototype)

This is a mobile-first HTML5 prototype with:
- Cricket-themed match screen and batting controls (defend, drive, loft, sweep)
- Career progress and training
- IPL 2027 team hub and international team hub
- Responsive layout suitable for Android phones

## Run it
Open `index.html` in Chrome, or serve this folder with any static web server.

## Android APK
This ZIP is source code, **not an APK**. To produce a native ARM64 APK, the project must be wrapped and built with Android tooling (for example Capacitor + Android Studio/Gradle) and tested on devices. This environment has not produced or signed an APK.

## Squad data accuracy
The CSK list is seeded from the user's previously supplied mock-auction/playing-XI context. The other nine IPL teams are present in the selector but await the user's final 10-team auction-result sheet; they are deliberately not filled with invented auction purchases.
International rosters are starter player pools for prototype gameplay, not certified live national selection lists. Update them before a release build.
