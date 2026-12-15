> Egyptian Arabic version: [01-why-mobile-is-different.md](01-why-mobile-is-different.md)

# 1. Why is a phone different from a computer?

**Where you are:** Part 1 "What kind of device is a phone?", chapter 1 of 52. All chapters are in the [curriculum](../../CURRICULUM.en.md).

**In short:** A phone is a full computer, but it runs on a battery, most phones have no fan, and its RAM is limited. So the operating system rations power, heat and memory, and anything that goes over the limit gets slowed down or killed. Most of the mobile rules you'll meet in the rest of this repo come from here.

**Read first:** Nothing. This is the first chapter.

## Level 1: The idea

Picture a big restaurant. The kitchen has power all the time, an extractor fan running, and a huge fridge. That's the computer on your desk.

Now picture a food truck on the street. It makes roughly the same food, but:

- **The stove runs on a gas cylinder.** When it's empty, work stops. That's the **battery**.
- **There's no extractor fan.** Turn on every burner at once and the truck heats up, so you have to turn the flame down. That's **heat**.
- **The counter is small.** There's no room for everything at once, so you clear off whatever nobody is asking for right now. That's **RAM**.

The truck owner decides who works now, who waits, and what gets cleared off the counter. On a phone, that owner is the **operating system**. Your app is one of the orders on the counter.

```mermaid
flowchart TD
    A["The phone"] --> B["A battery that runs out"]
    A --> C["No fan"]
    A --> D["Limited RAM"]
    B --> E["The system cuts work that isn't needed"]
    C --> F["The system slows the CPU when it gets hot"]
    D --> G["The system kills apps on its own"]
```

The idea that follows you through this whole repo: **on a phone, your app doesn't own the house. The system owns the house, and you're a guest.** A guest who takes up too much space gets shown the door.

## Level 2: How it works

### What's inside a phone

The heart of a phone is a single chip called an SoC, short for System on a Chip.

What does that mean? In a desktop computer, the CPU is one part, and the graphics card may be a separate part plugged in next to it. In a phone, these are combined into one chip. Think of a mall: instead of every shop being on a different street, they're all under one roof.

And since they're all in one place, they all draw from the same battery. You'll come back to this a lot in this chapter.

Inside the SoC:

| Part | What it does |
| --- | --- |
| CPU | Runs the code. It's split into cores, and each core can run a task on its own |
| GPU | Specialized in drawing, and in calculations done on many things at once |
| Other specialized processors | Like the one in the example below |

For example, Apple's specs for the iPhone 17 say its SoC, the A19, has a 6-core CPU, a 5-core GPU, and a third processor called the Neural Engine with 16 cores.

There are other specialized parts that can sit inside the same SoC or next to it, depending on the device:

| Part | What it does |
| --- | --- |
| ISP (Image Signal Processor) | Turns what comes off the camera sensor into an image |
| Modem | Talks to the cellular network |

And next to the SoC:

| Part | What it does |
| --- | --- |
| RAM | The memory that code and data live in while they're running |
| Storage | Much bigger than RAM, and keeps data when the phone is off |
| Sensors | Like the camera, location and motion sensors. They get their own chapters in part 10 |

The Android documentation says the CPU and GPU **share the same RAM**. So whatever the GPU is holding, it's holding in the same RAM your apps live in.

```mermaid
flowchart LR
    subgraph SoC["SoC"]
        CPU["CPU: fast cores and efficient cores"]
        GPU["GPU"]
        OTHER["Specialized processors"]
    end
    RAM["RAM"]
    STORAGE["Storage"]
    CPU <--> RAM
    GPU <--> RAM
    RAM <--> STORAGE
```

### Not all cores are equal

On many phones, including the iPhone 17 and the phone I ran the lab on, the CPU has two kinds of cores:

- **Performance cores:** faster, and use more power.
- **Efficiency cores:** slower, and use less power.

The point is that not every task needs speed. A background sync is not the same as the user's finger on the screen.

**So who decides which core a task runs on?** Not you. That's the job of the part of the system that hands work out to the cores, the scheduler.

You tell the system how important a task is, and it decides. Apple, for example, says the system usually puts background work on the lower-performance cores to make the battery last longer.

### The battery: who's eating it?

The easiest way to see what drains the battery is to look at what the system turns off when it tries to save it.

On iOS, the user can turn on Low Power Mode from Settings, on the Battery page.

Apple says that in this mode the system:

