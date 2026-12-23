> Egyptian Arabic version: [03-android-internals.md](03-android-internals.md)

# 3. Android internals

**Where you are:** Part 1 "What kind of device is a phone?", chapter 3 of 52. All chapters are in the [curriculum](../../CURRICULUM.en.md).

**In short:** When the phone boots, each piece checks that the next one is intact before running it, all the way up to the kernel. The kernel starts the first process, called init. Init starts the daemons and a process called Zygote. Zygote prepares the code every app needs once, and from then on every app that opens is a copy of it. On top of all that, a security layer locks down every process, even root. And the OS itself updates without bricking the phone, with some parts of it updated through Google Play.

**Read first:** [Chapter 1](01-why-mobile-is-different.en.md), [Chapter 2](02-what-the-os-does.en.md).

## Level 1: The idea

Picture a big pizza place opening in the morning.

- **Before anything else,** security checks that the locks are intact and nobody tampered with the door overnight. If something was tampered with, the place doesn't open.
- **Then the manager arrives** and turns everything on in order: the power, the fridges, the oven, the register.
- **The chef makes one big batch of dough in the morning,** with everything that goes into every pizza. When an order comes in, he cuts a piece of the ready dough instead of kneading from scratch.
- **Every employee carries a badge** listing exactly which rooms they can enter. Any room not on the badge is locked to them. Even the manager.
- **And when they renovate the kitchen,** they build a second kitchen next to it while the old one keeps working. Once the new one is done, they move over. If the new one turns out to have a problem, they go back to the old one.

On the phone:

| At the pizza place | On the phone |
| --- | --- |
| Security checking the locks | Verified Boot: each piece checks the next before running it |
| The manager turning everything on in order | init: the first process, which starts everything else |
| The ready dough | Zygote: every app starts as a copy of it |
| The badge listing the allowed rooms | SELinux |
| The second kitchen | The update installs onto a second copy of the OS while the old one keeps running |

```mermaid
flowchart TD
    A["The hardware checks the bootloader"] --> B["The bootloader checks the kernel and starts it"]
    B --> C["The kernel starts<br>init"]
    C --> D["init starts the daemons"]
    C --> E["init starts<br>Zygote"]
    E --> F["Zygote creates<br>system_server"]
    E --> G["and Zygote creates every app"]
```

So the phone doesn't come up all at once. It comes up piece by piece, and each piece has a job.

## Level 2: How it works

### How does the phone boot?

**1. Checking the OS is intact.** The program that starts the OS is called the bootloader. Before it runs, something protected inside the hardware checks that it's intact. And it in turn checks the kernel before starting it. The documentation says each stage verifies the integrity and authenticity of the next stage before handing over execution. This is called Verified Boot. Details below.

**2. The kernel.** It starts, sets up the hardware, and then starts init.

**3. init.** This is the first process in user space, and you'll see its process ID in the lab. The documentation describes it as "the bridge from the kernel till the framework is established". It reads files listing everything that has to run, and starts it all in order. If one of them stops, it can start it again.

**4. Daemons.** init starts many programs that run in the background with no UI. Each of these is a daemon. For example, the daemon that keeps the logs, and the daemon that reads battery information from the kernel.

**5. Zygote.** init starts a process called Zygote. The word means the first cell, the one a whole organism grows from. Zygote does two things:

- **It prepares the shared parts once.** The documentation says it starts when the system boots and loads common framework code and resources.
- **And it makes copies of itself.** One of those copies is the process holding the system services.

**6. System services.** That process is called:

`system_server`

In the [chapter 2 lab](../../labs/02-what-the-os-does/README.en.md) we saw the activity, window and package services inside it.

**7. Apps.** For any app that opens, the documentation says its process is forked from Zygote. The home screen is an app too, and you'll see it in the lab.

### How does Zygote make copies?

The way a process makes a copy of itself is called a fork. The Unix specification says the new process is an exact copy of the calling process, except for a few details such as its process ID.

So when you open an app:

1. The system forks Zygote.
2. The new process starts with everything Zygote already prepared.
3. Then it loads your app's own code and runs it.

