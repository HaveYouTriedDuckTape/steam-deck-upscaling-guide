[⬅️ ELDEN RING](./08-elden-ring.md) | [🏠 Hauptseite](../README.md) | [Weiter: HELLDIVERS 2 ➡️](./10-helldivers-2.md)

# 9. Hogwarts Legacy

> **Status:** ✅ Reines Singleplayer-Spiel (alle Mods inkl. **HelixSR & OptiScaler** erlaubt!)  
> **Engpass:** Starkes Asset-Streaming & CPU-Last im Schloss Hogwarts sowie in Hogsmeade.

> **⚡ TL;DR:** **Raytracing AUS**, **Population Quality = `Low`** (entscheidend gegen Hogsmeade-Ruckler!), **Intel XeSS `Quality`** (oder **`HelixSR HLX FSR 4.1.2 Lite`** im `Balanced`-Mode), **In-Game-FG AUS**. Mit **`30–40 Basis-FPS`** + **`Decky LSFG-VK 2.0` (`2x`)** oder **`MAKO 5.5`** fliegst du geschmeidig mit **60–80 FPS** über das Schloss!

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung & Modus** | `1280×800`, Randloses Vollbild, VSync AUS | SteamOS-Filter `Linear` |
| **Upscaler (Ohne Mods)** | **Intel XeSS `Quality`** *(oder FSR 3 `Quality`)* | Sharpness auf `0.2` halten |
| **In-Game Frame Gen** | **AUS** | Auf 800p unruhiger als LSFG-VK / MAKO |
| **Raytracing (alle 3)** | **AUS** | Auf dem Deck nicht sinnvoll |
| **Texture & Material Quality** | **`High`** | Schöne Schloss-Details bei geringen Kosten |
| **Population Quality** | **`Low`** | **Wichtigster CPU-Hebel** für Hogsmeade & Hogwarts! |
| **Fog / Sky / Foliage / Shadows / View Distance** | **`Medium`** *(Foliage/Shadows bei 40 FPS ggf. `Low`)* | Gute Balance beim Besenflug |
| **Film Grain / CA / Depth of Field / Motion Blur** | **Alle AUS** | Klareres Bild |

---

## 🚀 Schritt 2: Mods & Frame Generation (Singleplayer-Bonus)

* **Bestes Upscaling (Singleplayer):** **[HelixSR-Decky](../methods/05-helixsr-fsr4-lite-dlss.md)** mit **`HLX FSR 4` (FSR 4.1.2 Lite)** auf `Balanced` reduziert das typische Laub- und Architektur-Flimmern enorm.
* **Frame Generation (`60–80 FPS`):**
  * Basis-FPS im Spiel auf stabile **`30 FPS`** (100 % konstant) oder **`40 FPS`** begrenzen.
  * **`Decky LSFG-VK 2.0`:** **`2x`**, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 75–80 %*.
  * **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60` LCD / `80` OLED) – ideal für den Wechsel zwischen ruhigen Innenräumen und offenem Besenflug.

---

## 💡 Zusätzliche Performance-Tipps speziell für Hogwarts Legacy

* **NVMe-SSD ist Pflicht:** Das Spiel streamt beim Öffnen von Türen und beim Fliegen pausenlos Assets – von einer microSD kommt es zu langen Tür-Wartezeiten und heftigen Hängern.
* **UMA Frame Buffer auf `1 GB` belassen & Steam Game Recording AUS:** Hogwarts Legacy nutzt sehr viel Arbeitsspeicher – voller System-RAM reduziert Streaming-Ruckler drastisch!
* **CPU-Spitzen in Hogsmeade:** Teste **Manuellen GPU-Takt `1200 MHz`**, wenn im Dorf die CPU-Auslastung dauerhaft über 90 % liegt.

---

[⬅️ ELDEN RING](./08-elden-ring.md) | [🏠 Hauptseite](../README.md) | [Weiter: HELLDIVERS 2 ➡️](./10-helldivers-2.md)
