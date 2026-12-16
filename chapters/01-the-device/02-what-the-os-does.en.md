> Egyptian Arabic version: [02-what-the-os-does.md](02-what-the-os-does.md)

# 2. What does the operating system do?

**Where you are:** Part 1 "What kind of device is a phone?", chapter 2 of 52. All chapters are in the [curriculum](../../CURRICULUM.en.md).

**In short:** Your app never touches the hardware itself. It asks, and the request travels down layer by layer: the framework inside your app, then a system service, then the HAL, then the driver inside the kernel, and finally the hardware. The operating system in the middle has three jobs: it protects apps from each other, it shares out the CPU and RAM, and it decides which apps keep running and which get killed.

**Read first:** [Chapter 1](01-why-mobile-is-different.en.md).

## Level 1: The idea

Picture a big hotel. You're a guest, and your key card opens your room and nothing else.

Hungry? You don't walk into the kitchen and light the oven yourself. You pick up the phone and call reception. Reception sends the order to the kitchen, and the chef is the one who knows how that particular oven works.

Why does the hotel work this way?

- **If every guest went into the kitchen,** you'd have ten people fighting over the same oven.
- **If every guest had a key to every room,** anyone could walk into someone else's room and go through their things.
- **If the hotel swapped the oven for one from another brand,** guests wouldn't need to know. The order is the same, and the chef is the one who learns the new oven.
- **And if the hotel is full,** management decides who has to leave, not the guest.

On a phone:

| In the hotel | On the phone |
| --- | --- |
| The guest | Your app |
| The key card that only opens your room | The sandbox, explained below |
| Reception and management | The operating system |
| The chef | The code that knows how to talk to one specific piece of hardware |
| The oven | The hardware: camera, Wi-Fi, sensors |

```mermaid
flowchart TD
    A["Your app"] -- "I want a photo" --> B["The operating system"]
    B -- "ask the code that knows this camera" --> C["The code that knows the camera"]
    C --> D["The camera itself"]
    D -- "the photo" --> C
    C --> B
    B -- "the photo" --> A
```

So your app asks, and the system does the work. You'll find this under everything in the rest of the repo.

## Level 2: How it works

### Why do we need something in the middle?

1. **There are a huge number of phones.** Every manufacturer uses a different camera and SoC. If your app talked to the camera directly, you'd need code for every camera on the market. The system gives you one way to ask, and it talks to each camera in its own language.
2. **Hardware is shared.** One camera, many apps that want it. Someone has to decide who gets it right now.
3. **Not every app is trustworthy.** An app might try to read another app's data, or turn on the camera behind the user's back. Someone has to stop it.
4. **Resources are limited.** As we saw in [chapter 1](01-why-mobile-is-different.en.md): battery, heat and RAM. Someone has to share them out.

### What does the system do?

**1. It protects.** Android gives every app its own user ID (UID) and runs it in its own process. The kernel itself stops any app from touching another app's things. The Android documentation says that by default, apps can't interact with each other and have limited access to the OS. This confinement is called the sandbox. iOS has the same idea: Apple says all third-party apps are sandboxed.

And for your app to use something sensitive like the camera, the user has to agree first. That's a permission. The sandbox gets its own chapter (5), and so do permissions (7).

**2. It shares out the CPU and RAM.** That's what we saw in chapter 1: the scheduler hands work out to the cores, and when RAM runs low the system kills apps. The details are in chapters 12 and 15.

**3. It decides who lives.** The Android documentation calls it an unusual and fundamental feature of Android that an app's process lifetime **isn't directly controlled by the app itself**. The system decides, based on which parts of the app are running, how important they are to the user, and how much memory is left. On iOS, Apple says apps can only do background work through system-provided APIs. That's chapters 8 and 9.

An API here means the functions and classes the system gives you to ask it for things.

### The layers

The request your app sends goes through several layers, one on top of the other. These are Android's names for them:

**1. Your app.** The code you wrote.

**2. The framework.** Ready-made code from the system that you call from your code. The important part: the documentation says framework code **runs inside your app's process**. So when you call a framework function, you're still inside your app.

