> Egyptian Arabic version: [README.md](README.md)

# Try it yourself 2: See the layers for yourself

> **Chapter:** [2. What does the operating system do?](../../chapters/01-the-device/02-what-the-os-does.en.md)

**What you'll do:** On a real Android phone, you'll see the layers from the chapter, bottom to top: the kernel, Binder, the system services and the processes that host them, the HALs, and the sandbox. At the end you'll open the camera and see the processes a photo travels through.

**Every command only reads.** No command changes anything on the phone, and nothing gets installed on it.

**The rule here:** Same as the last lab. Before you run a command, you'll understand it piece by piece. Before you read the output, you'll know what it should look like.

## What you need

The same things as [the last lab](../01-why-mobile-is-different/README.en.md): a real Android phone, Developer options, USB or wireless debugging, and adb on your computer. If this is your first time typing commands, read the "What are these commands anyway?" part there first.

**What about the emulator?** The commands work on it, but its HALs are built for the emulator, not by a real vendor. And in step 7, the camera app may not stay connected to the camera.

### Every command we'll use

| Command | Where you type it | What it does | You'll meet it in |
| --- | --- | --- | --- |
| `adb devices` | Computer | Lists connected phones | Step 0 |
| `adb shell` | Computer | Takes you inside the phone | Step 0 |
| `uname` | Phone | Shows information about the kernel | Step 1 |
| `ls` | Phone | Lists the files in a folder | Steps 2 and 6 |
| `service` | Phone | Asks the service manager which services are registered with it | Steps 3 and 5 |
| `head` | Phone | Keeps only the first few lines | Steps 3 and 6 |
| `getprop` | Phone | Reads a system property | Step 1 |
| `sed` | Phone | Prints only certain lines | Step 7 |
| `dumpsys` | Phone | Prints a report from a service, or the ID of the process hosting it | Steps 4 and 7 |
| `ps` | Phone | Lists running processes | Steps 4, 5, 6 and 7 |
| `id` | Phone | Tells you which user you're running as | Step 6 |
| `grep` | Phone | Keeps only the lines containing what you're looking for | Most steps |
| `exit` | Phone | Takes you out of the phone | Last step |

The pipe, and the vertical bar that means "or" inside quotes, were both explained in the last lab.

## Step 0: Get inside the phone

**What you'll do:** Make sure the computer sees the phone, and go inside it. Same as step 0 in the last lab.

**The command (on the computer):**

```bash
adb devices
adb shell
```

**What you'll see:** The first command lists the phone, with this word next to it:

`device`

The second prints nothing. The line you type on changes to one coming from the phone, and from here on every command runs inside the phone.

## Step 1: The kernel

**What you'll do:** Find out the name of the kernel running on your phone, and which Android release it was built for. Then compare it with the Android version on the phone.

**The command (inside the phone):**

```sh
uname -r
getprop ro.build.version.release
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `uname` | Shows information about the kernel |
| `-r` | Only the kernel release |
| `getprop` | Reads a system property, like in the last lab |
| `ro.build.version.release` | The Android version on the phone |

**What you'll see:** Two lines. The first is long: three numbers separated by dots, then a dash, the word android stuck to a number, and then more numbers and letters. The second is the Android version number.

**What my phone printed:**

```text
5.10.236-android12-9-o-gf1436a4cfcc8
15
```

**What it means:** The GKI documentation splits the first line like this:

| Piece | Meaning |
| --- | --- |
| `5.10.236` | The Linux version the kernel is based on |
| `android12` | The Android release this kernel was built for |
| `9` | Goes up if the stable interface between the generic core and the vendor modules changes. If it changes, older vendor modules don't work with it |
| `o-gf1436a4cfcc8` | The documentation says it's ignored, and it can contain a build number and a git commit hash |

The documentation says this is exactly the value `uname` returns, and that two kernels with the same release name must be byte-for-byte identical.

**Look at the two lines together.** My phone runs Android 15, and its kernel was built for Android 12. That isn't a mistake. The documentation says each Android release works with kernels from earlier releases, and that Android 15 in particular supports kernels from:

`android12-5.10`

up to:

`android15-6.6`

So the OS on top can be several releases newer than the kernel underneath. That's one of the benefits of separating Google's code from the vendor's, from level 4 of the chapter.

## Step 2: Binder

**What you'll do:** See the device nodes for the three Binder domains from the chapter.

**The command (inside the phone):**

```sh
ls -l /dev/binder /dev/hwbinder /dev/vndbinder
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `ls` | Lists files |
| `-l` | With details: the file type, who can use it, and who owns it |
| `/dev/...` | The three files we're asking about |

