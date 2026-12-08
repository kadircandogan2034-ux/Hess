<div align="center">

# Hess — a personal AI assistant for Windows

**Talks Turkish, knows your computer, works with real tools, and asks before anything critical.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![LLM](https://img.shields.io/badge/brain-local%20LLM%20%2B%20Claude-8A63D2)
![Tests](https://img.shields.io/badge/automated%20tests-1900%2B-2EA043)
![Source](https://img.shields.io/badge/source-private-555555)

<img src="docs/screens/ana_ciel.png" alt="Hess main screen" width="860">

[Türkçe özet aşağıda ↓](#türkçe)

</div>

> **This is a showcase repository.** Hess is a private project: the source code is not published here.
> Everything below describes what it does and how it is built. Screenshots come from the app's demo mode
> with made-up data.

---

## What it is

Hess is a desktop assistant I designed and built for my own daily use, from June 2026 onward. You talk to it
by typing, by saying "Hess", or from your phone. It understands the request, picks from **167 tools** (files,
shell, git, documents, browser, Windows apps, calendar, hardware…) and does the work, while every critical step
waits for your approval on an on-screen card.

It is local-first: a local model handles everyday work for free and nothing leaves the computer; Claude is used
when the task needs more reasoning, and personal data is never sent without asking.

## Highlights

### 🧠 Brain and safety
- **Hybrid brain:** a local LLM (Ollama) and Anthropic Claude. Claude turns start on a fast, cheap model and
  escalate to a stronger one only for hard work (multi-file code, architecture, failed fixes).
- **Approval cards** for anything critical: deleting, running commands, editing files (with a colored diff and
  undo), commits, pushes, mail, clicking in other programs. No answer within 3 minutes means "no".
- **Prompt-injection defence:** web pages, files, screen text and clipboard are treated as data, never as
  instructions. Secrets in tool output are masked before the model sees them; links and search queries that
  could leak data need approval.
- **Protected areas** that cannot be written even with approval (system folders, SSH keys, Hess's own code),
  an emergency stop hotkey that locks the assistant, and an audit log of every approved action.
- **Plan mode:** for big jobs Hess only reads, writes a numbered plan, and changes nothing until you approve.
- **Measured, not guessed:** an evaluation harness runs the same tasks against real models and scores them in
  code; 1,900+ automated tests cover tools, safety rules and UI contracts.

### 🎙️ Voice
- **Wake word "Hess"**, recognised locally on the GPU (Whisper); audio never leaves the computer.
- **Conversation mode:** say "Hess" once, then keep talking naturally; it detects when you stop, answers, and
  keeps listening until you say "that's all".
- **Its own character voice**, generated locally (XTTS-v2) with an effects layer; barge-in on headphones.
- **Push-to-talk dictation** that types into any program.

### 🔧 Electronics workshop (KiCad / Proteus / Arduino)
- Reads KiCad and Proteus projects: bill of materials vs. home parts inventory, shopping list, and a
  step-by-step "make it physical" plan.
- **Design review** in plain Turkish: KiCad ERC/DRC plus its own rules (decoupling distance, MOSFET gate
  resistors, reverse-polarity protection, USB-C CC resistors, I²C address clashes, IPC-2221 track current…).
- **Simulation** with ngspice: DC operating point, AC frequency response, step and PWM response.
- **Production package** for JLCPCB (Gerbers, BOM, pick-and-place, pre-order checklist), optional live part
  pricing, multi-sheet schematics, PDF/Word project report, Arduino code skeleton and wiring checklist.
- **"Work together" mode:** a small floating window next to KiCad. Every time you save, Hess re-checks the
  design and tells you only what is new or fixed; with permission it also looks at the KiCad window.

### 📱 Phone and hardware
- **Phone app** (PWA over the home network or Tailscale): chat, approve actions, see the screen live and
  control it by touch.
- **Wake-on-LAN board** (ESP8266): turn the PC on from the phone, shut down with a countdown.
- **Presence sensor** (24 GHz mmWave radar on an Arduino Uno over USB): Hess knows whether you are at the desk.
- Arduino compile/upload and serial tools.

### And the everyday parts
Computer maintenance (disk cleanup, suspicious processes, startup apps, Defender), reminders and scheduled
tasks, calendar, notes to PDF, calorie and activity tracking, Spotify control, a module store, and an
"evolution" system where the orb changes form as you use it.

## How it works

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

## Screens

| Main screen (three forms) | | |
|:---:|:---:|:---:|
| <img src="docs/screens/ana_buyuk_bilge.png" width="280"> | <img src="docs/screens/ana_raphael.png" width="280"> | <img src="docs/screens/ana_ciel.png" width="280"> |

| Research with a live plan | Approval card | Clickable choices |
|:---:|:---:|:---:|
| <img src="docs/screens/sohbet_arastirma.png" width="280"> | <img src="docs/screens/onay_karti.png" width="280"> | <img src="docs/screens/secim_karti.png" width="280"> |

| Workshop | Schematic review | Simulation |
|:---:|:---:|:---:|
| <img src="docs/screens/atolye_3b.png" width="280"> | <img src="docs/screens/atolye_sema_buyuk.png" width="280"> | <img src="docs/screens/atolye_sim.png" width="280"> |

| "Work together" window | Module store | Maintenance |
|:---:|:---:|:---:|
| <img src="docs/screens/birlikte_calis.png" width="200"> | <img src="docs/screens/magaza.png" width="280"> | <img src="docs/screens/bakim.png" width="280"> |

| Evolution | Calories | Calendar |
|:---:|:---:|:---:|
| <img src="docs/screens/evrim.png" width="280"> | <img src="docs/screens/kalori.png" width="280"> | <img src="docs/screens/takvim.png" width="280"> |

## By the numbers

| | |
|---|---|
| Python | ~54,000 lines |
| Front end (JS/CSS/HTML) | ~16,000 lines |
| Tools the assistant can call | 167 |
| Automated tests | 1,900+ |
| Commits | 330+ since June 2026 |

## Tech

Python 3.12 · pywebview (WebView2) · vanilla JavaScript/CSS · Ollama · Anthropic Claude API · faster-whisper ·
XTTS-v2 · Windows UI Automation · Playwright · SQLite · KiCad CLI & IPC API · ngspice · Arduino CLI ·
ESP8266 & Arduino (C++) · Tailscale.

## Privacy

Personal data, keys and passwords live outside the code, on the computer only (Windows Credential Manager for
secrets). The local model sends nothing out. When Claude is used, reading files, mail, screen or clipboard is
asked for each time. External services are off by default.

## License

All rights reserved. This repository contains documentation and images only; no source code. See
[LICENSE](LICENSE). Interested in a demo or the details? Reach me on LinkedIn.

---

## Türkçe

**Hess, Windows için Türkçe konuşan kişisel yapay zekâ asistanı.** Haziran 2026'dan beri kendi günlük
kullanımım için tasarlayıp geliştiriyorum. Yazarak, "Hess" diye seslenerek ya da telefondan konuşulur; 167
araçla (dosya, kabuk, git, belge, tarayıcı, Windows programları, takvim, donanım…) gerçek iş yapar ve kritik
her adımda ekrandaki onay kartıyla önce sana sorar.

> **Bu bir vitrin deposudur.** Kaynak kod gizlidir ve burada yayımlanmaz. Görüntüler uygulamanın demo
> modundan, uydurma verilerle alındı.

- **Beyin ve güvenlik:** yerel model + Claude (zor işte güçlü modele geçen hibrit yapı), onay kartları, dış
  içerikteki talimatlara uymama, anahtar maskeleme, korunan klasörler, acil durdurma, denetim günlüğü, plan modu,
  1.900'ü aşkın otomatik test ve gerçek modellerle ölçüm.
- **Ses:** yerel "Hess" uyandırma, bir kez seslenip doğal konuşulan sohbet modu, yerelde üretilen karakter sesi,
  söz kesme, her programa yazan bas-konuş dikte.
- **Elektronik atölyesi:** KiCad/Proteus projeleri, malzeme ve envanter, Türkçe tasarım denetimi (ERC/DRC + kendi
  kuralları), ngspice simülasyonu, JLCPCB üretim paketi, rapor, Arduino kod iskeleti ve "Birlikte çalış" penceresi.
- **Telefon ve donanım:** telefon uygulaması (onay, canlı ekran, dokunarak kontrol), Wake-on-LAN kartı (ESP8266),
  Arduino Uno'da mmWave varlık sensörü.
- Ayrıca bakım, hatırlatıcı, takvim, notlar, kalori/aktivite, Spotify, modül mağazası ve kullanıldıkça form
  değiştiren küre.

Tüm hakları saklıdır; bu depoda kaynak kod yoktur. Demo ya da ayrıntı için LinkedIn'den ulaşabilirsin.
