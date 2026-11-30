# AYUMI · Hands-Free Health & Mobility Assistant

🌐 **Language:** **English** | [Español](README.es.md) | [简体中文](README.zh.md)

> **Created by Nicolás Carvajal**<br>
> 🦾 Bionic Athlete · Accessibility & Personal Autonomy Project<br>
> 📸 Instagram / Facebook: **@El.Bioniico** · 🎵 TikTok: **@nosoynico**<br>
> 👓 Built for **MemoMind One** Smart Glasses (600×350 HUD)

[![Download v1.0.0 (.mmpkg)](https://img.shields.io/badge/Download-v1.0.0%20(.mmpkg)-00e5ff?style=for-the-badge&logo=github)](https://github.com/NoSoyNico/AYUMI/releases/latest)
[![Support Nico on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/bioniico)
[![MIT License](https://img.shields.io/badge/License-MIT-00e676?style=for-the-badge)](LICENSE)

![AYUMI in MemoMind Studio](docs/screenshots/ayumi_studio_overview.png)

---

## 🦾 The Story Behind AYUMI: Why This App Exists

> *"I fell asleep thinking about what I could actually build that would be functional in my real life as an amputee, when my hands are often busy with my wheelchair or crutches. That's why I bought smart glasses—to make life easier. While thinking about how to make it practical, this app came to mind: reading health data from Apple Health, Oura, RingConn, Strava... so that in the morning, when you put the glasses on and ask how your health is doing, it gives you a summary completely hands-free."*<br>
> — **Nicolás Carvajal (@El.Bioniico)**

Most modern technology is designed under the assumption that the user always has two free hands to hold a phone, tap a screen, and type.

For amputees, wheelchair users, and people who walk with crutches or prosthetics, reality is very different: **our hands are our means of transport, our balance, and our support.** Every time we are forced to stop, pull a phone out of a pocket, and look down, we lose stability, time, and autonomy.

I bought **MemoMind One** smart glasses with one clear goal: **reclaiming freedom.** Having a floating optical display in my field of view and microphones right at the temple can change everyday life—but the most important piece was missing: **the right software.**

Traditional health apps ignore physical disability: they count "steps" when you're in a wheelchair, or fail to account for the biomechanical effort of walking with a prosthesis. That is why I created **AYUMI** (from the Japanese **歩み**: *walking, taking steps, moving forward*).

---

## 💡 How AYUMI Helps People

AYUMI is more than an app; it is a statement of autonomy and purpose-driven assistive technology:

1. **100% Hands-Free Autonomy:**
   * A wheelchair or crutch user no longer has to let go of wheels or canes just to check how they slept, their heart rate, or how much energy they have left. Just glance up and the data is right there.

2. **Real Mobility Inclusion (Wheelchair vs. Prosthesis):**
   * **Wheelchair Mode:** Tracks and displays **wheelchair pushes**, distance traveled, and active calories burned pushing.
   * **Prosthesis / Steps Mode:** When wearing a prosthesis to walk, switches instantly to **step count** and walking energy expenditure.

3. **Prevention & Health Monitoring:**
   * Daily physical exertion for an amputee or wheelchair user is significantly higher. AYUMI centralizes telemetry from **Oura Ring**, **RingConn**, and **Apple Health** (deep sleep, HRV recovery, resting heart rate, and SpO2) to prevent extreme fatigue and protect cardiovascular health.

4. **Hands-Free Auto-Cycling Carousel:**
   * While on the move, the HUD automatically cycles every 8 seconds between your health summary, sleep breakdown, vital signs, and mobility—no buttons required.

5. **International Accessibility (5 Languages):**
   * Natively localized into **English, Spanish, Chinese, French, and Russian**, bringing this tool to disability communities worldwide.

6. **Empowering the Community:**
   * Proving that people with disabilities are not just passive consumers of adaptive tech—we can **code, design, and innovate** real solutions that improve thousands of lives.

---

## 🌟 Application Features

| Module | What it does | Benefit for the user |
| :--- | :--- | :--- |
| **Mobility Switcher** | One-tap toggle between `♿ Wheelchair` and `🚶‍♂️ Prosthesis`. | Accurate telemetry whether rolling or walking with a prosthesis. |
| **Morning Health Briefing** | Projects your daily health score (0–100) and body battery when you put on the glasses. | Know your readiness level for the day immediately. |
| **Sleep Breakdown** | Stage bars (Deep, REM, Light) and sleep efficiency (Oura / Apple Health). | Understand recovery quality to pace physical effort. |
| **Heart & HRV Vitals** | Resting heart rate, HRV (nervous system recovery), and SpO2. | Early detection of physiological stress or overtraining. |
| **Voice Assistant** | Answers natural questions (*"How did I sleep?"*, *"How is my health?"*). | Concise 2-line responses formatted for the optical waveguide. |
| **Hands-Free Mode** | Auto-cycling HUD or single-tap temple button navigation. | Zero need to touch your smartphone screen. |

---

## 📸 Visual Gallery: Glasses HUD & Mobile Companion

### 👓 Glasses HUD Screens (600×350 Monochrome)

| Daily Health & Recovery | Wheelchair Mobility |
| :---: | :---: |
| ![Health & Recovery](docs/screenshots/hud_health_overview.png) | ![Wheelchair Mobility](docs/screenshots/hud_wheelchair_mobility.png) |
| **Vital Signs & Cardio** | **Sleep Stage Breakdown** |
| ![Vital Signs](docs/screenshots/hud_vital_signs.png) | ![Sleep Breakdown](docs/screenshots/hud_sleep_breakdown.png) |

### 📱 Mobile Companion Interface

| Telemetry Dashboard & Mode Switcher | Hands-Free Voice Assistant |
| :---: | :---: |
| ![Health Dashboard](docs/screenshots/phone_health_dashboard.jpg) | ![Voice Assistant](docs/screenshots/phone_voice_assistant.jpg) |

---

## 🏗️ Technical Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                    GLASSES (MemoMind One)                       │
│                                                                 │
│  [Temple Button]            [Front Microphones]         [HUD]   │
└────────┬─────────────────────────────┬────────────────────▲─────┘
         │ Button Event (0x0100)       │ Opus Audio 16kHz   │ LZ4 GRAY_4
         ▼                             ▼                    │ (560x272)
┌───────────────────────────────────────────────────────────┴─────┐
│                    PHONE (AYUMI Core)                           │
│                                                                 │
│  1. Event Dispatcher & State Machine (plugin.js)                │
│     [IDLE / HEALTH] ➔ [LISTENING] ➔ [THINKING] ➔ [RESPONSE]     │
│                                                                 │
│  2. Health & Mobility Service (health-service.js)               │
│     - Oura Ring Cloud API / Apple Health / Smart Profile        │
│     - Wheelchair (Pushes) vs. Prosthesis (Steps)                │
│                                                                 │
│  3. HUD Rendering Engine (hud-renderer.js)                      │
│     - Canvas 2D ➔ 4-bit Grayscale (GRAY_4) ➔ LZ4 Compression    │
│     - display.updateImageLz4 (via GM Web Bridge)                │
│                                                                 │
│  4. Internationalization Engine (i18n.js)                       │
│     - Native dictionaries for es, en, zh, fr, ru                │
│                                                                 │
│  5. AI & NLP Provider Layer (ai-provider.js)                    │
│     - AYUMI Local NLP (Offline semantic health queries)         │
│     - Direct Phone-to-Cloud: Gemini 2.0, OpenAI (Whisper+GPT),  │
│       and Anthropic Claude (no PC or Tailscale required)        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```text
AYUMI/
├── .gitignore                      # Strict exclusion of credentials and binaries
├── README.md                       # English documentation (main)
├── README.es.md                    # Spanish documentation
├── README.zh.md                    # Simplified Chinese documentation
├── build.js                        # Official .mmpkg packaging script
├── docs/
│   └── screenshots/                # Simulator and HUD screenshots
└── plugin/
    ├── manifest.json               # Web Bridge 2.0 permissions and metadata
    ├── index.html                  # Mobile companion UI and author credits
    ├── style.css                   # Modern dark-mode accessible UI
    ├── plugin.js                   # Central event orchestrator & state machine
    ├── i18n.js                     # Localization engine (es, en, zh, fr, ru)
    ├── health-service.js           # Oura, Apple Health & mobility aggregator
    ├── hud-renderer.js             # 600x350 monochrome HUD rendering engine
    ├── ai-provider.js              # AI providers & speech recognition
    ├── memory-service.js           # Local settings & history persistence
    ├── recording-lifecycle.js      # Race-condition-safe audio capture lifecycle
    └── vendor/                     # Official Web Bridge 2.0 SDK & Opus decoder
```

---

## 🔒 Privacy & Data Security

* **Zero hardcoded secrets:** This repository contains no API keys, Oura tokens, or private user data.
* Credentials are entered solely through the runtime settings UI and stored locally on your device (`gm.storage` / `localStorage`).

---

## 📦 Download & Install (Ready to Use)

1. Download **`com.ayumi.app-1.0.0.mmpkg`** directly from the [Releases page](https://github.com/NoSoyNico/AYUMI/releases/latest).
2. Load it into **MemoMind Plugin Studio** (to preview or send via QR) or install it onto your glasses via the mobile app's **Developer Workbench**.
3. *(Optional)* Open AYUMI **Settings ⚙️** on your phone to select **Gemini**, **OpenAI (ChatGPT)**, or **Claude** and enter your own API key (stored locally on your device only).

### Building from Source

To build the distributable plugin package yourself:

```bash
node build.js
```

This generates `dist/com.ayumi.app-1.0.0.mmpkg`, ready to load into **MemoMind Plugin Studio** or install onto the glasses via the mobile app's **Developer Workbench**.

---

## 🙏 Updates & MemoMind Developer Community Credits

* **Direct Phone-to-Cloud AI Providers (No PC / No Tailscale):** Added direct mobile support for **OpenAI (Whisper STT + GPT-4o mini)** and **Anthropic Claude**, alongside **Google Gemini 2.0 Flash** and **AYUMI Local**.
* **Simulator & Browser Microphone Fallback:** Added automatic `getUserMedia` fallback when testing in MemoMind Studio without physical glasses attached.
* **Improved Glasses Temple Input:** Mapped both `single` and `long` button events and release triggers for reliable hands-free activation.
* **Community Thanks:** Special thanks to the MemoMind Discord developer community in `#dev-discussions` & `#dev-support` (including **George**, **Tachyon**, **KIMDOYOON**, **PeerlessPattern**, and **memo fly fish** from the MemoMind team) for sharing real-device audio, button sensitivity, and HUD optimization insights.

---

## 💬 Community & Contact

If you are an amputee, wheelchair or prosthesis user, healthcare professional, or developer who would like to collaborate with ideas or integrations:

* ☕ **Ko-fi (Support the project):** [ko-fi.com/bioniico](https://ko-fi.com/bioniico)
* 📸 **Instagram:** [@El.Bioniico](https://www.instagram.com/El.Bioniico)
* 📘 **Facebook:** [@El.Bioniico](https://www.facebook.com/El.Bioniico)
* 🎵 **TikTok:** [@nosoynico](https://www.tiktok.com/@nosoynico)

---

## ⚖️ Legal Notice, Trademarks & Health Disclaimer

* **Independent Project:** AYUMI is an independent open-source project developed by Nicolás Carvajal (@El.Bioniico / @nosoynico) for accessibility and personal autonomy.
* **Trademarks:** *MemoMind*, *MemoMind One*, *XGIMI*, *Oura*, *RingConn*, *Apple*, *Apple Health*, *HealthKit*, *Google*, *Gemini*, and *Strava* are trademarks of their respective owners. Their mention in this project is strictly for descriptive interoperability and technical compatibility (*nominative fair use*).
* **Medical Disclaimer:** AYUMI is an informational accessibility tool. It is not a medical device and must not be used for diagnosing or treating any health condition.
* **License:** Distributed under the open-source [MIT License](LICENSE) for free community use and study.