- Reduces CPU and GPU performance.
- Lowers screen brightness.
- Pauses discretionary and background work.

So: the CPU, the screen, and background work.

There's a fourth one you don't see: **the radio**, the part that sends and receives data over the network. The Android documentation says that data transfers over the radio can be one of the biggest sources of battery drain in your app.

Why? Because the radio doesn't switch off the moment a request finishes. It stays at high power for a while, then drops to lower power, then goes idle. If your app sends a small request every so often, the radio never gets to rest, and the battery drains while the user has no idea why.

```mermaid
flowchart LR
    A["Full power: sending and receiving"] -- "a little after the transfer ends" --> B["Lower power"]
    B -- "a little later" --> C["Idle"]
    C -- "new request" --> A
    B -- "new request" --> A
```

Details and numbers are in level 3.

### Heat: there's no fan

A computer gets rid of heat with a fan. Most phones don't have one. So when the SoC gets hot, the system slows it down. This is called thermal throttling, or just throttling.

The Android documentation says devices can sustain peak performance **only for a limited time**, then they slow down. The thermal state depends on the environment, how long the device was busy before, and the device's own design.

That's why an app can fly for the first few minutes and then get sluggish, without you changing a single line of code.

### RAM: the system kills apps on its own

The Android documentation opens with an important line: the system works on the principle that **"free memory is wasted memory"**. It keeps apps you've closed in RAM so they reopen quickly if you come back. That's why a phone usually has very little free RAM, and that's normal.

So what happens when it needs room? It goes in this order:

1. **Free up memory without killing anything:** drop things that have a copy in storage, and compress other things inside RAM itself.
2. **Ask apps to trim.**
3. **Kill apps,** starting with the ones in the background.

iOS follows the same idea. Apple says that when RAM runs low, the system first tries to free memory by terminating suspended apps, meaning apps in the background that aren't running. If that's not enough, it sends running apps a warning to free memory. And if the pressure continues, it terminates more apps.

So keep this in mind: an app in the background can be killed at any moment. When that happens, don't call it a crash (a crash is the app dying from a bug in the code). The system is just doing its job.

### The result: why mobile rules look the way they do

| Limit | What the system does | What your app has to do | Chapter |
| --- | --- | --- | --- |
| RAM | Kills apps in the background | Save its state so it comes back as it was | 9 and 15 |
| Battery | Stops background work | Not assume its code keeps running | 31 |
| Radio | Spends power on every request and after it | Batch requests | 25 |
| Heat | Slows the CPU | Lighten its work when the system tells it to | 48 |
| Cores | Hands out work by importance | Tell the system how important each task is | 12 |

All these chapters are in the [curriculum](../../CURRICULUM.en.md).

## Level 3: Inside Android and iOS

### Android

**Cores.** Android runs on the Linux kernel. The kernel is the core of the operating system: it manages the CPU, memory and hardware. It knows the cores are different through a number called CPU capacity.

The most powerful core gets 1024, and the rest are relative to it. The formula, from the kernel documentation:

```text
capacity = work per cycle × max frequency
```

The kernel also has a feature called Energy Aware Scheduling. It works on chips with different kinds of cores, like Arm's big.LITTLE design, and estimates how much energy each choice would use before placing a task on a core.

On the phone I tested: 6 cores with a capacity of 348, and 2 with 1024.

**Memory.** The Android documentation says there are 3 kinds of memory: RAM, storage, and a third one called zRAM.

zRAM is a part of RAM itself that memory gets moved into so the rest of RAM frees up. Anything placed there is compressed, and decompressed when it's needed again. The device manufacturer sets its maximum size.

Moving part of memory somewhere else so RAM frees up is called swap.

Android doesn't swap to storage, unlike other Linux systems. The reason is that frequent writes wear out the storage and shorten its life.

When free RAM drops below a threshold, a part of the kernel starts freeing memory, and stops when it reaches a higher threshold. That part is called:

`kswapd`

"Clean" pages (ones with an identical copy in storage) get dropped. "Dirty" pages (modified ones) get moved to zRAM.

If that's not enough, the system tells the app to reduce its usage:

`onTrimMemory()`

And if that's still not enough, a part of the system that kills running processes steps in: the Low Memory Killer (LMK).

A process is a running program, together with its memory and resources. Every process has a score, and higher scores get killed first. The score is called:

`oom_adj_score`

