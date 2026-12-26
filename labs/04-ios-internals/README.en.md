> Egyptian Arabic version: [README.md](README.md)

# Try it yourself 4: Read your iPhone's own reports

> **Chapter:** [4. iOS internals](../../chapters/01-the-device/04-ios-internals.en.md)

**What you'll do:** Your iPhone writes reports about itself while it runs: when a process crashes, and when the system terminates processes to free memory. You'll open those reports from Settings and find things from the chapter in them: the kernel's name, the memory page size, a real jetsam report, and the process that launched the daemons and the apps.

**No computer, no commands.** The whole lab happens in Settings, and you only read. Nothing on the phone changes.

**The rule here:** Same as the earlier labs. Before you open a file, you'll know what it should look like. Then we'll go through every piece of it.

## What you need

- **An iPhone on iOS 15 or later.** Apple's docs say that starting with iOS 15, crash reports are stored in files ending in:

  `.ips`

  with the data inside written as JSON. That's the format you'll read throughout this lab.

- **No app has to have crashed on your phone.** My iPhone had plenty of reports, and most of them were about the system's own processes, not about apps.

### Everything we'll open

| What you'll open | Its name in the UI or file name | What's in it | Where you'll meet it |
| --- | --- | --- | --- |
| The list of reports | `Analytics Data` | Every report on the phone | Step 1 |
| A jetsam report | `JetsamEvent` | The system terminated processes to free memory | Steps 2 and 3 |
| A crash report | The name of the process that crashed | That process crashed, and who had launched it | Step 4 |

### How to read JSON

If this is your first time seeing JSON, here's what you'll run into:

| What it looks like | What it means |
| --- | --- |
| `"name" : "cdpd"` | A name in double quotes, then a colon, then the value |
| `[ ... ]` | A list |
| `{ ... }` | A group of names and values |
| `\/` | Just a slash. JSON allows a slash to be written with a backslash before it, and it means the same thing |

## Step 1: Open the list of reports

**What you'll do:** Go to the place where the iPhone shows its reports.

**Where to go:**

```text
Settings > Privacy & Security > Analytics & Improvements > Analytics Data
```

**Before you open it:**

| Piece | What it means |
| --- | --- |
| `Settings` | The Settings app |
| `Privacy & Security` | Privacy and security settings |
| `Analytics & Improvements` | The data the iPhone collects to help Apple improve its products |
| `Analytics Data` | That data itself, file by file |

This path comes from Apple's privacy page. If your iPhone is set to another language, the names will be translated, but the order is the same.

**What you'll see:** A long list of files. Each name starts with a process name or a report type, then the date and time, and ends with the report file extension.

**What I got on my phone:** Here are a few names from the list:

```text
JetsamEvent-2026-12-26-105743.ips
cameracaptured-2026-12-21-231844.ips
logd.cpu_resource-2026-11-28-212059.ips
backupd.cpu_resource-2026-12-24-205525.ips
SpringBoard.diskwrites_resource-2026-11-29-182637.ips
WiFiLQMMetrics-2026-11-26-230440.ips
```

There were also reports for apps I've installed, which I left out.

**What it means:** Take the first name apart:

| Piece | What it means |
| --- | --- |
| `JetsamEvent` | The report type: a jetsam report |
| `2026-12-26` | The date |
| `105743` | The time: 10:57:43. You'll find the same time written inside the file |
| `.ips` | The report file extension |

The second name is a system process, and its name suggests it belongs to the camera:

`cameracaptured`

And the names with a dot followed by a word, such as:

`cpu_resource`

and:

`diskwrites_resource`

are other kinds of reports. Apple doesn't explain them in any of the docs we found, so we won't guess what they mean. But I opened one, and the type number on its first line was 202, not 309. So it isn't a crash report. You'll see what that number means in the next step.

## Step 2: The top of a jetsam report

**What you'll do:** Open the most recent report whose name starts with:

`JetsamEvent`

and read its first few lines.

**Before you open it:** The file is long. Mine is about 10,000 lines. But what we need for this step is at the top:

| Where | What's there |
| --- | --- |
| The first line | One long line with information about the report itself, such as its type and time |
| After it | An opening brace, then the data: each line has a name and a value |

Apple's docs say a crash report file holds two things: the first line is information about the report, and the rest is the report itself. And the first line has a number that says what type of report it is. If the number is 309, it's a crash report. Other numbers are other types.

**What you'll see:** A long line, then a few lines later: the OS version, the phone model, and the kernel.

**What I got on my phone:** The first line. I removed the report's unique ID and put three dots in its place:

