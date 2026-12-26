> Egyptian Arabic version: [04-ios-internals.md](04-ios-internals.md)

# 4. iOS internals

**Where you are:** Part 1 "What kind of device is a phone?", chapter 4 of 52. All chapters are in the [curriculum](../../CURRICULUM.en.md).

**In short:** On the iPhone, Apple makes everything: the chip, the OS, and the updates. When the phone boots, each stage checks that the next one is signed by Apple, all the way up to the kernel. The kernel is part of an open-source foundation called Darwin. After that, a single process called launchd starts the daemons and starts the apps themselves, with no Zygote. Apps are code the processor runs directly, with no virtual machine, and it has to be signed by Apple. And updates come from Apple for every device, with no going back to an older version.

**Read first:** [Chapter 2](02-what-the-os-does.en.md), [Chapter 3](03-android-internals.en.md).

## Level 1: The idea

In [the last chapter](03-android-internals.en.md) we compared Android to a pizza place: Google writes the recipe, other companies build the branches and the ovens, and every branch looks different.

iOS is a different kind of restaurant: one chain that does everything itself. The building, the ovens, the recipe, the uniforms, even the flour supplier. So there's no odd branch, and nobody from outside gets into the kitchen.

| In the restaurant | On the iPhone |
| --- | --- |
| The chain builds the building, the ovens and the recipe | Apple makes the chip, the OS and the updates |
| No cook gets in without a badge from head office | No code runs without Apple's signature |
| The manager who opens up and hands out the work | launchd: the first process, which starts everything else |
| Food is cooked and served directly | Code is ready for the processor, with no virtual machine |
| New recipes come only from head office, and nobody goes back to an old one | Updates come only from Apple, and you can't go back to an older version |

```mermaid
flowchart TB
    A["Your app"] --> B["Frameworks<br>UIKit, Foundation"]
    B --> C["Daemons"]
    C --> D["Kernel<br>XNU"]
    D --> E["Hardware<br>from Apple"]
```

## Level 2: How it works

### Boot

The documentation says each step of the boot checks that the next step is signed by Apple before running it. Same idea as Verified Boot in the last chapter.

**1. The first code.** As soon as the phone powers on, the processor runs code stored in the chip itself, called:

Boot ROM

The documentation says it's laid down when the chip is made, and can't be changed. It holds Apple's public key, which it uses to check that the next stage is signed by Apple.

**2. The bootloader.** The next stage is called:

iBoot

This is the iPhone's bootloader. On devices with an A9 chip or older, there's a small extra bootloader in between: the Boot ROM checks it, and it checks iBoot.

**3. The kernel.** When iBoot finishes, it checks the kernel and runs it.

**What if something fails?** The documentation says the device goes into one of two modes:

| Mode | When |
| --- | --- |
| DFU mode | On older devices, if the Boot ROM can't load the next stage |
| Recovery mode | If the failure is in the bootloader |

In both cases, the phone has to be connected to a computer with a cable and restored to factory settings.

```mermaid
flowchart LR
    A["Boot ROM"] -->|"Signed by Apple?"| B["Bootloader<br>iBoot"]
    B -->|"Signed by Apple?"| C["Kernel"]
    C --> D["launchd"]
    A -.->|"No"| X["DFU mode"]
    B -.->|"No"| Y["Recovery mode"]
```

**The Secure Enclave has its own boot.** Its name is:

Secure Enclave

It's an isolated part of the chip that holds keys and handles fingerprint and face recognition, and it has its own chapter, 21. The documentation says it runs its own secure boot, checking that its software is signed by Apple.

### The kernel

The iOS kernel is called:

`XNU`

Its repository on GitHub says it:

- Stands for "X is Not Unix".
- Is part of an operating system called:

  Darwin

  This is the layer under both macOS and iOS.

- Is a hybrid kernel, made of three things.

| Piece | What it does |
| --- | --- |
| Mach | The processor and memory, scheduling, and messages between processes |
| BSD | Files, networking, processes and their IDs, and Unix security |
| IOKit | A way to write drivers |

What each of the three pieces does comes from an older Apple guide about the Mac kernel. But the repository itself says this same kernel runs on iOS.

**And Darwin is open source.** The kernel's code is there for anyone to read. The rest of iOS, like the frameworks and the apps, isn't open.

### launchd

After the kernel is running, the first process to run is called:

`launchd`

Apple's Mac documentation says its process ID is 1, that it finishes system initialization, and that it starts the daemons.

**A daemon here is the same as in the last chapter:** a program running in the background as part of the system, not tied to a particular user.

**More importantly, launchd starts the apps themselves.** Apple's documentation includes a sample crash report from an iPhone, with a line saying which process launched the app:

