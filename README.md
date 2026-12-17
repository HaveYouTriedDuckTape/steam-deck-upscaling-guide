# 🎮 Steam Deck Performance-, Upscaling- & Frame-Gen-Guide

> **Stand:** Dezember 2026 | **Plattform:** Steam Deck LCD & OLED (SteamOS 3.9) | **Fokus:** Maximale FPS, stabiles Frame-Pacing & scharfe Grafik

Ein kompakter, strukturierter Praxis-Guide für **alle aktuellen Upscaling-, Frame-Generation- und Tuning-Methoden** auf dem Steam Deck – inklusive konkreter Setups für **10 anspruchsvolle Top-Spiele**.

---

## ⚡ Schnell-Einstieg: In 10 Sekunden zur richtigen Lösung

| Was möchtest du erreichen? | Beste Methode (Ende 2026) | Direkt zum Guide |
| :--- | :--- | :--- |
| **Universelles Frame Gen (kostenlos, niedrigster Lag)** | **MAKO 5.5** (`MAKO FG V1.30`, Adaptive FG) | [03 – MAKO 5.5](./methods/03-mako-5-5.md) |
| **Universelles Frame Gen (sehr ausgereift, Steam-App)** | **Lossless Scaling** (`lsfg-vk 2.0` + `Decky LSFG-VK`) | [04 – Lossless Scaling](./methods/04-lossless-scaling-lsfg-vk.md) |
| **Bestes KI-Upscaling (Singleplayer)** | **HelixSR 3.4.1** (`HLX FSR 4.1.2 Lite` / `HLX DLSS`) | [05 – HelixSR](./methods/05-helixsr-fsr4-lite-dlss.md) |
| **Leichtgewichtiges Mod-Upscaling / Motion-Vector-FG** | **OptiScaler**, `Decky-Framegen` & **`DittoSR`** | [06 – OptiScaler & DittoSR](./methods/06-optiscaler-dittosr.md) |
| **100 % Anti-Cheat-sicher (Online-Spiele)** | **In-Game XeSS 3.0 / FSR 3.1** + **SteamOS-Tuning** | [01 – In-Game Upscaler](./methods/01-ingame-upscaling.md) |
| **Ältere Spiele, Pixel-Art & Docked am TV** | **SteamOS / Gamescope Scaling** (FSR 1 / Sharp / Integer) | [02 – Gamescope Scaling](./methods/02-steamos-gamescope-scaling.md) |
| **Mehr FPS ohne Qualitätsverlust (Undervolt & System)** | **BIOS-Undervolting, 40/45 Hz, GPU-Takt & SSD-Tipps** | [08 – System- & Hardware-Tuning](./methods/08-system-hardware-tuning.md) |
| **Konkrete Settings für 10 Top-Spiele (PoE 2, CP2077 …)** | **Fertige Schritt-für-Schritt-Spiele-Guides** | [🎮 Alle 10 Spiele-Guides](./games/README.md) |

---

## 🧭 Entscheidungsbaum

```mermaid
flowchart TD
    A[Spiel auf dem Steam Deck optimieren] --> B{Online-Spiel mit Anti-Cheat?<br/>z. B. PoE 2, Helldivers 2, Elden Ring}
    B -- Ja --> C[❌ KEINE DLL-Mods!<br/>Kein HelixSR / OptiScaler / DittoSR]
    C --> D[1. In-Game XeSS / FSR 3.1 + System-Tuning]
    D --> E{Noch mehr FPS nötig?}
    E -- Lokal --> F[MAKO 5.5 oder Decky LSFG-VK 2.0<br/>⚠️ Vulkan-Layer: eigenes Risiko]
    E -- Externes Rendering --> G[⚠️ PC- / Cloud-Streaming<br/>Extra PC oder Abo nötig!]

    B -- Nein: Singleplayer --> H{Hat das Spiel einen<br/>modernen Upscaler?}
    H -- Ja: FSR 3.1 / XeSS / TSR --> I[In-Game testen + System-Tuning]
    I --> J{Noch besseres Bild oder mehr FPS?}
    J -- Bestes Bild --> K[HelixSR: HLX FSR 4.1.2 Lite]
    J -- Minimaler GPU-Overhead --> L[DittoSR oder OptiScaler]
    J -- Mehr FPS / CPU-Limit --> M[MAKO 5.5 / LSFG-VK 2.0 oder<br/>OptiScaler/HelixSR Motion-Vector-FG]

    H -- Nein: Älteres Spiel / Emulator --> N[SteamOS Gamescope FSR 1 / Integer<br/>+ MAKO 5.5 / LSFG-VK 2.0]
```

