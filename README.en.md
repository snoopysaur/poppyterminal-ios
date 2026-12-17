<p align="center">
  <img src="App/Assets.xcassets/AppIcon.appiconset/AppIcon-Light.png" alt="PoppyTerminal icon" width="128">
</p>

<p align="center"><a href="README.md">Português</a> | English</p>

<h1 align="center">PoppyTerminal</h1>

<p align="center"><b>See what your coding agents are asking for on your iPhone, and answer without going back to your desk.</b></p>

<p align="center">
  <img src="docs/img/selo-versao.svg" alt="version 0.5.0">
  <img src="docs/img/selo-ios.svg" alt="iOS 17 or newer">
  <img src="docs/img/selo-licenca.svg" alt="MIT license">
</p>

<p align="center">
  <a href="https://github.com/snoopysaur/poppyterminal-ios/releases/tag/v0.5.0">Download the 0.5.0 IPA</a>
  &nbsp;·&nbsp; <a href="#install">How to install</a>
  &nbsp;·&nbsp; <a href="#faq">FAQ</a>
</p>

---

## What it is

PoppyTerminal is an iPhone app that works as a remote control for a terminal server running on your computer. It shows the sessions open there, tells you when a coding agent (such as Claude Code) needs you, and lets you approve or deny the request from your phone. It can also open the terminal of a specific window without changing what is focused on the computer.

It is not a generic SSH client: it is built to talk to a terminal server that understands sessions, windows and agents.

- **Sessions:** lists the server's sessions, with the state of each window (needs you, working, finished, error, idle).
- **Agents:** an inbox of approvals, questions, errors and completions. It shows the command and the risk of each request, and asks for Face ID when you approve or answer.
- **Terminal and chat:** a full terminal (SwiftTerm) with a key bar, plus an easier-to-read chat view when the window runs an agent.
- **Dictation:** a microphone button that turns speech into text. The text stays on screen for you to review and is never sent on its own.

## What you need

| Item | Requirement |
|---|---|
| Device | iPhone running iOS 17 or newer (iPad is not a target yet) |
| Server | A compatible terminal server running on your computer, reachable over HTTPS from the iPhone (see the note below) |
| Signing | To install the IPA, a signing service of your own (see Install) |
| Internet | Only to reach your own server; the app uses no other service |

> [!IMPORTANT]
> The app does not work on its own: it needs the server on the computer side, which speaks the protocol the app expects. That server does not have its own release or install guide yet. If you want to try the app today, open an issue and describe your case.

## Install

<a id="install"></a>

Today the only way to install is the IPA from the Releases page. It is **unsigned**, and it is not on the App Store or TestFlight.

1. Download `PoppyTerminal-v0.5.0.ipa` from the [0.5.0 release page](https://github.com/snoopysaur/poppyterminal-ios/releases/tag/v0.5.0).
2. Sign and install the IPA with a signing service you subscribe to yourself, or with your own signing tool. This repository does not endorse a specific service.
3. On the iPhone, open the app and enter the HTTPS address of your server, the user name and, if the server asks for one, the password. The password is stored in the device Keychain; the address and user name are kept in the app preferences.

> [!NOTE]
> Signing is up to the service you choose. Its validity and limits (renewal period, number of devices) depend on that service, not on PoppyTerminal.

Older files remain on the Releases page, marked as pre-releases. Use the most recent one.

## First steps

1. Open the app and fill in the connection screen (address, user, optional password).
2. On the **Sessions** tab, pick a session and a window to open its terminal.
3. On the **Agents** tab, tap a request to see its command and risk.
4. To approve a request that carries risk, hold the button for 0.8 s. Deny is always a single tap.
5. In **Settings** you can change the app icon and read the licenses.

## Privacy and data

- The app only talks to the server you configure. The app code has no telemetry, usage analytics or calls to third-party services (the exception is dictation, below).
- The password is stored in the iPhone Keychain. The address and user name are kept in the app preferences.
- Alerts are local notifications on the iPhone itself. The app does not use a push service.
- Dictation uses the iOS speech recognition framework (Speech), in Brazilian Portuguese, on the device when iOS allows it. Audio handling is that of Apple's system.
- Approving or answering a request, and sending a chat message to the agent, asks for Face ID (or the iPhone passcode if Face ID fails), with a short grace period for requests without risk. Denying and typing in the terminal do not.

## FAQ

<a id="faq"></a>

<details><summary><b>The app opens but shows nothing.</b></summary>

The server on the computer side is missing, or the address is wrong. The app only accepts valid HTTPS addresses.
</details>

<details><summary><b>Can I install it from the App Store?</b></summary>

No. The app is not on the App Store or TestFlight. You install the IPA with your own signing.
</details>

<details><summary><b>Approving does not work, the app is read-only.</b></summary>

The server only accepts approvals from someone it recognizes by identity on the private network you use to reach it. Without that, the app stays in read-only mode and shows a notice on screen.
</details>

<details><summary><b>Does it work on iPad?</b></summary>

The project is built for iPhone. iPad is not a target in this version.
</details>

<details><summary><b>Does it alert me with the screen locked?</b></summary>

Alerts are local, with no push service. Do not rely on background alerts in this version.
</details>

## Versions

Each version is on the [Releases page](https://github.com/snoopysaur/poppyterminal-ios/releases) with what changed. The current version is 0.5.0. It is an early version and the IPA is unsigned.

## Contributing

Issues are open and pull requests are welcome, with no promised response time.

## For maintainers

<details><summary>Build, test and contribute</summary>

The full guide is in [CONTRIBUTING.md](CONTRIBUTING.md) (in Portuguese). In short:

```sh
xcodegen generate                      # generates the Xcode project from project.yml
cd Packages/PoppyKit && swift test     # protocol logic, no simulator
python -I scripts/gen_theme.py --check # checks the color tokens
```

The project uses Swift 6, SwiftUI and iOS 17 as the minimum. The visual design is described in [DESIGN.md](DESIGN.md) (in Portuguese).
</details>

## License and credits

Code under the MIT license ([LICENSE](LICENSE)). Third-party components and their licenses are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md): SwiftTerm, JetBrains Mono, Nerd Fonts, Pixelify Sans and the Catppuccin palette.
