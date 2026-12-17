[⬅️ Path of Exile 2](./01-path-of-exile-2.md) | [🏠 Hauptseite](../README.md) | [Weiter: Red Dead Redemption 2 ➡️](./03-red-dead-redemption-2.md)

# 2. Cyberpunk 2077 (Patch 2.3+)

> **Status:** ✅ Reines Singleplayer-Spiel (alle Mods inkl. **HelixSR & OptiScaler** erlaubt!)  
> **Besonderheit:** Patch 2.3 brachte natives **Intel XeSS 2.0** und **AMD FSR 3.1**.

> **⚡ TL;DR:** Ignoriere das alte „Steam Deck“-Preset. Nutze **`1280×800`**, **Intel XeSS 2.0 (`Quality`/`Balanced`)** – oder für die allerbeste Grafik **`HelixSR` (`HLX FSR 4.1.2 Lite`)**. **In-Game FSR 3.1 FG AUS lassen** (HUD-Artefakte) und stattdessen **`Decky LSFG-VK 2.0`** oder **`MAKO 5.5`** (`30→60` / `40→80 FPS`) nutzen!

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung & Modus** | `1280×800`, Vollbild, VSync AUS | SteamOS-Filter auf `Linear` |
| **Upscaler (Ohne Mods)** | **Intel XeSS 2.0** (`Quality` / `Balanced`) | Deutlich weniger Flimmern an Neon/Gittern als FSR 2.1/3.1 |
| **In-Game Frame Gen** | **AUS** | Bekannt für fehlerhaftes Vignetten-/HUD-Masking |
| **Texture Quality** *(Hauptmenü)* | **`High`** | Sieht super aus, kaum FPS-Verlust |
| **Raytracing** | **AUS** | Zu schwer für 15W-APU |
| **Volumetric Fog & Clouds** | **`Low`** / **`Medium`** | Größter GPU-Hebel in Night City |
| **Cascaded Shadows Range/Res** | `Medium` / `Low` | Stabilisiert FPS bei Tag & Fahrten |
| **Screen Space Reflections** | `Low` oder `Medium` | Verhindert starkes Krieseln auf nassen Straßen |
| **Crowd Density (Gameplay-Tab!)** | **`Medium`** *(Dogtown: `Low`)* | **Massiver CPU-Booster** im Zentrum & DLC *Phantom Liberty* |
| **Motion Blur / Film Grain / CA** | **Alle AUS** | Deutlich saubereres Upscaling |

---

## 🚀 Schritt 2: Mods & Frame Generation (Singleplayer-Bonus)

* **Bestes Upscaling (Singleplayer-Upgrade):** Installiere **[HelixSR-Decky](../methods/05-helixsr-fsr4-lite-dlss.md)** und aktiviere **`HLX FSR 4` (FSR 4.1.2 Lite)** im `Balanced`- oder `Performance`-Modus – das schärfste, ruhigste Night City auf dem Steam Deck.
* **Frame Generation (`60–80 FPS`):**
  * **Basis-FPS im Spiel begrenzen:** **`30 FPS`** (LCD / oder für absolut stabiles *Dogtown*) bzw. **`40 FPS`** (OLED im Hauptspiel).
  * **`Decky LSFG-VK 2.0`:** `2x`, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 75–80 %*.
  * **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60` LCD / `80` OLED) – ideal, weil Dogtown und Hauptspiel unterschiedlich fordern!
  * *(Alternative über [OptiScaler](../methods/06-optiscaler-dittosr.md): Intel `XeFG` testen.)*

---

## 💡 Zusätzliche Performance-Tipps speziell für Cyberpunk 2077

* **HDD-Modus (Gameplay-Tab):** Bei Installation auf der **internen NVMe-SSD** auf **AUS** stellen (auf microSD auf **Auto** lassen).
* **Dogtown (*Phantom Liberty*):** Deutlich CPU-lastiger als Night City – senke dort **Crowd Density auf `Low`** und begrenze bei CPU-Spitzen testweise den **Manuellen GPU-Takt auf `1200 MHz`**.
* **Undervolting & Steam Game Recording AUS** stabilisieren schnelle Autofahrten spürbar.

---

[⬅️ Path of Exile 2](./01-path-of-exile-2.md) | [🏠 Hauptseite](../README.md) | [Weiter: Red Dead Redemption 2 ➡️](./03-red-dead-redemption-2.md)
