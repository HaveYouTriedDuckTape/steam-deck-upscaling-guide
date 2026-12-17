[⬅️ 07 – Post-Processing & HDR](./07-postprocessing-hdr.md) | [🏠 Hauptseite](../README.md) | [Weiter: 09 – Externes Streaming ➡️](./09-external-streaming.md)

# 08. System-, APU- & Hardware-Tuning (Kostenlose FPS für JEDES Spiel)

> **Stand:** Dezember 2026 (`SteamOS 3.9`) | **Anti-Cheat:** ✅ 100 % sicher | **Kosten:** Kostenlos

> **⚡ TL;DR:** Bevor du Grafikdetails zerlegst, hole dir **kostenlose Stabilität und +10–25 % bessere 1%-Lows** durch: **Steam Game Recording AUS**, **40/45-Hz-Ziel**, **sicheres BIOS-Undervolting (-20 bis -30 mV)**, **GPU-Takt-Balancing bei CPU-Limit**, **NVMe-SSD** und das gezielte Abschalten der 5 größten Grafik-Fresser.

---

## 1. Sofort-Gewinn in 60 Sekunden (Zero-Risk-Checkliste)

- [ ] **Steam Game Recording deaktivieren:** *Einstellungen → Spielaufnahme → Hintergrundaufnahme AUS* (oder pro AAA-Spiel abschalten). Spart permanent **3–8 % GPU-/CPU-Last**, RAM und Speicherbandbreite!
- [ ] **Shader Pre-Caching AN lassen:** *Einstellungen → Downloads → Shader-Vorab-Caching aktivieren*. Verhindert massives Nachladeruckeln beim Betreten neuer Gebiete.
- [ ] **Anspruchsvolle Spiele auf die interne NVMe-SSD:** Open-World- & UE5-Titel (*Path of Exile 2*, *Cyberpunk 2077*, *Hogwarts Legacy*, *Baldur’s Gate 3*, *Palworld*) stottern von langsamen microSD-Karten deutlich häufiger.
- [ ] **Aktuelles Proton nutzen:** **Proton Experimental** testen oder über **ProtonUp-Qt** (Discover Store) das neueste **`GE-Proton`** installieren.

---

## 2. Die „Golden 40“ (LCD) & „Golden 45“ (OLED) + Minimaler Input-Lag

| Ziel-FPS | Frametime | Wann nutzen? |
| :---: | :---: | :--- |
| **30 FPS** | `33,3 ms` | Schwerste AAA-Spiele / perfekte Basis für `2x` Frame Gen (→ 60 FPS LCD) |
| **40 FPS** ⭐ | `25,0 ms` | **Exakte gefühlte Mitte zwischen 30 & 60 FPS!** Läuft auf OLED automatisch bei **80 Hz** (weniger Lag!) |
| **45 FPS** ⭐ | `22,2 ms` | **Sweet Spot für Steam Deck OLED (90 Hz)** – oder Basis für `2x` Frame Gen (→ 90 FPS) |
| **60 FPS** | `16,6 ms` | Nur wenn lokal stabil erreichbar oder via Frame Gen |

* **Latenz-Tipp:** Wenn ein Spiel einen sauberen **In-Game-FPS-Limiter** hat, nutze bevorzugt diesen (VSync im Spiel AUS) und aktiviere im SteamOS-QAM optional **Tearing erlauben (Allow Tearing)** – das spart spürbar Input-Lag, besonders in Kombination mit Frame Generation! *(SteamOS 3.9.x hat zudem das Frame-Timing des eigenen Limiters verbessert.)*

---

## 3. Offizielles BIOS-Undervolting (Mehr Boost innerhalb von 15 Watt)

Weniger Spannung = weniger Hitze & geringerer Stromverbrauch → CPU und GPU halten innerhalb des **15-Watt-Limits** stabilere, höhere Boost-Taktraten bei leiserem Lüfter!

1. Steam Deck **komplett herunterfahren**.
2. **Lauter (`+`) gedrückt halten** + kurz **Power** drücken (bis zum Signalton) → BIOS.
3. Navigiere zu **Setup Utility → Advanced → CPU / GPU / SOC Undervolt**.
4. Taste dich konservativ in **`-10 mV`-Schritten** nach unten (viele Geräte laufen absolut stabil mit **`-20 mV` bis `-30 mV`** auf allen drei Reglern; jedes Silizium ist individuell!).
5. Nach jedem Schritt mindestens 30 Minuten in einem fordernden Spiel testen.

