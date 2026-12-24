<p align="center">
  <a href="https://taterassistant.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TaterTotterson/Tater/main/images/tater-logo-primary.png">
    <img src="https://raw.githubusercontent.com/TaterTotterson/Tater/main/images/tater-logo-light.png" alt="Tater Assistant website" width="39%" align="middle">
  </picture></a>
  &nbsp;&nbsp;
  <a href="https://tatertube.tv"><img src="https://raw.githubusercontent.com/TaterTotterson/tater-tube-server/main/frontend/public/logo.png" alt="Tater Tube website" width="22%" align="middle"></a>
</p>

<h1 align="center">Tater Totterson</h1>

<p align="center">Open-source projects for voice control, home automation, streaming, and classic games.</p>

<p align="center">
  <a href="#tater-assistant"><strong>Tater&nbsp;Assistant</strong></a> ·
  <a href="#tater-tube"><strong>Tater&nbsp;Tube</strong></a> ·
  <a href="#voice-satellites">Satellites</a> ·
  <a href="#companion-apps-and-remote-access">Apps</a> ·
  <a href="#wake-words-and-developer-tools">Wake&nbsp;words&nbsp;&amp;&nbsp;tools</a>
</p>

## Tater Assistant

Run a local AI assistant on your own hardware. Ask a question from your phone, dim the lights by voice, or set up a morning routine. You choose which models run on your hub.

**[Install Tater](https://github.com/TaterTotterson/Tater#install-tater)** · [First chat](https://github.com/TaterTotterson/Tater#start-your-first-chat) · [Website](https://taterassistant.com)

- **[Tater Integrations](https://github.com/TaterTotterson/Tater_Integrations)** connects your devices and services to Tater.
- **[Tater Shop](https://github.com/TaterTotterson/Tater_Shop)** adds background services (Cores), chat connections (Portals), and tools (Verbas).
- **[Home Assistant add-ons](https://github.com/TaterTotterson/hassio-addons-tater)** let you install Tater from Home Assistant.

### Voice satellites

Talk to Tater from another room with a microphone and speaker. [Find your device](https://github.com/TaterTotterson/Tater#tater-voice-satellites), install the matching software, then [pair your satellite](https://github.com/TaterTotterson/Tater/blob/main/docs/voice_satellites.md#pair-a-satellite).

- **[Tater Native Firmware](https://github.com/TaterTotterson/Tater-Native-Firmware)** for Voice PE, standalone Satellite1, ReSpeaker XVF3800, and ESP32-S3-BOX-3.
- **[Tater Echo Firmware](https://github.com/TaterTotterson/Tater-Echo-Firmware)** for supported, unlocked Amazon Echo, Dot, Show, and Spot devices.
- **[ThirdReality firmware](https://github.com/TaterTotterson/Tater-ThirdReality-Voice-Firmware)** for the Voice & Music Assistant S420.
- **[Satellite1 Raspberry Pi images](https://github.com/TaterTotterson/Tater-SAT1-RPi)** for the Satellite1 HAT.
- **[Tater Linux Satellite](https://github.com/TaterTotterson/Tater-Linux-Satellite)** for a Linux PC, Raspberry Pi with a mic and speaker, or Reachy Mini.

Already use Home Assistant? The **[Home Assistant Satellite Bridge](https://github.com/TaterTotterson/Tater-Home-Assistant-Satellites)** connects satellites to Assist or Mini-Tater without installing the full Tater app.

### Companion apps and remote access

- **[Little Spud](https://github.com/TaterTotterson/Little-Spud-App)** lets you talk or type to Tater on your phone. [iOS](https://apps.apple.com/app/little-spud/id6781400718) · [Android](https://play.google.com/store/apps/details?id=com.tatertotterson.littlespud.android) · [Pair your phone](https://github.com/TaterTotterson/Tater#little-spud-companion-app)
- **[Little Spud WebUI](https://github.com/TaterTotterson/Little-Spud-WebUI)** brings Tater chat to your browser.
- **[Tater Tunnel](https://github.com/TaterTotterson/Tater_Tunnel)** lets you reach home services while away using WireGuard and your own VPS.
- **[Cortana AI for XBMC4Xbox](https://github.com/TaterTotterson/skin.cortana.ai-xbmc)** brings Tater chat and Tater Tube to the original Xbox.

## Tater Tube

Stream your own movies, shows, and music across your home. Build scheduled channels with Tube TV or play classic games on a handheld.

**[Set up the server](https://tatertube.tv/server/guide.html)** · [Download Player](https://tatertube.tv/player/#player-downloads) · [Download Retro](https://tatertube.tv/images/) · [Website](https://tatertube.tv)

- **[Tater Tube Server](https://github.com/TaterTotterson/tater-tube-server)** runs on a Mac or in Docker on Linux or a NAS. Add your media folders, then pair each player with a six-digit code. You can also share ROMs and YouTube playlists with Retro.
- **[Tater Tube Player](https://github.com/TaterTotterson/Tater-Tube-Player)** is for watching movies, shows, and Tube TV on Apple TV, Google TV, Android TV, Steam Deck, or Linux.
- **[Tater Tube Retro](https://github.com/TaterTotterson/Tater-Tube-Retro)** combines media and classic games in a pixel-art interface. Play on Raspberry Pi, supported Anbernic and TrimUI handhelds, Steam Deck, or Linux. Sync saves for compatible games.

If you use Tater Assistant, add **Tater Tube Core** from [Tater Shop](https://github.com/TaterTotterson/Tater_Shop) for personalized Watch and Play suggestions in Retro.

## Wake words and developer tools

- **[Tater Wake Words](https://taterwakewords.com/)** lets you browse or request wake words for your satellites. [GitHub catalog](https://github.com/TaterTotterson/Tater-Wake-Words)
- **Train your own wake word** on [Apple Silicon](https://github.com/TaterTotterson/microWakeWord-Trainer-AppleSilicon) or in Docker with [NVIDIA](https://github.com/TaterTotterson/microWakeWord-Trainer-Nvidia-Docker) or [AMD](https://github.com/TaterTotterson/microWakeWord-Trainer-AMD-Docker).
- **[TaterBench](https://tatertotterson.github.io/TaterBench/)** compares the speed and accuracy of local AI models. [Run the benchmarks yourself](https://github.com/TaterTotterson/TaterBench)

---

[All repositories](https://github.com/TaterTotterson?tab=repositories) · [Profile license (AGPL v3.0)](https://github.com/TaterTotterson/TaterTotterson/blob/main/LICENSE) · [Tater Trademark Policy](https://github.com/TaterTotterson/TaterTotterson/blob/main/TRADEMARKS.md)