---

## 📊 Vergleich aller 9 Methoden

### A) Lokales Upscaling & Bildqualität (direkt auf dem Steam Deck)

| # | Methode | Typ | Bildqualität (800p) | FPS-Gewinn | Aufwand | Online / Anti-Cheat | Kosten | Guide |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| **1** | **In-Game Upscaler (XeSS 3.0, FSR 3.1/4, TSR, DRS)** | Temporal (Nativ) | ⭐⭐⭐⭐☆ | ⭐⭐⭐⭐☆ | 🟢 Minimal | ✅ 100 % sicher | Kostenlos | [Öffnen](./methods/01-ingame-upscaling.md) |
| **2** | **SteamOS / Gamescope (FSR 1, Sharp/NIS, Integer)** | Spatial (Systemweit) | ⭐⭐⭐☆☆ | ⭐⭐⭐☆☆ | 🟢 Minimal | ✅ 100 % sicher | Kostenlos | [Öffnen](./methods/02-steamos-gamescope-scaling.md) |
| **5** | **HelixSR 3.4.1 (`HLX FSR 4.1.2 Lite` & `HLX DLSS`)** | KI-Upscaling (RDNA 2) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐☆☆ | 🟡 Mittel | ❌ **NEIN (Banngefahr!)** | Kostenlos | [Öffnen](./methods/05-helixsr-fsr4-lite-dlss.md) |
| **6** | **OptiScaler, `Decky-Framegen` & `DittoSR`** | Mod-Tausch & Non-ML-Temporal | ⭐⭐⭐⭐☆–⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 🟡 Mittel | ❌ **NEIN (Banngefahr!)** | Kostenlos | [Öffnen](./methods/06-optiscaler-dittosr.md) |
| **7** | **Post-Processing (`vkBasalt`, `LetMeReShade`, AutoHDR)** | Schärfung (CAS), SMAA, HDR | ⭐⭐⭐⭐☆ | ⚪ Indirekt | 🟡 Mittel | 🟡 Vorsicht bei ReShade | Kostenlos | [Öffnen](./methods/07-postprocessing-hdr.md) |

### B) Lokale Frame Generation, Hardware-Tuning & Externes Streaming

| # | Methode | Typ | Bildqualität | FPS-Gewinn | Input-Lag | Online / Anti-Cheat | Kosten | Guide |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| **3** | **MAKO 5.5 (`MAKO FG V1.30`, Adaptive FG, Scaler)** | Vulkan-Layer (All-in-One) | ⭐⭐⭐⭐☆ | ⭐⭐⭐⭐⭐ | 🟢–🟡 Sehr gut (Adaptive) | 🟢 Meist sicher* | **Kostenlos** | [Öffnen](./methods/03-mako-5-5.md) |
| **4** | **Lossless Scaling (`lsfg-vk 2.0` / `Decky LSFG-VK`)** | Vulkan-Layer (Fixed 2x–6x) | ⭐⭐⭐☆☆–⭐⭐⭐⭐☆ | ⭐⭐⭐⭐⭐ | 🟡 Spürbar (+1–2 Frames) | 🟢 Meist sicher* | ~6,99 € (Steam) | [Öffnen](./methods/04-lossless-scaling-lsfg-vk.md) |
| **8** | **System-, APU- & Hardware-Tuning** | Fundament (Undervolt, Hz, Takt, SSD) | ⭐⭐⭐⭐☆ | ⭐⭐⭐☆☆ | 🟢 Verbessert Pacing | ✅ 100 % sicher | Kostenlos | [Öffnen](./methods/08-system-hardware-tuning.md) |
| **9** | **⚠️ Externes Rendering / Video-Streaming** *(Apollo+Moonlight / GeForce NOW)* | **Kein lokales Deck-Rendering!** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 🟢 LAN / 🟡 Cloud | ✅ 100 % sicher | **Eigener PC / Abo!** | [Öffnen](./methods/09-external-streaming.md) |