```mermaid
flowchart TD
    Z["Zygote<br>framework code already loaded"] -- "fork" --> S["system_server"]
    Z -- "fork" --> A["App 1"]
    Z -- "fork" --> B["App 2"]
    Z -- "fork" --> C["The home screen"]
```

This wins two things:

- **Apps start faster.** The documentation says this saves each app from having to do that setup on its own.
- **RAM is saved.** The documentation says most of the RAM holding framework code and resources ends up shared across all app processes. That's the shared memory from [chapter 1](01-why-mobile-is-different.en.md).

### SELinux: the badge every process carries

In [chapter 2](02-what-the-os-does.en.md) we saw the sandbox: every app has its own user, and the kernel keeps it out of other apps' files. That whole sandbox is built on users.

Android adds a second layer on top of it, called SELinux. The documentation says two important things about it:

- **It applies to every process,** even those running as root, meaning with full privileges.
- **Anything not explicitly allowed is denied.** It doesn't block certain things and allow the rest. The opposite: it allows certain things and denies everything else.

Every process carries a name in SELinux, like an employee's badge. The rules say exactly what each name is allowed to do. You'll see these names on your phone in the lab.

### Verified Boot: nobody tampered with the OS

The documentation says Verified Boot strives to ensure all executed code comes from a trusted source, usually the device manufacturer. It works as a chain:

```mermaid
flowchart LR
    R["Something protected in the hardware"] -- "checks" --> B["The bootloader"]
    B -- "checks" --> K["The boot partition"]
    K -- "then" --> S["The system and vendor partitions"]
```

A partition is a separate section of storage holding part of the OS. If any piece of the chain turns out to have been changed, the phone doesn't continue booting normally. The details are in level 3.

### How does the OS get updated?

There are two ways:

**1. Updating the whole OS.** This comes from the phone's manufacturer and is called an OTA (over-the-air) update. The documentation says it updates the operating system, the apps that ship with the system, and time zone rules. It doesn't touch apps you installed from Google Play.

Newer phones do it the two-kitchens way: the update installs onto a second copy of the OS while you use the phone normally. When you restart, the phone boots into the new one. If the new one doesn't boot, it goes back to the old one.

**2. Updating parts of the OS on their own.** Since Android 10, some parts of the OS are updated through Google Play, without updating the whole OS. This is called Mainline. Examples include ART itself, the time zone rules, and parts of the media stack.

```mermaid
flowchart TD
    A["The manufacturer"] -- "OTA<br>the whole OS" --> P["The phone"]
    G["Google Play"] -- "Mainline<br>specific parts only" --> P
```

## Level 3: Inside Android and iOS

### Android

#### The kernel and the drivers

The documentation says the Android kernel is based on an upstream Linux Long Term Supported (LTS) kernel. Google combines it with Android-specific patches, and the result is called an Android Common Kernel (ACK). From 5.10 onwards, these are the same generic kernel from [chapter 2](02-what-the-os-does.en.md). And the documentation says this kernel **doesn't contain any SoC-specific or board-specific code**. So where are the chip's drivers?

In separate pieces that the kernel loads while running. Each one is called a vendor module. The documentation says:

| What | Where | Name |
| --- | --- | --- |
| Modules needed early in boot | A vendor partition loaded early | `vendor_boot` |
| Everything else | A folder in the vendor partition | `/vendor/lib/modules` |

And the first stage of init is what loads the modules needed early.

#### init

init runs in two stages:

1. **First stage:** a small program at:

   `/init`

   It sets up the basics and loads the vendor modules needed early.

2. **Second stage:** it runs the real init from here:

   `/system/bin/init`

   This is what carries the boot the rest of the way.

init works from files written in its own language. These files end in:

`.rc`

The most important one, which init reads first, is:

`/system/etc/init/hw/init.rc`

After it, init reads every file in folders like these:

| Folder | What's in it |
| --- | --- |
| `/system/etc/init/` | Core system items |
| `/vendor/etc/init/` | Items from the chip vendor |
| `/odm/etc/init/` | Items from the phone manufacturer |