**What you'll see:** One line per file.

**What my phone printed:**

```text
lrwxrwxrwx 1 root root 20 2026-11-13 08:16 /dev/binder -> /dev/binderfs/binder
lrwxrwxrwx 1 root root 22 2026-11-13 08:16 /dev/hwbinder -> /dev/binderfs/hwbinder
lrwxrwxrwx 1 root root 23 2026-11-13 08:16 /dev/vndbinder -> /dev/binderfs/vndbinder
```

**What it means:**

| What to look for | Meaning |
| --- | --- |
| `l` at the start of the line | This file is a link, a shortcut pointing to another file |
| `->` | Followed by the file it points to |
| `/dev/binderfs/` | A place just for Binder. The kernel documentation says it lets the kernel add and remove Binder devices while it's running |

So all three files exist, and all three point to the real Binder devices. Each one is for:

| Device node | Who talks to whom |
| --- | --- |
| `/dev/binder` | Apps and the framework |
| `/dev/hwbinder` | The framework and vendor code, for older HALs |
| `/dev/vndbinder` | Vendor code with itself. Deprecated as of Android 11 |

The documentation says each of these has its own device node **and its own service manager**, and that you can only reach a service manager through the device node it belongs to.

## Step 3: System services

**What you'll do:** Count the system services registered on your phone, and look for four of them by name.

**The command (inside the phone):**

```sh
service list | head -1
service list | grep -E "[[:space:]](activity|window|package|media\.camera):"
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `service list` | Asks the service manager for every service registered with it. The first line has the count, then one line per service |
| `head -1` | Keeps only the first line, the one with the count |
| `grep -E "..."` | Keeps only the lines for the four services we're looking for |

And the part inside the quotes on the second line means:

| Piece | Meaning |
| --- | --- |
| `[[:space:]]` | A space, so the name has to start a word rather than sit in the middle of one |
| `(activity\|window\|package\|media\.camera)` | One of these four names |
| `\.` | A real dot. Without the backslash, a dot means "any character" |
| `:` | Followed immediately by a colon |

**What you'll see:** A line with the count, then 4 lines. Each line has a number, the service name, and the name of its interface in square brackets.

**What my phone printed:**

```text
Found 390 services:
```

```text
13	activity: [android.app.IActivityManager]
173	media.camera: [android.hardware.ICameraService]
253	package: [android.content.pm.IPackageManager]
389	window: [android.view.IWindowManager]
```

**What it means:** My phone has 390 services registered with the service manager. The number at the start of each line is just the service's position in the list.

| Service | Interface | Interface name in plain words |
| --- | --- | --- |
| `activity` | `android.app.IActivityManager` | Activity manager |
| `window` | `android.view.IWindowManager` | Window manager |
| `package` | `android.content.pm.IPackageManager` | Package manager, meaning apps |
| `media.camera` | `android.hardware.ICameraService` | The camera service |

The first three get their own chapters later. Look at the last line. The interface is called:

`ICameraService`

That's the same interface from step 3 of the camera walkthrough in the chapter, the one the framework uses to talk to the camera service.

## Step 4: Where do these services run?

**What you'll do:** Find out which process each of the four services runs in.

**The command (inside the phone):**

```sh
for s in activity window package media.camera; do echo "$s $(dumpsys --pid $s)"; done
ps -A -o PID,USER,NAME | grep -wE "system_server|cameraserver|servicemanager"
```

**Before you run it, the first line:**

| Piece | Meaning |
| --- | --- |
| `for s in ...; do ...; done` | A loop over the four names, like the cores loop in the last lab |
| `dumpsys --pid $s` | Instead of the report, prints only the ID of the process hosting this service |
| `echo "$s ..."` | Prints the service name, with the number next to it |

**The second line:**

| Piece | Meaning |
| --- | --- |
| `ps` | Lists processes |
| `-A` | All of them, not just yours |
| `-o PID,USER,NAME` | Show only these three columns: the process ID, the user it runs as, and its name |
| `grep -wE "..."` | Keeps the processes named one of these three |
| `-w` | The name has to be a whole word, not part of a longer name |

**What you'll see:** 4 lines, each with a service name and a number. Then one line for each of the three processes, with its ID, its user, and its name.

**What my phone printed:**

```text
activity 2238
window 2238
package 2238
media.camera 1640
```

```text
  561 system       servicemanager
 1640 cameraserver cameraserver
 1741 cameraserver camerahalserver
 2238 system       system_server
