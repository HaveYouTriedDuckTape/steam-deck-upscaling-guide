[⬅️ 01 – In-Game Upscaler](./01-ingame-upscaling.md) | [🏠 Hauptseite](../README.md) | [Weiter: 03 – MAKO 5.5 ➡️](./03-mako-5-5.md)

# 02. SteamOS / Gamescope Scaling (FSR 1, Sharp/NIS, Integer & Docked)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Aufwand:** 🟢 Minimal | **Kosten:** Kostenlos

> **⚡ TL;DR:** Systemweites Upscaling für **ältere Spiele ohne eigenen Upscaler**, **Pixel-Art** und den **TV-/Docked-Modus**. Wichtig: Gamescope-FSR wird **erst aktiv**, wenn du im Spiel eine **niedrigere Auflösung** als `1280×800` einstellst!

---

## 🔍 Verfügbare Filter im Quick Access Menü

* **FSR (AMD FSR 1.0):** Räumliches Edge-Adaptive-Upscaling mit Schärferegler (`0`–`5` im QAM).
* **Sharp (NVIDIA Image Scaling / NIS):** Oft etwas knackiger als FSR 1 – direkten Vergleich im Spiel wert.
* **Integer / Pixel:** Ideal für Retro- und Pixel-Art-Spiele (keine Unschärfe; *Integer* nutzt exakte ganzzahlige Faktoren).
* **Linear:** Standard (bei nativer Auflösung wählen).

*(Nachteil gegenüber In-Game-Upscalern: Da räumlich auf das fertige Bild skaliert wird, werden **Texte und HUD mit-skaliert**.)*

---

## 🛠️ Schritt-für-Schritt-Anleitung (Gaming Mode)

### Schritt 1: Spiel auf niedrigere Auflösung stellen
1. Öffne im Spiel die Grafikeinstellungen → Anzeigemodus auf **Fenster (Windowed)** oder **Randloses Fenster (Borderless)**.
2. Senke die Auflösung unter die Bildschirmauflösung:

| Modus | Empfohlene In-Game-Auflösung | Ergebnis |
| :--- | :--- | :--- |
| **Handheld (`1280×800`) – Scharf** | `1024×640` oder `960×600` | Gute Lesbarkeit + solider FPS-Schub |
| **Handheld (`1280×800`) – Leistung** | `853×533` oder `800×500` | Nur wenn sonst unter 30 FPS |
| **Docked am 1080p / 4K TV** | `1280×720` oder `1600×900` | **Vorher in Steam:** *Eigenschaften → Spielauflösung → `Nativ`*! |

*Bietet ein Spiel keine 16:10-Auflösung an, erzwinge sie vor dem Start über **Steam → Spiel → Eigenschaften → Allgemein → Spielauflösung**.*

### Schritt 2: Filter aktivieren & prüfen
1. Drücke `...` → Performance-Tab → **Profil pro Spiel aktivieren**.
2. **Skalierungsmodus:** `Auto` oder `Fit` (Pixel-Art: `Integer`).
3. **Skalierungsfilter:** `FSR` (Schärfe **`2`–`3`**) oder `Sharp`.
4. **Funktions-Check:** Performance-Overlay kurz auf **Stufe 4** stellen → oben links muss **`FSR: ON`** in Grün stehen!

> [!TIP]
> **Profi-Kombi:** Da FSR 1 keine eigene Kantenglättung hat, schalte im Spiel **TAA** oder **SMAA** ein und jegliches In-Game-Sharpening aus.

---

## 💻 Hinweis zu CLI-Startoptionen (Nur Desktop Mode!)

Im **Gaming Mode** läuft Steam bereits in Gamescope – starte dort **kein** verschachteltes `gamescope ... -- %command%`. Nutze CLI-Befehle nur im **Desktop Mode**:

```bash
# WICHTIG: Die CLI-Skala von --fsr-sharpness ist UMGEKEHRT zum QAM!
# 0 = maximale (aggressive) Schärfe | 20 = minimale Schärfe | 10-12 = moderat
gamescope -W 1280 -H 800 -w 960 -h 600 -F fsr --fsr-sharpness 10 -- %command%
```

---

[⬅️ 01 – In-Game Upscaler](./01-ingame-upscaling.md) | [🏠 Hauptseite](../README.md) | [Weiter: 03 – MAKO 5.5 ➡️](./03-mako-5-5.md)
