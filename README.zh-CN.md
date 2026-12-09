<p align="right"><a href="./README.md">English</a> · <b>简体中文</b></p>

<h1 align="center">你好，我是袁梓睿 👋</h1>

<p align="center">
  珠海科技学院 计算机科学与技术 本科生 · 全栈开发 · AI 探索者 · 胶片摄影爱好者
</p>

<p align="center">
  <a href="https://ayuanjc.online"><img src="https://img.shields.io/badge/在线-ayuanjc.online-111?style=flat-square" alt="ayuanjc.online"></a>
  <img src="https://img.shields.io/badge/坐标-广东珠海-555?style=flat-square" alt="广东珠海">
</p>

我喜欢把东西从头做到底：上到基于大模型的 Web 应用，中间是带 900+ 测试的 FastAPI 服务，下到固件容器分析，还有一个插上就能自己跑网络栈的 U 盘。我做的大多数项目，都来自自己在校园里或相机后面真实遇到的问题。

## 🔭 代表作品

| 项目 | 简介 | 技术栈 |
|---|---|---|
| **[Probe 探针](https://ayuanjc.online)** | AI 事实核查终端，已上线：ayuanjc.online。 | 大模型 · Web |
| **[ai-photo-gallery](https://github.com/ayuanjc/ai-photo-gallery)** | 云影图鉴：基于 [Immich](https://immich.app/) 的中文语义照片检索。CLIP 语义搜索、人脸聚类、事件驱动的 AI 标签/相册写回。910+ 单元测试，160 个破坏性测试。华为开发者大赛（珠科校赛）参赛作品。 | Python · FastAPI · Docker · 华为云 |
| **[campusbox](https://github.com/ayuanjc/campusbox)** | 一个插上电脑就识别成网卡的 U 盘：自动连校园 Wi-Fi、自动通过 Dr.COM 认证并转发流量，主机零安装。 | OpenWrt · RV1106 · USB gadget · Shell |
| **[moor](https://github.com/ayuanjc/moor)** | 一个 AI 账号，一个出口 IP：让每个 AI 账号固定走一条稳定的专属线路。 | Python · mihomo |
| **[sony-a7m3-firmware-analysis](https://github.com/ayuanjc/sony-a7m3-firmware-analysis)** | 索尼 A7M3 v4.04 升级程序静态分析：封装链与 UFU 容器格式。 | Python · 逆向工程 |
| **[KARDSHELP](https://github.com/ayuanjc/KARDSHELP)** | KARDS 卡组缺卡检查与天梯环境助手：离线运行、一键读取收藏、中英双语界面。 | Electron · JavaScript · UE4SS |
| **[humanlike-companion](https://github.com/ayuanjc/humanlike-companion)** | 可复现的调试笔记：怎么让 AI 虚拟陪伴更像人，涵盖人设设计与提示词工程。 | 大模型 · 提示词工程 |

## 🤝 开源贡献

**[SpektraLab](https://github.com/JamesQiu2005/SpektraLab)**：胶片与相纸模拟器（SwiftUI + Metal/C++ 渲染引擎）。我参与了 **Windows / Linux 移植**，主要负责 Windows 构建和 CI：

- [`d825d74`](https://github.com/ayuanjc/SpektraLab/commit/d825d74) 用 MSVC 编译渲染引擎，并在 `windows-2022` 上跑 CTest
- [`7766b84`](https://github.com/ayuanjc/SpektraLab/commit/7766b84) 修复 Windows 编译错误：避开 `rpcndr.h` 里的 `small` 宏，重命名 `meter_frame` 的字段
- [`5c8862d`](https://github.com/ayuanjc/SpektraLab/commit/5c8862d) 在没有 Vulkan loader 的 CI 机器上跳过依赖它的测试套件
- [`53299f7`](https://github.com/ayuanjc/SpektraLab/commit/53299f7) Vulkan：设备丢失（device lost）后在分配资源前拒绝新任务
- [`837270f`](https://github.com/ayuanjc/SpektraLab/commit/837270f) macOS 版本缺少 tag 时，为 Windows 构建单独发布 release
- [`efb35f2`](https://github.com/ayuanjc/SpektraLab/commit/efb35f2) 防止普通 push 取消正在进行的发布流程

## 🛠️ 技术栈

**语言：** Python · JavaScript · Shell · C/C++（嵌入式）
**后端与基础设施：** FastAPI · Docker · Nginx · Redis · OpenWrt · Linux
**AI：** 大模型应用与智能体 · CLIP / 语义检索 · 提示词工程
**硬件：** ESP32-S3 / ESP32-C3 · 传感器与显示屏

## 🌱 最近在做

- 用 ESP32 学嵌入式开发，目标是自己做一台**胶片测光表**和一台**全自动胶卷冲洗机**
- 担任学校智汇摄影协会副会长（分管技术），负责协会网站
- 继续做能真正端到端解决问题的 AI 工具

## 📫 联系我

- 网站：[ayuanjc.online](https://ayuanjc.online)
- X：[@Ayunnjc070601](https://x.com/Ayunnjc070601)
