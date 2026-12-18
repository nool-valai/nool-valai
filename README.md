<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Nool%20Valai%20%E2%80%A2%20%E0%AE%A8%E0%AF%82%E0%AE%B2%E0%AF%8D%20%E0%AE%B5%E0%AE%B2%E0%AF%88&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Local-First%20Software%20%E2%80%A2%20Native%20Utilities%20%E2%80%A2%20Open-Source%20Craft&descAlignY=63&descSize=16" width="100%" />

[![Maintainer](https://img.shields.io/badge/Maintainer-Suj%20K-a78bfa?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sujkrxsh)
[![License](https://img.shields.io/badge/Philosophy-FOSS%20%2F%20Local--First-38bdf8?style=for-the-badge)](#)
[![Twitch](https://img.shields.io/badge/Live%20Builds-sujkrxsh-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://twitch.tv/sujkrxsh)

</div>

---

### `// what is nool valai?`

**Nool Valai (நூல் வலை)** is an independent open-source software hub dedicated to building **local-first**, **zero-subscription** tools across Android, Desktop, Broadcast, and Retro Hardware.

Every project in the ecosystem is built around three rules:
- **Local-First by Default:** Your files, media, and daemons stay on your machine—no mandatory cloud accounts or paywalls.
- **Native Craft & Motion:** High-refresh-rate interfaces (60/120fps), custom shaders (AGSL/WebGL), and tactile feedback over bloated wrappers.
- **Systems Integration:** Bridging local APIs, WebSockets, and hardware directly so tools actually talk to each other.

---

### `// the ecosystem`

#### Desktop & Audio
| Project | Platform | Description |
| :--- | :--- | :--- |
| **[SFM](https://github.com/sujkrxsh/SFM)** | `Windows` `Web` | Dual-deck local music player and 3D spatial room with synced `.lrc` karaoke, local LLM DJ commentary (`node-llama-cpp`), and offline TTS. |
| **[Kinetic Deck](https://github.com/nool-valai)** | `Windows` `Tablet` | Wireless PC-to-tablet macro and stream deck powered by a local Flask/WebSocket tray daemon. |

#### Android & Google TV
| Project | Platform | Description |
| :--- | :--- | :--- |
| **[Cuttle](https://github.com/nool-valai/Cuttle)** | `Android` | Native video & audio downloader wrapping `yt-dlp` and FFmpeg with a glassmorphic Jetpack Compose UI and AGSL liquid shaders. |
| **[Nillu](https://github.com/nool-valai)** | `Android` `Google TV` | 120Hz `DreamService` idle display featuring AGSL shaders and dynamic album-art color extraction. |
| **[Petti](https://github.com/nool-valai/Petti)** | `Android` | Native storage analyzer with a color-coded Bento grid layout and background `WorkManager` scanning. |
| **[Prisma](https://github.com/nool-valai)** | `Android Tablet` | Low-latency S-Pen note-taking app built on Google's Jetpack Ink API with portable `.onote` JSON storage. |
| **[CosyTasks](https://github.com/nool-valai)** | `Android` | Gamified to-do and Pomodoro focus app with point-based theme unlocks and local deadline alerts. |

#### Valai — Broadcast & Streamer Tooling
| Project | Platform | Description |
| :--- | :--- | :--- |
| **[KollyClash](https://github.com/nool-valai)** | `OBS` `Twitch` | Browser-based Kollywood trivia, audio, and GIF game show wired directly into Twitch chat via Streamer.bot. |

#### Hardware & Homebrew
| Project | Platform | Description |
| :--- | :--- | :--- |
| **[Neram](https://github.com/nool-valai)** | `PSP (ARK-4/5)` | Hardware-accelerated C/C++ playtime tracker built with `PSPGU` for PlayStation Portable custom firmware. |

---

### `// architecture & tooling`

```text
Mobile      Kotlin · Jetpack Compose · AGSL Shaders · Jetpack Ink · WorkManager
Desktop     Web Audio · Three.js · node-llama-cpp · Python · Flask · C / C++
Broadcast   OBS Studio · Streamer.bot · WebSockets · FFmpeg · yt-dlp
