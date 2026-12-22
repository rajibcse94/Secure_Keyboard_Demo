# Secure Keypad Demo (Android 11 and newer)

A pretend bank app with fake data and no internet permission. It shows how a financial app can hide a
password or PIN while it is typed, and make a stolen PIN useless.

[See the demo](#see-the-demo) · [App screens](#app-screens) · [How the app works](#how-the-app-works) ·
[What protects what](#what-protects-what) · [Limits](#limits) · [Ask for access](#ask-for-access)

> Never type a real password or PIN into this demo. Use only the fake PIN `482615`.

## See the demo

The left phone is yours. The right phone is what a hacker watching your screen gets. First an ordinary
app, then a secure app.

![Simulation: in the ordinary app the hacker captures the PIN 482615. In the secure app the hacker sees a black screen and captures nothing.](images/simulation.gif)

*This is a browser simulation, not a recording of a real phone.*

| | Ordinary app | Secure app |
|---|---|---|
| Pressed key | Lights up | Looks the same as every other key |
| Last digit typed | Shows for a moment | Always hidden |
| Digit positions | Always the same | Shuffled every time |
| Hacker's view of the screen | Everything | Black |
| Needed to pay | PIN only | PIN, this phone, and a fingerprint or face |

**Try the simulation yourself:** open [preview.html](preview.html), press the download button
at the top right of the file, then open the downloaded file in any browser.

## App screens

These pictures were drawn by the app's own code in an Android test tool on a computer, not taken on a
phone. On a phone, the secure app is designed to block screenshots of itself.

| 1. Start | 2. Password | 3. Home |
|---|---|---|
| ![Start screen with the fake password and PIN](images/app-welcome.png) | ![Password screen with the app's own keyboard and four dots](images/app-password.png) | ![Home screen with a fake balance](images/app-home.png) |

| 4. Fake payment | 5. Secure PIN | 6. Stolen PIN blocked |
|---|---|---|
| ![Payment form](images/app-payment.png) | ![PIN screen with shuffled digits and three dots](images/app-pin.png) | ![Three attacks with the correct PIN, all blocked](images/app-attacks.png) |

The app also has an ordinary PIN screen with no protection, so you can compare. It uses the phone's
normal keyboard, which is not in this picture.

<img src="images/app-ordinary.png" width="270" alt="Ordinary PIN screen, unprotected on purpose">

## How the app works

1. The customer logs in with a password typed on the app's own keyboard.
2. They choose who to pay and how much.
3. They type their PIN on a keypad that shuffles its digits and never lights up.
4. The PIN is encrypted for the bank and erased from the keypad.
5. They check the amount and recipient, and approve with a fingerprint or face.
6. The bank accepts the payment only if the PIN, the phone's own key and the approval all match.

## What protects what

| Threat | Protection | Android version |
|---|---|---|
| Screenshots, recording, casting | The app tells Android to block capture of its screens | All |
| Seeing keys pressed | Own keypad with no highlight, sound or vibration, and shuffled digits | All |
| Malicious keyboard | The system keyboard is never opened for a secret | All |
| Windows drawn on top | Covered touches are ignored | All |
| Windows drawn on top | Other apps' overlays are hidden | 12+ |
| Accessibility malware | Keys are hidden from all services | 11 to 13 |
| Accessibility malware | Keys are readable only by declared accessibility tools | 14+ |
| Someone recording or controlling the phone | The keypad does not open | Service check 12+, recording check 15+ |
| Stolen PIN | Bank also needs this phone's hardware key and a fresh fingerprint or face | All |

## Limits

- This demo has not yet been checked on a real phone. Fingerprint or face approval, the hardware key and
  black screenshots still need that check.
- On a rooted or fully compromised phone, no app can guarantee that typing stays hidden.
- On Android 11 to 13 the keypad does not work with TalkBack. A real app needs another safe route for
  blind customers.
- Password letters keep their usual places. Only digits are shuffled.
- The PIN is held in memory until OK is pressed, then encrypted and erased.
- A real bank must do the checking on its own server, check key attestation and device integrity, verify
  identity before registering a phone, and have the whole design independently security tested.

## Ask for access

The source code and the installable app are private. To ask for access, contact the owner of this
repository. The owner decides who can see them.