**3. System services.** Completely separate processes, running all the time, each responsible for one thing: the camera, the screen, or the apps themselves. The documentation says the framework talks to system services to reach the hardware. So this is where the request leaves your app and goes to another process. The way processes talk to each other on Android is called Binder, and it gets its own chapter (28).

**4. The HAL (Hardware Abstraction Layer).** A layer that gives Android one way to talk to hardware from many different manufacturers. More on it below.

**5. The kernel.** The core of the operating system, and the part that talks to the hardware. Inside it are small pieces of code, each one knowing how to talk to one specific piece of hardware. Each of those is a driver.

**6. The hardware.** The camera itself, or Wi-Fi, or any other part.

```mermaid
flowchart TD
    A["Your app"] --> B["Framework"]
    B -- "Binder" --> C["System services"]
    C --> D["HAL"]
    D --> E["Driver inside the kernel"]
    E --> F["Hardware"]
    subgraph P1["Your app's process"]
        A
        B
    end
    subgraph P2["System processes"]
        C
        D
    end
    subgraph K["Kernel"]
        E
    end
```

Everything above the kernel, including the framework and the system services, runs with limited privileges. That area is called user space. The kernel runs separately, with full access to the hardware, in kernel space.

### The HAL versus the driver

People mix these up a lot. The difference:

| | Driver | HAL |
| --- | --- | --- |
| Where it runs | Inside the kernel | Outside the kernel, in user space |
| What it talks to | The hardware part itself | The driver below, and the system service above |
| What it looks like from outside | Different for every part | A fixed interface defined by Android |
| Who writes it | The company that makes the SoC or the phone | The same company, but against the interface Android defined |

The company that makes the hardware or the SoC, like MediaTek, is called the vendor.

Think of the HAL as a wall socket. Android says "the socket is this shape". Each vendor builds a plug in that shape, and behind it wires up its own hardware however it likes. The documentation says HALs let Android stay agnostic about the driver implementations underneath. And since Android 8, every HAL has a standard interface.

So Google writes the framework and system services once for every phone, and each vendor writes the HAL and drivers for its own phones.

### A complete example: from tapping the shutter to getting the photo

Let's follow a single photo on Android:

1. **The permission.** The first time, the user has to agree to let your app use the camera. Since Android 6, that consent is requested while the app is running, not at install time.
2. **Your app calls the camera framework.** That code is still running inside your app.
3. **The framework sends the request over Binder** to another process: the camera service.
4. **The camera service talks to the camera HAL.** The HAL is a separate process, written by the vendor.
5. **The HAL talks to the driver** in the kernel, and the driver drives the camera.
6. **The photo comes back** the same way in reverse: the camera, then the HAL, then the camera service, then your app.
7. **And while the camera is on,** the system, not your app, shows an icon in the status bar. That's since Android 12.

```mermaid
sequenceDiagram
    participant A as Your app
    participant S as Camera service
    participant H as Camera HAL
    participant K as Driver in the kernel
    participant C as Camera
    A->>S: Take a photo (over Binder)
    S->>H: Capture request
    H->>K: Start the sensor
    K->>C: Capture
    C-->>K: The image
    K-->>H: The image
    H-->>S: The image and its metadata
    S-->>A: The photo
```

Notice that the photo went through three processes (your app, the camera service and the HAL) and then the kernel. Your app never touched the camera once.

## Level 3: Inside Android and iOS

### Android

**The layers by their official names.** The Android documentation (the one Google writes for companies that build phones) splits the system like this, top to bottom:

| Layer | What's in it | Examples |
| --- | --- | --- |
| Android app | Built with the public API only, like your app | |
| Privileged app | Preinstalled with the system, and also uses an API reserved for partners | |
| Device manufacturer app | Preinstalled with the system, and only updated with system updates | |
| Android framework | Java classes and precompiled code, running inside the app's process | |
| System services | Separate components, each responsible for one thing | `system_server` · `SurfaceFlinger` · `MediaService` |
| Android runtime (ART) | Turns the app's bytecode into processor instructions | |
| HAL | A standard interface, with the vendor writing the code behind it | |
| Native daemons and libraries | Talk to the kernel directly, without a HAL | `init` · `logd` · `libc` · `libbinder` |
| Kernel | Talks to the hardware | |

