[⬅️ Spiele-Übersicht](./README.md) | [🏠 Hauptseite](../README.md) | [Weiter: Cyberpunk 2077 ➡️](./02-cyberpunk-2077.md)

# 1. Path of Exile 2 (Version 1.0)

> **Status:** ✅ Steam Deck Verified (Full Release 1.0 vom 11.12.2026) | **Speicher:** ~150–155 GB SSD  
> **Anti-Cheat:** ⚠️ Always Online – ❌ **KEINE DLL-Mods (`HelixSR`, `OptiScaler`, `DittoSR`)!**

> **⚡ TL;DR:** **DirectX 12**, **Intel XeSS 3.0 (`Quality`/`Balanced`)**, **Lighting = `Shadows` (GI AUS!)**, **Sound Channel Count = `Low`** (riesiger CPU-Trick!), **Dynamic Culling = EIN**. Ziel: **40 FPS** (Kampagne) / **30 FPS** (Endgame) – optional per **`MAKO 5.5`** oder **`Decky LSFG-VK 2.0`** auf **60–80 FPS**.

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Kampagne (40 FPS) | Endgame (30 FPS Stabil) | Effekt |
| :--- | :--- | :--- | :--- |
| **Renderer** | **DirectX 12** *(Vulkan gegentesten)* | **DirectX 12** | Stabilstes Frame-Pacing |
| **Auflösung** | **1280×800** (Vollbild) | **1280×800** (Vollbild) | Scharfes HUD |
| **Upscale Mode** | **Intel XeSS 3.0** *(oder FSR 3.1.6)* | **Intel XeSS 3.0** *(oder FSR 3.1.6)* | XeSS erhält dünne Effekte/Boss-Marker besser |
| **Image Quality** | `Quality` / `Balanced` | `Balanced` | Beste Balance auf 800p |
| **Sharpness** | `35–50 %` | `30–40 %` | Vermeidet Kanten-Flimmern |
| **Dynamic Culling** | **EIN** | **EIN** | Verhindert Abstürze der FPS in Horden |
| **Dynamic Resolution** | **EIN** (Ziel: 40) oder AUS | **EIN** (Ziel: 30–35) | Hält Basis-FPS stabil |
| **Engine Multithreading** | **EIN** | **EIN** | Pflicht für 4-Kern-CPU |
| **Lighting** | **`Shadows`** *(kein GI!)* | **`Shadows`** | **+15–25 % GPU-FPS!** |
| **Shadow / Sun / Water** | `Low` | `Low` | Spart GPU & Draw-Calls |
| **Texture Quality** | `Medium` | `Medium` | Schont VRAM auf dem Deck |
| **Audio → Sound Channel Count** | `Medium` / **`Low`** | **`Low`** | **Massiver kostenloser CPU-Gewinn!** |

---

## 🚀 Schritt 2: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

Da PoE 2 kein natives Frame Gen bietet, kannst du bei stabilen **30–40 Basis-FPS** einen Vulkan-Layer zuschalten *(Online-Nutzung auf eigenes Risiko; bei Pinnacle-Bossen oder im Hardcore-Modus für minimales Input-Lag deaktivieren!)*:
* **In-Game Foreground FPS Cap:** **`30`** (LCD) oder **`40`** (OLED).
* **`Decky LSFG-VK 2.0`:** `2x`, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 75 %* → **60–80 FPS**.
* **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60`/`80`), *Balanced*/*Performance*, *Flow Scale 75–80 %*.

---

## 💡 Zusätzliche Performance-Tipps speziell für PoE 2

* **CPU-Budget im Endgame erhöhen:** Hängt im Overlay die CPU bei 95–100 %, begrenze den **Manuellen GPU-Takt auf `1100–1200 MHz`** (gibt der CPU mehr Strom aus dem 15W-Budget).
* **Strikter Loot-Filter:** Nutze einen strikten Filter (z. B. *FilterBlade*) – hunderte gerenderte Item-Labels auf dem Boden kosten im Endgame spürbar CPU-Zeit!
* **SSD-Pflicht & Proton:** Unbedingt auf die **interne NVMe-SSD** installieren und bei Nachladerucklern nach 1.0-Patches **Proton Experimental** bzw. aktuelles **GE-Proton** testen.
* **BIOS-Undervolting** (`-20 mV` bis `-30 mV`) hilft der CPU, in dichten Maps den Boost-Takt länger zu halten.

---

> [!WARNING]
> **⚠️ EXTERNES RENDERING / VIDEO-STREAMING (Zusätzlicher Gaming-PC oder bezahltes Cloud-Abo erforderlich!)**  
> In extrem vollgepackten Tier-15+-Endgame-Maps (Breach/Delirium) stößt die 4-Kern-CPU des Steam Decks physikalisch an ihre Grenzen. Für konstante 60–90 FPS ohne Ruckler muss das Spiel **extern gerendert** und als Video gestreamt werden: über deinen **eigenen Windows-Gaming-PC** ([Apollo + Moonlight](../methods/09-external-streaming.md)) oder ein **kostenpflichtiges NVIDIA GeForce NOW Abo** *(PoE 2 ist nicht im Free-Tier spielbar!)*.

---

[⬅️ Spiele-Übersicht](./README.md) | [🏠 Hauptseite](../README.md) | [Weiter: Cyberpunk 2077 ➡️](./02-cyberpunk-2077.md)