> [!TIP]
> **Notfall-Reset (falls der Wert zu aggressiv war und das Deck nicht bootet):** Halte **`Leiser (-)` + `...`-Taste + Power-Button** gedrückt, bis die Power-LED mehrfach blinkt → BIOS/CMOS wird gefahrlos zurückgesetzt!

---

## 4. Das 15-Watt-Budget steuern (Manueller GPU-Takt)

CPU und GPU teilen sich gemeinsam **15 Watt**:
* **Bei CPU-Limit (Overlay zeigt CPU ~90–100 %, GPU < 85 % – z. B. *PoE 2*, *BG3 Akt 3*, *Helldivers 2*, Emulatoren):**
  * **Manuellen GPU-Takt** im QAM auf **`1000–1200 MHz`** begrenzen → mehr Strom wandert zur CPU → **deutlich ruhigere 1%-Low-FPS**!
* **Bei schwankender GPU-Last mit Mikrorucklern:**
  * Fester GPU-Takt von **`1400–1600 MHz`** verhindert Taktsprünge.
* **Ansonsten:** Manuellen GPU-Takt standardmäßig **AUS** lassen!

---

## 5. Die 6 größten universellen FPS-Fresser in Spielmenüs

Wenn ein Spiel ruckelt, drehe immer zuerst diese Einstellungen herunter (statt sofort Texturen matschig zu machen):

| Einstellung | Typischer FPS-Gewinn beim Senken | Optik-Verlust auf 7" / 7,4" |
| :--- | :---: | :---: |
| **1. Raytracing (alle Varianten)** | **+30 % bis +80 %** | Gering – auf dem Deck fast immer **AUS** |
| **2. Global Illumination (SSGI / GI)** | **+15 % bis +30 %** | Moderat – größter Hebel z. B. in *PoE 2* & *Helldivers 2* |
| **3. Volumetric Fog & Clouds** | **+10 % bis +25 %** | Sehr gering – fast immer auf **`Low`** stellen |
| **4. Shadow Quality & Reflections** | **+10 % bis +20 %** | Gering – **`Low` bis `Medium`** reicht auf 800p |
| **5. Crowd / Population Density & View Distance** | **+10 % bis +25 % (CPU!)** | Entscheidend gegen Ruckler in Städten (*BG3*, *Hogwarts*, *CP2077*) |
| **6. Audio Channel Count** *(oft vergessen!)* | **+5 % bis +15 % (CPU!)** | Kaum hörbar – Geheimwaffe in *PoE 2* |

**Was du fast kostenlos hoch lassen kannst:** **Texture Quality (`Medium`–`High`/`Ultra`, solange VRAM reicht)** und **Anisotropic Filtering (`4x`–`8x`)** kosten kaum FPS, sorgen aber für ein gestochen scharfes Bild!

---

## 6. Thermik & Mythen-Check (Stand Ende 2026)

* **Kühlung / Thermal Throttling:** Erreicht deine APU im Overlay dauerhaft **90–95 °C+** und taktet plötzlich ab, prüfe Lüftungsschlitze auf Staub (und vermeide weiche Decken unter dem Ansaugschlitz). Bei älteren LCD-Decks bringt das Ersetzen ausgetrockneter Wärmeleitpaste durch ein **PTM7950**-Pad oft 5–10 °C niedrigere Temperaturen.
* **❌ CryoUtilities & VibrantDeck:** Auf **SteamOS 3.6–3.9 überholt** – Valve hat ZRAM-Swap, Speicher-Tweaks und Farbregler nativ eingebaut.
* **❌ UMA Frame Buffer auf 4 GB im BIOS erzwingen:** Lass den Wert auf dem Standard **`1 GB`**! SteamOS weist VRAM dynamisch bis 8 GB zu; feste 4 GB stehlen RAM-hungrigen Spielen (*RDR2*, *Hogwarts Legacy*, *Palworld*) wertvollen Arbeitsspeicher.
* **❌ SMT über PowerTools abschalten:** Der alte SMT-Bug wurde bereits ab SteamOS 3.5 behoben – für PC-Spiele immer **AN** lassen (nur für einzelne alte Emulatoren relevant).

---

[⬅️ 07 – Post-Processing & HDR](./07-postprocessing-hdr.md) | [🏠 Hauptseite](../README.md) | [Weiter: 09 – Externes Streaming ➡️](./09-external-streaming.md)