The API reserved for partners is the System API. The documentation says it's available only to partners and OEMs, so your app can't rely on it.

**Binder.** Every time a request crosses from one process to another, it goes through Binder, which is a driver inside the kernel. Since Android 8 there are three separate Binder domains, each with its own device node:

| Device node | Who talks to whom |
| --- | --- |
| `/dev/binder` | Apps and the framework |
| `/dev/hwbinder` | The framework and vendor code, and vendor code with itself, for older HALs |
| `/dev/vndbinder` | Vendor code with itself. The documentation says it's deprecated as of Android 11 |

You'll see all three yourself in the lab.

**Inside the HAL.** The documentation says HALs written for Android 8 and later each **run in their own process**, separate from the process that uses them. Each HAL registers itself with a service manager so system services can find it.

The interface itself is written in a dedicated language. In Android 8 that was HIDL. Since Android 11, HALs can also be written in AIDL, the same language apps and services use. The documentation says HIDL has been deprecated as of Android 13, and new work uses AIDL. AIDL HAL names look like this, using the documentation's example of the vibrator HAL:

`android.hardware.vibrator.IVibrator/default`

**The kernel.** The Android kernel is based on the Linux kernel, with Android-specific additions from Google. Since Android 12, devices that ship with kernel 5.10 or later must ship with a unified kernel from Google, the GKI (Generic Kernel Image). That kernel is split in two:

- **A generic core,** the same for every phone, built by Google.
- **Vendor modules,** with the SoC- and device-specific code, loaded at runtime.

Between them is a stable interface, so vendor modules can be updated independently of the generic core. These kernels are named like this:

`android15-6.6`

That means a kernel for Android 15, based on Linux 6.6. You'll see your phone's kernel name in the lab.

**The sandbox.** The documentation says:

- Android assigns each app its own UID and runs it in its own process.
- The kernel uses that UID to build the sandbox, on top of the UNIX-style user separation that's been around for decades.
- The sandbox covers everything above the kernel, including the framework and the runtime. Anyone who wants to escape it has to compromise the kernel itself.

And Android has tightened it with almost every release:

| Since Android | What was added |
| --- | --- |
| 5.0 | SELinux separates apps from the system at the kernel level |
| 8.0 | All apps are limited in which system calls they can make |
| 9 | Each app gets its own SELinux sandbox, for apps targeting Android 9 or later |
| 10 | Apps no longer get a raw view of the whole filesystem, such as the photos folder |

**The camera, step by step.** Now back to the example, with the real names.

*1. The permission.* It's called:

`android.permission.CAMERA`

The documentation lists its protection level as "dangerous", which means the user has to grant it personally. Since Android 6, your app has to request it at runtime. Since Android 11, the user can choose "Only this time". That's why the documentation says to check that you have the permission **every time** you do something that needs it:

```kotlin
ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA)
```

*2. The framework.* The API underneath everything is Camera2. Google itself says that unless you need low-level features from Camera2, use the higher-level CameraX library. Camera2 starts from:

`CameraManager`

The documentation calls it a "system service manager" that you use to find and open the cameras on the device.

*3. Binder.* The framework talks to the camera service through two interfaces, one for the service as a whole and one for a specific opened camera:

`ICameraService`

`ICameraDeviceUser`

*4. The camera service.* Its code lives in:

`CameraService.cpp`

The documentation calls it "the actual code that interacts with the HAL". It runs in its own process:

`cameraserver`

That process was split out on its own in Android 7.

*5. The HAL.* Since Android 8, the camera HAL runs in a process separate from the camera service. The documentation says it's implemented by the SoC vendors. Since Android 13, new camera HAL work uses AIDL. Its three main interfaces:

| Interface | What it does |
| --- | --- |
| `ICameraProvider` | Lists the cameras on the device |
| `ICameraDevice` | One camera |
| `ICameraDeviceSession` | A camera that's open and running right now |

*6. The request and the photo.* The documentation describes the camera as a pipeline: one request in, one capture out. The path:

1. The camera service sets up the outputs the image will go into:

   `configureStreams`

2. It sends the request to the HAL:

   `processCaptureRequest`

3. As soon as the sensor starts exposing, the HAL sends a "shutter" message:

   `notify(SHUTTER)`

4. Then it returns the result: metadata about the capture, and one or more buffers holding the image itself:

   `processCaptureResult`

A buffer here is a block of memory holding the image data. The documentation says the image can arrive after its metadata, sometimes much later. Buffers are passed between processes using BufferQueue.

```mermaid
sequenceDiagram
    participant A as Your app
    participant S as Camera service<br>cameraserver
    participant H as Camera HAL
    A->>S: Take a photo<br>ICameraDeviceUser
    S->>H: processCaptureRequest
    H-->>S: Shutter<br>notify(SHUTTER)
    H-->>S: Metadata and buffers<br>processCaptureResult
    S-->>A: The photo
```

*7. The HAL and the driver.* The documentation treats the boundary between the camera service and the HAL as a security boundary. So the HAL has to validate and sanitize everything coming from the camera service before passing it to the hardware or to kernel drivers.

*8. The icon.* Since Android 12, whenever any app uses the camera or microphone, an icon appears in the status bar. The documentation says it's handled by the System UI, which is part of the system itself, and that it appears when an app uses the camera through its permission. So it isn't your app that decides whether it shows.

### iOS

Apple doesn't publish a layer breakdown like Android's. But its documentation describes the same ideas.

**The sandbox.** From Apple's platform security guide:

- All third-party apps are sandboxed, so one app can't gather or modify information stored by another.
- Each app has its own directory for its files, randomly assigned when the app is installed.
- Apps run as a non-privileged user called `mobile`.
- The operating system partition is mounted read-only.
- If an app wants data outside its own directory, it has to go through services provided by iOS.

For an app to use a feature like iCloud, it needs a permission recorded in its signature, called an entitlement. Apple says entitlements are digitally signed, so the app can't change them.

**The kernel.** Apple's security guide says:

- When the phone boots, each step checks that the next one is signed by Apple, all the way up to the kernel.
- After the kernel finishes initializing, a protection is enabled that prevents modification of kernel and driver code.

Apple's older documentation for the Mac kernel says drivers there are written with a framework called I/O Kit. Apple's kernel as a whole is covered in [chapter 4](../../CURRICULUM.en.md).

**The camera.** On iOS, your app talks to the camera through a framework called AVFoundation. It has four main pieces:

| Piece | What it does |
| --- | --- |
| `AVCaptureDevice` | The camera or microphone |
| `AVCaptureDeviceInput` | Takes what comes from the camera and feeds it into the session |
| `AVCapturePhotoOutput` | Produces photos |
| `AVCaptureSession` | Connects inputs to outputs |

Apple says the session "manages your app's exclusive access to the OS capture infrastructure and capture devices". So even here, your app doesn't hold the camera. It holds a session, and the system holds the camera.

Permissions on iOS:

- **The user has to grant it explicitly,** per app.
- **The first time,** the system shows an alert. You write the text in it, in the app's Info.plist, under this key:

  `NSCameraUsageDescription`

- **The system remembers the answer,** so the alert doesn't show up again.
- **The user can change their mind** in Settings, on the Privacy page.
- **And whenever an app uses the camera,** Apple says a green indicator appears.

Before you open the camera, check the status. This is Apple's own code:

```swift
let status = AVCaptureDevice.authorizationStatus(for: .video)
var isAuthorized = status == .authorized
if status == .notDetermined {
    isAuthorized = await AVCaptureDevice.requestAccess(for: .video)
}
```

**And if you forget that key?** Apple says plainly that it has to be there before you request authorization or use a capture device. "Otherwise, the system terminates your app."

### Comparison

| | Android | iOS |
| --- | --- | --- |
| Sandbox | A UID per app, enforced by the kernel | A sandbox per app, running as a non-privileged user |
| Camera API | `CameraX` · `Camera2` | `AVFoundation` |
| Permission | `android.permission.CAMERA` | `NSCameraUsageDescription` |
| Indicator while the camera is on | Since Android 12, shown by the System UI | A green indicator |
| Who talks to the hardware | A HAL written by the vendor, and the driver | Apple makes both the hardware and the software |