```text
{"bug_type":"298","timestamp":"2026-12-26 10:57:43.00 +0200","os_version":"iPhone OS 27.2.1 (24B156)","roots_installed":0,"incident_id":"..."}
```

And a few lines later:

```text
  "build" : "iPhone OS 27.2.1 (24B156)",
  "product" : "iPhone14,2",
  "kernel" : "Darwin Kernel Version 27.2.0: Tue Oct 13 21:26:30 PDT 2026; root:xnu-13432.42.3~28\/RELEASE_ARM64_T8110",
```

**What it means:**

**Type 298, not 309.** So this isn't a crash report. That matches the chapter: a jetsam report is one thing, a crash report is another. The number 298 itself isn't listed in the docs we found.

Apple's docs say the top of a jetsam report describes the device, such as the OS version and the model:

| Name | What it means | My value |
| --- | --- | --- |
| `build` | The iOS version, with the build number in parentheses | `iPhone OS 27.2.1 (24B156)` |
| `product` | The phone model | `iPhone14,2` |
| `kernel` | The kernel | The long line below |

**And the kernel line** has things from the chapter in it:

| Piece | What it means |
| --- | --- |
| `Darwin Kernel Version 27.2.0` | This is the Darwin kernel |
| `xnu-13432.42.3` | The kernel's name, followed by its version |
| `ARM64` | The kernel is built for an ARM processor |

That matches what the kernel's repository says: that's the kernel's name, and it's part of Darwin. We'll skip the rest, such as the date and the letters at the end, because Apple doesn't explain this line.

## Step 3: Memory in the jetsam report

**What you'll do:** Keep going in the same file, see how memory is counted, and find which process was terminated.

**Before you open it:** Apple's docs say memory is divided into chunks called pages, and the report counts memory in pages. So to get a size in bytes, you need the page size. Here are the names you'll look for:

| Name | What Apple's docs say |
| --- | --- |
| `pageSize` | The size of a page, in bytes |
| `largestProcess` | The process using the most pages on the device |
| `processes` | A list, with one entry per process |
| `states` | The process's state, such as being the frontmost app, or suspended and not actively using memory |
| `rpages` | The number of pages the process is using |
| `name` | The process name |
| `reason` | Why it was terminated. Only the terminated process has it |

**What you'll see:** The first two names a little way into the file. Two lines after them, the list starts, and its first entry is the first process.

**What I got on my phone:**

```text
  "pageSize" : 16384,
```

```text
  "largestProcess" : "cameracaptured",
```

And the first process in the list. I removed the lines we won't explain and put three dots in their place:

```text
  {
    "states" : [
      "daemon",
      "idle"
    ],
    ...
    "rpages" : 237,
    ...
    "name" : "cdpd",
    ...
    "reason" : "vm-compressor-thrashing",
    "pid" : 4142,
    ...
  },
```

**What it means:**

**A page is 16,384 bytes,** which is 16 KB. That's the same number as in Apple's example.

**The largest process on the phone** at the time of the report was the camera process we saw in step 1.

**And the first process in the list:**

| Name | Value | Meaning |
| --- | --- | --- |
| `states` | `daemon`, `idle` | A daemon, and it was idle, not doing anything |
| `rpages` | `237` | It was using 237 pages |
| `name` | `cdpd` | Its name |
| `reason` | `vm-compressor-thrashing` | It has a reason, so it was terminated |

Work out its memory the way Apple's docs say: the number of pages times the page size.

```text
237 × 16384 = 3,883,008
```

That's about 3.9 MB.

**This reason isn't on Apple's list.** The docs list the reasons, such as an app crossing the per-app memory limit, or the system needing memory for the frontmost app. The reason in my report isn't one of them, so we won't guess what it means.

**But look at what got terminated:** a daemon, not an app. So jetsam terminates parts of the system too.

**On the computer, I counted the whole file.** It had 349 processes, and 150 of them had a reason. So this time the system terminated 150 processes at once. Of those, 115 were idle daemons, like the first one. Most of them had this reason:

`long-idle-exit`

which isn't on Apple's list either. And the camera process, the largest one, was using 60,245 pages, which is about 987 MB.

## Step 4: A crash report: who launched the process?

**What you'll do:** Open a crash report and see which process had launched the process that crashed.

**What to open:** A file named with a process name followed directly by the date, like the camera file in step 1. Check that its first line contains:

`"bug_type":"309"`

which means it's a crash report. If you have a report for one of your apps, open that one. If not, any system process will do.

