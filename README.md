# 🎮 Steam Deck Guide: Upscaling, FSR 4, Frame Generation & Grafik-Optimierung

> **Stand:** Dezember 2026 | **Getestet für:** Steam Deck LCD & OLED (SteamOS 3.9)

Ein vollständiger, aktueller Leitfaden für alle Möglichkeiten, auf dem **Steam Deck** höhere Framerates, ruhigeres Frame-Pacing und eine schärfere Grafik zu erzielen – von nativen In-Game-Upscalern über **MAKO 5.5**, **Lossless Scaling (`lsfg-vk 2.0`)**, **HelixSR (`FSR 4.1.2 Lite` / `HLX DLSS`)**, **OptiScaler & DittoSR** bis zu System-Tuning und Game-Streaming.

---

## 🧭 Schnell-Entscheidung: Welche Methode ist die richtige?

```mermaid
flowchart TD
    A[Spiel auf dem Steam Deck optimieren] --> B{Online-Spiel mit Anti-Cheat?<br/>z. B. Path of Exile 2}
    B -- Ja --> C[❌ KEINE DLL-Mods!<br/>Kein HelixSR / OptiScaler / DittoSR]
    C --> D[1. In-Game XeSS 3.0 / FSR 3.1 + SteamOS 40/45 Hz]
    D --> E{Noch mehr FPS nötig?}
    E -- Lokal --> F[MAKO 5.5 Adaptive FG / LSFG-VK 2.0<br/>⚠️ Nutzung auf eigenes Risiko]
    E -- Endgame / Max Grafik --> G[Apollo+Moonlight oder GeForce NOW]

    B -- Nein: Singleplayer --> H{Hat das Spiel einen<br/>modernen Upscaler?}
    H -- Ja: FSR 3.1 / XeSS 3 --> I[In-Game Upscaler testen]
    I --> J{Willst du noch besseres Bild<br/>oder mehr FPS?}
    J -- Bestes Bild --> K[HelixSR: HLX FSR 4.1.2 Lite]
    J -- Extrem leichtgewichtig --> L[DittoSR oder OptiScaler]
    J -- Mehr FPS / CPU-Limit --> M[MAKO 5.5 Adaptive FG oder<br/>OptiScaler/HelixSR Motion-Vector-FG]

    H -- Nein: Älteres Spiel / Emulator --> N[SteamOS Gamescope FSR 1 / Integer<br/>+ MAKO 5.5 für 60/90 FPS]
```

---

## 🏆 Kurz-Fazit: Was ist Ende 2026 die beste Methode?

* 🥇 **Bestes Upscaling (Singleplayer):** **[HelixSR (`HLX FSR 4` / FSR 4.1.2 Lite)](./guides/05-helixsr-fsr4-lite-dlss.md)** – schlägt FSR 2/3 bei der Bildruhe um Längen; dadurch sieht selbst *Balanced/Performance* oft besser aus als *FSR 3 Quality*.
* 🥇 **Bestes universelles Frame Generation:** **[MAKO 5.5 (`MAKO FG V1.30`)](./guides/03-mako-5-5.md)** – 100 % kostenlos, braucht kein Lossless Scaling mehr, bietet **Adaptive FG** (geringeres Input-Lag), 50 % weniger Ghosting (*Spectral Edge v2*) und integriert direkt *MAKO Scaler + vkBasalt*.
* 🥇 **Bestes leichtgewichtiges Mod-Upscaling (knappes GPU-Budget):** **[DittoSR](./guides/06-optiscaler-decky-framegen-dittosr.md)** (extrem geringer Overhead) oder **[In-Game XeSS / FSR 3.1](./guides/01-ingame-upscaling.md)**.
* 🥇 **Beste Methode für Online-Spiele (z. B. *Path of Exile 2* 1.0):** **[In-Game XeSS 3.0 / FSR 3.1.6](./guides/01-ingame-upscaling.md)** + **[SteamOS/APU-Tuning](./guides/08-steamos-hardware-optimierung.md)** – oder ohne Hardware-Kompromisse **[Apollo+Moonlight / GeForce NOW](./guides/09-streaming-moonlight-geforcenow.md)**.

---

## 📊 Vergleich & Bewertung aller Methoden

### A) Upscaling & Bildqualität