The documentation says this language has 5 kinds of statements. The two most important:

| Kind | Meaning |
| --- | --- |
| Action | A named group of commands that runs when something specific happens |
| Service | A program init starts, and can start again if it stops |

Zygote itself is a service in one of these files. This is the example from the documentation:

```text
service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote --start-system-server
```

| Piece | Meaning |
| --- | --- |
| `service zygote` | A service named zygote |
| `/system/bin/app_process64` | The program that runs |
| `--zygote` | "Run as Zygote" |
| `--start-system-server` | "And start the system server" |

So Zygote is what creates the process holding the system services, and it says so right in this line. You'll see it for yourself in the lab.

#### Daemons and native libraries

The documentation says this layer contains daemons such as:

| Daemon | What it does |
| --- | --- |
| `init` | Starts everything else |
| `logd` | Keeps the logs of the system and apps |
| `healthd` | Reads battery information from the kernel |
| `storaged` | Retrieves storage information and provides it to the framework |

And underneath all native code on Android is a library called Bionic. Its documentation says it is Android's C library, math library, and dynamic linker. So any C or C++ code on Android goes through it.

#### ART

The documentation says ART is the managed runtime used by apps and some system services. It runs code in a format called DEX, which is what the build tools turn your code into when you build the app.

| Since Android | What happened |
| --- | --- |
| Before 5.0 | The runtime was called Dalvik |
| 5.0 | ART became the runtime, and each app gets its own instance of ART inside its process |
| 7 | ART started mixing three approaches: compiling code before it runs, compiling it while it runs, and interpreting it. The before-time compilation is guided by the parts of the app that actually get used |
| 12 | ART became a Mainline module, so it's updated through Google Play |
| 14 | Compiling app code on the device is handled by a service that's part of ART |

All the details are in chapter 14.

#### Zygote from the inside

Zygote has a list of classes it initializes as soon as it starts. The documentation says this saves each app from initializing them on its own, so apps start faster and share pages in memory. That list lives in the Android source here:

`frameworks/base/config/preloaded-classes`

#### system_server

The documentation says this process contains multiple code files, including the services one:

`services.jar`

It holds many of the services we discussed in [chapter 2](02-what-the-os-does.en.md), like the ones we saw in its lab. And because it's forked from Zygote, it runs on ART like any app.

#### SELinux from the inside

**How it evolved:**

| Since Android | State |
| --- | --- |
| 4.3 | SELinux is present, but only logs violations without blocking them |
| 4.4 | It blocks in a small number of critical processes, Zygote among them |
| 5.0 | It blocks everywhere, in more than 60 domains |
| 9 | Each app gets its own SELinux sandbox, for apps targeting Android 9 or later |

**The two modes:**

| Mode | Meaning |
| --- | --- |
| Enforcing | Violations are blocked, and logged |
| Permissive | Violations are only logged, not blocked |

The documentation says permissive mode isn't supported on production devices, and compatibility tests confirm that enforcing mode is on.

**The name each process carries.** It's called a security context. It looks like this; this is the documentation's example for an app:

`u:r:untrusted_app:s0:c15,c256,c513,c768`

| Piece | Meaning |
| --- | --- |
| `u` | The user. Android doesn't use it, and the only user defined is this one |
| `r` | The role. This one is for processes; files get object_r |
| `untrusted_app` | The type, which is the part that matters. For a process, the type is called its domain. This is the domain for ordinary apps |
| `s0` | A sensitivity level. Android doesn't use it, so it's always this |
| `c15,c256,...` | Categories. Since Android 12, they separate each app's data from other apps, and each user's data on the phone from other users |

A rule reads like: "this domain is allowed to do this to that". Anything without a rule is denied.

**When something gets blocked:** the documentation says the process gets an "operation not permitted" error. The violation is logged, and the log line contains:

`avc:`

#### Verified Boot from the inside

**How it evolved:**