```mermaid
flowchart TD
    A["Free RAM drops below the threshold"] --> B["kswapd<br>drops clean pages,<br>compresses dirty ones into zRAM"]
    B --> C{"Enough?"}
    C -- "Yes" --> D["Done"]
    C -- "No" --> E["onTrimMemory<br>apps trim"]
    E --> F{"Enough?"}
    F -- "Yes" --> D
    F -- "No" --> G["LMK<br>kills processes by score"]
```

The kill order in the documentation, from first to go to last:

1. Apps in the background.
2. The app that was open before the one in front of you.
3. The home screen (the launcher). If it's killed, the wallpaper disappears.
4. Services running in the background, like syncing or uploading to a server.
5. Apps the user can perceive without them being in front, like music playing.
6. The app in front of you. If it's killed, it looks to the user like a crash.
7. Core device services, like telephony and Wi-Fi.
8. The system. If it's killed, the phone may look like it's rebooting.
9. Native processes at the very bottom, like the one that frees memory itself.

**A limit per app.** On top of total RAM, Android sets a limit per app on a part of memory called the heap, where long-lived objects are stored. The limit varies from device to device, depending on RAM. If the app goes over it, you get this error, which means "out of memory":

`OutOfMemoryError`

You can read the limit, in megabytes, from:

`ActivityManager.getMemoryClass()`

**Heat.** Temperature readings come from the hardware through a layer called the Thermal HAL.

This layer gives the system one way to talk to temperature sensors from different manufacturers. Each sensor has a name and a type: CPU, GPU, battery, the outer skin of the phone, and others. Each sensor has a threshold in degrees Celsius for each of 7 levels.

Apps see the current level through:

`PowerManager`

| Value | Name | Meaning in the documentation |
| --- | --- | --- |
| 0 | `THERMAL_STATUS_NONE` | No throttling |
| 1 | `THERMAL_STATUS_LIGHT` | Light throttling, the user doesn't notice |
| 2 | `THERMAL_STATUS_MODERATE` | Moderate throttling, the user barely notices |
| 3 | `THERMAL_STATUS_SEVERE` | Severe throttling, the user notices |
| 4 | `THERMAL_STATUS_CRITICAL` | The platform has done everything it can to reduce power |
| 5 | `THERMAL_STATUS_EMERGENCY` | Key components are shutting down, and the device's capabilities are limited |
| 6 | `THERMAL_STATUS_SHUTDOWN` | Must shut down immediately |

There are two functions for reading the thermal state:

| Function | Since Android | What it does |
| --- | --- | --- |
| `getCurrentThermalStatus()` | 10 | Returns the current level. A listener tells you when the level changes |
| `getThermalHeadroom()` | 11 | Tells you how close you are to throttling, instead of waiting for it to happen: 0 means no throttling, 1 means heavy throttling |

**The radio.** The Android documentation describes the radio as a state machine: something with several states that moves between them by rules.

The radio has 3 states: full power, low power, and standby. It can't jump from standby to full power instantly, so it delays dropping to the lower states.

The documentation's example uses 3G. The numbers are old, but the idea is the same. An app that sends data for one second, 3 times a minute, keeps the radio awake the whole time. If it batches the same data into one 3-second transfer every minute, the radio stays awake for only 20 seconds of each minute and rests for 40.

### iOS

**Cores.** In the documentation for its chips (written for the Mac), Apple explains that a task's priority affects which core it runs on. That priority is called QoS (Quality of Service): how important this task is. The system usually puts background work on the lower-performance cores to extend battery life. QoS is covered in chapter 12.

**Memory.** From Apple's documentation:

When RAM runs low, the system first tries to free memory by terminating suspended apps.

If that's not enough, the system sends a **memory warning** to running apps. The warning arrives in three ways:

| Method | Where it arrives |
| --- | --- |
| `applicationDidReceiveMemoryWarning(_:)` | The app delegate, the part of your code that receives app-wide events |
| `didReceiveMemoryWarning()` | Each screen on its own (the view controllers) |
| `didReceiveMemoryWarningNotification` | Any part of your code observing this notification |

Apple's advice: as soon as the warning arrives, free as much memory as you can, as fast as you can.

If the pressure continues, the system terminates apps. This is called a jetsam event. The system writes a JSON report about it, with the memory use of every app and system process on the device.

