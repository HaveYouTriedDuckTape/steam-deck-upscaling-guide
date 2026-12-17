[⬅️ Methode 1: In-Game Upscaling](./01-ingame-upscaling.md) | [🏠 Hauptseite](../README.md) | [Methode 3: MAKO 5.5 ➡️](./03-mako-5-5.md)

# 2. SteamOS / Gamescope System-Upscaling (FSR 1, Sharp/NIS, Integer & Pixel)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Aufwand:** 🟢 Minimal

Über den integrierten Compositor **Gamescope** bietet SteamOS ein systemweites Upscaling, das mit **jedem Spiel** funktioniert – ideal für ältere Titel ohne Upscaler, Pixel-Art-Spiele und den Docked-Modus am TV.

---

## 🔍 Die verfügbaren Filter

* **FSR (AMD FSR 1.0):** Räumliches Edge-Adaptive-Upscaling mit Schärferegler (`0`–`5` im QAM).
* **Sharp (NVIDIA Image Scaling / NIS):** Alternative zu FSR 1, häufig etwas knackiger.
* **Integer & Pixel:** Perfekt für Retro-/Pixel-Art-Spiele (keine verwaschenen Kanten; *Integer* skaliert exakt ganzzahlig wie 2x/3x).
* **Linear:** Standardfilter (ohne Extrakosten bei nativer Auflösung).

---

## ⚖️ Bewertung

| Kriterium | Bewertung | Details |
| :--- | :---: | :--- |
| **Bildqualität** | ⭐⭐⭐☆☆ | Solide für 960×600 → 800p oder 720p → 1080p; **HUD & Schrift werden aber mit-skaliert**. |
| **FPS-Gewinn** | ⭐⭐⭐☆☆ | +15 % bis +40 % FPS (je nach gewählter Spielauflösung). |
| **Input-Lag** | 🟢 Sehr niedrig | Kein spürbarer Overhead. |
| **Kompatibilität** | ⭐⭐⭐⭐⭐ | Läuft in 100 % aller Spiele im Gaming Mode. |

---

## 🛠️ Schritt-für-Schritt-Anleitung (Gaming Mode)

> [!IMPORTANT]
> **Der häufigste Fehler:** Gamescope-FSR bleibt komplett **inaktiv**, solange das Spiel in nativer Bildschirmauflösung (`1280×800`) läuft! Du **musst** im Spiel zuerst eine niedrigere Auflösung wählen.

### Schritt 1: Niedrigere Spiel-Auflösung einstellen
1. Öffne die Grafikeinstellungen des Spiels.
2. Stelle den Modus auf **Fenster (Windowed)** oder **Randloses Fenster (Borderless)**.
3. Wähle eine niedrigere Auflösung:

| Ziel | Empfohlene In-Game-Auflösung | Einsatzzweck |
| :--- | :--- | :--- |
| **Handheld (1280×800) – Scharf** | `1024×640` oder `960×600` | Beste Balance aus FPS & Textlesbarkeit |
| **Handheld (1280×800) – Leistung** | `853×533` oder `800×500` | Nur wenn das Spiel sonst unter 30 FPS fällt |
| **Docked auf 1080p / 4K TV** | `1280×720` oder `1600×900` | Ideal fürs Wohnzimmer (vorher in Steam: *Eigenschaften → Spielauflösung → Nativ*) |

*Falls das Spiel keine passende Auflösung anbietet, erzwinge sie vor dem Start im Gaming Mode über: **Spiel → Eigenschaften (Zahnrad) → Allgemein → Spielauflösung**.*

### Schritt 2: Filter im Quick Access Menü aktivieren
1. Drücke `...` → **Performance-Tab** → **Profil pro Spiel verwenden** einschalten.
2. Setze **Skalierungsmodus** auf `Auto` oder `Fit` (für Pixel-Art: `Integer`).
3. Wähle **Skalierungsfilter: `FSR`** (oder teste `Sharp`).
4. Stelle **FSR-Schärfe** im QAM auf **`2` oder `3`** (`0` = weich, `5` = maximal scharf).
5. **Kontrolle:** Schalte das Performance-Overlay kurz auf **Stufe 4** → oben links muss **`FSR: ON`** in Grün erscheinen!

> [!TIP]
> Aktiviere im Spiel (falls vorhanden) **TAA** oder **SMAA** und deaktiviere In-Game-Schärfung. Da FSR 1 keine eigene Kantenglättung bietet, sieht *TAA + Gamescope FSR 1* deutlich ruhiger aus.

---

## 💻 Hinweis zu Gamescope-Startoptionen (Nur Desktop Mode!)

Im **Gaming Mode** läuft Steam bereits innerhalb von Gamescope – starte dort **kein** verschachteltes `gamescope ... -- %command%`! Nutze die CLI-Parameter nur im **Desktop Mode**:

```bash
# ACHTUNG: Per CLI ist die Skala bei --fsr-sharpness UMGEKEHRT!
# 0 = maximale Schärfe (sehr aggressiv), 20 = minimale Schärfe.
# Moderater Startwert für 960x600 -> 1280x800: 10 bis 12
gamescope -W 1280 -H 800 -w 960 -h 600 -F fsr --fsr-sharpness 10 -- %command%
```

---

[⬅️ Methode 1: In-Game Upscaling](./01-ingame-upscaling.md) | [🏠 Hauptseite](../README.md) | [Methode 3: MAKO 5.5 ➡️](./03-mako-5-5.md)