### And where does Flutter fit?

The Flutter documentation says that, to the operating system, a Flutter app is like any native app. So all the layers above are exactly the same.

Dart itself has no private path to the hardware. Any camera plugin in Flutter ends up calling the same system APIs described above, through native code. That's chapter 45.

That's why you have to add the camera permission on Android, and the

`NSCameraUsageDescription`

key on iOS, to your Flutter project yourself. The system sees your app as a normal app and applies the same rules.

## Level 4: The hidden stuff

**The framework is inside your app, not in the system.** A lot of people think that when you call an Android function, that code runs "in the system". It doesn't: the framework runs inside your process. The request only leaves your app when it needs a system service.

**Not every HAL is its own process.** There's a small exception, whose membership Google controls, called Same-Process HALs. Examples include the graphics HALs OpenGL and Vulkan. As the name says, these are loaded into the process that uses them.

**The documentation doesn't agree with itself.** The Android developer site still describes the HAL as library modules the system loads when it needs them. But the AOSP documentation says HALs for Android 8 and later each run in their own process and are reached over Binder. The first description is old; the second is how new phones work. You'll see it yourself in the lab.

**Cameras aren't all the same.** The camera HAL is written by the vendor. So the same Camera2 code can behave differently on two phones from two different manufacturers, because the code underneath is different.

**Even the system is sandboxed.** The documentation says the sandbox covers everything above the kernel: OS libraries, the framework, the runtime, and apps. So a system service can't just do whatever it wants either.

**Apps that come with the phone aren't better than yours... mostly.** The documentation says Android's core apps, like messaging and the browser, have no special status compared to apps the user installs. But "privileged apps" that the manufacturer preinstalls are a different story: they use the System API that your app can't reach.

**Why all this separation between Google's code and the vendor's?** Updates. The documentation says Android now separates the vendor implementation from the OS framework, and that the unified kernel exists so vendor modules can be updated independently. So Google can update the system without waiting for every vendor to rewrite their code.

## Level 5: Problems that show up after the app ships

### 1. "The app closes as soon as the user opens the camera, on iOS only"

**How it shows up:** The app closes suddenly, and the permission alert never even appears. On Android everything's fine.

**Why it happens:** The

`NSCameraUsageDescription`

key is missing from Info.plist. Apple says the system terminates the app in that case.

**How to find it:** It happens every time, on every iPhone, before the permission alert ever shows. It's common in Flutter, because you install the plugin in Dart and forget the iOS file.

**How to fix it:** Add the key, with a sentence that tells the user why you need the camera. The same goes for saving to the photo library: Apple says the system terminates the app if it tries to save without that permission.

### 2. "The camera works on my phone, and breaks on certain phones"

**How it shows up:** Complaints from one manufacturer's phones only: a feature doesn't work, the image looks odd, or the camera won't open.

**Why it happens:** The camera HAL differs from vendor to vendor, and not every camera supports the same things.

**How to find it:** Break crashes and complaints down by manufacturer and model. That's chapter 49.

**How to fix it:** Ask the camera what it supports before using any feature, through:

`CameraManager`

If you don't need low-level features, use CameraX as Google recommends. And test on phones with SoCs from different vendors.

### 3. "The user said yes, and later the app crashed"

**How it shows up:** The app worked fine the first time, then crashed when the user came back to it.

**Why it happens:** The permission is gone. Since Android 11, the user can choose "Only this time". On iOS, the user can revoke it in Settings at any time.

**How to fix it:** As the documentation says: check that you have the permission every time before using the camera, not just once.

### 4. "The screen freezes for a second when the camera opens on iOS"

**Why it happens:** The function that starts the session:

`startRunning()`

Apple says it's a blocking call that can take some time. If you call it on the main thread, the screen freezes.

**How to fix it:** Apple says to start it on a separate serial queue so the UI stays responsive. The main thread is covered in chapter 12.

## Level 6: Team lead decisions

