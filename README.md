<p align="center">
  <img src="icon_512.png" alt="LitLink app icon" width="180" />
</p>

<h1 align="center">LitLink — Virtual Audio Cable for Mac: Volume, EQ and Routing for Every App</h1>

<p align="center">
  A free virtual audio driver and per-app volume mixer for macOS that routes system audio and your microphone to any application.<br/>
  One-toggle setup, no Audio MIDI Setup. Pro adds an EQ with up to 31 bands, per-app routing and playback on all your devices at once.
</p>

<p align="center">
  <a href="https://github.com/linguaholic/litlink-app/releases/latest"><strong>Download LitLink Free</strong></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://litpads.app/litlink">Website</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://litpads.app/litlink/buy">Get LitLink Pro</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-blue?logo=apple&logoColor=white" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Apple-Signed%20%26%20Notarized-brightgreen?logo=apple&logoColor=white" alt="Signed and notarized" />
  <img src="https://img.shields.io/badge/Architecture-Universal%20(ARM%20%2B%20Intel)-orange" alt="Universal binary" />
  <img src="https://img.shields.io/github/v/release/linguaholic/litlink-app?label=Latest%20Release" alt="Latest release" />
  <img src="https://img.shields.io/github/downloads/linguaholic/litlink-app/total?label=Downloads" alt="Total downloads" />
</p>

---

## What Is LitLink?

LitLink is a virtual audio driver for macOS with a companion app. It adds a virtual audio device, **LitLink Audio Bridge**, that any application (Discord, OBS, Zoom, QuickTime or any DAW) can use as its input to receive system audio, your microphone, or both.

Unlike BlackHole or other virtual audio cables that need manual Audio MIDI Setup configuration, LitLink sets everything up for you with a single toggle. It also adds the per-app volume mixer macOS never shipped.

---

## Features

### LitLink Free

Everything you need for everyday audio routing. Free, no account required, no time limit.

| Feature | Description |
|---------|-------------|
| **Per-App Volume Mixer** | A different volume for every app, mute apps individually, and a master fader, right from the menu bar. The mix plays through the output you already use. |
| **System Audio Passthrough** | Routes all system audio into LitLink Audio Bridge with one toggle. Creates the multi-output device for you, and can follow your Mac's output when you switch to headphones or AirPods. |
| **Mic Passthrough** | Mixes your microphone (USB, built-in, audio interface, or Bluetooth headsets like AirPods) into the same stream as system audio. No aggregate device needed. |
| **Recording** | Record whatever flows through LitLink Audio Bridge (mic, system audio or both) to a .wav file, no DAW needed. |
| **Menu Bar App** | Visual controls, live level meters and status, with the same controls in the menu bar. |
| **Persistence** | Your setup survives restarts and updates. |
| **Built-in Setup Guide** | Step-by-step setup for Discord, OBS, Zoom and other apps. |

### LitLink Pro: $3.99/month or $29 lifetime

For streamers, podcasters and musicians who need more than one thing going on.

| Feature | Description |
|---------|-------------|
| **Play on Several Outputs** | Your Mac plays on speakers, headphones, a TV or a LitLink track at the same time, in sync, each at its own volume. A single app can play on several outputs too. |
| **Per-App Routing** | Send each app to its own LitLink track (8 tracks, each a separate input in OBS, Discord or your DAW) or straight to a different output device: music on the speakers while the call stays on your AirPods. |
| **Mix Mode and Hear Yourself** | Blend apps, mic and system audio into one mix and send it to your stream, recordings and calls. Hear your mic or instrument in your headphones with very little delay. |
| **Mic Sends and Additional Inputs** | Your mic into any track at its own level, plus a second mic or an instrument with its own EQ. |
| **Volume Boost up to 400%** | Make quiet apps loud, with a limiter that keeps them clean. |
| **EQ, Limiter and AU Plugins** | An equalizer with 3, 10 or 31 bands or parametric and 35 presets (or your own), for one app, a track or everything you hear, plus a limiter and any Audio Unit effect. |
| **Separate-Tracks and Per-Track Recording** | Your mic, your apps and each track as separate files from one take, or Dual-Mono (mic left, apps right). |
| **Multi-Track Editor** | Stack a session's recordings, trim, fade, mix and export. |
| **Named Tracks and DAW-to-DAW Routing** | Your own track names in OBS, Discord and your DAW, and up to 8 tracks between two DAWs. |
| **7-Day Free Trial** | Start it in the app. No credit card required. |