`Parent Process: launchd [1]`

So the app's parent process is launchd, with ID 1. Remember Android? Every app's parent was Zygote. Here there's nothing like that in between.

```mermaid
flowchart TB
    subgraph A["Android"]
        A1["init<br>ID 1"] --> A2["Zygote"]
        A2 --> A3["Your app"]
    end
    subgraph I["iOS"]
        I1["launchd<br>ID 1"] --> I3["Your app"]
    end
```

You'll see the same information on your own iPhone in the lab, written in a different format.

### Frameworks

Your app doesn't talk to the kernel directly. It talks to Apple's frameworks. The best known:

| Framework | Apple describes it as |
| --- | --- |
| `UIKit` | Building and managing the interface, and handling touches and events |
| `Foundation` | The essential data types, collections, and operating-system services |

The frameworks talk to the daemons, and the daemons talk to the kernel. Same idea as the layers in [chapter 2](02-what-the-os-does.en.md).

### Native code, no virtual machine

On Android, code is turned into DEX, and ART runs it, compiling it while it runs or before. iOS has nothing like that. The Swift documentation says Swift code is compiled and optimized to get the most out of modern hardware. So the app reaches the phone as code the processor understands directly.

The crash report above has a line saying this too:

`Code Type: ARM-64 (Native)`

That's code for an ARM processor. The documentation says the word in parentheses means it runs directly, not through a translator.

**And all code has to be signed.** The documentation says:

- Any executable code has to be signed with an Apple-issued certificate, even apps not made by Apple.
- This stops apps from loading unsigned code, or code that modifies itself.
- When an app launches, the system checks the signature of every library it uses.

This signature is called:

Code signing

The details are in chapter 5.

### Updates

On Android, the full update comes from the company that made the phone. On iOS, it comes from Apple for every device. The documentation says an update works like this:

1. The phone sends a server at Apple a description of the parts it's about to install, like the bootloader, the kernel and the OS.
2. Along with them, it sends a fresh random value, and a unique ID for its own chip.
3. The server checks whether Apple still allows this version. If it does, it signs it with that chip ID.
4. The phone installs it, and the boot checks that signature from then on.

**What does that mean?**

- **The signature belongs to your phone alone.** The documentation says an older version from one device can't be copied to another.
- **The random value stops someone from recording the server's reply** and using it later.
- **And you can't go back to an older version.** The documentation says Apple stops signing older versions with known vulnerabilities, so nobody can put the phone back on them.
- **And you need a connection.** Any update to a device with an Apple chip has to talk to Apple.

```mermaid
sequenceDiagram
    participant M as Phone
    participant S as Apple server
    M->>S: Parts to install, random value, chip ID
    S->>S: Is this version still allowed?
    S-->>M: A signature for this phone only
    M->>M: Installs, and the boot checks the signature
```

**There are smaller updates too.** Starting with iOS 26.1, Apple sends small security updates between the big ones, called:

Background Security Improvements

The documentation says they're for things like Safari, the engine under web pages, and other system libraries. You can remove them, and the phone goes back to the big update before them.

## Level 3: Inside iOS

### iOS

#### Boot and the system partition

**The system partition is read-only.** The documentation says the partition holding the whole operating system is mounted read-only.

**And since iOS 15, the system itself is sealed with a signature.** This protection is called:

Signed System Volume

The documentation says:

- The data in the system has hashes, the hashes are collected in a tree, and at the top there's a single hash covering the whole system, called the seal.
- The bootloader checks that the seal is intact and matches what Apple signed, before running the kernel.
- The kernel checks the data as it's read. If something doesn't match its hash, it won't return it.
- If there's a mismatch at boot, the phone asks the user to update the system.
- And the user isn't allowed to turn this protection off.

It's close to something on Android we saw in the last chapter:

`dm-verity`

#### The kernel

| Piece | The documentation says |
| --- | --- |
| Mach | Manages the processor and memory, handles scheduling, protects each process's memory, and provides messaging to the layers above it |
| BSD | Based on FreeBSD. It has file systems, networking, the Unix security model, process IDs and signals, and many of the Unix APIs |
| IOKit | A way to write drivers, in a restricted subset of C++ |

Since iOS 16, Apple also has a way to write drivers that run in user space, called:

DriverKit

Messages between processes get a chapter of their own: chapter 28.

#### What processes run as

The documentation says:

- **All apps not made by Apple are sandboxed.** Each app has its own folder, given a random name at install time.
- **Most system parts run as a regular user, not root.** That user is called:

  `mobile`

  And all apps run as it too.

