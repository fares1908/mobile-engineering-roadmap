# How Mobile Works Under the Hood

> Egyptian Arabic version: [README.md](README.md)

You've probably run into at least one of these:

- You leave an app in the background for a while, come back, and it starts over from the first screen.
- The app is fast for the first few minutes, then slows down on its own.
- The battery drains, and it turns out your app is the reason.

The odd part is that your code is often fine. The cause is underneath it: the device itself, and the operating system running on it.

This repo explains that layer. It starts from zero and goes all the way to what a team lead needs to understand.

## So is this a Kotlin, Swift or Flutter course?

No. There's no language, framework or tool to learn here.

What you'll learn is what sits under all of them: how an app launches, why the system kills it, how a notification arrives, how the screen gets drawn. Frameworks change every couple of years. This stuff stays with you.

## Who is it for?

- You build apps (Android, iOS, Flutter, anything) and want to understand what's underneath.
- You're just starting out and want to start right.
- You're preparing for interviews and you're tired of memorizing answers.

## How to read it

Go in this order:

1. **Start with [Chapter 1. Why is a phone different from a computer?](chapters/01-the-device/01-why-mobile-is-different.en.md)**
2. **Read the chapter.** The top tells you where you are in the curriculum and which chapters to read first.
3. **Do its lab** on your own phone. The link is in the "Try it yourself" section of the chapter.
4. **Move on.** Every chapter and every lab ends with a "What's next" link, so you never have to go looking.

If you get lost, the [curriculum](CURRICULUM.en.md) lists every chapter in order, with links to each published chapter and its lab.

Each chapter builds on the ones before it and answers a single question, like "How does an app launch?". Every chapter covers both Android and iOS, with Flutter as an example.

Chapters are split into 6 levels, from easy to deep. You don't have to finish them in one go. Stop at the level that's enough for you and come back whenever you like:

| Level | What's in it |
| --- | --- |
| 1 | The idea, for someone hearing about the topic for the first time |
| 2 | How it works, step by step |
| 3 | The details inside Android and iOS |
| 4 | Hidden details and edge cases |
| 5 | Real problems that show up after the app ships, and how to fix them |
| 6 | The decisions a team lead makes |

At the end of each chapter: common mistakes, a hands-on lab you run on your phone, interview questions, and the sources everything came from.

## The curriculum

13 parts, 52 chapters. All the titles are in the [curriculum](CURRICULUM.en.md).

| # | Part | Chapters |
| --- | --- | --- |
| 1 | What kind of device is a phone? | 1–4 |
| 2 | The app inside the OS | 5–10 |
| 3 | Inside a running app | 11–15 |
| 4 | The screen and touch | 16–19 |
| 5 | Data on the device | 20–21 |
| 6 | Networking | 22–27 |
| 7 | Your app and other apps | 28–30 |
| 8 | Background work | 31–33 |
| 9 | Notifications | 34–36 |
| 10 | Hardware | 37–43 |
| 11 | A framework on top of the OS (Flutter as the example) | 44–46 |
| 12 | The app after it ships | 47–50 |
| 13 | Design | 51–52 |

## How the repo is organized

```
mobile-engineering-roadmap/
├── README.md              Egyptian Arabic version of this file
├── README.en.md           This file
├── CURRICULUM.en.md       The full table of contents
├── GLOSSARY.md            Terms and their Egyptian Arabic wording
├── SOURCES.md             Sources, how facts are checked, reporting mistakes
├── chapters/              Chapters, one folder per part
└── labs/                  Labs, one folder each, with the steps and code
```

Every chapter and lab has two files side by side: the Egyptian Arabic one, and an English one ending in `.en.md`.

## Where does this come from?

Nothing here is made up. Every technical claim has an official source, like the Android or Apple documentation, and the links are at the end of each chapter. The numbers in the labs come from a real phone, not from the internet.

## Found a mistake?

Tell me, really. A mistake left in a repo like this gets learned by a lot of people. Open an issue with the chapter, the wrong sentence, and the correct version with a link to an official source.

## Where are we?

Still writing. Chapters come out in order, and each one gets a link in the [curriculum](CURRICULUM.en.md) when it's published.

---

If the repo helped you, a star ⭐ helps it reach more people, and keeps me going.
