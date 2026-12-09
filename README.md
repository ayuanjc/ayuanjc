<p align="right"><b>English</b> · <a href="./README.zh-CN.md">简体中文</a></p>

<h1 align="center">Hi, I'm Yuan 👋</h1>

<p align="center">
  CS undergrad at Zhuhai College of Science and Technology · full-stack developer · AI explorer · film photographer
</p>

<p align="center">
  <a href="https://ayuanjc.online"><img src="https://img.shields.io/badge/Live-ayuanjc.online-111?style=flat-square" alt="ayuanjc.online"></a>
  <img src="https://img.shields.io/badge/Based_in-Zhuhai,_China-555?style=flat-square" alt="Zhuhai, China">
</p>

I like building things that go all the way down: from an LLM-powered web app, to a FastAPI service with 900+ tests, to firmware containers and a USB stick that boots its own network stack. Most of what I make starts with a problem I actually ran into, either on campus or behind a camera.

## 🔭 Featured work

| Project | What it is | Stack |
|---|---|---|
| **[Probe 探针](https://ayuanjc.online)** | AI fact-checking terminal, live at ayuanjc.online. | LLM · web |
| **[ai-photo-gallery](https://github.com/ayuanjc/ai-photo-gallery)** | Chinese semantic photo search on top of [Immich](https://immich.app/): CLIP search, face clustering, event-driven AI tag/album write-back. 910+ unit tests, 160 adversarial tests. Built for the Huawei Developer Contest (campus round). | Python · FastAPI · Docker · Huawei Cloud |
| **[campusbox](https://github.com/ayuanjc/campusbox)** | A USB stick that shows up as a network card: joins campus Wi-Fi, passes the Dr.COM portal by itself, and routes traffic. Zero install on the host. | OpenWrt · RV1106 · USB gadget · Shell |
| **[moor](https://github.com/ayuanjc/moor)** | One AI account, one exit IP: keeps each AI account pinned to a stable, dedicated route. | Python · mihomo |
| **[sony-a7m3-firmware-analysis](https://github.com/ayuanjc/sony-a7m3-firmware-analysis)** | Static analysis of the Sony A7M3 v4.04 updater: packaging chain and the UFU container format. | Python · reverse engineering |
| **[KARDSHELP](https://github.com/ayuanjc/KARDSHELP)** | Offline deck-gap checker and ladder meta companion for KARDS, with one-click collection read and bilingual UI. | Electron · JavaScript · UE4SS |
| **[humanlike-companion](https://github.com/ayuanjc/humanlike-companion)** | Reproducible field notes on making an AI companion feel human: persona design and prompt engineering. | LLM · prompt engineering |

## 🤝 Open-source contributions

**[SpektraLab](https://github.com/JamesQiu2005/SpektraLab)**: a spectral film and print simulator (SwiftUI + Metal/C++ engine, with a Vulkan port for Windows/Linux). I work on the **Windows side** (3 PRs merged), from a real low-end failure case (RTX 5060 Laptop, 8 GB) and my own medium-format files (FUJIFILM GFX50S II, up to 204 MP pixel-shift).

- **[#62](https://github.com/JamesQiu2005/SpektraLab/issues/62)**: traced a GPU crash (TDR → `VK_ERROR_DEVICE_LOST`) on an 86 MP frame to the Vulkan backend's submission shape (a full queue round-trip per node), not the frame size.
- **[#64](https://github.com/JamesQiu2005/SpektraLab/pull/64)** · merged: PR that latches a lost Vulkan device instead of driving it for the rest of the session.
- **[#65](https://github.com/JamesQiu2005/SpektraLab/issues/65)**: found that the MSVC toolchain was never compiled by CI, and the two MSVC-only build failures hiding behind it.
- **[#66](https://github.com/JamesQiu2005/SpektraLab/pull/66)** · merged: PR that states the C++ standard so MSVC can build the tree (233/233 build steps, 33/33 CTest).
- **[#91](https://github.com/JamesQiu2005/SpektraLab/pull/91)** · merged: PR that adds an MSVC + CTest job on `windows-2022`. Its first runs caught a build break already sitting on the branch.

## 🛠️ What I work with

**Languages:** Python · JavaScript · Shell · C/C++ (embedded)
**Backend & infra:** FastAPI · Docker · Nginx · Redis · OpenWrt · Linux
**AI:** LLM apps & agents · CLIP / semantic search · prompt engineering
**Hardware:** ESP32-S3 / ESP32-C3 · sensors & displays

## 🌱 Right now

- Learning embedded development on ESP32, working toward a DIY **film light meter** and an automatic **film-developing machine**
- Leading the tech side of my school's photography association as vice president (in charge of technology), and running its website
- Shipping more AI tools that do something useful end to end

## 📫 Reach me

- Website: [ayuanjc.online](https://ayuanjc.online)
- Email: [ayuanjc@stu.zcst.edu.cn](mailto:ayuanjc@stu.zcst.edu.cn)