| Since Android | What happened |
| --- | --- |
| 4.4 | Verified Boot was added, along with a kernel feature called dm-verity |
| 7.0 | It started strictly preventing compromised devices from booting |
| 8.0 | A new version called AVB, or Verified Boot 2.0 |

**dm-verity.** Large partitions like the system partition aren't all checked at once while you boot. The documentation says their verification is a continuous process, happening as data is read. The kernel does this with:

`dm-verity`

The documentation says:

- Every block of the partition (typically 4 KB) has a hash, a fingerprint of its data.
- Each block is verified individually, and only when it's accessed.
- If the fingerprint doesn't match, the read fails with an error saying the block can't be read.

**Going back to an old version.** Someone could try installing an old Android version with a known vulnerability. So the phone records the latest installed version in tamper-evident storage, and refuses to boot anything older. This is called rollback protection.

**Locked and unlocked bootloader:**

| State | Meaning |
| --- | --- |
| Locked | You can't flash new software to the phone, and it boots only if the OS is properly signed |
| Unlocked | You can modify the software, and the phone boots even if the OS isn't properly signed |

The documentation says every change between the two states wipes the data on the phone, after asking you.

**The colors.** The bootloader passes the boot state to the OS in a parameter called:

`androidboot.verifiedbootstate`

| Value | Meaning |
| --- | --- |
| `green` | The bootloader is locked, with the original key |
| `yellow` | The bootloader is locked, but with a key the user set |
| `orange` | The bootloader is unlocked |

If the bootloader is unlocked, the phone shows a warning screen before booting. If it finds no valid OS at all, it shows a red screen and doesn't boot. You'll see your phone's state in the lab.

#### Updates from the inside

**OTA with two copies.** This approach is called A/B updates. The documentation says:

- There are two copies of the partitions, each called a slot: A and B.
- The update installs onto the other slot while the phone is running, without interrupting the user.
- The only downtime is the reboot.
- If the phone doesn't boot into the new one, the bootloader falls back to the old one and the phone stays usable.

```mermaid
flowchart LR
    A["Slot A<br>running now"] -.- B["Slot B<br>the update installs here"]
    B -- "restart" --> C{"Booted?"}
    C -- "yes" --> D["Carry on with B"]
    C -- "no" --> A
```

But two copies took twice the storage. So a leaner approach came along, called Virtual A/B. The documentation says:

- It keeps two copies only of the partitions the bootloader needs to boot.
- For the rest, the changes are written to a temporary snapshot, then merged into the original after the phone boots successfully.
- It's required on phones launching with Android 11 or later that ship with Google services.
- Since Android 12, that snapshot can be compressed.

And updating the old way, without two copies, has been deprecated as of Android 15, according to the documentation.

**Mainline.** The documentation says:

- It started in Android 10.
- Modules are updated through "Google Play system updates", or through the manufacturer's OTA.
- Each module installs or rolls back all at once.
- Modules come in two formats: an ordinary app package, or a new format called APEX.

The documentation says modules in the ordinary app format can't be used early in boot. APEX packages can contain things like the runtime, HALs, and native services.

APEX packages that ship with the phone live here:

`/system/apex`

If an update arrives, it's stored in data and takes effect after a restart. Either way, the system finds the module here:

`/apex/<module_name>`

Some modules, and the Android version they became updatable in:

| Module | Format | Since Android |
| --- | --- | --- |
| ART | APEX | 12 |
| Time zone data | APEX | 10 |
| Media | APEX | 10 |
| DNS resolver | APEX | 10 |
| Wi-Fi | APEX | 11 |
| adb itself | APEX | 11 |
| Bluetooth | APEX | 13 |

You can see the date of your phone's last update in Settings: "About phone", then "Android version", where you'll find "Google Play system update". The names may differ a little between manufacturers.

### iOS

This chapter is about Android. iOS internals are in chapter 4. But in [chapter 2](02-what-the-os-does.en.md) we saw that Apple has two of the same ideas:

| Idea | Android | iOS |
| --- | --- | --- |
| Each boot stage checks the next | Verified Boot | Each step checks that the next is signed by Apple |
| Every app is locked in | A user per app, with SELinux on top | A sandbox per app |