- **No app can raise its own privileges** to modify another app or the system.
- **Extra privileges are granted with entitlements,** like the ones in [chapter 2](02-what-the-os-does.en.md). The documentation says system apps and daemons use them heavily.

#### No JIT for apps

JIT means code is compiled while it runs, written into memory, and then executed. That needs memory that can be written and executed at the same time. The documentation says:

- Memory that can be both written and executed is allowed only under tightly controlled conditions.
- The kernel checks that the process has a special entitlement **that only Apple grants.**
- Safari uses it for its JavaScript JIT.

So your own app can't do JIT. That's one of the big differences from Android, where ART does JIT routinely.

The App Store review rules say the same from another angle: an app may not download, install or run code that adds or changes its features.

#### Memory

Apple's older memory guide says iOS has no place on storage to move part of memory to:

- Things that are only read, like code, are dropped from memory and reloaded from storage when needed.
- Data that was written, the system **never removes from memory.**
- When free memory runs low, the system asks apps to free some. **Apps that don't are terminated.**

That termination is called:

Jetsam

It leaves a report on the phone, and you'll see one in the lab. Memory gets the full treatment in chapter 15.

### What about Android?

| | Android | iOS |
| --- | --- | --- |
| Who makes the hardware | Many companies | Only Apple |
| The kernel | Linux, plus modules from the vendor | The Darwin kernel, from Apple |
| First process | init | launchd |
| Apps' parent | Zygote | launchd itself |
| App code | DEX, run by ART | Processor code, directly |
| JIT | ART does it | Not for apps, except with an Apple entitlement |
| Security above the user | SELinux | Sandbox, and a signature on all code |
| Checking the system while it runs | dm-verity | Signed System Volume, since iOS 15 |
| The full update | From the company that made the phone | From Apple, with a signature per device |
| Small updates | Mainline, through Google Play | Background Security Improvements, since iOS 26.1 |
| Going back to an older version | Blocked by rollback protection | Blocked, because Apple stops signing old ones |

### Where does Flutter fit in?

The Flutter documentation says:

- **On iOS, Flutter is loaded inside a regular iPhone screen.** That screen belongs to UIKit, and is called:

  `UIViewController`

- **The part connecting Flutter to the OS** is written in Swift and Objective-C. It does two things:

  | Part | What it does |
  | --- | --- |
  | `FlutterEngine` | Hosts the Dart VM and your code |
  | `FlutterViewController` | Passes touches from UIKit to Flutter, and displays the frames Flutter rendered |

- **While you develop,** the app runs inside a VM, for hot reload.
- **In release,** the code is compiled directly to processor code. The engine documentation says that on iOS this produces a library containing machine code.

So a Flutter app in release follows the same rule as any iOS app: native code, signed. As far as the OS is concerned, it's a regular iOS app.

## Level 4: The hidden stuff

**There's no Zygote.** On Android, every app is a copy of one ready-made process. On iOS, the crash report says the parent is launchd itself.

**Root isn't what runs everything.** The documentation says most system parts run as the same regular user the apps run as. Privileges are granted with entitlements.

**JIT is for Apple only.** The entitlement that allows memory to be written and executed is granted only by Apple, and Safari uses it. So if your app has something that runs code at runtime, like a JavaScript engine, you can't give it a JIT.

**You can't go back to an older iOS, even if you have the file.** The signature has to be made for your device, and Apple stops signing older versions.

**Background Security Improvements can be removed.** The documentation says the user can remove them, and Apple can also remove the most recent one if it causes a problem. A restart is needed to finish the removal.

**The iPhone's kernel is on GitHub.** Anyone can read the kernel's code. But that doesn't mean you can build iOS yourself, because the rest of the system is closed, and any code has to be signed by Apple.

**There's no backup for memory.** Data your app wrote into memory doesn't get moved anywhere. So when memory runs low, the system doesn't push part of it to storage the way a Mac can. It terminates apps.

## Level 5: Problems that show up after release

### 1. The app gets killed while launching, for some users only

**What it looks like:** Users say the app opens, the screen stays blank for a while, then it closes. On your own phone it works fine.

**Why it happens:** The documentation says the system has something that monitors app launch times and kills unresponsive apps. It's called:

Watchdog

It kills apps that block the main thread for a significant time. Among the examples the documentation gives: a network request waiting on the main thread, or processing a large JSON file.

**How to spot it:** In the crash report you'll find this line:

`Termination Reason: Namespace SPRINGBOARD, Code 0x8badf00d`

The code reads "ate bad food". The documentation has an example of an app that didn't draw its interface in time, and the system killed it after about 20 seconds.

**How to fix it:** Any heavy work at launch moves off the main thread. The main thread gets chapter 12.