---

## Quick Start

1. **Download** the latest [LitLink installer](https://github.com/linguaholic/litlink-app/releases/latest) and run it
2. **Open LitLink** from Applications
3. **Turn on System Audio Passthrough**, one click
4. **Select "LitLink Audio Bridge"** as the input device in Discord, OBS, Zoom or any app
5. **Optional:** turn on Mic Passthrough to mix your voice in

That's it. No Audio MIDI Setup, no multi-output device configuration, no clock settings.

---

## Use Cases

| Use Case | How |
|----------|-----|
| **Balance your apps' volumes** | Open the Per-App Volume tab or the menu bar and set each app's level (free) |
| **Share audio on Discord** | Turn on System Audio Passthrough, select LitLink Audio Bridge as the input in Discord's voice settings |
| **Capture system audio in OBS** | Add LitLink Audio Bridge as an audio input source in OBS |
| **Play audio in Zoom meetings** | Select LitLink Audio Bridge as your microphone in Zoom |
| **Record app audio** | Use LitLink's Record button, or choose LitLink Audio Bridge in QuickTime |
| **Route a soundboard to Discord or OBS** | Use [LitPads](https://litpads.app) for the soundboard and LitLink for routing |
| **Stream with per-app control** | LitLink Pro: game on its own track for OBS, music kept out of the call |
| **Record a podcast** | LitLink Pro: your mic, your guest's app and the mix as separate files from one take |

---

## LitLink vs BlackHole

| | LitLink Free | LitLink Pro | BlackHole |
|---|---|---|---|
| **Price** | Free | $3.99/month or $29 lifetime | Free (open source) |
| **Setup** | One toggle | One toggle | Manual Audio MIDI Setup |
| **Companion App** | Included | Included | Not included |
| **Per-App Volume** | Included | Included | Not included |
| **Mic Passthrough** | Built in | Built in | Not included |
| **Recording** | Built in | Per track and separate files | Not included |
| **Per-App Routing** | Not included | 8 tracks or any output device | Not included |
| **EQ and Limiter** | Not included | Per app, mic and mix | Not included |

---

## Technical Specifications

| Spec | Value |
|------|-------|
| **Driver Type** | Core Audio HAL plug-in (runs inside macOS's audio service, no kernel extension) |
| **Audio Format** | 32-bit float, stereo |
| **Sample Rates** | 44.1 kHz, 48 kHz, 96 kHz |
| **Architecture** | Universal (Apple Silicon and Intel) |
| **Minimum macOS** | 14.0 Sonoma (Pro per-app routing needs 14.2) |
| **Installer** | Signed with Developer ID, notarized by Apple |
| **Installer Size** | About 10.2 MB |

---

## Common Mac Audio Problems, Solved

### How do I send my Mac's sound and my microphone into Discord at the same time?

Turn on System Audio Passthrough and Mic Passthrough in LitLink and choose LitLink Audio Bridge as the input device in Discord. Both are free and need no Audio MIDI Setup. If you are in a call, the others would hear themselves this way: leave System Audio Passthrough off and send only the apps they should hear through Per-App Routing (Pro, $29 once).

### BlackHole is too complicated. Is there an easier free alternative for Mac that mixes in my microphone?

LitLink is a free alternative to BlackHole that builds the multi-output device with one switch and mixes in your microphone with another. You never open Audio MIDI Setup. BlackHole is the better fit if you want open source, 16 or 64 channels, or your Mac runs a macOS older than 14.

### How do I play a soundboard into Zoom on a Mac together with my voice?

In LitLink, turn on Mic Passthrough (free) for your voice, send the soundboard through Per-App Routing (Pro, 7-day trial without a card), and choose LitLink Audio Bridge as the microphone in Zoom. Everybody in the meeting hears both, and nobody hears themselves back.

### How do I record each app on its own track on a Mac?

LitLink Pro ($29 once) sends apps to up to 8 separate tracks and records each track to its own file in one take, together with your mic and the whole mix. Recording your Mac's sound and your mic into one WAV file is free. LitLink has no recording timers; for recordings on a schedule, Audio Hijack ($69) is the better fit.

### Which Mac app combines a virtual audio cable with a per-app volume mixer?

LitLink has both in its free version: a volume slider and mute for every app (macOS 14.2 or later), and a virtual audio cable that OBS, Discord, Zoom and music software pick as their input. Pro adds an equalizer, an output for each app and 8 tracks.

### Is there a Voicemeeter for Mac?

Voicemeeter runs only on Windows. On a Mac, LitLink mixes your mic with your Mac's sound into one input for Discord, OBS and Zoom, for free. Mix Mode in Pro has separate levels for what you stream and what you hear. Loopback ($99) is the better fit if you want to build your own virtual devices.

### How do I send Spotify to my headphones and everything else to my speakers?

With Per-App Routing in LitLink Pro, pick your headphones as the output for Spotify; every other app keeps playing on your speakers. It needs macOS 14.2 or later. AirPlay outputs are not supported for single apps; SoundSource ($49) can do that.

### How do I make one app louder than 100% on a Mac?

LitLink Pro boosts a single app up to 400% and everything together up to 200%, and a limiter switches on by itself while boosting. FaceTime calls go up to 200% in the free version.

---

## Frequently Asked Questions

<details>
<summary><strong>Is LitLink really free?</strong></summary>
<br/>
Yes. LitLink Free includes the per-app volume mixer, System Audio Passthrough, Mic Passthrough, recording, the menu bar app and the setup guide. No trial period, no time limit, no account required. These features stay free.
</details>

<details>
<summary><strong>How do I get LitLink Pro?</strong></summary>
<br/>
Install LitLink Free first. In the app, open the Pro section and start the 7-day free trial (no card needed), or click Buy Pro and choose monthly ($3.99) or lifetime ($29). After purchase you get a transaction ID by email: enter it in the app and Pro unlocks instantly, no reinstall needed.
</details>

<details>
<summary><strong>Does LitLink work with Apple Silicon and Intel Macs?</strong></summary>
<br/>
Yes. The app and the driver are universal binaries and run natively on Apple Silicon and Intel Macs, without Rosetta.
</details>

<details>
<summary><strong>Can I use AirPods or other Bluetooth headsets as my mic?</strong></summary>
<br/>
Yes. LitLink converts their low sample rate itself. While their mic is in use, macOS plays Bluetooth headsets at call quality, the same as in any calling app.
</details>

<details>
<summary><strong>Is LitLink safe to install?</strong></summary>
<br/>
LitLink is signed with a Developer ID certificate and notarized by Apple, and macOS Gatekeeper checks the signature before installation. The installer places the audio driver in the standard system audio plug-in folder and the app in your Applications folder.
</details>

<details>
<summary><strong>Does LitLink add latency?</strong></summary>
<br/>
System Audio Passthrough adds no noticeable delay. Mic Passthrough and per-app routing pass through a short buffer that LitLink keeps small, well within what calls and streams tolerate. If you ever need numbers, Export Diagnostics in the app reports the measured delay.
</details>

<details>
<summary><strong>How do I uninstall LitLink?</strong></summary>
<br/>
Open LitLink and click Uninstall Driver in the Driver Status card at the bottom of the sidebar. LitLink turns off passthrough, removes its multi-output device, restores your original output and removes the driver. Then delete LitLink from Applications.
</details>

<details>
<summary><strong>Which apps work with LitLink?</strong></summary>
<br/>
Any app that accepts audio input on macOS: Discord, OBS, Zoom, Google Meet, Microsoft Teams, QuickTime, GarageBand, Logic Pro, Ableton Live, Audacity and other DAWs and recording tools.
</details>

<details>
<summary><strong>Why doesn't an app show up in the per-app list?</strong></summary>
<br/>
Apps appear once they play audio. Start playback in the app and it shows up; you can also add and pin apps so they stay in the list.
</details>

<details>
<summary><strong>Can I control or route a single web app?</strong></summary>
<br/>
Yes, with Safari: open the site in Safari and choose File > Add to Dock. The web app then appears in LitLink as its own app with its own volume, and with Pro its own routing. Web apps installed from Chrome or Edge play their sound through the browser together with all its tabs, so they can't be separated from it.
</details>

<details>
<summary><strong>Can I use LitLink with LitPads?</strong></summary>
<br/>
Yes. LitPads is a custom soundboard app for Mac, iPad and iPhone. LitLink routes LitPads audio to Discord, OBS, Zoom or any other app.
</details>

<details>
<summary><strong>Is there a volume mixer for Mac like the one on Windows?</strong></summary>
<br/>
macOS has one volume for everything. LitLink adds a volume mixer for free: every app that plays sound gets its own slider and mute button, in the app and in the menu bar, with a master fader for all of them.
</details>

<details>
<summary><strong>Is LitLink a SoundSource alternative?</strong></summary>
<br/>
Yes. LitLink's per-app volume and mute are free; Pro ($29 once) adds an EQ, volume up to 400%, Audio Unit effects and a separate output for each app. SoundSource costs $49. LitLink's EQ works on headphones and speakers. Choose SoundSource if you want ready-made correction profiles for your exact headphone model (its Headphone EQ), or Magic Boost. Full comparison: [SoundSource alternative for Mac](https://litpads.app/litlink/soundsource-alternative-mac).
</details>

<details>
<summary><strong>Is LitLink a Loopback alternative?</strong></summary>
<br/>
Yes, for sending your Mac's sound and your mic into other apps (free) and single apps to their own tracks or outputs (Pro, $29). Choose Loopback ($99) if you need devices with up to 64 channels or want to wire devices together freely. Full comparison: [Loopback alternative for Mac](https://litpads.app/litlink/loopback-alternative-mac).
</details>

<details>
<summary><strong>Does LitLink have an equalizer for Mac?</strong></summary>
<br/>
Yes, in Pro (7-day free trial, no card): 3, 10 or 31 bands or parametric, with 35 presets, for one app, a track or everything you hear, with a limiter. The equalizer is not part of the free version. More: [Equalizer for Mac](https://litpads.app/litlink/mac-equalizer).
</details>

<details>
<summary><strong>How do I record internal (system) audio on a Mac?</strong></summary>
<br/>
Turn on System Audio Passthrough in LitLink and press Record: everything your Mac plays goes into a WAV file, free and without a time limit. With Mic Passthrough on, your voice is in it too. Step by step: [Record audio on your Mac](https://litpads.app/litlink/record-audio-mac).
</details>

---

## Download

**[Download the latest LitLink installer](https://github.com/linguaholic/litlink-app/releases/latest)** · macOS 14+ · about 10.2 MB · Signed & notarized by Apple

Looking for a specific version? Every release is archived on the **[releases page](https://github.com/linguaholic/litlink-app/releases)**.

Learn more at **[litpads.app/litlink](https://litpads.app/litlink)**

---

## Support

Get help from the developer and other users on the new **[LitLink Discord](https://discord.gg/8dSZhchKXA)**, in English or German. Other languages: [support@litpads.app](mailto:support@litpads.app)

---

## License

LitLink is proprietary software. Free features are available at no cost. Pro features require a paid license. See [Terms of Service](https://litpads.app/terms) for details.

---

Other languages: [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Nederlands](README.nl.md) · [Português](README.pt-BR.md)
