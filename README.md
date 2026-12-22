# Secure Keyboard

A keyboard for typing a PIN or password inside a financial app, on Android and iPhone. A hacker who watches or
controls the phone does not see what is typed.

[See the demo](#see-the-demo) · [How it works](#how-it-works) · [Limits](#limits) · [Ask for access](#ask-for-access)

> This is a demo. Never type a real PIN or password into it.

## See the demo

First an ordinary app, then the secure keyboard. The right phone is what a hacker sees.

![Simulation: in the ordinary app the hacker captures the PIN 482615. With the secure keyboard the hacker sees a black screen and captures nothing.](images/simulation.gif)

*This is a browser simulation of Android, not a recording of a real phone. To try it yourself, open [preview.html](preview.html),
download the file, and open it in any browser.*

## The Android demo app

| 1. Start | 2. Type a PIN | 3. What the bank gets |
|---|---|---|
| ![Start screen with buttons to type a PIN or a password](images/app-start.png) | ![PIN screen with digits in new places and dots for what was typed](images/app-pin.png) | ![Result screen: the PIN was correct and only encrypted text left the keyboard](images/app-result.png) |

| Password | If something is wrong | Ordinary keyboard, to compare |
|---|---|---|
| ![Password screen with letters in their normal places](images/app-password.png) | ![The keyboard closed and the screen explains why](images/app-stopped.png) | ![Ordinary PIN screen, unprotected on purpose](images/app-ordinary.png) |

*Drawn by the app's own code on a computer, not taken on a phone. On a phone the keyboard blocks screenshots.*

The iPhone keyboard looks almost the same:

![The iPhone PIN keyboard and password keyboard](images/ios-keyboard.png)

## Easy to use

- **One new thing to learn:** the PIN digits are in new places each time. They stay still while you type.
- **Letters are in their normal places,** so a password is as easy to type as usual.
- **Take your time.** Typing is erased only after 30 seconds without a tap.
- **If the keyboard closes,** it says why and what to do, with a "Try again" button.

An app can choose the **strongest mode** instead. PIN digits then move after every tap and letters are mixed up. It is slower to
use, and helps only against someone who can tell where your finger lands but cannot see the screen.

## How it works

![Flowchart. The bank sends a one-time number. The app checks that it is safe to type and opens its own keyboard. For each key: you tap, the app checks again, and the key is encrypted. Then your fingerprint or face approves, and the bank checks everything. A red box shows where typing stops.](images/flowchart.png)

## Limits

- **Not yet tested on a real phone,** and not yet checked by an independent security company. Both are needed before real
  customers use it.
- **iPhone screenshots cannot be blocked.** They show the keys, but not which one was tapped. While the screen is recorded or
  shared, the keys disappear. An iPhone app cannot know that iPhone Mirroring to a Mac is on.
- **On a fully hacked phone** (rooted or jailbroken), no keyboard can promise that typing stays hidden. The bank must also check the phone.
- **In easy mode, letters keep their normal places.** Someone who can tell where your finger lands, but cannot see the screen, could work
  out a password. For a PIN they learn only whether a digit was repeated.
- **Blind customers:** on Android 13 and older the keyboard does not work with TalkBack, so the app must offer another way, such as a
  fingerprint.
- **Someone standing next to you** can still see your finger and the screen.
- The demo's bank is a pretend one inside the app. A real bank's server must do the checking and lock the account after a few
  wrong tries.

## Ask for access

The source code and the installable app are private. To ask for access, contact the owner of this
repository. The owner decides who can see them.
