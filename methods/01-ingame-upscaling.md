[🏠 Hauptseite](../README.md) | [Weiter: 02 – Gamescope Scaling ➡️](./02-steamos-gamescope-scaling.md)

# 01. In-Game Temporale Upscaler (XeSS 3.0, FSR 3.1/4, TSR & DRS)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Aufwand:** 🟢 Minimal | **Kosten:** Kostenlos

> **⚡ TL;DR:** Immer deine **erste Wahl**. Lasse das Spiel auf nativen **`1280×800`**, stelle den SteamOS-Filter auf **`Linear`** und teste auf 800p zuerst **Intel XeSS (`Quality`/`Balanced`)** vor **AMD FSR 3.1**.

---

## 🔍 Wie es funktioniert

Temporale Upscaler rendern die 3D-Welt intern in geringerer Auflösung und rekonstruieren das Bild anhand von **Bewegungsvektoren (Motion Vectors)** und vorherigen Frames auf native `1280×800`. **HUD, Menüs und Texte bleiben dabei gestochen scharf in nativer Auflösung.**

* **Intel XeSS (2.x / 3.0 via DP4a):** Läuft über den offenen DP4a-Pfad auf dem Steam Deck. Minimal höherer GPU-Bedarf als FSR 2/3, liefert auf 800p aber meist die **ruhigste, flimmerärmste Darstellung** (besonders bei dünnen Linien, Haaren & Effekten).
* **AMD FSR (2.x / 3.1.x / 4.x):** Sehr schnell auf RDNA 2. **FSR 3.1.x** flimmert deutlich weniger als älteres FSR 2.x. *(Natives FSR 4 erfordert RDNA 4 – auf dem Deck greift automatisch FSR 3.1, außer du nutzt Singleplayer-Mods wie [HelixSR](./05-helixsr-fsr4-lite-dlss.md).)*
* **Unreal Engine TSR:** Nativ in UE5-Spielen; optisch oft stabiler als FSR 2, aber rechenintensiver.
* **Dynamic Resolution Scaling (DRS):** Senkt die interne Auflösung nur in Kampfmomenten automatisch ab, um die Ziel-FPS zu halten.

---

## 🛠️ Schritt-für-Schritt-Anleitung

1. **Auflösung im Spiel nativ lassen:** Handheld **`1280×800`** | Docked: native TV-/Monitor-Auflösung (`1920×1080`).
2. **SteamOS-Filter neutral stellen:** `...`-Taste → Performance-Tab → **Skalierungsfilter = `Linear`**.
3. **Upscaler wählen (empfohlene Test-Reihenfolge auf 800p):**
   1. **Intel XeSS** (oft beste Bildruhe)
   2. **AMD FSR 3.1.x** (bester Kompromiss aus FPS & Qualität)
   3. **UE5 TSR**
   4. **AMD FSR 2.x**
4. **Qualitätsstufe für 800p richtig wählen:**

| Stufe | Interne Auflösung (bei 800p) | Empfehlung fürs Steam Deck |
| :--- | :---: | :--- |
| **Native AA (100 %)** | `1280×800` | Beste Kantenglättung (besser als TAA), kein FPS-Gewinn |
| **Quality (~67 %)** | `~853×533` | ⭐ **Sweet Spot** – beste Balance aus Schärfe & +25–40 % FPS |
| **Balanced (~59 %)** | `~753×470` | Sehr gut bei fordernden Titeln (besonders mit XeSS) |
| **Performance (~50 %)** | `640×400` | Nur als Notlösung (auf 800p oft unruhig/verwaschen) |

5. **Störfilter ausschalten:** Deaktiviere **Motion Blur**, **Film Grain** und **Chromatic Aberration** und halte In-Game-Sharpness moderat (**20–45 %**).
6. **Natives In-Game Frame Generation:** Nur aktivieren, wenn ohne FG mindestens **35–40 stabile Basis-FPS** erreicht werden (und prüfe auf HUD-Artefakte – in manchen Spielen wie *Cyberpunk 2077* oder *Witcher 3 Remastered* sind [MAKO 5.5](./03-mako-5-5.md) oder [Decky LSFG-VK](./04-lossless-scaling-lsfg-vk.md) sauberer).

---

[🏠 Hauptseite](../README.md) | [Weiter: 02 – Gamescope Scaling ➡️](./02-steamos-gamescope-scaling.md)
