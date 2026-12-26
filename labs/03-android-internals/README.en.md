> Egyptian Arabic version: [README.md](README.md)

# Try it yourself 3: Watch Android boot

> **Chapter:** [3. Android internals](../../chapters/01-the-device/03-android-internals.en.md)

**What you'll do:** On a real Android phone, you'll walk through the boot order from the chapter: the Verified Boot state and the slot, the kernel modules, the first process, Zygote and the processes forked from it, the names SELinux gives each process, and the Mainline modules.

**Every command only reads.** No command changes anything on the phone, and nothing gets installed on it.

**The rule here:** Same as the earlier labs. Before you run a command, you'll understand it piece by piece. Before you read the output, you'll know what it should look like.

## What you need

The same things as [lab 1](../01-why-mobile-is-different/README.en.md): a real Android phone, Developer options, USB or wireless debugging, and adb on your computer. If this is your first time typing commands, read the "What are these commands anyway?" part there first.

**What about the emulator?** Most commands work on it, but its kernel modules and vendor process names are built for the emulator, not for a real phone.

### Every command we'll use

| Command | Where you type it | What it does | You'll meet it in |
| --- | --- | --- | --- |
| `adb devices` | Computer | Lists connected devices | Step 0 |
| `adb shell` | Computer | Takes you inside the phone | Step 0 |
| `getprop` | Phone | Reads a system property | Step 1 |
| `lsmod` | Phone | Lists the kernel modules that are loaded | Step 2 |
| `wc -l` | Phone | Counts lines | Steps 2 and 7 |
| `ls` | Phone | Lists the files in a folder | Step 2 |
| `head` | Phone | Keeps only the first few lines | Steps 2, 5 and 6 |
| `ps` | Phone | Lists running processes | Steps 3 to 6 |
| `grep` | Phone | Keeps only the lines containing what you're looking for | Most steps |
| `getenforce` | Phone | Tells you which mode SELinux is in | Step 6 |
| `id` | Phone | Tells you who you are | Step 6 |
| `pm` | Phone | The package manager: lists what's installed | Step 7 |
| `exit` | Phone | Takes you out of the phone | Last step |

The pipe, and the vertical bar that means "or" inside quotes, were explained in lab 1. The grep option that matches a whole word only was explained in lab 2.

## Step 0: Get inside the phone

**What you'll do:** Make sure the computer sees the phone, and go inside it. Same as step 0 in lab 1.

**The command (on the computer):**

```bash
adb devices
adb shell
```

**What you'll see:** The first command lists the phone, with this word next to it:

`device`

The second takes you inside the phone, and from here on every command runs inside the phone.

**If you have more than one device connected,** like an emulator running next to the phone, the second command prints an error ending in:

`more than one device/emulator`

Then tell adb which device you want:

```bash
adb -s <serial> shell
```

Replace the part between the angle brackets with the name in the first column next to your phone, in the output of the first command.

## Step 1: Boot

**What you'll do:** See your phone's Verified Boot state, and which slot it booted from.

**The command (inside the phone):**

```sh
getprop ro.boot.verifiedbootstate
getprop ro.boot.slot_suffix
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `getprop` | Reads a system property, as in the earlier labs |
| `ro.boot.verifiedbootstate` | The Verified Boot state |
| `ro.boot.slot_suffix` | The slot the phone booted from |

**Why do they start like that?** The chapter said the bootloader passes the boot state to the OS in a parameter. Those parameters start with:

`androidboot.`

And the documentation says properties starting with:

`ro.boot.`

are filled in from those parameters. So these are things the bootloader told the OS while it booted, and you're reading them.

**What you'll see:** Two lines: a color word, then an underscore and a letter.

**What I got on my phone:**

```text
green
_a
```

**What it means:**

| Line | Meaning |
| --- | --- |
| `green` | The bootloader is locked, with the original key. That's the first row of the color table in the chapter |
| `_a` | The phone booted from slot A |

If you get an OTA update, the phone installs it to the other slot while you keep using it, and boots from that slot after the restart. So if you run the command again after the update, the second line will be:

`_b`

## Step 2: The kernel and vendor modules

**What you'll do:** See the drivers the kernel loaded while running, and count them.

**The command (inside the phone):**

```sh
lsmod | head -5
lsmod | wc -l
ls /vendor/lib/modules | grep -c "\.ko$"
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `lsmod` | Lists the modules the kernel loaded, their sizes, and what depends on them |
| `head -5` | Only the first 5 lines |
| `wc -l` | Counts lines |
| `ls /vendor/lib/modules` | The files in the vendor modules folder |
| `grep -c` | Counts matching lines, as in lab 2 |
| `\.ko$` | A name ending in a dot followed by those two letters, which is the module file extension. The sign at the end means "end of line" |

