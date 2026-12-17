[⬅️ Zurück zur Hauptseite](../README.md) | [Weiter zu Methode 2: SteamOS / Gamescope FSR ➡️](./02-steamos-gamescope-fsr.md)

# 1. In-Game Temporale Upscaler & Dynamische Auflösung (FSR 3.1/4, XeSS 3.0, TSR, DRS)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Aufwand:** 🟢 Minimal

Die erste und wichtigste Anlaufstelle für jedes moderne Spiel sind die **direkt im Spiel integrierten temporalen Upscaler**.

---

## 🔍 Wie es funktioniert

Das Spiel rendert die 3D-Szene intern in einer niedrigeren Auflösung (z. B. `853×533` bei *Quality*) und rekonstruiert das Bild mithilfe von **Bewegungsvektoren (Motion Vectors)**, Tiefenpuffern und vorherigen Frames auf native `1280×800`. **Texte, Menüs und HUD bleiben dabei gestochen scharf in nativer Auflösung.**

* **Intel XeSS (2.x / 3.0 via DP4a):** Läuft ohne Intel-GPU über den DP4a-Pfad auf dem Steam Deck. Kostet minimal mehr GPU-Zeit als FSR 2/3, liefert auf 800p aber häufig die **ruhigste, flimmerärmste Bildqualität**.
* **AMD FSR (2.x / 3.1.x / 4.x):** Sehr performant auf der AMD-RDNA-2-APU. FSR 3.1.x ist deutlich sauberer als älteres FSR 2.0/2.1. Manche Titel bieten zudem natives **FSR 3 Frame Generation**.
* **Unreal Engine TSR:** In vielen UE5-Titeln verbaut; oft ruhiger als älteres FSR 2, aber etwas rechenintensiver.
* **Dynamic Resolution Scaling (DRS):** Senkt die interne Auflösung nur dynamisch ab, wenn die Ziel-FPS unterschritten werden.

---

## ⚖️ Bewertung

| Kriterium | Bewertung | Details |
| :--- | :---: | :--- |
| **Bildqualität** | ⭐⭐⭐⭐☆ | Scharfes UI, gute Kantenglättung. Rangfolge auf 800p meist: XeSS 3.0 ≥ FSR 3.1 > TSR > FSR 2. |
| **FPS-Gewinn** | ⭐⭐⭐⭐☆ | +25 % bis +60 % FPS bei GPU-limitierten Spielen. |
| **Input-Lag** | 🟢 Sehr niedrig | Bei reinem Upscaling sogar geringer als nativ (durch mehr FPS). |
| **Sicherheit** | ⭐⭐⭐⭐⭐ | Offiziell im Spiel integriert, 100 % Anti-Cheat-sicher. |

---

## 🛠️ Schritt-für-Schritt-Anleitung

1. **Auflösung im Spiel nativ lassen:**
   * Handheld: **`1280×800`** | Docked: native TV-/Monitor-Auflösung (z. B. `1920×1080`).
2. **SteamOS-Filter neutral stellen:**
   * Quick Access Menü (`...`) → Performance-Tab → **Skalierungsfilter auf `Linear`** stellen.
3. **Upscaler wählen (Test-Reihenfolge auf 800p):**
   1. **Intel XeSS** (oft beste Bildruhe auf 800p)
   2. **AMD FSR 3.1.x** (bester Kompromiss aus FPS & Qualität)
   3. **Unreal Engine TSR** (bei UE5 testen)
   4. **AMD FSR 2.x** (nur falls nichts Neueres vorhanden ist)
4. **Qualitätsstufe für 800p:**
   * **Native AA (100 %):** Beste Grafik (besser als Standard-TAA), kein FPS-Gewinn.
   * **Quality (~67 % → ~853×533 intern):** **Sweet Spot für das Steam Deck.**
   * **Balanced (~59 % → ~753×470 intern):** Gut für anspruchsvolle Titel (besonders mit XeSS).
   * **Performance (~50 % → 640×400 intern):** Auf 800p nur im Notfall (starkes Krieseln/Unschärfe).
5. **Schärfe & Störfilter anpassen:**
   * In-Game-Sharpness moderat auf **20–45 %** stellen.
   * **Motion Blur, Film Grain und Chromatic Aberration ausschalten** – sie verschlechtern temporale Upscaler auf 800p massiv.
6. **Optional: Natives In-Game Frame Generation:**
   * Nur einschalten, wenn das Spiel ohne FG mindestens **35–40 stabile FPS** erreicht.

---

[⬅️ Zurück zur Hauptseite](../README.md) | [Weiter zu Methode 2: SteamOS / Gamescope FSR ➡️](./02-steamos-gamescope-fsr.md)