| # | Methode | Typ | Bildqualität (800p) | FPS-Gewinn | Aufwand | Online / Anti-Cheat | Kosten | Guide |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| **1** | **In-Game Upscaler (FSR 3.1/4, XeSS 3.0, TSR, DRS)** | Temporal (Nativ) | ⭐⭐⭐⭐☆ | ⭐⭐⭐⭐☆ | 🟢 Sehr gering | ✅ 100 % sicher | Kostenlos | [Anleitung](./guides/01-ingame-upscaling.md) |
| **2** | **SteamOS / Gamescope (FSR 1, Sharp/NIS, Integer)** | Spatial (Systemweit) | ⭐⭐⭐☆☆ | ⭐⭐⭐☆☆ | 🟢 Sehr gering | ✅ 100 % sicher | Kostenlos | [Anleitung](./guides/02-steamos-gamescope-fsr.md) |
| **5** | **HelixSR (`HLX FSR 4.1.2 Lite` & `HLX DLSS 3.7`)** | KI-Upscaling auf RDNA 2 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐☆☆ | 🟡 Mittel | ❌ **NEIN (Banngefahr!)** | Kostenlos | [Anleitung](./guides/05-helixsr-fsr4-lite-dlss.md) |
| **6** | **OptiScaler, `Decky-Framegen` & `DittoSR`** | Upscaler-Tausch & Non-ML-Temporal | ⭐⭐⭐⭐☆–⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 🟡 Mittel | ❌ **NEIN (Banngefahr!)** | Kostenlos | [Anleitung](./guides/06-optiscaler-decky-framegen-dittosr.md) |
| **7** | **Post-Processing (`vkBasalt` & `LetMeReShade`)** | Schärfung (CAS), SMAA, AutoHDR | ⭐⭐⭐⭐☆ | ⚪ Indirekt | 🟡 Mittel | 🟡 Vorsicht bei ReShade | Kostenlos | [Anleitung](./guides/07-postprocessing-vkbasalt-reshade.md) |

### B) Frame Generation, System-Fundament & Streaming

| # | Methode | Typ | Bildqualität | FPS-Gewinn | Input-Lag | Online / Anti-Cheat | Kosten | Guide |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| **3** | **MAKO 5.5 (`MAKO FG V1.30`, Adaptive FG, Scaler)** | Vulkan-Layer (All-in-One) | ⭐⭐⭐⭐☆ | ⭐⭐⭐⭐⭐ | 🟢–🟡 Sehr gut (Adaptive) | 🟢 Meist sicher* | **Kostenlos** | [Anleitung](./guides/03-mako-5-5.md) |
| **4** | **Lossless Scaling (`lsfg-vk 2.0` / `Decky LSFG-VK`)** | Vulkan-Layer (Fixed 2x–6x) | ⭐⭐⭐☆☆–⭐⭐⭐⭐☆ | ⭐⭐⭐⭐⭐ | 🟡 Spürbar (+1–2 Frames) | 🟢 Meist sicher* | ~6,99 € (Steam) | [Anleitung](./guides/04-lossless-scaling-lsfg-vk.md) |
| **8** | **SteamOS-, APU- & Engine-Optimierung** | Fundament (40/45 Hz, Takt, Undervolt) | ⭐⭐⭐⭐☆ | ⭐⭐⭐☆☆ | 🟢 Verbessert Pacing | ✅ 100 % sicher | Kostenlos | [Anleitung](./guides/08-steamos-hardware-optimierung.md) |
| **9** | **Game-Streaming (Apollo+Moonlight / GeForce NOW)** | PC- / Cloud-Offloading | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 🟢 LAN / 🟡 Cloud | ✅ 100 % sicher | 0 € / Abo | [Anleitung](./guides/09-streaming-moonlight-geforcenow.md) |

*\*Hinweis zu Vulkan-Layern (MAKO & LSFG-VK): Beide verändern keine Spieldateien, sondern arbeiten als Post-Processing-Layer. Bei kompetitiven Online-Spielen mit strengem Anti-Cheat gilt dennoch: Nutzung auf eigenes Risiko.*

---

## 🔥 Praxisbeispiel: Path of Exile 2 (Version 1.0)

Wie kombiniert man alle Techniken sinnvoll in einem anspruchsvollen Online-ARPG (inkl. der Neuerungen aus Patch 1.0.0)?
👉 **[Zum ausführlichen Path of Exile 2 Steam-Deck-Guide](./guides/10-praxisbeispiel-path-of-exile-2.md)**

---

## ⚠️ Die 3 goldenen Regeln (Fehler vermeiden)

> [!WARNING]
> **Kein doppeltes Upscaling!** Wenn du im Spiel bereits FSR, XeSS oder TSR nutzt, lasse die In-Game-Auflösung auf **nativ 1280×800** und stelle den SteamOS-Skalierungsfilter auf **Linear**.

> [!CAUTION]
> **Keine DLL-Injection in Online-Spielen!** **HelixSR, OptiScaler, Decky-Framegen und DittoSR** ersetzen oder injizieren DLLs direkt im Spielprozess. Nutze diese Tools ausschließlich in **Singleplayer-/Offline-Spielen**!

> [!TIP]
> **GPU-Limit vs. CPU-Limit verstehen:** Upscaling entlastet fast nur die **GPU**. Hängt ein Spiel im **CPU-Limit** (z. B. volle Städte oder Endgame-Maps in *Path of Exile 2*), hilft niedrigere Auflösung kaum – hier brauchst du **Frame Generation (MAKO / LSFG-VK)**, CPU-Einstellungen oder **Streaming**.
