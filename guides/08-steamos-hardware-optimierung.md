[⬅️ Methode 7: Post-Processing (vkBasalt & ReShade)](./07-postprocessing-vkbasalt-reshade.md) | [🏠 Hauptseite](../README.md) | [Methode 9: Game-Streaming ➡️](./09-streaming-moonlight-geforcenow.md)

# 8. SteamOS-, APU- & Hardware-Optimierung (Das Fundament)

> **Stand:** Dezember 2026 (`SteamOS 3.9` / `3.9.9 Beta`) | **Anti-Cheat:** ✅ 100 % sicher

Upscaling und Frame Generation wirken erst dann wirklich rund, wenn **Frame-Pacing, Energieverteilung und Software-Basis** sauber eingestellt sind.

---

## ⚖️ Überblick

| Maßnahme | Effekt | Risiko | Aufwand |
| :--- | :--- | :---: | :---: |
| **40 Hz (LCD) / 45 Hz (OLED) Ziel-FPS** | Deutlich flüssiger als 30 FPS bei wenig Last | 🟢 Null | 🟢 10 Sekunden |
| **Manueller GPU-Takt (CPU/GPU-Balance)** | Bessere 1%-Lows in CPU-limitierten Spielen | 🟢 Null | 🟢 30 Sekunden |
| **Proton Experimental / `GE-Proton`** | Performance- & Stutter-Fixes, bessere Video-Codecs | 🟢 Null | 🟢 2 Minuten |
| **BIOS-Undervolting (APU)** | Stabilere Boost-Takte bei 15 W, kühler & leiser | 🟡 Gering (reversibel) | 🟡 15–30 Minuten |

---

## 🛠️ Die 5 wichtigsten Maßnahmen Schritt für Schritt

### 1. Die „Golden 40“ (LCD) bzw. „Golden 45“ (OLED)
Statt das Deck mit hässlichem *Performance*-Upscaling auf instabile 60 FPS zu zwingen, wähle das mathematisch ideale Ziel:
* `30 FPS` = `33,3 ms` pro Bild
* **`40 FPS`** = `25,0 ms` pro Bild (**exakt die gefühlte Mitte zwischen 30 und 60 FPS!** Auf dem OLED läuft 40 FPS automatisch bei **80 Hz**, was zusätzlich Input-Lag spart)
* **`45 FPS` (OLED 90 Hz)** = `22,2 ms` pro Bild (sehr geschmeidig)
* **Einstellung:** Quick Access Menü (`...`) → Performance-Tab → **Profil pro Spiel aktivieren** → Regler auf **40 FPS** oder **45 FPS**.

*(Tipp: SteamOS 3.9.x hat das Frame-Timing des eingebauten Framelimiters – sowohl mit als auch ohne VRR – weiter verbessert.)*

### 2. Das 15-Watt-Budget balancieren (Manueller GPU-Takt)
CPU und GPU teilen sich gemeinsam **15 Watt**.
* **Bei CPU-lastigen Spielen (z. B. *Path of Exile 2*, *Baldur's Gate 3*, Emulatoren):**
  * Begrenze den **Manuellen GPU-Takt** testweise auf **1000–1200 MHz** → die CPU bekommt mehr Strombudget und die **1%-Low-FPS stabilisieren sich spürbar**.
* **Bei stark schwankender GPU-Last:**
  * Ein fester GPU-Takt (**1400–1600 MHz**) verhindert Mikro-Ruckler durch ständiges Heruntertakten.
* *Standardmäßig sonst AUS lassen!*

### 3. Aktuelles Proton nutzen (`Proton Experimental` / `GE-Proton`)
1. Installiere im Desktop Mode über den **Discover Store** die App **ProtonUp-Qt**.
2. Lade darüber die neueste **`GE-Proton`**-Version für Steam herunter.
3. Im Gaming Mode: *Spiel → Eigenschaften → Kompatibilität → `Proton Experimental` oder `GE-Proton` erzwingen*.

### 4. Offizielles BIOS-Undervolting (Mehr Boost innerhalb von 15 Watt)
1. Steam Deck komplett ausschalten.
2. **Lauter (`+`) gedrückt halten** + kurz **Power** drücken → BIOS öffnet sich.
3. Gehe zu **Setup Utility → Advanced → CPU / GPU / SOC Undervolt**.
4. Taste dich vorsichtig in **`-10 mV`-Schritten** nach unten (viele Geräte schaffen stabil **`-20 mV` bis `-30 mV`**).
5. Nach jedem Schritt ausgiebig unter Last testen!
6. **Notfall-Reset (falls das Deck nicht mehr bootet):** Halte **`Leiser (-)` + `...`-Taste + Power-Button** gedrückt, bis die Power-LED mehrfach blinkt → BIOS/CMOS wird sicher auf Werkseinstellungen zurückgesetzt.

### 5. Mythos-Check 2026: Brauche ich noch *CryoUtilities* oder *VibrantDeck*?
> [!NOTE]
> **Nein!** Seit SteamOS 3.5/3.6 (und aktuell **SteamOS 3.9**) integriert Valve ZRAM-Swap, Speicheroptimierungen und native Farb-/Sättigungsregler direkt ab Werk. Die alten Tweaks aus 2022–2023 sind überholt und werden nicht mehr empfohlen.

---

[⬅️ Methode 7: Post-Processing (vkBasalt & ReShade)](./07-postprocessing-vkbasalt-reshade.md) | [🏠 Hauptseite](../README.md) | [Methode 9: Game-Streaming ➡️](./09-streaming-moonlight-geforcenow.md)
