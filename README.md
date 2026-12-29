<p align="center">
  <a href="https://spokebank.app"><img src="assets/banner.png" alt="SpokeBank. Turntablism made simple. Arrange battle routines in REL. Build scratch tools for ABS." width="838"></a>
</p>

<p align="center">
  <a href="https://github.com/spokebank/spokebank/releases/download/free-v1.0/SpokeBank-FREE-1.0.zip"><img src="assets/btn-free.png" alt="Download SpokeBank FREE 1.0 for Mac, 48 MB" width="400"></a>
  <a href="#free-and-pro"><img src="assets/btn-pro-soon.png" alt="SpokeBank Pro is not on sale yet. See what is in it." width="400"></a>
</p>

<p align="center">
  macOS 15 or later · Apple Silicon · signed and notarized<br>
  <a href="https://spokebank.app">Website</a> ·
  <a href="https://github.com/spokebank/spokebank/releases/tag/free-v1.0">Release notes</a> ·
  <a href="https://www.youtube.com/@spokebank">Tutorials</a> ·
  <a href="https://discord.gg/ZuEpFZkHJk">Discord</a>
</p>

SpokeBank is turntablism software for Mac. Put your own sounds on a record, see where each one lands, and play them from control vinyl.

By downloading you agree to the [EULA](https://spokebank.app/eula). See our [Privacy policy](https://spokebank.app/privacy).

## See it work

![Dragging sounds from the library onto the spokes of the record in SpokeBank](assets/place-sounds.gif)

1. **Load your one-shots.** Open a folder of your own sounds, or cut them out of a long track.
2. **Place every sound on a spoke.** Pull them all on at once, then drag any sound to another spoke.
3. **Build.** You get a `.wav` for your DVS and a map (`.png`) to print and keep beside the deck.

<sub>The images on this page show 12 spokes per turn, which is a PRO setting in ABS. FREE goes up to 8.</sub>

## Two modes

<table>
  <tr>
    <th width="50%">ABS: scratch tools</th>
    <th width="50%">REL: battle routines</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/abs.jpg" alt="ABS mode: a round dial with sounds placed on spokes" width="300"></td>
    <td align="center"><img src="assets/rel.jpg" alt="REL mode: a long strip with one block of sounds per turn" width="390"></td>
  </tr>
  <tr>
    <td valign="top">Every sound has a fixed spot on the record, like a skipless record. Drop the needle there and you get that sound.</td>
    <td valign="top">Lay your routine out in the order you play it, one block per turn, on two decks.</td>
  </tr>
</table>

One turn at 33⅓ RPM takes 1.8 seconds. SpokeBank cuts that turn into equal slices called spokes, and each sound starts right on its spoke.

## FREE and PRO

| | FREE | PRO |
|---|:---:|:---:|
| Spokes per turn (ABS) | up to 8 | up to 24 |
| Layers (ABS) | 3 | up to 15 |
| Turns (REL) | up to 16 | More than 16 |
| Built-in DVS (relative mode) | up to 16 turns | *In development* |
| Two decks (REL) | ✓ | ✓ |
| Built-in stem split (approximate) | ✓ | ✓ |
| Unlimited projects and all themes | ✓ | ✓ |
| Auto-cut | | ✓ |
| Bank build | Standard | Standard and scratch-ready exports |
| Printed map | Watermarked | Clean |
| Updates | Bug fixes | Full features and future updates |

**FREE** has no account, no licence key and no time limit.

**PRO** is not on sale yet, and features may change before release. It will be US$89 one-time, tax included. The release date is to be announced.

## Install

1. Download [SpokeBank-FREE-1.0.zip](https://github.com/spokebank/spokebank/releases/download/free-v1.0/SpokeBank-FREE-1.0.zip) and unzip it.
2. Drag **SpokeBank FREE** into **Applications**.
3. Open it. The app is signed and notarized, so it opens normally.

**Updating?** Quit SpokeBank FREE first, then replace the old copy. Your projects and settings stay as they are. Keep a backup of your projects.

<details>
<summary><b>Check the download (optional)</b></summary>

Run this in Terminal:

```bash
shasum -a 256 SpokeBank-FREE-1.0.zip
```

The result should be:

```text
eb0a6cc372b7718a295142d0b5ccc3005a65cd46e4d30dbe8d90b7b3eb5bff8d
```

</details>

## What you need

- A Mac with Apple Silicon, on macOS 15 (Sequoia) or later.
- Turntables with control vinyl.
- One way to play your layout:
  - **Built-in DVS (REL):** a DJ mixer or audio interface with at least 4 inputs and 4 outputs that works with macOS, plus vinyl and a set-up from the [tested list](https://spokebank.app/#dvs). Other vinyl or set-ups may not work.
  - **Your own DVS software:** play the `.wav` you build, like any track.

## Questions

<details>
<summary><b>Does it come with control vinyl?</b></summary>

No. You use the control records you already own.
</details>

<details>
<summary><b>Will my projects move between FREE and PRO?</b></summary>

Yes, both ways. A PRO project that goes past FREE's limits opens in FREE to view only: you can't edit it, and a REL layout longer than 16 turns doesn't play from vinyl. Nothing in the file changes.
</details>

<details>
<summary><b>Why does macOS ask for microphone access?</b></summary>

macOS asks the first time you turn on the built-in DVS, because the control signal comes in through an audio input. The signal is never recorded or sent.
</details>

<details>
<summary><b>How do I get new versions?</b></summary>

SpokeBank FREE doesn't check for updates by itself. Click **About**, then **Check for Updates…** to open the download page. You can also choose **Watch → Custom → Releases** at the top of this page to hear about new releases from GitHub.
</details>

<details>
<summary><b>Is SpokeBank open source?</b></summary>

No. SpokeBank's own source code is not published, and this repository only hosts the downloads. SpokeBank includes some open-source libraries; their licences are listed in the app's About screen and in its licenses folder, which also explains how to get their source code. You don't need the "Source code" files GitHub adds to each release.
</details>

## Help and feedback

- Ask in **#help** or post bugs in **#bug-reports** on the [SpokeBank Discord](https://discord.gg/ZuEpFZkHJk).
- Email hello@spokebank.app, or message [@spokebankapp](https://www.instagram.com/spokebankapp/) on Instagram.

---

<sub>© 2026 SpokeBank. All rights reserved. · <a href="https://spokebank.app/eula">EULA</a> · <a href="https://spokebank.app/privacy">Privacy</a> · <a href="https://spokebank.app/terms">Terms of Sale</a> · <a href="https://spokebank.app/refunds">Refund Policy</a></sub>