```mermaid
flowchart TD
    A["RAM runs low"] --> B["The system terminates suspended apps"]
    B --> C{"Enough?"}
    C -- "Yes" --> D["Done"]
    C -- "No" --> E["Memory warning to running apps"]
    E --> F{"Still under pressure?"}
    F -- "No" --> D
    F -- "Yes" --> G["jetsam<br>terminates apps and writes a report"]
```

**Heat.** You read the thermal state from:

`ProcessInfo.thermalState`

It gives you 4 states, and Apple tells you what to do in each:

| State | Meaning | What Apple says to do |
| --- | --- | --- |
| `nominal` | Within normal limits | Nothing |
| `fair` | Slightly elevated. The system stops background services the user doesn't need right now | Reduce or defer background work, like prefetching content |
| `serious` | High, and performance is impacted | Reduce networking and Bluetooth, location accuracy, and CPU and GPU work, and drop from 60 to 30 frames per second |
| `critical` | The device needs to cool down | Reduce everything to the minimum the user needs, and stop the camera, flash, microphone and speaker if you can |

When the state changes, you receive:

`ProcessInfo.thermalStateDidChangeNotification`

**Low Power Mode.** You can check whether it's on with:

`ProcessInfo.processInfo.isLowPowerModeEnabled`

And when it changes, you receive:

`NSProcessInfoPowerStateDidChange`

### And where does Flutter fit?

The Flutter documentation says that, to the operating system, a Flutter app is packaged like any other native app. So everything above applies to it exactly: it gets killed when memory runs low, heat slows it down, and the radio drains the battery the same way.

Flutter passes the memory warning through to your Dart code via:

`WidgetsBindingObserver.didHaveMemoryPressure()`

The documentation says it's called when the operating system is low on memory.

Heat and Low Power Mode, though, come from the platform APIs above. To reach them from Dart, you have to talk to native code. That's chapter 45.

## Level 4: The hidden stuff

**GHz lies to you.** On my phone, the efficiency cores max out at 2.0 GHz and the performance cores at 2.2. Only a 10% difference. But in CPU capacity the gap is huge: 348 versus 1024, so an efficiency core is about a third of a performance core. The reason is the formula above: big cores have a different design. The kernel documentation says they have more pipeline stages (the line that executes instructions inside the core) and bigger caches (small, fast memory inside the CPU), so they do more work per cycle.

**"Free RAM" is a confusing number.** On the same phone, total RAM is about 7.5 GB, and truly free RAM was only about 170 MB. But Android's report says free RAM is about 3.2 GB. Why? Because it counts the memory of cached apps it can kill if it needs to, plus the kernel's cache. At the same moment, about 2.9 GB of data was stored in zRAM, taking up less than 0.9 GB. All these numbers come from step 3 of the lab.

**Every device has its own limits.** The manufacturer sets the thermal thresholds in the thermal layer described above. On my phone, the skin reaches level 3 (severe throttling) at 47 °C, and the CPU at 85 °C. So the same app can be throttled on one phone and not on another. The same goes for the heap limit and the size of zRAM.

**Manufacturers add things.** The battery report on the same phone printed an extra section from the manufacturer, before the Android section. So command output differs from device to device. If you're going to build on this in code, get it from the official API, not from commands.

**The emulator is not a phone. Don't trust it on performance.** The emulator runs on the computer's CPU, so the core, thermal and battery numbers it reports aren't those of a real phone. Anything to do with performance, battery or heat, test it on a real device.

**Not every device tells you why.** In level 5 you'll see an exit reason called:

`REASON_LOW_MEMORY`

The documentation says not all devices support it. Those devices give you this instead:

`REASON_SIGNALED`

## Level 5: Problems that show up after the app ships

### 1. "I left the app for a while, came back, and it started over"

**How it shows up:** The user comes back to the first screen, or the form they were filling in is empty. And there's no crash in the reports.

**Why it happens:** The system killed the process while it was in the background, to free memory.

**How to find it:** On Android 11 and later, this function returns the reasons the app's process ended in previous runs:

`ActivityManager.getHistoricalProcessExitReasons()`

If you see this reason, the system killed it for memory:

`REASON_LOW_MEMORY`

On iOS: the jetsam reports.

**How to fix it:** The app saves its state so it can restore it, which is chapter 9. It should also use less memory while in the background: the Android documentation says the less memory a cached app uses, the better its chances of not being killed. But it can still be killed at any moment.

### 2. "The app is smooth for the first few minutes, then gets slow"

**How it shows up:** Complaints come from long sessions, like games, the camera, or maps. The developer doesn't see it during a short test.