**Before you open it:** Here are the names you'll look for:

| Name | What Apple's docs say |
| --- | --- |
| `pid` | The ID of the process that crashed |
| `cpuType` | The CPU architecture the code is built for |
| `translated` | True only for x86-64 code running translated under Rosetta on a Mac with Apple silicon |
| `procName` | The process name |
| `procPath` | Where the executable is on disk |
| `parentProc` | The name of the process that launched it |
| `parentPid` | The ID of the process that launched it |

**What you'll see:** The first line has the report type. About 20 lines later, you'll find these names close together.

**What I got on my phone:** A crash report for the camera process:

`cameracaptured`

The first line, shortened:

```text
{"app_name":"cameracaptured",...,"bug_type":"309","os_version":"iPhone OS 27.2.1 (24B156)",...}
```

And a bit further down:

```text
  "pid" : 71,
  "translated" : false,
  "cpuType" : "ARM-64",
```

```text
  "procName" : "cameracaptured",
  "procPath" : "\/usr\/libexec\/cameracaptured",
  "bundleInfo" : {"CFBundleVersion":"764.42.8","CFBundleShortVersionString":"1.0"},
  "parentProc" : "launchd",
  "parentPid" : 1,
```

**What it means:**

**Type 309.** So this really is a crash report.

**The process that launched it is launchd, with ID 1.** That's the same as Apple's example in the chapter. The difference is that this file is JSON. Apple's docs say tools that show these reports, such as the Console app on a Mac, translate them into an easier format. After translation, these two names become the line from the chapter:

`Parent Process: launchd [1]`

**The processor:** this value:

`ARM-64`

means code for an ARM processor, like what we saw in the kernel line. And the line above it has the value:

`false`

so the code isn't running through a translator.

**The path:** with the backslashes removed, it's:

`/usr/libexec/cameracaptured`

So this program lives in the system's own folders.

### And an installed app?

I opened a crash report for an app not made by Apple, installed on my phone. I won't say which one.

- **The same two lines exactly:** the parent is launchd, with ID 1.
- **And the path starts like this:**

  `/private/var/containers/Bundle/Application/`

  followed by a folder named with a long ID, then the app's name. So apps are installed somewhere completely different from the system's programs.

So launchd launched the camera process, and it launched the app too. There's no process in between, like Zygote.

## What about Android?

| | Android, in lab 3 | iOS, in this lab |
| --- | --- | --- |
| How we saw the processes | Commands from the computer, inside the phone | The phone's own reports, from Settings |
| Process 1 | init | launchd |
| Parent of the apps | Zygote, with ID 1224 | launchd, with ID 1 |
| The kernel | Linux, plus vendor modules | The Darwin kernel |

## What you should take away

- Your iPhone writes reports about itself, and you can read them in Settings without a computer.
- A jetsam report has the kernel's name and version, and it's the Darwin kernel.
- Memory is counted in pages. To get bytes: the number of pages times the page size.
- Jetsam doesn't only terminate apps. It terminates daemons too, and it can terminate many processes at once.
- launchd is process 1, and it's what launches the daemons and the apps, with no Zygote.

## Where this came from

| Source | What we took from it |
| --- | --- |
| [Device Analytics & Privacy](https://www.apple.com/legal/privacy/data/en/device-analytics/) | Where the reports are in Settings, and what this data is collected for |
| [Diagnosing issues using crash reports and device logs](https://developer.apple.com/documentation/xcode/diagnosing-issues-using-crash-reports-and-device-logs) | The device keeps crash reports and jetsam reports |
| [Interpreting the JSON format of a crash report](https://developer.apple.com/documentation/xcode/interpreting-the-json-format-of-a-crash-report) | The format since iOS 15, the first line, the crash report type number, the meaning of the names in a crash report, and how the parent line looks once translated |
| [Identifying high-memory use with jetsam event reports](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports) | Pages and their size, the device information, the largest process, the process list, the reason and the list of reasons, and working out memory in bytes |
| [XNU](https://github.com/apple-oss-distributions/xnu) | The kernel's name, and that it's part of Darwin |
| [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259#section-7) | A slash in JSON can be written with a backslash before it |

## What's next

- **Done with the lab?** Go to chapter 5. What is an app, as far as the OS is concerned? It's still being written. Its outline is in the [curriculum](../../CURRICULUM.en.md).
- **Something unclear?** Go back to [the chapter](../../chapters/01-the-device/04-ios-internals.en.md).

---

Last tested: 2026-12-26, on an iPhone running iOS 27.2.1.