### 2. The app disappears, and there's no crash

**What it looks like:** A user says the app crashed, and you look through the crashes and find nothing.

**Why it happens:** Jetsam. The documentation says that when memory runs low, the system terminates apps. If it terminates yours while it's on screen, it looks like it crashed.

**How to spot it:** The documentation says a jetsam report is different from a crash report:

- It has the memory of every app and system process on the phone.
- It has nothing from your code.
- Only the process that was terminated has a reason next to it.

If the reason says your app went over the per-app memory limit, the problem is yours.

**How to fix it:** Use less memory, and respond to the memory warnings the system sends. The details are in chapter 15.

### 3. A quick fix, and the App Store rejects the upload

**What it looks like:** There's a crash in the app, you fixed it, and you want to ship a build fast. The upload is rejected.

**Why it happens:** Apple changes the upload requirements. For example, since April 28, 2026, any app uploaded has to be built with Xcode 26 or later. So if your build machine is still on an older Xcode, you can't upload.

**How to spot it:** Apple's upcoming requirements page, or the rejection message itself.

**How to fix it:** Follow those requirements, and update Xcode on your build machines before the deadline, not on the day you need a fix.

## Level 6: Team lead decisions

### 1. What's the lowest iOS you'll support?

Apple publishes device percentages. On June 7, 2026:

| Devices | Share on iOS 26 |
| --- | --- |
| All iPhones | 79% |
| iPhones introduced in the last 4 years | 86% |

Apple also sets a floor: since September 9, 2026, the lowest version an uploaded app supports has to be iOS 13 or later.

| Choice | Upside | Downside |
| --- | --- | --- |
| Support many old versions | More users | More testing, and new APIs only behind checks |
| Support the latest one or two | Simpler code | You lose people who haven't updated |

**My take:** Look at your own users' numbers, not just Apple's. If a small share on an old version is costing you most of the work, let the numbers decide.

### 2. When do you update Xcode?

Apple's requirements page lists two Xcode requirements, and both started in April: Xcode 15 from April 29, 2024, and Xcode 26 from April 28, 2026.

| Choice | Upside | Downside |
| --- | --- | --- |
| Update as soon as the new one is out | You find problems early | Tools or libraries may not be ready yet |
| Update right before the deadline | Longer stability | If something breaks, there's no time |

**My take:** Try the build on the new Xcode in a separate branch as soon as it's out, and move over calmly well before the deadline.

### 3. What do you measure performance on?

The Flutter documentation says debug mode isn't built for speed, and release doesn't run on the simulator or emulator. And on iOS, debug runs inside a VM, while release is native code.

| Choice | Upside | Downside |
| --- | --- | --- |
| Measure in debug | Easy and fast | The numbers aren't what users will see |
| Measure on a real phone, in profile or release | Real numbers | Needs a device, and slower builds |

**My take:** Any performance number you'll make a decision on gets measured on a real iPhone, in profile mode. The details are in chapter 48.

## Common mistakes

- **Mistake:** iOS is completely closed, and nobody knows what's inside.
  **Right:** The kernel and Darwin are open source, with the code on GitHub. What's closed is the rest of the system.

- **Mistake:** Swift runs on a virtual machine, like Kotlin on Android.
  **Right:** Swift code is compiled to processor code, and runs natively.

- **Mistake:** The system runs as root, and only the apps are locked down.
  **Right:** The documentation says most system parts run as the same regular user as the apps.

- **Mistake:** Flutter in debug is like release, so if it's fast in debug, it's fine.
  **Right:** Debug runs inside a VM, and release is native code. The numbers differ.

- **Mistake:** You can install an old iOS on an iPhone the way you would on a computer.
  **Right:** The signature is specific to your device, and Apple stops signing older versions.

## Try it yourself