**Why count only files ending like that?** Because the folder also has a few files that aren't modules, like a list of the modules to load.

**What you'll see:** 5 lines, the first one being the column headers. Then two numbers.

**What I got on my phone:**

```text
Module                  Size  Used by
wlan_drv_gen4m_6789  3563520  0 
wmt_chrdev_wifi        61440  1 wlan_drv_gen4m_6789
gps_pwr                20480  2 
gps_drv_stp           131072  2 
```

```text
444
246
```

**What it means:**

| Column | Meaning |
| --- | --- |
| `Module` | The module's name |
| `Size` | Its size |
| `Used by` | A counter of how many times the module is in use, followed by the names of the modules that depend on it, if any |

The first two modules are for Wi-Fi, as their names show. Look at the end of the first name:

`6789`

That's the chip number we saw in lab 1. And the second line says this driver depends on the module on that line.

The chapter said the generic kernel has no chip-specific code. So all these drivers are loaded once the kernel is running, as separate modules.

**And the two numbers:**

- **444 lines,** the first being the header line. So the kernel has 443 modules loaded.
- **Only 246 modules** in the vendor modules folder. So some modules were loaded from other places. The chapter said modules needed early in boot live on a separate partition that's loaded early.

## Step 3: The first process

**What you'll do:** See process number 1.

**The command (inside the phone):**

```sh
ps -o PID,PPID,USER,NAME -p 1
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `ps -o ...` | Show only these columns |
| `PID` | The process ID |
| `PPID` | The parent process ID, meaning the process that started it |
| `USER` | The user it runs as |
| `NAME` | Its name |
| `-p 1` | Only the process with ID 1 |

**What you'll see:** A header line, and one line under it.

**What I got on my phone:**

```text
  PID  PPID USER         NAME                       
    1     0 root         init
```

**What it means:**

- **Process 1 is called init.** It's the first process, as the chapter said.
- **Its parent is zero.** No process started it. The kernel did.
- **It runs as root.** But you'll see in step 6 that this doesn't mean it can do anything it wants.

## Step 4: Zygote and system_server

**What you'll do:** See who started Zygote, and who started system_server. Then read Zygote's line in the init file yourself.

**The command (inside the phone):**

```sh
ps -A -o PID,PPID,USER,NAME | grep -wE "zygote64|system_server"
grep "^service" /system/etc/init/hw/init.zygote64.rc
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `ps -A` | All processes |
| `grep -wE "zygote64\|system_server"` | Only processes named exactly one of these two |
| `grep "^service" ...` | This time grep reads a file directly, not the output of a command before it |
| `^service` | Only lines starting with this word |
| `/system/etc/init/hw/init.zygote64.rc` | The init file that holds Zygote |

**What you'll see:** Two lines for the two processes. Then a long line from the file.

**What I got on my phone:**

```text
 1224     1 root         zygote64
 2238  1224 system       system_server
```

```text
service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote --start-system-server --socket-name=zygote
```

**What it means:**

| Process | Its ID | Its parent | Meaning |
| --- | --- | --- | --- |
| `zygote64` | 1224 | 1 | init started Zygote |
| `system_server` | 2238 | 1224 | system_server is forked from Zygote |

And system_server is the same process we saw in lab 2, with the same ID, hosting the services.

The line from the file is the same documentation example shown in the chapter, and it contains:

`--start-system-server`

Meaning "and start system_server". So the file itself says what we saw in the numbers.

At the end there's a part that isn't in the documentation example, giving a name to Zygote's socket. A socket is one of the ways processes talk to each other, and it has a place in chapter 28.

## Step 5: Apps

**What you'll do:** Confirm that apps are forked from Zygote.

**The command (inside the phone):**

```sh
ps -A -o PID,PPID,USER,NAME | grep "u0_a" | head -5
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `grep "u0_a"` | Processes whose user is an app, as in lab 2 |
| `head -5` | Only the first 5 |

**What you'll see:** 5 lines, one per app.

**What I got on my phone:**

```text
 2398  1224 u0_a231      com.google.android.adservices.api
 2781  1224 u0_a221      com.coloros.assistantscreen
 2825  1224 u0_a183      com.android.systemui
 3145  1224 u0_a180      com.android.launcher
 3470  1224 u0_a244      com.google.android.ext.services
