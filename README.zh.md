# AYUMI · 免手持健康与行动辅助智能助手

🌐 **语言：** [English](README.md) | [Español](README.es.md) | **简体中文**

> **作者：Nicolás Carvajal**<br>
> 🦾 仿生义肢运动员 · 无障碍与个人自主生活项目<br>
> 📸 Instagram / Facebook：**@El.Bioniico** · 🎵 TikTok：**@nosoynico**<br>
> 👓 专为 **MemoMind One** 智能眼镜打造（600×350 HUD 显示）

[![下载 v1.0.0 (.mmpkg)](https://img.shields.io/badge/下载-v1.0.0%20(.mmpkg)-00e5ff?style=for-the-badge&logo=github)](https://github.com/NoSoyNico/AYUMI/releases/latest)
[![在 Ko-fi 支持 Nico](https://img.shields.io/badge/Ko--fi-支持此项目-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/bioniico)
[![MIT 开源协议](https://img.shields.io/badge/License-MIT-00e676?style=for-the-badge)](LICENSE)

![AYUMI 在 MemoMind Studio 中的运行画面](docs/screenshots/ayumi_studio_overview.png)

---

## 🦾 AYUMI 背后的故事：为什么创建这款应用？

> *“那天夜里我睡不着，一直在想作为一名截肢者，如何能打造出真正实用的工具——因为平时我的双手经常要用来推轮椅或拄拐杖。我之所以买智能眼镜，就是为了让生活更轻松。顺着这个想法，这款应用便诞生了：读取 Apple 健康、Oura、RingConn、Strava 等平台的数据……这样每天早上戴上眼镜，只需开口问一句健康状况，无需动手就能看到完整摘要。”*<br>
> — **Nicolás Carvajal (@El.Bioniico)**

当今大多数科技产品都默认用户拥有两只空闲的双手来握持手机、点击屏幕和打字。

然而对于截肢者、轮椅使用者以及使用拐杖或义肢行走的人来说，现实完全不同：**我们的双手就是我们的交通工具、平衡支撑与依靠。** 每一次为了看手机而不得不停下来、从口袋掏出手机并低头查看时，我们都在失去稳定性、时间和自主性。

我购买 **MemoMind One** 智能眼镜只有一个明确的目标：**重获自由**。在视野中悬浮一块光学显示屏，并在镜腿集成麦克风，这能彻底改变日常生活——但最关键的一块拼图一直缺失：**真正懂残障人士需求的软件。**

传统的健康应用往往忽视肢体残障群体：当你坐在轮椅上时它依然在计算“步数”，或者根本无法衡量穿戴义肢行走所付出的生物力学消耗。因此，我创造了 **AYUMI**（源自日语 **歩み**：*行走、迈出步伐、不断前进*）。

---

## 💡 AYUMI 如何帮助更多人？

AYUMI 不仅仅是一款应用，它代表了自主生活与以人为本的辅助科技：

1. **100% 免手持自主体验：**
   * 轮椅或拐杖使用者不再需要松开轮圈或手杖去查看睡眠质量、心率或剩余体力。只需抬眼，信息即刻呈现。

2. **真正的行动方式包容（轮椅 vs. 义肢）：**
   * **轮椅模式：** 记录并展示**轮椅推动次数（wheelchair pushes）**、行进距离以及推动消耗的热量。
   * **义肢 / 步数模式：** 穿戴义肢行走时，一键切换为**步数统计**与步行能量消耗。

3. **健康预防与身体监测：**
   * 截肢者或轮椅使用者日常承受的体能消耗明显更高。AYUMI 整合来自 **Oura Ring**、**RingConn** 和 **Apple 健康** 的数据（深度睡眠、HRV 恢复度、静息心率、血氧 SpO2），帮助预防过度疲劳并守护心脏健康。

4. **移动中的自动轮播显示：**
   * 在行进过程中，眼镜 HUD 每 8 秒自动在健康总览、睡眠分析、生命体征与行动数据之间切换，无需按任何按钮。

5. **国际化无障碍支持（5 种语言）：**
   * 原生支持**中文（简体）、英语、西班牙语、法语和俄语**，让世界各地的残障社群都能使用。

6. **激励社群共同创新：**
   * 证明残障人士不仅是辅助科技的被动使用者，我们同样能够**编写代码、设计与创新**出改善成千上万人生活的实际解决方案。

---

## 🌟 核心功能特性

| 功能模块 | 功能说明 | 为用户带来的价值 |
| :--- | :--- | :--- |
| **行动模式切换** | 一键在 `♿ 轮椅` 与 `🚶‍♂️ 义肢` 之间切换。 | 无论推轮椅还是穿戴义肢行走，都能获得精准数据。 |
| **晨间健康简报** | 早上戴上眼镜即可投射每日健康评分（0–100）与身体电量。 | 第一时间掌握全天的体能准备状态。 |
| **睡眠阶段分析** | 展示深睡、REM、浅睡阶段条形图及睡眠效率（Oura / Apple 健康）。 | 了解真实恢复质量，合理分配每日体力。 |
| **心率与 HRV 体征** | 静息心率、HRV（神经系统恢复指标）与血氧 SpO2。 | 及时发现生理压力或过度训练信号。 |
| **语音智能助手** | 回答自然语言提问（*“我昨晚睡得怎么样？”*、*“今天健康如何？”*）。 | 针对光学波导屏优化的简明双行回复。 |
| **纯免手持模式** | HUD 自动轮播或轻触镜腿按键切换视图。 | 彻底告别频繁掏出和点击手机屏幕。 |

---

## 📸 界面展示：眼镜 HUD 与手机端配套应用

### 👓 眼镜端 HUD 画面（600×350 单色显示）

| 每日健康与恢复 | 轮椅行动数据 |
| :---: | :---: |
| ![健康与恢复](docs/screenshots/hud_health_overview.png) | ![轮椅行动](docs/screenshots/hud_wheelchair_mobility.png) |
| **生命体征与心肺数据** | **睡眠阶段详细拆解** |
| ![生命体征](docs/screenshots/hud_vital_signs.png) | ![睡眠阶段](docs/screenshots/hud_sleep_breakdown.png) |

### 📱 手机端配套控制台

| 遥测仪表盘与模式切换 | 免手持语音助手 |
| :---: | :---: |
| ![健康仪表盘](docs/screenshots/phone_health_dashboard.jpg) | ![语音助手](docs/screenshots/phone_voice_assistant.jpg) |

---

## 🏗️ 技术架构

```text
┌─────────────────────────────────────────────────────────────────┐
│                    眼镜端 (MemoMind One)                        │
│                                                                 │
│  [镜腿按键]                 [前置麦克风]               [HUD]    │
└────────┬─────────────────────────────┬────────────────────▲─────┘
         │ 按键事件 (0x0100)           │ 16kHz Opus 音频    │ LZ4 GRAY_4
         ▼                             ▼                    │ (560x272)
┌───────────────────────────────────────────────────────────┴─────┐
│                    手机端 (AYUMI 核心)                          │
│                                                                 │
│  1. 事件分发与状态机 (plugin.js)                                │
│     [IDLE / 健康] ➔ [LISTENING] ➔ [THINKING] ➔ [RESPONSE]       │
│                                                                 │
│  2. 健康与行动服务 (health-service.js)                          │
│     - Oura Ring Cloud API / Apple 健康 / 智能档案               │
│     - 轮椅（推动次数）vs. 义肢（步数）                          │
│                                                                 │
│  3. HUD 渲染引擎 (hud-renderer.js)                              │
│     - Canvas 2D ➔ 4-bit 灰度 (GRAY_4) ➔ LZ4 压缩                │
│     - display.updateImageLz4（通过 GM Web Bridge）              │
│                                                                 │
│  4. 多语言国际化引擎 (i18n.js)                                  │
│     - 原生词典：es, en, zh, fr, ru                              │
│                                                                 │
│  5. AI 与自然语言层 (ai-provider.js)                            │
│     - AYUMI 本地 NLP（离线健康语义查询）                        │
│     - 手机直连云端（无需电脑或 Tailscale）：Gemini 2.0、        │
│       OpenAI（Whisper+GPT）与 Anthropic Claude                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 仓库目录结构

```text
AYUMI/
├── .gitignore                      # 严格排除私钥、令牌与编译产物
├── README.md                       # 英文文档（主页面）
├── README.es.md                    # 西班牙语文档
├── README.zh.md                    # 简体中文文档
├── build.js                        # 官方 .mmpkg 打包脚本
├── docs/
│   └── screenshots/                # 模拟器与眼镜 HUD 截图
└── plugin/
    ├── manifest.json               # Web Bridge 2.0 权限与元数据
    ├── index.html                  # 手机配套界面与作者信息
    ├── style.css                   # 深色无障碍现代 UI
    ├── plugin.js                   # 核心事件调度与状态机
    ├── i18n.js                     # 多语言引擎（es, en, zh, fr, ru）
    ├── health-service.js           # Oura、Apple 健康与行动数据聚合器
    ├── hud-renderer.js             # 600x350 单色 HUD 渲染引擎
    ├── ai-provider.js              # AI 接口与语音识别模块
    ├── memory-service.js           # 本地设置与历史记录存储
    ├── recording-lifecycle.js      # 无竞态条件的安全录音生命周期控制
    └── vendor/                     # 官方 Web Bridge 2.0 SDK 与 Opus 解码器
```

---

## 🔒 隐私与数据安全

* **代码中零密钥：** 本仓库不包含任何 API 密钥、Oura 令牌或用户隐私数据。
* 所有凭据仅在运行时通过应用设置界面输入，并保存在用户的本地设备中（`gm.storage` / `localStorage`）。

---

## 📦 下载与安装（开箱即用）

1. 前往 [Releases 页面](https://github.com/NoSoyNico/AYUMI/releases/latest) 直接下载 **`com.ayumi.app-1.0.0.mmpkg`**。
2. 导入 **MemoMind Plugin Studio** 进行预览或扫码传输，或通过手机 App 的 **Developer Workbench（开发者工作台）** 安装到眼镜中。
3. *（可选）* 在手机端打开 AYUMI 的 **设置 ⚙️**，选择 **Gemini**、**OpenAI (ChatGPT)** 或 **Claude** 并填写自己的 API 密钥（仅保存在本地设备）。

### 从源码编译

如需自行构建适用于 MemoMind One 的可分发插件包：

```bash
node build.js
```

该命令将生成 `dist/com.ayumi.app-1.0.0.mmpkg`，可直接导入 **MemoMind Plugin Studio** 或通过手机 App 的 **Developer Workbench（开发者工作台）** 安装到眼镜上。

---

## 🙏 更新日志与 MemoMind 开发者社群致谢

* **手机直连多家 AI（无需电脑与 Tailscale）：** 在 **Google Gemini 2.0 Flash** 与 **AYUMI 本地模式** 基础上，新增手机端直连 **OpenAI（Whisper 语音识别 + GPT-4o mini）** 与 **Anthropic Claude** 支持。
* **模拟器与浏览器麦克风兜底：** 在 MemoMind Studio 未连接实体眼镜时，自动启用 `getUserMedia` 麦克风采集。
* **镜腿按键识别优化：** 同时适配 `single` 与 `long` 按键及释放事件，提升免手持触发稳定性。
* **社群致谢：** 特别感谢 MemoMind Discord 开发者频道 `#dev-discussions` 与 `#dev-support` 的伙伴们（包括 **George**、**Tachyon**、**KIMDOYOON**、**PeerlessPattern** 以及 MemoMind 官方团队的 **memo fly fish**）分享真机音频、按键灵敏度与 HUD 性能优化经验。

---

## 💬 社群与联系方式

如果你也是截肢者、义肢或轮椅使用者、医疗康复专业人士或开发者，欢迎一起交流建议与功能合作：

* ☕ **Ko-fi（支持此项目）：** [ko-fi.com/bioniico](https://ko-fi.com/bioniico)
* 📸 **Instagram：** [@El.Bioniico](https://www.instagram.com/El.Bioniico)
* 📘 **Facebook：** [@El.Bioniico](https://www.facebook.com/El.Bioniico)
* 🎵 **TikTok：** [@nosoynico](https://www.tiktok.com/@nosoynico)

---

## ⚖️ 法律声明、商标与健康免责说明

* **独立开源项目：** AYUMI 是由 Nicolás Carvajal (@El.Bioniico / @nosoynico) 独立开发的开源项目，旨在促进无障碍体验与个人生活自主性。
* **商标归属：** *MemoMind*、*MemoMind One*、*XGIMI*、*Oura*、*RingConn*、*Apple*、*Apple Health*、*HealthKit*、*Google*、*Gemini* 和 *Strava* 均为其各自所有者的注册商标。在本项目中提及这些名称仅用于描述技术兼容性与互操作性（*指示性合理使用 / nominative fair use*）。
* **医疗免责声明：** AYUMI 是一款信息辅助与无障碍工具，不属于医疗器械，不得用于任何健康状况的诊断或治疗。
* **开源协议：** 本项目基于 [MIT 协议](LICENSE) 开源发布，供社区自由使用与学习。