These decisions are my opinion, based on the information above. They're not rules from the documentation.

1. **Which layer do you use?** Every layer you go down gives you more control, and more device differences to handle yourself. CameraX versus Camera2 is a clear example. My rule: use the highest layer that does what you need, and go lower only when something is missing up top.
2. **Permissions are part of the screen design, not a line of code.** Apple says to request them at a time that's appropriate for your app, not the moment it opens. Every screen that needs a permission needs a design for when the user says no, and for when they say "Only this time".
3. **Test by vendor, not by price.** Since the vendor writes the HAL, two phones at the same price with different SoCs can behave differently. The test plan needs SoCs from different vendors.
4. **Don't build on anything the system hasn't promised you.** The public API is the contract between you and the system. The System API is for partners only, and anything undocumented can change in any update.

## Common mistakes

- **Wrong:** "My app talks to the camera directly."
  **Right:** Your app talks to the framework, the framework talks to the camera service, the service talks to the HAL, and the HAL talks to the driver. Your app never touches the camera.
- **Wrong:** "The framework is a part of the system running away from my app."
  **Right:** Framework code runs inside your app's process. What's outside are the system services.
- **Wrong:** "The HAL is the driver."
  **Right:** The driver is inside the kernel and talks to the hardware. The HAL is outside the kernel and gives Android a fixed interface on top of the driver.
- **Wrong:** "The user granted the permission once, so we're done."
  **Right:** It can disappear at any time. Check every time.
- **Wrong:** "Flutter talks to the camera its own way."
  **Right:** Flutter calls the same system APIs, and every permission rule applies to it.

## Try it yourself