```

**What it means:**

- **The first three services have the same number, 2238.** So all three run inside one process:

  `system_server`

  That's the process the chapter gave as an example of system services. Its user is:

  `system`

- **The camera service has a different number, 1640.** So it runs in its own process:

  `cameraserver`

  With its own user, too, of the same name. That's the process the chapter said was split out on its own in Android 7.

- **The first line** is the service manager. The documentation says that since Android 8, it's used only by the framework and apps, meaning it belongs to the first of the three Binder domains from step 2. Every service from step 3 is registered with it.

- **And there's an extra line:**

  `camerahalserver`

  Its name isn't one of the three we're looking for, but it showed up because its user is the same as the camera service's, and the filter searches the whole line. Its name says it's the camera HAL server. We'll come back to it in step 7.

## Step 5: HALs

**What you'll do:** See the HALs registered on your phone the new way, and look for the vibrator HAL from the chapter, and the camera HAL. Then look at the other service managers.

**The command (inside the phone):**

```sh
service list | grep -cE "[[:space:]]android\.hardware\."
service list | grep -E "[[:space:]]android\.hardware\.(vibrator|camera)"
ps -A -o PID,USER,NAME | grep -wE "hwservicemanager|vndservicemanager"
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `[[:space:]]android\.hardware\.` | A service whose name starts with these two words, which is how HAL names start |
| `-c` | Counts the lines instead of showing them |
| `(vibrator\|camera)` | On the second line: the vibrator HAL, or the camera HAL |
| The third line | The same process command as step 4, looking for two other processes |

**What you'll see:** A number, then the lines for the HALs it found. If the phone doesn't have one of the two as a new-style HAL, there won't be a line for it. At the end, two lines, one per process.

**What my phone printed:**

```text
15
```

```text
39	android.hardware.vibrator.IVibrator/default: []
40	android.hardware.vibrator.IVibratorManager/default: []
```

```text
  564 system       hwservicemanager
  565 system       vndservicemanager
```

**What it means:**

**15 HALs are registered the new way,** with the same service manager as in step 4.

**The vibrator HAL is there,** with exactly the name from the chapter:

`android.hardware.vibrator.IVibrator/default`

The square brackets are empty because the command couldn't reach the HAL itself to ask for its interface, so it printed only the name.

**And the camera HAL isn't there.** Even though the phone has a camera, and the camera service is running. So the camera HAL on this phone is registered somewhere else, which is what the third line shows you.

**There are three service managers, not one.** The documentation says each of the three Binder domains from step 2 has its own service manager:

| Process | Its Binder | Who registers with it |
| --- | --- | --- |
| `servicemanager` | `/dev/binder` | System services, and new-style HALs |
| `hwservicemanager` | `/dev/hwbinder` | Old-style HALs |
| `vndservicemanager` | `/dev/vndbinder` | Vendor services talking to each other |

So the camera HAL on my phone is old-style, and registered with the second one. The chapter said new-style camera HALs came with Android 13. That fits what we saw in step 1: the OS is Android 15, but the parts underneath are older.

## Step 6: The sandbox

**What you'll do:** See that every app runs as its own user, and that even you, inside the shell, are in a sandbox.

**The command (inside the phone):**

