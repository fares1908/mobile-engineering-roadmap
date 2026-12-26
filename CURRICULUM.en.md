# Curriculum

> Egyptian Arabic version: [CURRICULUM.md](CURRICULUM.md)

52 chapters in 13 parts. Each chapter answers one question, and under it are the topics it covers. Every chapter covers both Android and iOS, with Flutter as the example.

**Each chapter gets a link here when I publish it.** Chapters without a link haven't been written yet.

**How to move through it:** read a chapter, then do its lab, then move on to the next chapter. Every chapter and lab ends with a "What's next" link.

## How it's ordered

- **Each chapter only needs the ones before it.**
- **The order:**
  - The device, then the operating system, then the app inside it, then what happens inside the app while it runs.
  - After that: the screen, data, networking, background work, notifications, and hardware.
  - And finally: the app after it ships, and design.

## What it was checked against

The curriculum was compared against these official indexes so no important topic gets missed:

| Reference | What it covers |
| --- | --- |
| [AOSP Core Topics](https://source.android.com/docs/core) | Android internals: graphics, audio, camera, power, storage, and the runtime |
| [Android Application fundamentals](https://developer.android.com/guide/components/fundamentals) | The app inside Android |
| [Apple: App and environment](https://developer.apple.com/documentation/uikit/app-and-environment) | The app inside iOS: lifecycle, scenes, and traits |
| [Apple: Security](https://developer.apple.com/documentation/security) | Keychain, code signing, the sandbox, and AutoFill |

---

## Part 1: What kind of device is a phone?

### 1. Why is a phone different from a computer?

**[Read the chapter](chapters/01-the-device/01-why-mobile-is-different.en.md)** · **[Try it yourself](labs/01-why-mobile-is-different/README.en.md)**

- What's inside a phone: the SoC (CPU, GPU, ISP, and modem), RAM, storage, and sensors.
- Big and little cores: why they aren't all the same.
- The battery: what uses the most power.
- Heat: there's no fan, so the device slows itself down.
- RAM is limited: how the OS handles it when it runs low.
- The result: why all the rules of mobile look the way they do.

### 2. What does the operating system do?

**[Read the chapter](chapters/01-the-device/02-what-the-os-does.en.md)** · **[Try it yourself](labs/02-what-the-os-does/README.en.md)**

- Why we need something in the middle between the app and the hardware.
- Its jobs: protection, sharing out the CPU and RAM, and managing the lifecycle of apps.
- The layers: app, framework, system services, HAL, driver, and kernel.
- HAL vs. driver.
- A full example: the camera, from tap to photo.

### 3. Android internals

**[Read the chapter](chapters/01-the-device/03-android-internals.en.md)** · **[Try it yourself](labs/03-android-internals/README.en.md)**

- The Linux kernel and the drivers.
- The HAL.
- Native libraries and ART.
- System services, and the process that hosts them:
  - system_server
- The framework the app talks to.
- Zygote.
- Security from the ground up:
  - SELinux
  - Verified Boot
- How the OS itself gets updated: over-the-air (OTA) updates, and the parts of the system updated through Google Play.

### 4. iOS internals

**[Read the chapter](chapters/01-the-device/04-ios-internals.en.md)** · **[Try it yourself](labs/04-ios-internals/README.en.md)**

- Darwin and its kernel:
  - XNU
- The frameworks.
- Services running in the background (daemons).
- Native code, with no virtual machine.
- Secure boot and updates.
- A quick comparison with Android.

## Part 2: The app inside the OS

### 5. What is an app, as far as the OS is concerned?

- The package, and what's inside it:
  - APK
  - AAB
  - IPA
- Identity: package name, bundle ID, and signature.
- Installation: what happens.
- The sandbox: on Android each app is its own user, and on iOS each app gets its own container.
- Where app data is stored, and when it gets deleted.
- Installed ≠ running.

### 6. What are the app's entry points?

- Android's four components:
  - Activity
  - Service
  - BroadcastReceiver
  - ContentProvider
- The manifest: how the OS knows what the app contains.
- On iOS:
  - AppDelegate
  - SceneDelegate
- Extensions: parts of the app that run in their own process (notifications, widgets, and sharing).
- How these components relate to processes.

### 7. Permissions

- Why permissions, when there's already a sandbox.
- Their types on Android: install-time, runtime, and special.
- On iOS: the usage description that tells the user why you need the permission, and the first-time prompt.
- Asking when you need it, denial, and permanent denial.
- Entitlements on iOS.
- Privacy: approximate location, picking only selected photos, and the tracking permission on iOS.

### 8. How does an app launch?

- From tapping the icon, to the launcher, to the OS.
- Zygote creates the process.
- The Application class, the first Activity, and the first frame.
- On iOS: from the first line of code to the first frame.
- Cold start, warm start, and hot start.
- The splash screen.
- How Flutter launches inside all of this.

### 9. The lifecycle

- App states: foreground, background, stopped, and not running.
- The Activity lifecycle.
- iOS states:
  - Active
  - Inactive
  - Background
  - Suspended
- Scenes on iOS, and why they became mandatory.
- When the OS kills a process, and the order of importance.
- How state comes back after the process dies.
- Tasks and the Back button (the back stack).

### 10. The device changes while the app is running

- What can change: rotation, language, dark mode, font size, and the keyboard.
- Android: the Activity gets recreated, and what changed in Android 17.
- iOS: traits.
- Resources per device: density, language, and size.
- Language and direction: Arabic is right-to-left.
- Multi-window, foldables, and tablets.

## Part 3: Inside the app while it runs

### 11. The process

- What's inside it: code, heap, stack, threads, and open files.
- PID and UID.
- One app in more than one process.
- A Service is not a process.
- Who creates it, who kills it, and what dies with it.

### 12. Threads

- Process vs. thread.
- The main thread: why the UI has a single thread.
- When the app stops responding: ANR on Android, and the watchdog on iOS.
- Worker threads.
- Race conditions.
- Locks and mutexes.
- Cores: concurrency vs. parallelism.
- Work priority: QoS on iOS, thread priorities on Android, and how they affect which core the work runs on.

### 13. The event loop

- What an event queue is.
- Android:
  - Looper
  - Handler
  - MessageQueue
- iOS:
  - RunLoop
  - Main Queue
- Dart:
  - Event Queue
  - Microtask Queue
- Async doesn't mean a new thread.
- Heavy work blocks the queue: jank, and an app that stops responding.
- Isolates.

### 14. How does code run?

- From source code to something the device understands.
- Android: DEX, ART, JIT, AOT, and Baseline Profiles.
- iOS: native code compiled before it ships.
- Dart: JIT compilation while you develop, and AOT compilation in the release build.
- Why Dart code doesn't run on ART.
- How this affects launch speed and app size.

### 15. Memory

- Heap and stack.
- The garbage collector: in ART and in Dart.
- ARC on iOS, and retain cycles.
- Leaks vs. OOM.
- What the OS does when memory runs low: the low memory killer on Android, Jetsam on iOS, and the warnings that come before them.
- Memory outside the heap: images, the GPU, and native code.
- How to measure memory.

## Part 4: The screen and touch

### 16. From code to pixels

- How the screen refreshes: 60, 90, and 120 times per second.
- VSync.
- The stages of a frame: build, layout, and paint.
- The GPU, and rasterization.
- The compositor: SurfaceFlinger on Android, and Core Animation on iOS.
- The time budget for each frame, and jank.
- How Flutter draws inside all of this (Impeller).

### 17. How does touch reach the app?

- How a touchscreen senses touch.
- From the hardware, to the OS, to the app.
- Events: down, move, and up.
- Gestures: who gets the touch when more than one widget wants it.
- Flutter: the gesture arena.

### 18. How is the UI built and updated?

- The UI tree.
- The old way: views you modify directly.
- The declarative way: you describe how it should look, and the framework works out the difference.
- Flutter as an example: widgets, elements, and render objects.
- Layout: constraints go down, sizes go up.
- Text and fonts: how Arabic gets rendered, fallback fonts, and emoji.
- Long lists: why we only draw what's visible.

### 19. How does a screen reader read the app?

- Who uses a screen reader.
- The accessibility tree: how the OS sees the app.
- The screen reader on Android and on iOS:
  - TalkBack
  - VoiceOver
- Flutter: the semantics tree.
- Large text, contrast, and button size.

## Part 5: Data on the device

### 20. Storage

- Storage hardware, and the file system.
- The app's own locations: files, cache, and temporary files.
- Small saved values (SharedPreferences and UserDefaults), and databases (most of which run on SQLite underneath).
- Shared files: photos and downloads, and Android's rules for them (scoped storage).
- Backup: when it happens and where it goes.
- What gets deleted when the app is uninstalled.

### 21. Secrets and encryption

- Why a token can't just go anywhere.
- The key store on Android and on iOS:
  - Keystore
  - Keychain
- Secure hardware:
  - TEE
  - StrongBox
  - Secure Enclave
- File encryption, and the device while it's locked.
- Fingerprint and face: how they unlock the key.
- AutoFill: the OS fills in passwords and codes.

## Part 6: Networking

### 22. Networking basics

- IP addresses and ports.
- Sockets.
- TCP vs. UDP.
- Packets.
- NAT: why a phone has no public address.
- localhost and the emulator.

### 23. How does a request travel?

- DNS.
- The TCP connection.
- TLS and certificates.
- Platform rules for secure connections:
  - App Transport Security (iOS)
  - Network Security Config (Android)
- Where a request can fail.
- Flutter: how Dart talks to the network, and what difference that makes.

### 24. HTTP

- Request and response.
- Methods and status codes.
- Headers.
- Cookies, tokens, and sessions.
- Caching: how long the server tells you to keep a response.
  - Cache-Control
  - ETag
- Keep-alive: the connection stays open between requests.
- Newer versions of the protocol:
  - HTTP/2
  - HTTP/3

### 25. Networking on mobile

- The radio and the battery.
- Wi-Fi vs. mobile data, and switching between them.
- Weak and dropped connections.
- Metered networks, and Data Saver.
- Retrying the right way (backoff).
- Offline.

### 26. The shape of data

- What serialization means.
- JSON.
- From text to objects.
- Bad data from the server.
- Why Flutter has no reflection.
- Formats other than JSON, and when you need them.

### 27. Real-time communication

- Polling vs. a persistent connection.
- WebSockets.
- Why the connection drops when the app goes to the background.
- Push as an alternative.

## Part 7: The app and other apps

### 28. How do processes talk to each other?

- Why processes need to talk to each other.
- Binder vs. sockets.
- The Service Manager.
- The language that describes calls between processes on Android:
  - AIDL
- When the other side dies or hangs.
- On iOS:
  - XPC
- IPC security: components exposed to other apps.

### 29. Links

- Intents: explicit and implicit.
- Intent filters.
- Deep links and custom schemes.
- Links that prove the domain is yours:
  - App Links
  - Universal Links
- The app is closed, or not installed.
- Which apps can see which (package visibility).
- Link security.

### 30. WebView

- A browser inside your app: what's in it.
- Android: WebView gets updated through Google Play.
- iOS: WebView runs in its own process.
- Communication between the page and the app (the JavaScript bridge).
- The risks: JavaScript, files, and links.
- WebView vs. opening the browser:
  - Custom Tabs
  - SFSafariViewController

## Part 8: Background work

### 31. Why does the OS restrict the background?

- Battery and RAM.
- An app in the background ≠ a background thread ≠ background work.
- Doze.
- App Standby Buckets.
- On iOS: the app gets suspended.

### 32. Background work on Android

- WorkManager: constraints, repetition, and retries.
- JobScheduler under the hood.
- Foreground services and their types.
- Alarms and exact alarms.
- Scenarios: the Home button, swiping the app away from recents, Force Stop, and reboot.
- What to choose, and when.

### 33. Background work on iOS

- What happens when you leave the app.
- Finishing important work before the app gets suspended.
- Scheduling work:
  - BGTaskScheduler
- Background modes: audio, location, and calls.
- Background uploads and downloads.
- Silent push and its limits.

## Part 9: Notifications

### 34. How does a notification arrive?

- Who displays the notification.
- Push: from the server, to Google's or Apple's service, to the device:
  - FCM
  - APNs
- The token.
- Message types.
- Local notifications.
- Channels on Android, and permissions.

### 35. The user tapped the notification

- Delivered ≠ opened.
- The app is open, in the background, or closed.
- Navigating while the app is still launching.
- Problems: the same screen opening twice, a different account, and the Back button.

### 36. Notifications aren't guaranteed

- Sent ≠ delivered.
- Delays, lost messages, and duplicates.
- Message lifetime, and collapsing.
- The extension that modifies a notification before it appears on iOS.
- Designing notifications for a chat app.

## Part 10: Hardware

### 37. The camera

- The lens, the sensor, and the ISP.
- Camera libraries:
  - Camera2
  - CameraX
  - AVFoundation
- Preview, capture, and analysis.
- Formats:
  - YUV
  - JPEG
- The sideways photo (EXIF data).
- The camera is busy or got interrupted.

### 38. Location

- GNSS: the satellites only transmit.
- Location error.
- Location without satellites: Wi-Fi and cell towers.
- Permissions: precise, approximate, and background.
- Geofencing.
- Battery.

### 39. Bluetooth

- Classic Bluetooth, and Bluetooth Low Energy.
- Discovery ≠ connection.
- GATT.
- Permissions.
- The background.
- Problems that show up after the app ships.

### 40. NFC

- A card with no battery.
- NDEF.
- Reading and writing.
- The phone acting as a card, and the secure element.
- NFC on iOS.

### 41. Audio and video

- Sampling and codecs.
- The audio path, and latency.
- Who has the audio right now:
  - Audio Focus
  - Audio Session
- Video and keyframes.
- Streaming.
- Background audio.

### 42. Sensors

- The tiny sensors inside the phone (MEMS).
- Drift.
- Sensor fusion.
- Sampling rate and battery.
- Vibration.

### 43. Device differences and troubleshooting

- How to find out what the device can do.
- Differences between manufacturers.
- OS versions and compatibility.
- Is the problem in the app or in the platform?
- Tools and logs.
- A proper bug report.

## Part 11: A framework on top of the OS (Flutter as an example)

### 44. How does Flutter sit on top of the OS?

- The embedder, the engine, and the framework.
- Threads, and what changed in Flutter 3.29.
- Flutter on Android and on iOS.
- The engine lifecycle.

### 45. Talking to native code

- Channels:
  - MethodChannel
  - EventChannel
- How a message gets across.
- Pigeon.
- FFI.
- Platform views.
- Threads and errors.

### 46. Plugins under the hood

- A plugin ≠ a channel.
- How a plugin is put together.
- Taking apart a well-known plugin.
- Writing a small plugin.

## Part 12: The app after it ships

### 47. Security

- Reverse engineering.
- Secrets inside the app.
- Scrambling the code so it's hard to read (obfuscation).
- Signing and code integrity.
- Root and jailbreak.
- TLS and pinning.
- How the server knows the app is genuine:
  - Play Integrity
  - App Attest
- IPC, link, and WebView security.

### 48. Performance

- Launch speed.
- Frames.
- Memory.
- Battery and heat.
- Networking.
- App size.
- Measuring: profile mode and the tools.

### 49. Crashes, monitoring, and testing

- Crashes and ANRs after release.
- Logging and tracing.
- Types of tests.
- Testing on real devices.

### 50. From code to the store

- The build:
  - Gradle
  - Xcode
- Shrinking:
  - R8
- Install files: APK and AAB.
- Signing and provisioning.
- Versions and build numbers.
- Publishing, review, and staged rollout.
- Updating without breaking anything.
- The minimum version and the target version:
  - minSdk
  - targetSdk

## Part 13: Design

### 51. App architecture

- Why architecture at all.
- The layers.
- A single source of truth, and data flowing in one direction.
- DI: giving a class what it needs from the outside.
- State management.
- Offline and sync.

### 52. Mobile system design

- System design basics.
- A complete chat app.
- File uploads.
- Calls.
- Monitoring.
- The tech lead's role.

---