**Why it happens:** Thermal throttling.

**How to find it:** Log the thermal state alongside your performance metrics, using the functions in level 3 (on Android and on iOS). And test a long session on a real device.

**How to fix it:** Lighten the work before the system forces you to. The Android documentation says to monitor the thermal state and reduce work early to avoid throttling. Apple says to drop from 60 to 30 frames per second when the thermal state reaches the third state in its table.

### 3. "The app eats the battery"

**How it shows up:** Bad reviews, or the app shows up near the top of the Battery page in Settings.

**Why it happens:** One cause is lots of small network requests, each of which wakes up the radio.

**How to find it:** Android has two tools that read battery usage. The details are in chapter 48:

batterystats

Battery Historian

**How to fix it:** Batch requests, and download data you'll probably need in one go instead of in pieces. But the documentation warns: prefetching too much increases battery and data usage.

### 4. "It crashes only on certain devices, with an out-of-memory error"

**Why it happens:** The heap limit differs from device to device. What runs fine on your phone can go over the limit on a weaker one.

**How to find it:** Crash reports broken down by device. That's chapter 49.

**How to fix it:** Size caches (like an image cache) from the heap limit this function returns, not from a fixed number. The documentation itself suggests this:

`getMemoryClass()`

## Level 6: Team lead decisions

These decisions are my opinion, based on the information above. They're not rules from the documentation.

1. **What do you test on?** Memory and thermal limits differ from device to device, and the emulator doesn't reproduce them. So the test plan needs real devices, including weak ones, and long sessions, not just a quick check.
2. **Design for the process dying.** This is an architecture decision from day one, not something you patch later. Important state gets saved, and screens know how to come back without relying on anything that was in RAM. That's chapters 9 and 51.
3. **Who wakes up the radio?** If every part of the app sends its own requests, you'll never be able to batch them. Have one place that decides when non-urgent requests go out. That's chapter 25.
4. **What does the app do when the device is struggling?** Decide early: when heat rises or Low Power Mode turns on, what stops first? Prefetching? Animations? Video quality? This decision is much easier to make while you're designing than while you're putting out a fire.

## Common mistakes

- **Wrong:** "There's very little free RAM, so something is wrong with the phone."
  **Right:** Android fills RAM on purpose. What matters is what the system can free, not what's free right now.
- **Wrong:** "The app was killed in the background, so it's a crash."
  **Right:** The system may have killed it to free memory. That's normal, and the app needs to come back as it was.
- **Wrong:** "Higher GHz means faster."
  **Right:** The core's design matters. Look at CPU capacity.
- **Wrong:** "I tried it on the emulator and performance is fine."
  **Right:** The emulator runs on the computer's CPU. Heat, battery and cores have to be tested on a device.
- **Wrong:** "Lots of small requests are lighter than one big request."
  **Right:** Every request wakes up the radio, and the radio stays awake after it. Batch them.

## Try it yourself