In [this chapter's lab](../../labs/02-what-the-os-does/README.en.md) you'll see the layers yourself on a real Android phone: the kernel, the system services and the processes that host them, the HALs, Binder, and the sandbox. At the end you'll open the camera and watch the camera service see your app.

## Interview questions

**1. A user taps the shutter button in an Android app. What happens until the photo arrives?**

The app calls the camera framework, which runs inside the app's process. The framework sends the request over Binder to the camera service, which runs in a process called

`cameraserver`

The service sends the request to the camera HAL, another process written by the vendor. The HAL talks to the driver in the kernel. Then the photo comes back: the HAL sends the shutter notification, then the metadata and buffers, and the service delivers them to the app. Since Android 12, the system shows an icon while the camera is on.

**2. What's the difference between a HAL and a driver?**

The driver lives inside the kernel, talks to the hardware part directly, and looks different for every part. The HAL lives in user space, has a fixed interface defined by Android, and the vendor writes the code behind it. The HAL means the Android framework doesn't need to know anything about the drivers.

**3. Why does Android separate vendor code from Google's code?**

For updates. HALs have had standard interfaces since Android 8, and the unified kernel separates the generic core from vendor modules. That way Google can update the system and the vendor can update its own code, without each waiting on the other.

**4. An iOS app closes as soon as the user opens the camera, and no permission alert appears. What do you check first?**

The

`NSCameraUsageDescription`

key in Info.plist. Apple says that if it isn't there before the app requests authorization or uses the camera, the system terminates the app.

**5. Who decides how long your app's process stays alive?**

The system, not the app. The Android documentation says it decides based on which parts of the app are running, how important they are to the user, and how much memory is left. On iOS, the app can only do background work through system APIs.

## Sources

**Android:**

| Source | What it was used for |
| --- | --- |
| [Architecture overview](https://source.android.com/docs/core/architecture) | The layers and each one's definition, the framework running inside the app's process, the framework talking to system services to reach hardware, the System API being partner-only, and HALs keeping Android agnostic of drivers |
| [Hardware abstraction layer (HAL) overview](https://source.android.com/docs/core/architecture/hal) | What a HAL is, the standard interface since Android 8, HALs running in their own process, the service manager, HIDL and AIDL and when each applies, and same-process HALs |
| [Android platform architecture](https://developer.android.com/guide/platform) | Core apps having no special status, and the older HAL description |
| [Kernel overview](https://source.android.com/docs/core/architecture/kernel) | The Android kernel being based on Linux, the unified kernel and its parts, and kernel naming |
| [Generic Kernel Image (GKI) project](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) | GKI being required since Android 12 with kernel 5.10 or later |
| [Use binder IPC](https://source.android.com/docs/core/architecture/hidl/binder-ipc) | Binder being a driver, the three Binder domains since Android 8, and vndbinder being deprecated as of Android 11 |
| [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals) | AIDL HALs since Android 11, and their naming |
| [Application sandbox](https://source.android.com/docs/security/app-sandbox) | A UID per app, the kernel-level sandbox covering everything above the kernel, and the hardening in each release |
| [Processes and app lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle) | Process lifetime not being controlled by the app, and what the system bases its decision on |
| [Camera](https://source.android.com/docs/core/camera) | The camera layers, the Binder interfaces, the camera service talking to the HAL, the HAL interfaces, and the service/HAL boundary being a security boundary |
| [Camera HAL3](https://source.android.com/docs/core/camera/camera3) | The camera as a pipeline, and AIDL camera HALs since Android 13 |
| [HAL subsystem](https://source.android.com/docs/core/camera/camera3_requests_hal) | The request steps, the shutter notification, and the result and buffers |
| [Camera versioning](https://source.android.com/docs/core/camera/versioning) | The camera service split out in Android 7, the HAL in its own process since Android 8, vendors writing it, buffers passed between processes, and separating vendor code |
| [Camera2](https://developer.android.com/media/camera/camera2) | Google recommending CameraX |
| [android.hardware.camera2](https://developer.android.com/reference/android/hardware/camera2/package-summary) | The camera as a pipeline, CameraManager, and images arriving after their metadata |
| [Manifest.permission.CAMERA](https://developer.android.com/reference/android/Manifest.permission#CAMERA) | The camera permission and its protection level |
| [Request runtime permissions](https://developer.android.com/training/permissions/requesting) | Runtime permissions since Android 6, "Only this time" since Android 11, and checking every time |
| [Privacy indicators](https://source.android.com/docs/core/permissions/privacy-indicators) | The indicator being shown by the System UI |
| [Explain access to more sensitive information](https://developer.android.com/training/permissions/explaining-access) | The indicator since Android 12 |

**Apple:**

| Source | What it was used for |
| --- | --- |
| [Security of runtime process](https://support.apple.com/guide/security/security-of-runtime-process-sec15bfe098e/web) | The sandbox, the random home directory, the non-privileged user, the read-only system partition, entitlements, and background work only through the system |
| [Operating system integrity](https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web) | The protection against modifying kernel and driver code |
| [Boot process for iPhone and iPad](https://support.apple.com/guide/security/boot-process-for-ipad-and-iphone-devices-secb3000f149/web) | Each boot step verifying the signature of the next |
| [Kernel Architecture Overview](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Architecture/Architecture.html) | Drivers in the Mac kernel using I/O Kit |
| [Requesting authorization to capture and save media](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media) | The user having to grant access, the first-time alert, the system remembering the answer, Settings, the code sample, and the system terminating the app without the key |
| [NSCameraUsageDescription](https://developer.apple.com/documentation/bundleresources/information-property-list/nscamerausagedescription) | The key being required to use the camera |
| [Setting up a capture session](https://developer.apple.com/documentation/avfoundation/setting-up-a-capture-session) | Sessions, inputs and outputs, and the session managing exclusive camera access |
| [AVCaptureSession](https://developer.apple.com/documentation/avfoundation/avcapturesession) | startRunning() blocking, so start it on another queue |
| [Control access to hardware features on iPhone](https://support.apple.com/guide/iphone/control-access-to-hardware-features-iph168c4bbd5/ios) | The green indicator when an app uses the camera |

**Flutter:**

| Source | What it was used for |
| --- | --- |
| [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview) | A Flutter app looking like any native app to the OS, and talking to native code |

## What's next

1. **If you haven't done the lab yet:** [Try it yourself 2](../../labs/02-what-the-os-does/README.en.md).
2. **Next chapter:** Chapter 3. Android from the inside. It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).

---

Last reviewed: 2026-12-16
