[⬅️ GTA V Enhanced](./07-gta-v-enhanced.md) | [🏠 Hauptseite](../README.md) | [Weiter: Hogwarts Legacy ➡️](./09-hogwarts-legacy.md)

# 8. ELDEN RING

> **Status:** ✅ Steam Deck Verified | ⚠️ **Easy Anti-Cheat (EAC)** bei Online-Spiel (❌ **keine DLL-Mods** im Online-Modus!)  
> **Besonderheit:** Das Spiel hat **keinen eingebauten Upscaler** und ein festes 60-FPS-Limit.

> **⚡ TL;DR:** **Raytracing AUS**, **Volumetrische Qualität = `Low`**, Rest auf `Medium`/`High` bei nativen **`1280×800`** (oder Fenstermodus `960×600` + **SteamOS Gamescope FSR 1**). Mit stabilen **30–40 Basis-FPS** + **`Decky LSFG-VK 2.0` (`2x`)** oder **`MAKO 5.5`** spielst du endlich mit geschmeidigen **60–80 FPS** *(bei harten Bossen/PvP für minimalen Lag abschalten)*.

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung (2 Wege)** | **Nativ `1280×800`** *(beste Schärfe)* **oder** Fenster `960×600` + **SteamOS FSR 1** *(mehr Puffer)* | Spiel bietet selbst kein FSR/XeSS |
| **Raytracing** | **AUS** | Sofortiger Einbruch bei Aktivierung |
| **Texture Quality** | **`High`** | Kaum FPS-Verlust, sehr gute Optik |
| **Antialiasing** | **`High` (TAA)** | Wichtig gegen Kantenflimmern |
| **Volumetric Quality** | **`Low`** | **Größter GPU-Hebel** bei Nebel & Boss-Arenen |
| **Shadow / Lighting / Effects / Grass** | **`Medium`** *(DLC Shadow of the Erdtree: `Low`/`Medium`)* | Konstante 30–40 Basis-FPS |
| **Motion Blur** | **AUS** | Bessere Übersicht im Kampf |

---

## 🚀 Schritt 2: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

Da Elden Ring lokal meist zwischen 35 und 45 FPS pendelt, sorgt ein Vulkan-Layer für einen enormen Flüssigkeits-Sprung *(Online-Nutzung mit EAC wie immer auf eigenes Risiko!)*:
* **Basis-Lock:** **30 FPS** (auf High/Medium, sehr stabil) oder **40 FPS** (auf Medium/Low).
* **`Decky LSFG-VK 2.0`:** **`2x`**, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 80–85 %* → **60 FPS** (LCD) bzw. **80 FPS** (OLED).
* **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60`/`80`) – glättet besonders die anspruchsvolleren Areale im DLC *Shadow of the Erdtree*.
* **Kampf-Tipp:** Bei extrem knappen Ausweich-/Parier-Timings (Endbosse, PvP) Frame Gen kurz ausschalten für direktes Input-Verhalten!

---

## 💡 Zusätzliche Performance-Tipps speziell für ELDEN RING

* **Shader-Cache-Vorteil auf SteamOS:** Valve liefert für Elden Ring optimierte Vulkan-Shader-Caches – lasse **Shader Pre-Caching unbedingt AN**, damit die berühmten PC-Mikroruckler verschwinden!
* **40 Hz / 40 FPS ohne Frame Gen:** Wer keinen Input-Lag toleriert, sperrt das Spiel auf **40 FPS @ 40 Hz (LCD) / 80 Hz (OLED)** – deutlich reaktionsfreudiger als 30 FPS bei gleichzeitig sauberem Pacing.
* **BIOS-Undervolting** (`-20 mV` bis `-30 mV`) hält den Takt in offenen Gebieten (Liurnia, Shadow Realm) merklich stabiler.

---

[⬅️ GTA V Enhanced](./07-gta-v-enhanced.md) | [🏠 Hauptseite](../README.md) | [Weiter: Hogwarts Legacy ➡️](./09-hogwarts-legacy.md)