### And where does Flutter fit?

The Flutter documentation says:

- On Android, Flutter runs inside an ordinary Activity.
- To the OS, a Flutter app is packaged the same way as any native app.
- When it starts, it loads the Flutter libraries and initializes the Dart runtime.

So a Flutter app is a process forked from Zygote like any app, with ART inside it. On top of that, Flutter runs its own engine, which the documentation says is mostly written in C++. The documentation also says a Flutter release build is compiled directly to machine code. The details are in chapter 14.

## Level 4: The hidden stuff

**The system services themselves are forked from Zygote.** The line in Zygote's file says so itself. So the process that manages every app is a copy of the same dough.

**Root isn't all-powerful.** Lots of people think root can do anything. But the documentation says SELinux applies to every process, even those running as root. So even root carries a badge, and some rooms are locked to it.

**What kills apps when memory runs low has moved.** In [chapter 1](01-why-mobile-is-different.en.md) we said the system kills apps when RAM runs low. The documentation says this used to happen inside the kernel. As of kernel 4.12 it was removed from Linux, and a daemon now does it:

`lmkd`

**The phone doesn't check the whole OS while booting.** dm-verity checks each block only when it's read. So a corrupt block in a file nobody opens won't show up. And if a corrupt file is read, the read fails right then.

**The runtime your app runs on can change without an OS update.** Since Android 12, ART is a Mainline module. So it can be updated through Google Play on a phone that never got an OTA.

**Time zones aren't code, they're data.** And governments change them. Egypt, for example, brought back daylight saving time in 2023, and the global time zone database shipped that change in a release called:

`2023a`

on March 22, 2023. Daylight saving was due to start on the last Friday of April. So phones had about a month for the update to reach them. That's why Android made time zone data its own Mainline module.

**The documentation disagrees on when Virtual A/B started.** One page says Android 10, two say Android 11. What's certain is that it became required on phones launching with Android 11.

**Unlocking the bootloader wipes the phone.** The documentation says every change between locked and unlocked wipes the data, after the phone asks you. So anyone who wants to unlock the bootloader to try something needs a backup first.

## Level 5: Problems that show up after the app ships

### 1. "My native code gets a permission error on certain phones"

**How it shows up:** A native library, or code that reads a system file, worked on an older Android. On a newer one, it fails with a permission error.

**Why it happens:** SELinux blocked it. The rules get stricter with each release, as the table above shows. And the documentation says a violation shows up as an "operation not permitted" error for the process.

**How to find it:** Search the logs for:

`avc:`

You'll find a line saying what was blocked, and from what.

**How to fix it:** You can't change SELinux rules on users' phones. The fix is to use the public API that gives the same information, instead of reading system files yourself.

### 2. "The app's behavior changed, and nobody updated anything"

**How it shows up:** A new problem appears for some users. Your app's version is the same, and so is the Android version.

**Why it happens:** A Mainline module was updated through Google Play, such as ART, media, or the DNS resolver.

**How to find it:** Ask the user for the date of their "Google Play system update" from Settings, and compare the phones that have the problem with the ones that don't.

**How to fix it:** If your app relies on behavior that isn't documented, that's what breaks first. Rely only on what's documented.

### 3. "The time in the app is an hour off for some users"

**How it shows up:** Appointments, or scheduled notifications, come out an hour late or early after a country changes its daylight saving time.

**Why it happens:** The time zone rules on the phone are out of date. This happens if the change was announced late, or the phone didn't get the update.

**How to find it:** The problem is limited to one country, and starts the day the clocks change.

**How to fix it:** For times that have to be exact, compute them on the server and send them to the phone as universal time. If the server's time and the phone's time differ for a user, that's a sign their data is out of date.

## Level 6: Team lead decisions

These decisions are my opinion, based on the information above. They're not rules from the documentation.