*\*Vulkan-Layer (`MAKO` & `LSFG-VK`) verändern keine Spieldateien, sondern arbeiten als Post-Processing-Layer. Bei kompetitiven Online-Spielen mit strengem Anti-Cheat gilt dennoch: Nutzung auf eigenes Risiko.*

---

## 🎮 Fertige Spiele-Guides (10 Top-Titel)

👉 **[Zur kompletten Spiele-Übersicht mit Vergleichstabelle](./games/README.md)**

| Spiel | Fokus & Besonderheit | Direkt-Link |
| :--- | :--- | :--- |
| **1. Path of Exile 2 (v1.0)** | Verified, XeSS 3.0 / FSR 3.1.6, Sound-Channel-CPU-Trick, Anti-Cheat-Regeln | [Guide öffnen](./games/01-path-of-exile-2.md) |
| **2. Cyberpunk 2077 (v2.3+)** | XeSS 2.0 vs. HelixSR HLX FSR 4, warum In-Game-FG aus bleibt | [Guide öffnen](./games/02-cyberpunk-2077.md) |
| **3. Red Dead Redemption 2** | Vulkan, Ultra-Texturen, 800p TAA vs. FSR 2 + LSFG-VK 60–80 FPS | [Guide öffnen](./games/03-red-dead-redemption-2.md) |
| **4. Baldur’s Gate 3** | **Nativer Steam-Deck-Linux-Build**, Akt-3-Optimierung + LSFG-VK | [Guide öffnen](./games/04-baldurs-gate-3.md) |
| **5. The Witcher 3 — Remastered** | XeSS Quality, In-Game-FG aus, LSFG-VK Present-Mode-Fix | [Guide öffnen](./games/05-witcher-3-remastered.md) |
| **6. Palworld (v1.0)** | DX12, View-Distance/Grass-Tuning, stabile 30→60 FPS mit FG | [Guide öffnen](./games/06-palworld.md) |
| **7. Grand Theft Auto V Enhanced** | Pflicht-Parameter `-nobattleye` für Story, 45→90 FPS OLED, Online-Hinweis | [Guide öffnen](./games/07-gta-v-enhanced.md) |
| **8. ELDEN RING** | Kein In-Game-Upscaler, Gamescope FSR 1 / Nativ + 30/40→60/80 FPS FG | [Guide öffnen](./games/08-elden-ring.md) |
| **9. Hogwarts Legacy** | Population-CPU-Fix für Hogsmeade, XeSS / HelixSR + LSFG-VK | [Guide öffnen](./games/09-hogwarts-legacy.md) |
| **10. HELLDIVERS 2** | Mai-2026-Patch (FSR 3.1, XeSS, DRS, Anti-Lag 2), GameGuard-Regeln | [Guide öffnen](./games/10-helldivers-2.md) |

---

## ⚠️ Die 4 goldenen Regeln

> [!WARNING]
> **1. Kein doppeltes Upscaling:** Läuft im Spiel bereits XeSS, FSR 2/3 oder TSR, lasse die In-Game-Auflösung auf **nativ `1280×800`** und den SteamOS-Filter auf **`Linear`**.

> [!CAUTION]
> **2. Keine DLL-Mods in Online-Spielen:** **HelixSR, OptiScaler, Decky-Framegen und DittoSR** injizieren/ersetzen DLLs. Nutze sie **ausschließlich offline im Singleplayer**!

> [!TIP]
> **3. Basis-FPS vor Frame Gen stabilisieren:** Frame Generation (`MAKO 5.5` / `Decky LSFG-VK`) braucht mindestens **30–40 stabile Basis-FPS**. Darunter steigen Artefakte und Input-Lag stark an.

> [!NOTE]
> **4. GPU-Limit vs. CPU-Limit unterscheiden:** Upscaling entlastet fast nur die **GPU**. Hängt ein Spiel im **CPU-Limit** (Städte, dichte Kämpfe), helfen **Frame Generation**, **niedrigerer GPU-Takt (1000–1200 MHz)**, **weniger NPCs/Soundkanäle** – oder externes Rendering.