```

**What it means:** Look at the second column. All five have parent 1224, which is Zygote's ID from the last step. So they're all forked from it.

Among them is this line:

`com.android.launcher`

Its name says it's the launcher, meaning the home screen. So even the home screen is an app, forked from Zygote like any other app.

## Step 6: SELinux

**What you'll do:** See which mode SELinux is in, the badge each process carries, and where that badge comes from.

**The command (inside the phone):**

```sh
getenforce
id -Z
ps -A -o LABEL,USER,NAME | grep -wE "init|zygote64|system_server|cameraserver|camerahalserver"
ps -A -o LABEL,USER,NAME | grep untrusted_app | grep "com.google" | head -3
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `getenforce` | Tells you the mode: enforcing or permissive |
| `id -Z` | The context of the shell you're in |
| `LABEL` | A new process column: each process's context |
| The third line | Processes from the last two chapters |
| `grep untrusted_app` | In the fourth line: regular apps only |
| `grep "com.google"` | And of those, only Google's apps, to keep the list short |

**What you'll see:** A word, then the shell's context, then a line per process, and finally 3 apps.

**What I got on my phone:**

```text
Enforcing
u:r:shell:s0
```

```text
u:r:init:s0                    root         init
u:r:zygote:s0                  root         zygote64
u:r:cameraserver:s0            cameraserver cameraserver
u:r:mtk_hal_camera:s0          cameraserver camerahalserver
u:r:system_server:s0           system       system_server
```

```text
u:r:untrusted_app:s0:c135,c256,c512,c768 u0_a135 com.google.android.webview:webview_service
u:r:untrusted_app:s0:c136,c256,c512,c768 u0_a136 com.google.android.gm
u:r:untrusted_app:s0:c226,c256,c512,c768 u0_a226 com.google.android.inputmethod.latin
```

**What it means:**

**The phone is in enforcing mode.** Anything not allowed gets blocked. The chapter said this is required on any phone that's sold.

**You have a badge too.** The shell's domain is:

`shell`

So even the commands you type are seen by SELinux, and it decides what you can do.

**Each process has its own domain.** Look at the third part of each context:

| Process | Domain |
| --- | --- |
| init | `init` |
| Zygote | `zygote` |
| The camera service | `cameraserver` |
| The camera HAL | `mtk_hal_camera` |
| system_server | `system_server` |

init and Zygote both run as root, but each has its own domain, and each domain has its own rules. That's what the chapter meant by SELinux locking down even root.

The camera HAL and the camera service run as the same user, as we saw in lab 2. But each has a different domain. Same user, two different badges.

**Regular apps** have this domain:

`untrusted_app`

That's the same domain as the documentation example in the chapter. The categories at the end of the context differ from app to app. The chapter said they keep each app's data apart from the others.

### Where does that domain come from?

The documentation says SELinux policy has been split since Android 8: one part on the system partition and one on the vendor partition, with the vendor writing its own part. Let's look for where the two camera domains are defined in each part.

**The command (inside the phone):**

```sh
grep -l "(type cameraserver)" /system/etc/selinux/plat_sepolicy.cil /vendor/etc/selinux/vendor_sepolicy.cil
grep -l "(type mtk_hal_camera)" /system/etc/selinux/plat_sepolicy.cil /vendor/etc/selinux/vendor_sepolicy.cil
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `grep -l` | Instead of printing the lines, prints the name of the file it found the text in |
| `(type ...)` | How a type is defined in these files |
| `/system/etc/selinux/plat_sepolicy.cil` | The policy file on the system partition |
| `/vendor/etc/selinux/vendor_sepolicy.cil` | The policy file on the vendor partition |

**What you'll see:** One line from each command, naming the file that holds the definition.

**What I got on my phone:**

```text
/system/etc/selinux/plat_sepolicy.cil
/vendor/etc/selinux/vendor_sepolicy.cil
```

**What it means:** The camera service's domain is defined in the system part, so it comes from Android itself. The camera HAL's domain is defined only in the vendor part. So the vendor created the domain for its own HAL.

## Step 7: Mainline

**What you'll do:** Count the Mainline modules in APEX format on your phone, and see the version of two of them.

**The command (inside the phone):**

```sh
pm list packages --apex-only | wc -l
pm list packages --apex-only --show-versioncode | grep -E "art|tzdata"
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `pm list packages` | Lists installed packages |
| `--apex-only` | APEX only |
| `wc -l` | Counts them |
| `--show-versioncode` | And shows the version code next to each one |
| `grep -E "art\|tzdata"` | The ART module, and the time zone data module |

**Why not just look in the APEX folder?** Because the shell isn't allowed to list it, and you'd get:

`Permission denied`

**What you'll see:** A number, then two lines. Each line has a module name and its version code.

**What I got on my phone:**

```text
35
```

```text
package:com.google.android.tzdata6 versionCode:372038420
package:com.google.android.art versionCode:372042720
```