In [this chapter's lab](../../labs/01-why-mobile-is-different/README.en.md) you'll see for yourself the SoC, the cores, RAM, zRAM, the kill order, heat and the battery, on a real Android phone.

## Interview questions

**1. Why do Android phones always seem to have very little free RAM? Is that a problem?**

No. Android works on the principle that free RAM is wasted RAM, so it keeps closed apps in RAM so they come back quickly. When it needs room: the kernel drops pages that have a copy in storage and compresses into zRAM, then the system asks apps to trim, and finally it kills processes, background ones first.

**2. A user came back to your app and it started from scratch. What happened, and how do you confirm it?**

The first suspect: the system killed the process in the background for memory. On Android, check the exit reasons the system records (the function in level 5) and look for the low-memory reason, keeping in mind that not every device supports it. On iOS, the jetsam reports. The fix is for the app to save its state and restore it.

**3. A game is smooth for the first 5 minutes, then starts stuttering. What's the first thing you suspect?**

Thermal throttling. Most phones have no fan, and a device can sustain peak performance only for a limited time. Measure the thermal state alongside performance, and lighten the work early: fewer frames, less detail, less background work.

**4. You have a small request every 20 seconds that refreshes something. Why is that bad for the battery?**

Every request wakes the radio to full power, and the radio stays at high power for a while after the transfer ends. So small, frequent requests never let it rest. The fix is to batch requests, or to prefetch with care.

**5. A phone has 2.2 GHz cores and 2.0 GHz cores. So the performance difference is 10%?**

No. Capacity = work per cycle × max frequency, and the big cores are designed to do more work per cycle. On a real phone with these numbers, the kernel's capacity came out at 348 for the efficiency cores versus 1024 for the performance cores.

## Sources

**Android:**

| Source | What it was used for |
| --- | --- |
| [Memory allocation among processes](https://developer.android.com/topic/performance/memory-management) | "Free memory is wasted memory", the three kinds of memory, CPU and GPU sharing RAM, zRAM, storage not being used for swap, how the kernel frees memory, the trim message to apps, killing and its order |
| [Overview of memory management](https://developer.android.com/topic/performance/memory-overview) | The per-app heap limit and the function that returns it, cached apps, and how each process's memory is counted |
| [Thermal API](https://developer.android.com/games/optimize/adpf/thermal) | Peak performance for a limited time, the factors that affect heat, and the headroom value |
| [PowerManager](https://developer.android.com/reference/android/os/PowerManager) | Thermal status levels 0 to 6, and their Android versions |
| [Optimize network access](https://developer.android.com/develop/connectivity/network-ops/network-access-optimization) | The radio as a major battery drain, its states, the 3G example, batching and prefetching |
| [ApplicationExitInfo](https://developer.android.com/reference/android/app/ApplicationExitInfo) | The low-memory exit reason, and that not all devices support it |
| [ActivityManager](https://developer.android.com/reference/android/app/ActivityManager) | Historical exit reasons since Android 11, and the heap limit |
| [Thermal HAL: TemperatureThreshold.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/thermal/aidl/android/hardware/thermal/TemperatureThreshold.aidl) | A thermal threshold per level, and the value meaning a threshold isn't set |
| [Camera HAL3: requests](https://source.android.com/docs/core/camera/camera3_requests_hal) | The ISP |

**Linux:**

| Source | What it was used for |
| --- | --- |
| [Capacity Aware Scheduling](https://docs.kernel.org/scheduler/sched-capacity.html) | CPU capacity and its formula, and the difference between big and small cores |
| [CPU capacity binding](https://www.kernel.org/doc/Documentation/devicetree/bindings/cpu/cpu-capacity.txt) | The most powerful core gets 1024 |
| [Energy Aware Scheduling](https://docs.kernel.org/scheduler/sched-energy.html) | The kernel estimating energy on chips with different kinds of cores |

**Apple:**

| Source | What it was used for |
| --- | --- |
| [iPhone 17 Tech Specs](https://www.apple.com/iphone-17/specs/) | The SoC, and the CPU, GPU and Neural Engine cores |
| [ProcessInfo.ThermalState](https://developer.apple.com/documentation/foundation/processinfo/thermalstate-swift.enum) | The four states, and what to do in each |
| [thermalStateDidChangeNotification](https://developer.apple.com/documentation/foundation/processinfo/thermalstatedidchangenotification) | The notification when the thermal state changes |
| [isLowPowerModeEnabled](https://developer.apple.com/documentation/foundation/processinfo/islowpowermodeenabled) | What Low Power Mode reduces, and the notification when it changes |
| [Responding to memory warnings](https://developer.apple.com/documentation/uikit/responding-to-memory-warnings) | The system terminating suspended apps first, then memory warnings and how they arrive |
| [Identifying high-memory use with jetsam event reports](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports) | Jetsam and its report |
| [Tuning your code's performance for Apple silicon](https://developer.apple.com/documentation/apple-silicon/tuning-your-code-s-performance-for-apple-silicon) | Priority affecting the core, and background work on the lower-performance cores |

**Flutter:**

| Source | What it was used for |
| --- | --- |
| [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview) | A Flutter app looking like any native app to the OS |
| [didHaveMemoryPressure](https://api.flutter.dev/flutter/widgets/WidgetsBindingObserver/didHaveMemoryPressure.html) | The memory warning in Dart |

**Numbers from a real phone** (core capacity, RAM, zRAM, and thermal thresholds): from the [lab](../../labs/01-why-mobile-is-different/README.en.md), on an Android 15 phone with a MediaTek SoC, on 2026-12-14.

## What's next

1. **If you haven't done the lab yet:** [Try it yourself 1](../../labs/01-why-mobile-is-different/README.en.md).
2. **Next chapter:** Chapter 2. What does the operating system do? It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).

---

Last reviewed: 2026-12-14