```sh
id
ps -A -o UID,USER,NAME | grep "u0_a" | head -5
ls /data/data
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `id` | Tells you which user your shell is running as |
| `ps -A -o UID,USER,NAME` | Every process: the user ID, the user name, and the process name |
| `grep "u0_a"` | Keeps the processes whose user starts with these letters, which are the apps |
| `head -5` | Only the first 5 |
| `ls /data/data` | Tries to list the folder that holds the apps' data folders |

**What you'll see:** A long line from the first command, 5 lines from the second, and a message from the third.

**What my phone printed:**

```text
uid=2000(shell) gid=2000(shell) groups=2000(shell),1004(input),1007(log),1011(adb),1015(sdcard_rw),1028(sdcard_r),1078(ext_data_rw),1079(ext_obb_rw),3001(net_bt_admin),3002(net_bt),3003(inet),3006(net_bw_stats),3009(readproc),3011(uhid),3012(readtracefs) context=u:r:shell:s0
```

```text
10183 u0_a183      com.android.systemui
10180 u0_a180      com.android.launcher
10244 u0_a244      com.google.android.ext.services
11076 u0_a1076     com.spotify.music
10388 u0_a388      com.oplus.mediacontroller
```

```text
ls: /data/data: Permission denied
```

**What it means:**

**The shell itself has a user.** The start of the first line:

`uid=2000(shell)`

You're running as a user called shell, with the number 2000. That number is fixed in Android, reserved for adb. The rest of the line lists the groups this user belongs to, and we don't need them now.

**Every app has a user.** Each line from the second command is an app, and each one has its own user ID. The name is built from the number like this:

| Piece | Meaning |
| --- | --- |
| `u0` | Phone user number 0, the first user created on the phone. If you add another user on the same phone, its apps get a different number in place of the 0 |
| `a` | An app |
| The number after it | The user ID minus 10000, because app IDs on Android start at 10000 |

That's exactly what's in the first column. So for example:

`u0_a183`

has the ID 10183. And the number can go past a thousand, like:

`u0_a1076`

with the ID 11076. That's the number the chapter said the kernel uses to build the sandbox.

Look at the first line. Its name says it's the System UI, which the chapter said shows the camera icon. It's an app too, with its own user like any other.

**And you're locked in too.** The third command printed:

`Permission denied`

That means "not allowed", like we saw at the end of the last lab. That's the folder holding the apps' files, and the documentation says no other app can reach each app's files there. Even you, inside the phone with commands, aren't allowed by the kernel to see the names of those folders. It's the same thing that happens when an app tries to read another app's files.

## Step 7: The camera

**What you'll do:** Open the camera, see the processes the chapter said a photo goes through, and watch the camera service see the app.

**First, by hand:** Open the camera app on the phone and leave it open. Look at the status bar: you'll see the icon the chapter said the system shows since Android 12.

**The command (inside the phone):**

```sh
ps -A -o USER,PID,NAME | grep camera
dumpsys media.camera | grep -E "CONNECT|DISCONNECT" | sed -n 1p
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `ps ... \| grep camera` | Every process with "camera" anywhere in its line |
| `dumpsys media.camera` | The camera service's report. That's the name you saw in step 3 |
| `grep -E "CONNECT\|DISCONNECT"` | Keeps the lines where an app connected to the camera or disconnected from it |
| `sed -n 1p` | Only the first line, meaning the last thing that happened, because the log starts with the most recent |

**Why not head, like in the earlier steps?** Because head quits after the first line, so the report finds nobody reading from it and prints an error ending in:

`Broken pipe`

sed, on the other hand, reads the whole report and prints only the first line.

**What you'll see:** A few lines with the camera processes. Then one line from the camera service's log, with a time, connect or disconnect, the app's package name and its process ID.

**What my phone printed:**

```text
cameraserver  1640 cameraserver
cameraserver  1741 camerahalserver
u0_a129      14881 com.oplus.camera
```

```text
  12-16 21:30:11 : CONNECT device 0 client for package com.oplus.camera (PID 14881)
```

**What it means:**

**Three processes, with three different IDs:**

| Process | Its user | Who it is in the chapter |
| --- | --- | --- |
| `com.oplus.camera` | `u0_a129` | The app. Here it's the manufacturer's camera app, running as an ordinary app user like any app in step 6 |
| `cameraserver` | `cameraserver` | The camera service, which we saw in step 4 |
| `camerahalserver` | `cameraserver` | The camera HAL |

That's the same picture as in the chapter: the photo goes through the app, the camera service, and the HAL, and then the kernel. The app itself never touched the camera.

The name of the HAL process differs from phone to phone, because the vendor makes it. On the emulator, for example, it was called:

`android.hardware.camera.provider@2.7-service-google`

**And the camera service sees the app.** The second line says the camera app connected to camera 0, and gives its process ID: 14881. That's the same number from the first command.

**Try it yourself:** Close the camera app and run both commands again.

**What my phone printed:**

```text
cameraserver  1640 cameraserver
cameraserver  1741 camerahalserver
u0_a129      14881 com.oplus.camera
```

```text
  12-16 21:32:04 : DISCONNECT device 0 client for package com.oplus.camera (PID 14881)
```

**What it means:**

- **The log now starts with a disconnect line,** for the same app and the same process ID. So the app let go of the camera, and the camera service knows.
- **But the app's process is still there,** with the same ID, 14881. So you closed the camera, but the system is still keeping the app in memory. That's what we saw in the kill order in the last lab: apps in the background stay in memory, and the system kills them when it needs to.

## Exit