**What it means:**

- **35 APEX modules** on my phone.
- **The time zone data module:**

  `com.google.android.tzdata6`

  The documentation gives exactly this name for Android 15, and says the name differs from one Android release to another.

- **The ART module:**

  `com.google.android.art`

  So the runtime your apps run on is a package, with a version code like any package.

These modules update through Google Play, without an OTA. You can see when they were last updated in Settings, as the chapter described.

## Exit

**The command (inside the phone):**

```sh
exit
```

**What happens:** You leave the phone and return to your computer's terminal.

## What about iOS?

This lab is Android only. iOS internals are the subject of [chapter 4](../../chapters/01-the-device/04-ios-internals.en.md), which has [its own lab](../04-ios-internals/README.en.md).

## What you should take away

- The bootloader tells the OS the boot state and the slot, and you can read both.
- The chip's drivers are separate modules, loaded once the kernel is running.
- init is process 1, and the kernel started it.
- Zygote is forked from init, and system_server, the apps and the home screen are all forked from Zygote.
- Every process has an SELinux domain, even your shell, and even processes running as root. And the vendor creates domains for its own components.
- ART and the time zone data are modules with version codes, and they update without an OTA.

## Where this came from

| Source | What we took from it |
| --- | --- |
| [adb](https://developer.android.com/tools/adb) | Getting inside the phone, the error when more than one device is connected, and picking the device |
| [Boot flow](https://source.android.com/docs/security/features/verifiedboot/boot-flow) | The Verified Boot state parameter, and what each color means |
| [Implement A/B updates](https://source.android.com/docs/core/ota/ab/ab_implement) | The slot parameter |
| [Implement bootconfig](https://source.android.com/docs/core/architecture/bootloader/implementing-bootconfig) | Properties starting that way are filled in from the bootloader's parameters |
| [A/B system updates](https://source.android.com/docs/core/ota/ab) | Updates are installed to the other slot |
| [lsmod.c](https://android.googlesource.com/platform/external/toybox/+/refs/heads/main/toys/other/lsmod.c) | What the modules command does, and the counter in the third column |
| [GKI project](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) | The generic kernel has no chip code |
| [Kernel modules](https://source.android.com/docs/core/architecture/kernel/modules) | Modules needed early live on a separate partition |
| [Kernel module support](https://source.android.com/docs/core/architecture/kernel/kernel-module-support) | The vendor modules folder, and the module file extension |
| [ps.c](https://android.googlesource.com/platform/external/toybox/+/refs/heads/main/toys/posix/ps.c) | The meaning of the process columns, including the parent ID and the context |
| [Optimize boot times](https://source.android.com/docs/core/perf/boot-times) | The Zygote line example |
| [Overview of memory management](https://developer.android.com/topic/performance/memory-overview) | Apps are forked from Zygote |
| [getenforce.c](https://android.googlesource.com/platform/external/toybox/+/refs/heads/main/toys/android/getenforce.c) | The SELinux mode command |
| [id.c](https://android.googlesource.com/platform/external/toybox/+/refs/heads/main/toys/posix/id.c) | The option that prints only the context |
| [Validate SELinux](https://source.android.com/docs/security/features/selinux/validate) | Permissive mode isn't allowed on phones that are sold |
| [SELinux concepts](https://source.android.com/docs/security/features/selinux/concepts) | The context format, the regular app domain, and the categories |
| [Build SELinux policy](https://source.android.com/docs/security/features/selinux/build) | Policy split between system and vendor since Android 8, with the vendor writing its own part |
| [CIL type statements](https://github.com/SELinuxProject/selinux/blob/main/secilc/docs/cil_type_statements.md) | How a type is defined in the policy files |
| [PackageManagerShellCommand.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/pm/PackageManagerShellCommand.java) | The option that lists only APEX, and the option that shows the version code |
| [Mainline](https://source.android.com/docs/core/ota/modular-system) | ART and time zone data are modules, updated through Google Play |
| [APEX](https://source.android.com/docs/core/ota/apex) | The APEX folder |
| [Time Zone Data](https://source.android.com/docs/core/ota/modular-system/timezone) | The time zone module's name for each Android release |
| [Check & update your Android version](https://support.google.com/android/answer/7680439) | Where the Google Play system update lives in Settings |

## What's next

- **Done with the lab?** Go on to [chapter 4. iOS internals](../../chapters/01-the-device/04-ios-internals.en.md)
- **Something unclear?** Go back to [the chapter](../../chapters/01-the-device/03-android-internals.en.md).

---

Last tested: 2026-12-23, on an Android 15 phone with a MediaTek chip.