In [this chapter's lab](../../labs/04-ios-internals/README.en.md) you'll open the reports your iPhone writes about itself, from Settings and without a computer. In them you'll find the kernel's name, the memory page size, a real jetsam report, and the process that launched the daemons and the apps.

## Interview questions

**1. What's the difference between how an app launches on Android and on iOS?**

On Android, an app is a copy of Zygote, which already has the framework loaded. On iOS, launchd launches the app, as the crash report shows in the process's parent. And the code itself on iOS is native and signed, not DEX.

**2. Why can't iOS apps do JIT?**

Because JIT needs memory that can be written and executed together. The kernel allows that only for a process with an entitlement that only Apple grants, and Safari uses it. On top of that, the App Store rules forbid an app from downloading code that changes its features.

**3. Why can't you put an iPhone back on an older iOS version?**

Because an update needs a signature from Apple's server, the signature is specific to the device, and it includes a fresh random value each time. Apple stops signing older versions, so there's no valid signature to get.

**4. Your app is killed for some users at launch, and the crash has the code that reads "ate bad food". What happened?**

The watchdog killed the app, because the main thread was busy for a long time during launch. Look for heavy work on the main thread, like networking or large files, and move it off.

**5. What's the difference between a jetsam report and a crash report?**

A crash report has the code that was running in your app when it crashed. A jetsam report has no code at all: it has the memory of every process, and a reason next to the one that was terminated.

## Where this came from

| Source | What we took from it |
| --- | --- |
| [Boot process for iPad and iPhone devices](https://support.apple.com/guide/security/boot-process-for-ipad-and-iphone-devices-secb3000f149/web) | Boot ROM and Apple's key, iBoot, the extra bootloader on older devices, DFU and Recovery mode, the Secure Enclave's boot |
| [Signed system volume security](https://support.apple.com/guide/security/signed-system-volume-security-secd698747c9/web) | Signed System Volume since iOS 15, the seal, checking on read, asking the user to update, can't be turned off |
| [Secure software updates](https://support.apple.com/guide/security/secure-software-updates-secf683e0b36/web) | Apple's server, the random value and the chip ID, the per-device signature, older versions, the connection |
| [Background Security Improvements](https://support.apple.com/guide/security/background-security-improvements-sec87fc038c2/web) | Small security updates since iOS 26.1, what they cover, removal and the restart |
| [About Background Security Improvements](https://support.apple.com/en-us/104957) | Where they are in Settings |
| [App code signing process](https://support.apple.com/guide/security/app-code-signing-process-sec7c917bf14/web) | All code must be signed, blocking unsigned and self-modifying code, checking libraries at launch |
| [Security of runtime process](https://support.apple.com/guide/security/security-of-runtime-process-sec15bfe098e/web) | The sandbox, the random folder, the user for system and apps, the read-only partition, entitlements, writable and executable memory, Safari's JIT |
| [XNU](https://github.com/apple-oss-distributions/xnu) | The kernel's name and meaning, being part of Darwin on macOS and iOS, and its pieces |
| [Kernel Architecture Overview](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Architecture/Architecture.html) | What each piece of the kernel does, and Darwin being open source |
| [DriverKit](https://developer.apple.com/documentation/driverkit) | Drivers in user space, since iOS 16 |
| [Daemons and Agents](https://developer.apple.com/library/archive/technotes/tn2083/_index.html) | launchd's ID is 1, and what a daemon is |
| [Creating Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) | launchd finishes system initialization after the kernel, and starts the daemons |
| [Examining the fields in a crash report](https://developer.apple.com/documentation/xcode/examining-the-fields-in-a-crash-report) | A sample iPhone crash report, the process's parent, and the code type |
| [UIKit](https://developer.apple.com/documentation/uikit) | What UIKit does |
| [Foundation](https://developer.apple.com/documentation/foundation) | What Foundation does |
| [About Swift](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/aboutswift/) | Swift code is compiled and optimized for the hardware |
| [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) | An app may not download code that changes its features, guideline 2.5.2 |
| [About the Virtual Memory System](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/AboutMemory.html) | No backing store for memory on iOS, and apps that don't free memory are terminated |
| [Identifying high-memory use with jetsam event reports](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports) | The jetsam report, how it differs from a crash report, the reason, and termination looking like a crash |
| [Addressing watchdog terminations](https://developer.apple.com/documentation/xcode/addressing-watchdog-terminations) | The watchdog, its code, the examples, and the 20-second example |
| [Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/) | The Xcode 26 requirement from April 28, 2026, Xcode 15 from April 29, 2024, and iOS 13 from September 9, 2026 |
| [App Store usage](https://developer.apple.com/support/app-store/) | Share of iPhones on iOS 26 on June 7, 2026 |

| Source | What we took from it |
| --- | --- |
| [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview) | Flutter inside a UIKit screen, the two parts connecting it to the OS and their languages, the VM in development, and processor code in release |
| [Flutter's modes](https://github.com/flutter/flutter/blob/main/docs/engine/Flutter%27s-modes.md) | Release on iOS is a library containing machine code |
| [Build modes](https://docs.flutter.dev/testing/build-modes) | Debug isn't built for speed, and release doesn't run on the simulator |

## What's next

1. **If you haven't done the lab yet:** [Try it yourself 4](../../labs/04-ios-internals/README.en.md).
2. **Next chapter:** Chapter 5. What is an app, as far as the OS is concerned? It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).

---

Last reviewed: 2026-12-26