1. **Don't rely on anything inside the OS that isn't documented.** With Mainline, parts of the OS update every few weeks without anyone noticing. What's in the documentation is the only promise you have.
2. **Decide what your app does on a phone with an unlocked bootloader.** If your app handles money or sensitive data, there's no guarantee the OS on that phone is intact. This decision has to be made early, not after the first incident.
3. **Compute important times on the server.** The phone shows the time to the user, but anything tied to money or important appointments should be computed by the server.

## Common mistakes

- **Wrong:** "An app starts from scratch when I open it."
  **Right:** An app starts as a copy of Zygote, with the framework code already loaded.
- **Wrong:** "Root can do anything."
  **Right:** SELinux applies to root too.
- **Wrong:** "The OS only gets updated when the manufacturer sends an update."
  **Right:** Since Android 10, parts of the OS are updated through Google Play.
- **Wrong:** "The system services are part of the kernel."
  **Right:** They're an ordinary process in user space, forked from Zygote.
- **Wrong:** "The phone checks the whole OS as soon as it boots."
  **Right:** The bootloader checks the essentials, and the rest is checked piece by piece as it's read.

## Try it yourself

In [this chapter's lab](../../labs/03-android-internals/README.en.md) you'll see on your own phone: the first process, Zygote and the processes forked from it, the names SELinux gives each process, the Verified Boot state, the slot the phone booted from, and the Mainline modules.

## Interview questions

**1. What happens from the moment you press the power button until the home screen appears?**

Something protected in the hardware checks the bootloader. The bootloader checks the kernel and starts it. The kernel starts init, the first process. init reads files telling it what to start, so it starts the daemons and Zygote. Zygote loads the framework code and forks the system server. After that, every app, the home screen included, is forked from Zygote.

**2. Why does Android fork apps from Zygote instead of starting each one from scratch?**

Zygote loads the framework code and shared classes once. So every app starts with them ready, and opens faster. And the RAM holding them is shared across all apps, instead of each app getting its own copy.

**3. Android's sandbox is built on a user per app. Why does it also need SELinux?**

SELinux is a second layer on top of users. It applies to every process, even those running as root, and anything not explicitly allowed is denied. Since Android 9, each app gets its own SELinux sandbox.

**4. How does the phone make sure an OS update won't brick it?**

With two slots. The update installs onto the other slot while the phone is running. After the restart, if the phone doesn't boot into the new one, the bootloader goes back to the old one. Virtual A/B does the same thing, but keeps full copies only of the partitions needed to boot, so it saves space.

**5. An app started behaving differently for some users, even though neither its version nor the Android version changed. What could the cause be?**

A Mainline module was updated through Google Play, such as ART, media, or the DNS resolver. These modules update without a full OS update.

## Sources

**Android:**

| Source | What it was used for |
| --- | --- |
| [Verified Boot](https://source.android.com/docs/security/features/verifiedboot) | The chain of trust from the hardware to the bootloader to the partitions, each stage checking the next, code from a trusted source, Android 4.4 and 7.0, and rollback protection |
| [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot/avb) | Verified Boot 2.0 since Android 8.0 |
| [Verifying boot](https://source.android.com/docs/security/features/verifiedboot/verified-boot) | Continuous verification of large partitions as they're read, and recording the latest version in tamper-evident storage |
| [dm-verity](https://source.android.com/docs/security/features/verifiedboot/dm-verity) | A hash per block, verification on access, and the error when a block is corrupt |
| [Boot flow](https://source.android.com/docs/security/features/verifiedboot/boot-flow) | The boot state colors, the parameter the bootloader passes them in, and the warning screens |
| [Device state](https://source.android.com/docs/security/features/verifiedboot/device-state) | Locked and unlocked bootloaders, and the wipe when the state changes |
| [Init README](https://android.googlesource.com/platform/system/core/+/refs/heads/main/init/README.md) | init's language and statement kinds, services restarting when they stop, the main init file and folders, and the two stages |
| [Optimize boot times](https://source.android.com/docs/core/perf/boot-times) | init as the bridge from the kernel to the framework, and Zygote's line |
| [Architecture overview](https://source.android.com/docs/core/architecture) | The daemons in the native layer, and system services |
| [Logcat](https://developer.android.com/tools/logcat) | The daemon that keeps the logs |
| [Health 2.1](https://source.android.com/docs/core/perf/health/implementation-2-1) | The daemon that reads battery information from the kernel |
| [Health](https://source.android.com/docs/core/perf/health) | The daemon that retrieves storage information |
| [Overview of memory management](https://developer.android.com/topic/performance/memory-overview) | Zygote starting at boot and loading framework code, every app being forked from it, and the shared RAM |
| [fork](https://pubs.opengroup.org/onlinepubs/9699919799/functions/fork.html) | The new process being a copy of the old one |
| [Configure ART](https://source.android.com/docs/core/runtime/configure) | The list of classes Zygote preloads and where it lives, the mixed approach since Android 7, and the ART service since Android 14 |
| [Boot image profiles](https://source.android.com/docs/core/runtime/boot-image-profiles) | The system server containing several code files, including the services one |
| [Android runtime](https://source.android.com/docs/core/runtime) | ART for apps and some system services, and the code format |
| [Platform architecture](https://developer.android.com/guide/platform) | ART since Android 5.0 with an instance per app, and Dalvik before it |
| [Bionic README](https://android.googlesource.com/platform/bionic/+/refs/heads/main/README.md) | What Bionic is and what's in it |
| [Kernel overview](https://source.android.com/docs/core/architecture/kernel) | The kernel being based on an LTS kernel, Google's patches, and modules |
| [GKI project](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) | The generic kernel containing no SoC- or board-specific code |
| [Kernel modules](https://source.android.com/docs/core/architecture/kernel/modules) | Vendor modules, where they live, and the ones needed early |
| [Kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support) | The modules folder, and the first stage of init loading them |
| [lmkd](https://source.android.com/docs/core/perf/lmkd) | Killing apps moved from the kernel to a daemon |
| [SELinux](https://source.android.com/docs/security/features/selinux) | Applying to every process even root, default deny, the two modes, and the versions from 4.3 to 5.0 |
| [SELinux concepts](https://source.android.com/docs/security/features/selinux/concepts) | The shape of a context and each part, the domain, categories since Android 12, and the permission error |
| [Validate SELinux](https://source.android.com/docs/security/features/selinux/validate) | Permissive not supported on production devices, and the violation keyword in the logs |
| [Application sandbox](https://source.android.com/docs/security/app-sandbox) | A per-app SELinux sandbox since Android 9 |
| [OTA updates](https://source.android.com/docs/core/ota) | What an OTA does and doesn't update, and the old way being deprecated as of Android 15 |
| [A/B system updates](https://source.android.com/docs/core/ota/ab) | The two slots, updating while the phone runs, and falling back to the old one |
| [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab) | Two copies only of boot partitions, merging after boot, required since Android 11, and compression since Android 12 |
| [Mainline](https://source.android.com/docs/core/ota/modular-system) | Mainline since Android 10, updates through Google Play, the two formats, and the module table |
| [APEX](https://source.android.com/docs/core/ota/apex) | APEX since Android 10, where it lives, updates taking effect after a restart, and why not an ordinary app |
| [Time Zone Data](https://source.android.com/docs/core/ota/modular-system/timezone) | Time zone data changing often, and becoming a module in Android 10 |
| [Check & update your Android version](https://support.google.com/android/answer/7680439) | Where to find the Google Play system update in Settings |

**Time zones:**

| Source | What it was used for |
| --- | --- |
| [tzdb NEWS](https://data.iana.org/time-zones/tzdb/NEWS) | Egypt bringing back daylight saving time in release 2023a on March 22, 2023, starting the last Friday of April |

**Flutter:**

| Source | What it was used for |
| --- | --- |
| [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview) | Flutter inside an Activity, packaged like any app, loading its libraries and the Dart runtime, the engine in C++, and release builds compiled to machine code |

## What's next

1. **If you haven't done the lab yet:** [Try it yourself 3](../../labs/03-android-internals/README.en.md).
2. **Next chapter:** Chapter 4. iOS internals. It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).

---

Last reviewed: 2026-12-19
