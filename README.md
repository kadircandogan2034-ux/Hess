<div align="center">

<img src="docs/banner.jpg" alt="Hess — personal AI assistant for Windows" width="100%">

<br>

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_11-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Tests](https://img.shields.io/badge/1900%2B_tests-2EA043?style=for-the-badge)
![Source](https://img.shields.io/badge/source-private-555555?style=for-the-badge)

**[Highlights](#-highlights)** · **[How it works](#-how-it-works)** · **[Gallery](#-gallery)** ·
**[Tech](#-tech)** · **[Türkçe](#-türkçe)**

</div>

> [!NOTE]
> **This is a showcase repository.** Hess is a private project and its source code is not published.
> Everything here describes what it does and how it is built. All screens come from the app's demo mode with
> made-up data.

<br>

## 🎬 Watch the tour

<div align="center">
<a href="https://kadircandogan2034-ux.github.io/Hess/"><img src="docs/video-thumb.jpg" alt="Watch the 80-second tour of Hess" width="88%"></a>
<br><sub>80 seconds · research with a live plan, approval cards, the electronics workshop, modules, maintenance and evolution</sub>
</div>

<br>

## 👋 Meet Hess

Hess is a desktop assistant I designed and built for my own daily use, starting in June 2026. You talk to it by
typing, by saying **"Hess"**, or from your phone. It understands the request, picks from **167 tools** (files,
shell, git, documents, browser, Windows apps, calendar, hardware…) and gets the job done, while every critical
step waits for your approval.

It is **local-first**: a local model handles everyday work for free and nothing leaves the computer. Claude
steps in when a task needs more reasoning, and personal data is never sent without asking.

<div align="center">
<img src="docs/chat.gif" alt="Asking Hess to research a topic: it plans, works through the steps and reports" width="88%">
<br><sub>Ask → Hess writes a plan, works through it live, and reports back.</sub>
</div>

<br>

## ✨ Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Brain and safety
- **Hybrid brain:** local LLM (Ollama) + Anthropic Claude. Claude turns start on a fast model and escalate to a
  stronger one only for hard work.
- **Approval cards** for anything critical: deleting, commands, file edits (colored diff + undo), commits, mail,
  clicking in other apps. No answer in 3 minutes means *no*.
- **Prompt-injection defence:** web pages, files, screen text and clipboard are data, never instructions.
  Secrets are masked before the model sees them.
- **Protected areas**, an **emergency stop** hotkey, an **audit log**, and a read-only **plan mode**.

</td>
<td width="50%" valign="top">
<img src="docs/screens/onay_karti.png" alt="Approval card" width="100%">
<sub>Critical actions are shown in plain language with a preview, then wait for approval.</sub>
</td>
</tr>

<tr>
<td width="50%" valign="top" align="center">
<img src="docs/orb.gif" alt="Hess orb" width="78%">
</td>
<td width="50%" valign="top">

### 🎙️ Voice
- **Wake word "Hess"**, recognised locally on the GPU (Whisper); audio never leaves the computer.
- **Conversation mode:** say "Hess" once, then just talk. It hears when you stop, answers, and keeps listening
  until you say *that's all*.
- **Its own character voice**, generated locally (XTTS-v2), with barge-in on headphones.
- **Push-to-talk dictation** that types into any program.

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🔧 Electronics workshop
- Reads **KiCad** and **Proteus** projects: bill of materials vs. home inventory, shopping list, build plan.
- **Design review in plain Turkish:** KiCad ERC/DRC plus its own rules (decoupling distance, MOSFET gates,
  USB-C CC resistors, I²C address clashes, IPC-2221 track current…).
- **ngspice simulation:** DC, AC frequency response, step and PWM response.
- **JLCPCB production package**, project report, Arduino code skeleton, wiring checklist.
- **"Work together" mode:** a floating window next to KiCad that re-checks the design on every save and only
  speaks up about what is new or fixed.

</td>
<td width="50%" valign="top">
<img src="docs/screens/atolye_sema_buyuk.png" alt="Schematic review with findings" width="100%">
<sub>Findings are pinned on the schematic; click one to jump to the part in KiCad.</sub>
</td>
</tr>

<tr>
<td width="50%" valign="top" align="center">
<img src="docs/screens/birlikte_calis.png" alt="Work together window" width="62%">
</td>
<td width="50%" valign="top">

### 📱 Phone and hardware
- **Phone app** (PWA over the home network or Tailscale): chat, approve actions, see the screen live and
  control it by touch.
- **Wake-on-LAN board** (ESP8266): turn the PC on from the phone, shut it down with a countdown.
- **Presence sensor:** a 24 GHz mmWave radar on an Arduino Uno over USB tells Hess whether you are at the desk.
- Arduino compile, upload and serial tools.

### 🗂️ And the everyday parts
Maintenance (disk cleanup, suspicious processes, startup apps, Defender), reminders, calendar, notes to PDF,
calorie and activity tracking, Spotify control, a module store, and an orb that evolves as you use it.

</td>
</tr>
</table>

<br>

## 🧭 How it works

```mermaid
flowchart LR
    U([You]) -->|text · voice · phone| UI[Desktop app<br/>floating orb · phone app]
    UI --> B{{Brain<br/>local LLM · Claude}}
    B -->|tool calls| T[167 tools]
    T --> G{Guard<br/>approval · leak filter<br/>protected areas}
    G -->|approval card| U
    G -->|allowed| W[Windows · files · apps<br/>browser · git]
    G --> H[Arduino · KiCad<br/>sensors]
    S[Watchers<br/>reminders · health checks<br/>CAD saves · coding agents] -->|notifications| UI
```

1. A request arrives from the desktop window, the floating orb, the phone, or the wake word.
2. Short, frequent commands run locally without touching a model; everything else goes to the brain.
3. Every tool call passes the guard: critical steps become an approval card, outside content stays data.
4. Watchers run on their own: reminders, morning briefing, disk/memory/Defender alerts, design checks.

<br>

## 🖼️ Gallery

| | | |
|:---:|:---:|:---:|
| <img src="docs/screens/ana_buyuk_bilge.png" width="100%"><br><sub>Form I · Great Sage</sub> | <img src="docs/screens/ana_raphael.png" width="100%"><br><sub>Form II · Raphael</sub> | <img src="docs/screens/ana_ciel.png" width="100%"><br><sub>Form III · Ciel</sub> |
| <img src="docs/screens/sohbet_arastirma.png" width="100%"><br><sub>Research with a live plan</sub> | <img src="docs/screens/secim_karti.png" width="100%"><br><sub>Decisions as clickable choices</sub> | <img src="docs/screens/atolye_3b.png" width="100%"><br><sub>Electronics workshop</sub> |
| <img src="docs/screens/atolye_sim.png" width="100%"><br><sub>ngspice simulation</sub> | <img src="docs/screens/magaza.png" width="100%"><br><sub>Module store</sub> | <img src="docs/screens/bakim.png" width="100%"><br><sub>Computer maintenance</sub> |
| <img src="docs/screens/evrim.png" width="100%"><br><sub>Evolution: forms and achievements</sub> | <img src="docs/screens/kalori.png" width="100%"><br><sub>Calorie tracking</sub> | <img src="docs/screens/takvim.png" width="100%"><br><sub>Calendar</sub> |

<br>

## 📊 By the numbers

<div align="center">

| 🐍 Python | 🎨 Front end | 🧰 Tools | ✅ Tests | 📝 Commits |
|:---:|:---:|:---:|:---:|:---:|
| **~54k** lines | **~16k** lines | **167** | **1,900+** | **330+** since Jun 2026 |

</div>

<br>

## 🛠️ Tech

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Anthropic](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Whisper](https://img.shields.io/badge/faster--whisper-412991?style=flat-square)
![XTTS](https://img.shields.io/badge/XTTS--v2-6E56CF?style=flat-square)
![WebView2](https://img.shields.io/badge/pywebview_·_WebView2-0078D6?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![ngspice](https://img.shields.io/badge/ngspice-555555?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Espressif](https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)

</div>

<br>

## 🔒 Privacy

Personal data, keys and passwords live outside the code, on the computer only (secrets in Windows Credential
Manager). The local model sends nothing out. When Claude is used, reading files, mail, screen or clipboard is
asked for each time. External services are off by default.

## 📄 License

All rights reserved. This repository contains documentation and images only, no source code. See
[LICENSE](LICENSE). Interested in a demo or the details? Reach me on LinkedIn.

<br>

---

## 🇹🇷 Türkçe

**Hess, Windows için Türkçe konuşan kişisel yapay zekâ asistanı.** Haziran 2026'dan beri kendi günlük
kullanımım için tasarlayıp geliştiriyorum. Yazarak, **"Hess"** diye seslenerek ya da telefondan konuşulur; 167
araçla gerçek iş yapar ve kritik her adımda önce onay ister.

> **Bu bir vitrin deposudur.** Kaynak kod gizlidir ve burada yayımlanmaz. Görüntüler uygulamanın demo
> modundan, uydurma verilerle alındı.

| | |
|---|---|
| 🧠 **Beyin ve güvenlik** | Yerel model + Claude (zor işte güçlü modele geçen hibrit yapı), onay kartları, dış içerikteki talimatlara uymama, anahtar maskeleme, korunan klasörler, acil durdurma, denetim günlüğü, plan modu |
| 🎙️ **Ses** | Yerel "Hess" uyandırma, bir kez seslenip doğal konuşulan sohbet modu, yerelde üretilen karakter sesi, söz kesme, her programa yazan dikte |
| 🔧 **Elektronik atölyesi** | KiCad/Proteus projeleri, malzeme ve envanter, Türkçe tasarım denetimi, ngspice simülasyonu, JLCPCB üretim paketi, "Birlikte çalış" penceresi |
| 📱 **Telefon ve donanım** | Telefon uygulaması (onay, canlı ekran, dokunarak kontrol), Wake-on-LAN kartı (ESP8266), Arduino Uno'da mmWave varlık sensörü |
| 🗂️ **Günlük işler** | Bakım, hatırlatıcı, takvim, notlar, kalori/aktivite, Spotify, modül mağazası, kullanıldıkça form değiştiren küre |

Tüm hakları saklıdır; bu depoda kaynak kod yoktur. Demo ya da ayrıntı için LinkedIn'den ulaşabilirsin.
