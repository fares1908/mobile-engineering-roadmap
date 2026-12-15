> Egyptian Arabic version: [README.md](README.md)

# Try it yourself 1: See your phone's limits for yourself

> **Chapter:** [1. Why is a phone different from a computer?](../../chapters/01-the-device/01-why-mobile-is-different.en.md)

**What you'll do:** Read from a real Android phone: the SoC, the cores, RAM, zRAM, the order apps get killed in, heat, and the battery.

**Every command only reads.** Nothing changes anything on the phone, and nothing gets installed on it.

**The rule here:** before you run any command, you'll understand it piece by piece. And before you read the output, you'll know what it should look like. Don't memorize a command you don't understand.

## What you need

| Item | Why |
| --- | --- |
| A real Android phone | The emulator will run the commands, but its core, thermal and battery numbers aren't those of a phone |
| Developer options enabled on the phone | That's where you turn on the connection to the computer |
| USB debugging | One of these two is enough |
| or Wireless debugging | Needs Android 11 or later |
| adb on the computer | It's what you'll talk to the phone with, explained below |
| Android SDK Platform-Tools | The package adb comes in. Download it from Google, as described in [its documentation](https://developer.android.com/tools/adb) |

## What are these commands, anyway?

What you'll type here **isn't code in a programming language**: not Kotlin, Swift or Dart. These are **commands**: short lines you type to talk to the operating system directly, without screens or buttons.

You type them in a window where you talk to the computer with the keyboard instead of clicking with the mouse. That window is the terminal:

| Your computer | Open this | Or this |
| --- | --- | --- |
| Windows | PowerShell | Command Prompt |
| macOS or Linux | Terminal | |

### The program that talks to the phone

The program is called `adb`, short for Android Debug Bridge: the bridge between your computer and Android. Its documentation describes it as a command-line tool that lets you communicate with a device. It has 3 parts:

| Part | Where | What it does |
| --- | --- | --- |
| client | On the computer | What you type commands into |
| server | Also on the computer | Runs in the background and passes messages between the client and the phone |
| `adbd` (the daemon) | On the phone | A background program with no UI that runs the commands |

```mermaid
flowchart LR
    A["You type in the terminal"] --> B["adb<br>on the computer"]
    B -- "cable or Wi-Fi" --> C["adbd<br>on the phone"]
    C --> D["The command runs on the phone"]
```

### Two kinds of commands

| Kind | Example | Where you type it |
| --- | --- | --- |
| Commands starting with `adb` | `adb devices` | In the computer's terminal |
| Everything else | `getprop` | Inside the phone |

So how do you get inside the phone? You type this on the computer:

`adb shell`

It opens a shell on the phone: a terminal, but inside the phone itself. From then on, anything you type runs on the phone, not the computer. The documentation says Android includes most of the common Unix command-line tools.

### Every command we'll use

| Command | Typed where | What it does | You'll meet it in |
| --- | --- | --- | --- |
| `adb devices` | Computer | Lists connected phones | Step 0 |
| `adb shell` | Computer | Takes you inside the phone | Step 0 |
| `getprop` | Phone | Reads a system property | Step 1 |
| `for ... do ... done` | Phone | A loop that repeats the same command over many things | Step 2 |
| `echo` | Phone | Prints text | Step 2 |
| `cat` | Phone | Shows what's in a file | Step 2 |
| `dumpsys` | Phone | Prints a report about one of the system services | Steps 3 to 6 |
| `\|` | Phone | The pipe: takes the output of the command before it and feeds it to the command after it | Steps 3 to 6 |
| `grep` | Phone | Keeps only the lines that contain what you're searching for | Steps 3 to 6 |
| `sed` | Phone | Cuts out a piece of text between two lines | Step 4 |
| `exit` | Phone | Leaves the phone and takes you back to the computer | Last step |

The letters after a dash are called options, and they change how a tool behaves. You'll meet these, and each one is explained in its step:

- `-E`
- `-A 6`
- `-n`

## Step 0: Check the phone is connected, and go inside it

**What you'll do:** Make sure the computer can see the phone.

**The command (on the computer):**

```bash
adb devices
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `adb` | The program |
| `devices` | "List the connected devices" |

**What you should see:** A header line, then one line per connected device: the device name, and its state next to it. For example:

```text
List of devices attached
<phone name>	device
```

**What it means:**

| State | Meaning |
| --- | --- |
| `device` | The phone is connected to the server |
| `offline` | Not connected, or not responding |

**Then go inside the phone (on the computer):**

```bash
adb shell
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `shell` | "Open a shell inside the phone" |

**What you should see:** No text. The line you type on changes to a different prompt that comes from the phone and waits for a command.

**From here on, every command is typed inside the phone**, not on the computer. That's why they work the same whether your computer runs Windows, macOS or Linux.

## Step 1: The SoC

**What you'll do:** Find the name of the SoC in your phone.

**What's an SoC again?** A single chip containing the CPU, the GPU and other specialized processors. Instead of every part being separate like in a computer, they're all combined into one chip. The details are in level 2 of the chapter.

**The command (inside the phone):**

```sh
getprop ro.soc.manufacturer
getprop ro.soc.model
```

**Before you run it:**

| Piece | Meaning |
| --- | --- |
| `getprop` | Reads a system property. You write the property's name after it |
| `ro.soc.manufacturer` | The name of the company that made the SoC |
| `ro.soc.model` | The name of the SoC itself |

**What you should see:** Two lines: the company name, and the SoC name under it.

**On my phone:**

```text
Mediatek
MT6789
```

**What it means:** The SoC is from MediaTek, and its name is on the second line. If you want the same two values from code, they're here, since Android 12:

`Build.SOC_MANUFACTURER`

`Build.SOC_MODEL`

## Step 2: The cores

**What you'll do:** See how powerful each core is, and its maximum frequency.

**The command (inside the phone):**

```sh
for c in /sys/devices/system/cpu/cpu[0-9]*; do echo "${c##*/} $(cat $c/cpu_capacity) $(cat $c/cpufreq/cpuinfo_max_freq)"; done
```

**Before you run it, piece by piece:**

| Piece | Meaning |
| --- | --- |
| `/sys` | A special folder where the kernel exposes hardware information as files. Each core has a folder inside it |
| `for` | A loop: repeats the same command over many things |
| `c` | A name holding the folder whose turn it is in each round. You can pick any name |
| `in /sys/devices/system/cpu/cpu[0-9]*` | What we loop over: every folder named "cpu" followed by a number |
| `do ... ; done` | Whatever is between them repeats every round |
| `echo "..."` | Prints a line |
| `${c##*/}` | Takes the last part of the folder name, so just the core name without the full path |
| `$(cat $c/cpu_capacity)` | Reads the capacity file and puts its contents in that spot in the line |
| `$(cat $c/cpufreq/cpuinfo_max_freq)` | The same, but for the max frequency file |

**What you should see:** One line per core, with 3 things in order: the core name, its capacity, and its max frequency.

**Output:**

```text
cpu0 348 2000000
cpu1 348 2000000
cpu2 348 2000000
cpu3 348 2000000
cpu4 348 2000000
cpu5 348 2000000
cpu6 1024 2200000
cpu7 1024 2200000
```

**What it means:**

| Column | Meaning |
| --- | --- |
| First | The core name |
| Second | The core's capacity in the kernel. The most powerful core gets 1024, and the rest are relative to it |
| Third | The core's max frequency in kHz. So 2000000 = 2.0 GHz |

On this phone: 6 efficiency cores and 2 performance cores. The frequency difference is only 10%, but an efficiency core's capacity is about a third of a performance core's. The reason is explained in level 4 of the chapter.

## Step 3: RAM and zRAM

**What you'll do:** See total RAM, how much is truly free, and how much zRAM is holding.

**The command (inside the phone):**

```sh
dumpsys meminfo | grep -E "Total RAM|Free RAM|Used RAM|ZRAM"
```

**Before you run it, piece by piece:**

| Piece | Meaning |
| --- | --- |
| `dumpsys meminfo` | The memory service report. Very long, and lists every running app |
| `\|` | The pipe: takes that whole report and feeds it to the next command |
| `grep -E "..."` | Keeps only the lines containing any of the four phrases |
| `-E` | Makes the tool treat the vertical bar inside the quotes as "or" |

**Watch out:** the vertical bar outside the quotes is the pipe. The one inside the quotes means "or". Same character, two different meanings.

**What you should see:** 4 lines: total RAM, free, used, and zRAM. All numbers are in kilobytes, which is what the K next to each number means.

**Output:**

```text
Total RAM: 7,875,748K (status normal)
 Free RAM: 3,401,153K (2,128,149K cached pss + 1,098,696K cached kernel +   174,308K free)
 Used RAM: 6,195,233K (4,488,845K used pss + 1,706,388K kernel)
     ZRAM:   936,636K physical used for 3,058,220K in swap (7,864,316K total swap)
```

**What it means:**

| Look for | Meaning |
| --- | --- |
| `Total RAM` | All the RAM, about 7.5 GB |
| `174,308K free` | Truly free, only about 170 MB. That's "free memory is wasted memory" in front of your eyes |
| `cached pss` | Memory of cached apps, which the system can kill if it needs to. You'll find roughly the same number on the last line of step 4 |
| `pss` | Android's way of counting an app's memory: memory shared between several apps is split among them |
| `ZRAM` | About 2.9 GB of data stored compressed in less than 0.9 GB of RAM |

The free and used lines don't add up to exactly the total. Treat them as a general picture, not numbers to calculate with.

## Step 4: The kill order

**What you'll do:** See how the system groups apps into levels so it knows what to kill first.

**The command (inside the phone):**

```sh
dumpsys meminfo | sed -n "/Total PSS by OOM adjustment/,/Total PSS by category/p" | grep -E "^ {0,6}[0-9,]+K: [A-Z]"
```

**Before you run it, piece by piece:**

| Piece | Meaning |
| --- | --- |
| `dumpsys meminfo` | The same report as step 3 |
| `sed -n "/.../,/.../p"` | Cuts out a piece of the report: from the line with the first phrase to the line with the second |
| `Total PSS by OOM adjustment` | The line the cut starts at |
| `Total PSS by category` | The line the cut stops at |
| `-n` | "Don't print anything except what I tell you to" |
| `p` | At the end, means "print this piece" |
| `grep -E "..."` | Keeps only the level header lines, without the app names listed under each level |

The pattern in quotes in the last piece means:

| Piece | Meaning |
| --- | --- |
| `^` | From the start of the line |
| ` {0,6}` | 0 to 6 spaces only. App names are indented further, so they get dropped |
| `[0-9,]+` | A number, possibly with commas |
| `K: [A-Z]` | Followed by K, a colon and a space, then a capital letter, which is the start of the level name |

**What you should see:** One line per level: the amount of memory in that level, then its name.

**Output:**

```text
    731,587K: Native
    444,170K: System
    608,814K: Persistent
     33,935K: Persistent Service
    286,287K: Foreground
    976,334K: Visible
     36,560K: Perceptible
     50,641K: Perceptible Low
    731,565K: Heavy Weight
    386,599K: Previous
    271,331K: B Services
  2,118,065K: Cached
```

**What it means:** This is process memory, grouped by the levels the system uses to decide what to kill when memory runs low. The order here goes from hardest to kill (first line) to easiest (last line).

Compare it with the kill order in level 3 of the chapter. It's the same idea in reverse, with extra groups. The two most important lines:

| Line | Meaning |
| --- | --- |
| `Previous` | The app that was open before the one in front of you |
| `Cached` | Apps in the background, the first to be killed |

## Step 5: Heat

**What you'll do:** See the current thermal level, each sensor's temperature, and the thresholds the manufacturer set.

**The command (inside the phone):**

```sh
dumpsys thermalservice | grep "Thermal Status"
dumpsys thermalservice | grep -A 6 "Current temperatures from HAL"
dumpsys thermalservice | grep "TemperatureThreshold{mType=3"
```

**Before you run it, piece by piece:**

| Piece | Meaning |
| --- | --- |
| `dumpsys thermalservice` | The thermal service report |
| First line | Keeps only the thermal status line |
| Second line | Gets the current temperatures header and the sensors under it |
| `-A 6` | "Give me this line and the 6 lines after it" |
| Third line | Keeps only the threshold line for the sensor of type 3 |

**What you should see:** 3 things: the thermal status number, then the current temperature of each sensor, then the thresholds for the phone's skin.

**Output:**

```text
Thermal Status: 0
```

```text
Current temperatures from HAL:
	Temperature{mValue=34.723, mType=0, mName=CPU, mStatus=0}
	Temperature{mValue=34.723, mType=1, mName=GPU, mStatus=0}
	Temperature{mValue=24.8, mType=2, mName=BATTERY, mStatus=0}
	Temperature{mValue=27.714, mType=3, mName=SKIN, mStatus=0}
	Temperature{mValue=34.601, mType=9, mName=NPU, mStatus=0}
Current cooling devices from HAL:
```

```text
	TemperatureThreshold{mType=3, mName=SKIN, mHotThrottlingThresholds=[NaN, NaN, NaN, 47.0, 56.0, 58.0, 80.0], mColdThrottlingThresholds=[NaN, NaN, NaN, NaN, NaN, NaN, NaN]}
```

**What it means:**

| Look for | Meaning |
| --- | --- |
| `Thermal Status: 0` | Level 0 in the table in level 3 of the chapter: no throttling |
| `mValue` | The current temperature in °C. The CPU is about 35, the battery 24.8, and the skin about 28 |
| `mName` | The sensor name |
| `mType` | The sensor type as a number. 3 means the outer skin of the phone |
| `mHotThrottlingThresholds` | 7 numbers, one per level from 0 to 6 |
| `NaN` | No threshold set for that level |

So on this phone, when the skin reaches 47 °C it's at level 3 (severe throttling), at 56 level 4, at 58 level 5, and at 80 it has to shut down.

**Try it:** Use the phone for something heavy for a while, like recording video or playing a game, then run the same commands again. The numbers vary from device to device and from one environment to another, so I won't tell you what you'll get.

## Step 6: The battery

**What you'll do:** See the battery's state the way the system sees it.

**The command (inside the phone):**

```sh
dumpsys battery | grep -E "^  (level|status|health|temperature):"
```

**Before you run it, piece by piece:**

| Piece | Meaning |
| --- | --- |
| `dumpsys battery` | The battery service report |
| `grep -E "..."` | Keeps only the lines below |

The pattern in quotes means:

| Piece | Meaning |
| --- | --- |
| `^  ` | The line starts with two spaces |
| `(level\|status\|health\|temperature)` | Followed by one of these four words. The vertical bar here means "or" |
| `:` | And a colon after the word |

**What you should see:** 4 lines: charging status, battery health, charge level, and temperature. All numbers.

**Output:**

```text
  status: 3
  health: 2
  level: 64
  temperature: 248
```

**What it means:**

| Line | Name in the documentation | Meaning |
| --- | --- | --- |
| `level: 64` | | Charge is 64 out of 100 |
| `status: 3` | `BATTERY_STATUS_DISCHARGING` | The battery is draining, not on the charger |
| `health: 2` | `BATTERY_HEALTH_GOOD` | The battery is healthy |
| `temperature: 248` | | The temperature, explained below |

**Why is the temperature 248?** The documentation only says it's an integer, and doesn't give the unit. But at the same moment, the thermal layer in step 5 said the battery was at 24.8 °C. So this number is in tenths of a degree.

**Note:** On my phone, the unfiltered battery report printed an extra section from the manufacturer before the Android section. So if your output looks different, that's normal.

## Exit

**The command (inside the phone):**

```sh
exit
```

**What happens:** You leave the phone and go back to the computer's terminal.

## Files that may be refused

System files vary from device to device, and some can't be read without root (full control over the phone). On my phone, for example, this command:

`cat /proc/swaps`

printed:

`Permission denied`

That's why the lab reads zRAM from the memory report instead.

## What about iOS?

This lab **hasn't been done on iOS yet**, because the equivalent tools there need a Mac and Xcode. What you can see without code: Settings, on the Battery page, which has Low Power Mode. The functions from the chapter will be added here as code once they've been tested on a Mac.

## What you should take away

- Cores aren't all equal, and GHz alone doesn't tell the whole story.
- Truly free RAM is low, and that's normal.
- The system has an order for what gets killed first, and background apps are at the front of the line.
- Thermal limits are set by the manufacturer and differ from device to device.

## Sources

| Source | What it was used for |
| --- | --- |
| [adb](https://developer.android.com/tools/adb) | The client, server and daemon, device states, getting a shell on the phone, wireless debugging since Android 11, and Android including most Unix tools |
| [dumpsys](https://developer.android.com/tools/dumpsys) | The tool printing reports about system services |
| [System properties](https://source.android.com/docs/core/architecture/configuration/add-system-properties) | Reading system properties |
| [sysfs](https://docs.kernel.org/filesystems/sysfs.html) | The special folder exposing kernel data |
| [Build](https://developer.android.com/reference/android/os/Build) | The manufacturer and SoC names from code, since Android 12 |
| [SocProperties.sysprop](https://android.googlesource.com/platform/system/libsysprop/+/refs/heads/main/srcs/android/sysprop/SocProperties.sysprop) | The SoC name in code is read from the same property we read |
| [Capacity Aware Scheduling](https://docs.kernel.org/scheduler/sched-capacity.html) | CPU capacity |
| [CPU capacity binding](https://www.kernel.org/doc/Documentation/devicetree/bindings/cpu/cpu-capacity.txt) | The most powerful core gets 1024 |
| [CPU Performance Scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html) | The max frequency file, in kHz |
| [Overview of memory management](https://developer.android.com/topic/performance/memory-overview) | How an app's memory is counted |
| [Memory allocation among processes](https://developer.android.com/topic/performance/memory-management) | The kill order |
| [PowerManager](https://developer.android.com/reference/android/os/PowerManager) | The thermal status level numbers |
| [Temperature.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/thermal/aidl/android/hardware/thermal/Temperature.aidl) | Temperature in °C |
| [TemperatureType.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/thermal/aidl/android/hardware/thermal/TemperatureType.aidl) | Type 3 means the phone's skin |
| [TemperatureThreshold.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/thermal/aidl/android/hardware/thermal/TemperatureThreshold.aidl) | 7 thresholds per sensor |
| [BatteryManager](https://developer.android.com/reference/android/os/BatteryManager) | What the battery status, health and temperature values mean |

## What's next

- **Done with the lab?** Go on to chapter 2. What does the operating system do? It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).
- **Something unclear?** Go back to [the chapter](../../chapters/01-the-device/01-why-mobile-is-different.en.md).

---

Last tested: 2026-12-14, on an Android 15 phone with a MediaTek SoC.
