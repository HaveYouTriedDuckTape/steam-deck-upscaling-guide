[⬅️ Hogwarts Legacy](./09-hogwarts-legacy.md) | [🏠 Hauptseite](../README.md) | [🎮 Spiele-Übersicht](./README.md)

# 10. HELLDIVERS 2

> **Status:** ⚠️ Always-Online-Koop-Shooter mit **nProtect GameGuard** (❌ **KEINE DLL-Mods wie `HelixSR`, `OptiScaler` oder `DittoSR`!**)  
> **Wichtige Neuerung (2026):** Seit dem **„Optimizing Liberty“-Patch (Mai 2026)** besitzt das Spiel nativ **AMD FSR 3.1**, **Intel XeSS**, **Dynamic Resolution Scaling (DRS)** und **AMD Anti-Lag 2**!

> **⚡ TL;DR:** **SSGI AUS**, **Volumetric Fog/Clouds = `Lowest`**, Rest `Low` (Texturen `Medium`–`High`), **FSR 3.1 / XeSS + DRS EIN + AMD Anti-Lag 2 EIN**. Auf hohen Stufen (7–10) hängt das Spiel im CPU-Limit (30–35 FPS) – viele Spieler nutzen optional **`Decky LSFG-VK 2.0`** oder **`MAKO 5.5`** (`2x` → 60–70 FPS), oder bleiben fürs präzisere Zielen bei **30 FPS + Anti-Lag 2**.

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen (Mai-2026-Patch ausnutzen!)

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung & Modus** | `1280×800`, Vollbild, VSync AUS | SteamOS-Filter `Linear` |
| **Upscaler** | **AMD FSR 3.1 (`Quality`/`Balanced`)** oder **Intel XeSS (`Balanced`)** | XeSS etwas ruhiger bei Rauch & Partikeln |
| **Dynamic Resolution Scaling (DRS)** | **EIN** | Fängt GPU-Einbrüche bei Orbital-Schlägen ab |
| **AMD Anti-Lag 2** | **EIN** | Spürbar direktere Shooter-Steuerung! |
| **Screen-Space Global Illumination (SSGI)** | **AUS** | **Größter einzelner GPU-Booster!** |
| **Volumetric Fog & Clouds** | **`Lowest`** | Massiver FPS-Gewinn auf Nebel-Planeten |
| **Shadow / Lighting / Object / Render Distance / Space** | **`Low`** | Reduziert GPU- & CPU-Last |
| **Particle Quality** | `Low` / `Lowest` | Stabilisiert Explosionen |
| **Texture Quality** | `Medium` bis `High` | Bleibt scharf bei geringen Kosten |
| **Async Compute** | **Nein** | Auf dem Deck meist stabiler ohne |

---

## 🚀 Schritt 2: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

Auf hohen Schwierigkeitsgraden (7–10) und Stadt-Karten fällt das Deck wegen der 4-Kern-CPU häufig auf 28–35 FPS ab.
* **Beliebtes Community-Setup** *(Vulkan-Layer – Online-Nutzung mit GameGuard dennoch auf eigenes Risiko!)*:
  * **Proton Experimental** oder aktuelles **GE-Proton**.
  * Basis-Limit auf **`30–35 FPS`** + **`Decky LSFG-VK 2.0`** (`2x`, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 70–75 %*) oder **`MAKO 5.5`** (`Adaptive` Ziel `60`).
* **Shooter-Tipp:** Wenn dir beim Zielen jeder Millisekunden-Lag auffällt, verzichte auf Frame Gen und spiele nativ mit **30 FPS Lock + AMD Anti-Lag 2**.

---

## 💡 Zusätzliche Performance-Tipps speziell für HELLDIVERS 2

* **CPU-Budget gegen Horden:** Auf Stufe 8–10 den **Manuellen GPU-Takt auf `1100–1200 MHz`** begrenzen → mehr Strom für die CPU bei hunderten Bugs/Bots!
* **Steam Game Recording AUS & BIOS-Undervolting** (`-20 mV` bis `-30 mV`) helfen direkt gegen CPU-Drops im Chaos.
* **Steuerungs-Tipp:** Belege das D-Pad auf die Rücktasten (L4/L5/R4/R5) oder das rechte Trackpad, um beim Sprinten Stratagems einzugeben.

---

> [!WARNING]
> **⚠️ EXTERNES RENDERING / VIDEO-STREAMING (Zusätzlicher Gaming-PC oder bezahltes Cloud-Abo erforderlich!)**  
> Für konstante **60–90 FPS ohne CPU-Einbrüche und ohne Frame-Gen-Input-Lag** auf Super Helldive (Stufe 9–10 / Stadt-Maps) reicht die 15-Watt-APU lokal nicht aus. Hier hilft nur **externes Rendering** über deinen **eigenen Windows-Gaming-PC** ([Apollo + Moonlight](../methods/09-external-streaming.md)) oder einen **kostenpflichtigen Cloud-PC-/Streaming-Dienst** *(vorab Katalog-Verfügbarkeit prüfen – Helldivers 2 ist nicht bei jedem Anbieter wie GeForce NOW standardmäßig enthalten!)*.

---

[⬅️ Hogwarts Legacy](./09-hogwarts-legacy.md) | [🏠 Hauptseite](../README.md) | [🎮 Spiele-Übersicht](./README.md)
