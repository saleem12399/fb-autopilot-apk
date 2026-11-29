# FB AutoPilot — APK build notes (2026-11-29)

## What this is
A Capacitor wrapper around the Facebook Automation Agent dashboard
(https://facebook-automation-agent-two.vercel.app). The APK opens the
dashboard full-screen in a WebView. It does NOT change the dashboard and
embeds NO password or token.

- App display name: **FB AutoPilot**
- Package ID: **com.saleem.fbautopilot**
- Dashboard URL (prefilled): https://facebook-automation-agent-two.vercel.app
- First launch shows a setup screen (Dashboard link + Admin password),
  saved locally on the phone (localStorage). A Settings screen lets the
  user change the saved link/password later. The setup screen never shows
  the saved password back in plain text.
- External links (Facebook post links, etc.) open in the system browser,
  not inside the WebView (allowNavigation is set to the dashboard domain
  only — verified in Capacitor's BridgeWebViewClient/Bridge source).

## Project layout
- `capacitor.config.json` — appId com.saleem.fbautopilot, appName
  "FB AutoPilot", webDir www, allowNavigation = the Vercel domain.
- `www/index.html` — the app shell (setup screen + redirect + settings).
  JS syntax-checked OK. Uses localStorage (no bundler, no plugin needed).
- `android/` — the Capacitor Android project (minSdk 24, compileSdk 36,
  targetSdk 36, AGP 8.13.0, Gradle wrapper 8.14.3).
- `keystore/fb-autopilot-release.keystore` — release signing keystore.
  Passwords are ONLY in `keystore/PRIVATE_NOTES.md` (never in chat, never
  in git, never in the APK). Alias: fbautopilot.

## Toolchain (already installed on this VM)
- JDK: Temurin 17.0.21.1 at `~/jdk17` (java + keytool work; the apt
  openjdk-17 install was slow/stuck — ignore it).
- Android SDK at `~/Android`: platform-tools 37.0.3 (adb works),
  platforms/android-36 (android.jar), build-tools 36.0.0 (aapt, aapt2,
  d8, apksigner), cmdline-tools latest. `android/local.properties`
  has `sdk.dir=/home/hatch/Android`.
- Gradle 8.14.3 at `~/gradle/gradle-8.14.3` (bin distribution).
- NOTE: /tmp is a 512 MB tmpfs — do NOT download large files there.
  SDK zips are kept at `~/Android/downloads/`.

## How to build (once the blocker below is lifted)
```
export JAVA_HOME=/home/hatch/jdk17
export PATH=/home/hatch/jdk17/bin:$PATH
export ANDROID_HOME=/home/hatch/Android
export ANDROID_SDK_ROOT=/home/hatch/Android
cd ~/workspace/fb-agent-apk
# Proxy (password ROTATES — always parse it fresh from $https_proxy):
PROXY_USER=$(echo "$https_proxy" | sed -E 's#^https?://([^:]+):([^@]+)@.*#\1#')
PROXY_PASS=$(echo "$https_proxy" | sed -E 's#^https?://([^:]+):([^@]+)@.*#\2#')
PROXY_HOST=$(echo "$https_proxy" | sed -E 's#^https?://[^@]+@([^:]+):([0-9]+).*#\1#')
PROXY_PORT=$(echo "$https_proxy" | sed -E 's#^https?://[^@]+@([^:]+):([0-9]+).*#\2#')
GRADLE_PROXY="-Dhttps.proxyHost=$PROXY_HOST -Dhttps.proxyPort=$PROXY_PORT -Dhttps.proxyUser=$PROXY_USER -Dhttps.proxyPassword=$PROXY_PASS -Dhttp.proxyHost=$PROXY_HOST -Dhttp.proxyPort=$PROXY_PORT -Dhttp.proxyUser=$PROXY_USER -Dhttp.proxyPassword=$PROXY_PASS -Dhttp.nonProxyHosts=localhost|127.0.0.1 -Dhttps.nonProxyHosts=localhost|127.0.0.1"
# Debug APK:
~/gradle/gradle-8.14.3/bin/gradle assembleDebug $GRADLE_PROXY
#   -> android/app/build/outputs/apk/debug/app-debug.apk
# Release APK (signed):
~/gradle/gradle-8.14.3/bin/gradle assembleRelease $GRADLE_PROXY
#   -> android/app/build/outputs/apk/release/app-release-unsigned.apk
# then align + sign with zipalign/apksigner using the keystore above.
```
Validate the APK with:
```
unzip -l app-debug.apk        # must show AndroidManifest.xml, classes.dex
~/Android/build-tools/36.0.0/aapt dump badging app-debug.apk
#   -> package: name='com.saleem.fbautopilot'  application-label:'FB AutoPilot'
```

## BLOCKER (2026-11-29) — why no .apk yet
Gradle cannot run on this VM because the sandbox blocks TCP connections
made by JAVA processes. Evidence:
- `gradle assembleDebug` / `gradle help` fail with
  "Could not receive a message from the daemon." /
  "MessageIOException: Could not read message from '/127.0.0.1:44915'"
  caused by "IllegalArgumentException: Unexpected type tag 109 found"
  (109 = ASCII 'm'). The daemon DOES start and listen on 127.0.0.1
  (port 33467 in the last run) and registers fine, but the client reads
  garbage and removes it from the registry.
- A minimal Java test (Java client -> Java server on 127.0.0.1) returned
  the interceptor message:
  "muse: Other TCP connections is turned off for this assistant. To allow
  it, ask the user to open Muse" — first byte 'm' = 109, exactly the
  Gradle error. The same test in Python (two separate processes, same
  localhost TCP) works fine. So the block is Java-specific, not a
  localhost/network problem.
- sdkmanager (Java) also fails the same way (its CONNECT tunnel to the
  egress proxy gets the interceptor message instead of a valid HTTP
  response). curl (native) works fine through the proxy, which is how the
  SDK/Gradle were downloaded.
- The Gradle daemon REQUIRES client<->daemon TCP on localhost, and its
  dependency downloads are also Java TCP, so Gradle cannot work while
  this restriction is in place. `--no-daemon` does not help (it still
  forks a single-use daemon that talks over localhost TCP).

## Ways forward (in order of preference)
1. **Lift the Java TCP restriction** — the message says "ask the user to
   open Muse". If the user enables it (Muse app / the relevant
   permission), re-run the build commands above; everything is installed
   and ready.
2. **Build on another machine / CI** — this project is complete and
   ready. Push it to GitHub and build with GitHub Actions (Android SDK
   + JDK 17 setup) or build on the user's own computer with Android
   Studio / the commands above. No Java-TCP sandbox there.
3. **PWABuilder (web service)** — builds the APK on Microsoft's servers
   from the dashboard URL, no local Gradle needed. Needs a browser
   session (the generic subagent cannot drive it; the main agent can).
   Note: the dashboard is not a PWA (no manifest/service worker), so a
   plain TWA package may need asset-links verification for full-screen;
   a WebView-style package is the fallback.

## Do NOT
- Change ~/workspace/facebook-automation-agent/src/ or public/ (the web
  dashboard is untouched by this project).
- Embed any password/token in the app (the setup screen stores the
  user's own values on their own phone only).
- Publish to the Play Store (no account/review — direct .apk install).
- Put the keystore password in chat, in git, or in the APK.