**The command (inside the phone):**

```sh
exit
```

**What happens:** You leave the phone and go back to your computer's terminal.

## What about iOS?

This lab **hasn't been done on iOS yet**, because the equivalent there needs a Mac and Xcode. What you can see without code:

- **The permission:** Open Settings, then "Privacy & Security", then Camera. Apple says you'll find the apps that requested the camera, and you can turn access on or off for any of them. That's the permission from the chapter.
- **The indicator:** Open the camera and look at the top of the screen. Apple says that whenever an app uses the camera, a green indicator appears.

## What you should come away with

- The kernel on your phone has a name that tells you which Linux it's based on and which Android it was built for. It can be older than the Android on the phone.
- Many services share one process, while the camera service has a process and a user of its own.
- HALs are registered by name, like services. Some are new-style and some old-style, and each style has its own service manager.
- Every app has its own user, and even you, from the shell, can't open the apps' files.
- A photo goes through your app, the camera service, and the HAL, and you saw them for yourself.

## Sources

| Source | What it was used for |
| --- | --- |
| [adb](https://developer.android.com/tools/adb) | Getting inside the phone |
| [GKI versioning](https://source.android.com/docs/core/architecture/kernel/gki-versioning) | The parts of the kernel release, it being what `uname` returns, and the same name meaning the same binary |
| [Android common kernels](https://source.android.com/docs/core/architecture/kernel/android-common) | The number after the Android release, older vendor modules not working if it changes, and the kernels each Android release supports |
| [Build.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/os/Build.java) | The Android version being read from the property we read |
| [ls](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/ls.html) | The first character on the line meaning the file is a link |
| [binderfs](https://docs.kernel.org/admin-guide/binderfs.html) | The place just for Binder devices |
| [Use binder IPC](https://source.android.com/docs/core/architecture/hidl/binder-ipc) | The three Binder domains, each with its own service manager, the service manager being framework- and app-only since Android 8, and the vendor service manager |
| [ListCommand.cpp](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/cmds/lshal/ListCommand.cpp) | Old-style HALs registering with the other service manager |
| [service.cpp](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/cmds/service/service.cpp) | The service command asking the service manager, and the shape of its output |
| [dumpsys.cpp](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/cmds/dumpsys/dumpsys.cpp) | The option that prints the process ID instead of the report |
| [ps.c](https://android.googlesource.com/platform/external/toybox/+/refs/heads/main/toys/posix/ps.c) | The meaning of the process columns |
| [Architecture overview](https://source.android.com/docs/core/architecture) | System services, and the example |
| [Camera](https://source.android.com/docs/core/camera) | The interface the framework uses to talk to the camera service |
| [Camera versioning](https://source.android.com/docs/core/camera/versioning) | The camera service split out in Android 7, and the HAL in its own process since Android 8 |
| [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals) | The service manager, and the vibrator HAL's name |
| [android_filesystem_config.h](https://android.googlesource.com/platform/system/core/+/refs/heads/main/libcutils/include/private/android_filesystem_config.h) | The shell user's ID, the camera service's ID, and app IDs starting at 10000 |
| [grp_pwd.cpp](https://android.googlesource.com/platform/bionic/+/refs/heads/main/libc/bionic/grp_pwd.cpp) | How app user names are built from the number |
| [Application sandbox](https://source.android.com/docs/security/app-sandbox) | An ID per app, which the kernel uses to build the sandbox |
| [Supporting multiple users](https://source.android.com/docs/devices/admin/multi-user) | The first user created on the phone |
| [Test multiple users](https://source.android.com/docs/devices/admin/multi-user-testing) | That user's ID being 0 |
| [Device Explorer](https://developer.android.com/studio/debug/device-file-explorer) | The folder holding the apps' files |
| [App-specific storage](https://developer.android.com/training/data-storage/app-specific) | No other app can reach an app's files |
| [Privacy indicators](https://source.android.com/docs/core/permissions/privacy-indicators) | The icon that shows up with the camera |
| [Control access to hardware features on iPhone](https://support.apple.com/guide/iphone/control-access-to-hardware-features-iph168c4bbd5/ios) | Where the permission lives in iOS Settings, and the green indicator |

## What's next

- **Done with the lab?** Go to chapter 3. Android from the inside. It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).
- **Something unclear?** Go back to [the chapter](../../chapters/01-the-device/02-what-the-os-does.en.md).

---

Last tested: 2026-12-16, on an Android 15 phone with a MediaTek chip.
